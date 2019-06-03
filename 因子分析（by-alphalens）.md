
## 目录
1. Alphalens是什么？
2. 使用Alphalens的数据准备工作？
3. 如何用Alphalens测试选股因子效果？
4. 什么是信息系数？
5. 如何通过信息系数的可视化呈现进一步观测因子效果？
6. 更多：因子在不同板块的选股能力比较分析

## Alphalen是什么？
Alphalens是一个Python第三方库，专门用于选股因子alpha(α)的绩效分析。

* 因子：
  对股价未来涨跌有预测效果的指标

下载方式： pip install alphalens == 0.2.1

官方网站： http://quantopian.github.io/alphalens/index.html

## 使用Alphalens的数据准备工作？

* factor: MultiIndex（用stack()方法来转换）

* prices: DataFrame

* 索引要求均为日期-datetime日期格式

* 将以上数据通过alphalens处理成标准格式-factor_data 用于进一步分析

下面以沪深300成分股为例，构造选股因子(factor)并


```python
    from jaqs_fxdayu.data import DataView # 可以视为一个轻量级的数据库，数据格式基于pandas，方便数据的调用和处理
    from jaqs_fxdayu.data import RemoteDataService # 数据服务，用于下载数据
    import os
    import warnings
    warnings.filterwarnings("ignore")
    dataview_folder = '../Factor'
    if not (os.path.isdir(dataview_folder)):
        os.makedirs(dataview_folder)
    # 数据下载
    def save_dataview():
        data_config = {
        "remote.data.address": "tcp://data.quantOS.org:8910",
        "remote.data.username": "18566262672",
        "remote.data.password": "eyJhbGciOiJIUzI1NiJ9.eyJjcmVhdGVfdGltZSI6IjE1MTI3MDI3NTAyMTIiLCJpc3MiOiJhdXRoMCIsImlkIjoiMTg1NjYyNjI2NzIifQ.O_-yR0zYagrLRvPbggnru1Rapk4kiyAzcwYt2a3vlpM"
        }
        ds = RemoteDataService()
        ds.init_from_config(data_config)
        dv = DataView()
        props = {'start_date': 20140101, 'end_date': 20140201, 'universe': '000300.SH',
                 'fields': "pb,pe,ps,float_mv,sw1",
                 'freq': 1}
        dv.init_from_config(props, ds)
        dv.prepare_data()
        dv.save_dataview(dataview_folder) # 保存数据文件到指定路径，方便下次直接加载
    # save_dataview()
```

    


```python
# 加载数据

dv = DataView()
dv.load_dataview(dataview_folder)
```

    Dataview loaded successfully.
    


```python
dv.fields
```




    ['close_adj',
     'low_adj',
     'ps',
     'index_weight',
     'open',
     'volume',
     'high',
     'low',
     'ann_date',
     'high_adj',
     'pe',
     'roe',
     'vwap',
     'adjust_factor',
     'vwap_adj',
     'open_adj',
     'float_mv',
     'sw1',
     'index_member',
     'pb',
     'close',
     'quarter',
     'trade_status']




```python
import pandas as pd
from datetime import datetime

factor = dv.get_ts("pb")
factor.index = pd.Index(map(lambda x: datetime.strptime(str(x),"%Y%m%d") , factor.index)) #索引调整为datetime日期格式
factor = factor.stack()#处理成MultiIndex格式（alphalens分析因子必须的格式）

factor.head()
```




                symbol   
    2014-01-02  000001.SZ    1.0563
                000002.SZ    1.2891
                000008.SZ    4.8981
                000009.SZ    3.5794
                000012.SZ    2.3725
    dtype: float64




```python
def change_index(df):
    df.index = pd.Index(map(lambda x: datetime.strptime(str(x),"%Y%m%d") , df.index)) #索引调整为datetime日期格式 
    return df
```


```python
prices = dv.get_ts("close_adj") #获取价格
prices = change_index(prices)
prices.head()
```




<div>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th>symbol</th>
      <th>000001.SZ</th>
      <th>000002.SZ</th>
      <th>000008.SZ</th>
      <th>000009.SZ</th>
      <th>000012.SZ</th>
      <th>000024.SZ</th>
      <th>000027.SZ</th>
      <th>000039.SZ</th>
      <th>000046.SZ</th>
      <th>000059.SZ</th>
      <th>...</th>
      <th>601998.SH</th>
      <th>603000.SH</th>
      <th>603160.SH</th>
      <th>603288.SH</th>
      <th>603699.SH</th>
      <th>603799.SH</th>
      <th>603833.SH</th>
      <th>603858.SH</th>
      <th>603885.SH</th>
      <th>603993.SH</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2014-01-02</th>
      <td>685.432796</td>
      <td>869.28004</td>
      <td>54.679500</td>
      <td>57.244120</td>
      <td>155.894015</td>
      <td>97.545898</td>
      <td>45.840241</td>
      <td>348.968736</td>
      <td>130.848969</td>
      <td>7.635187</td>
      <td>...</td>
      <td>4.617178</td>
      <td>79.318951</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>6.541196</td>
    </tr>
    <tr>
      <th>2014-01-03</th>
      <td>668.619236</td>
      <td>852.96064</td>
      <td>54.375725</td>
      <td>55.721670</td>
      <td>153.407362</td>
      <td>95.883723</td>
      <td>44.750802</td>
      <td>354.379104</td>
      <td>128.507153</td>
      <td>7.359216</td>
      <td>...</td>
      <td>4.545408</td>
      <td>78.055589</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>6.438347</td>
    </tr>
    <tr>
      <th>2014-01-06</th>
      <td>654.047484</td>
      <td>813.79408</td>
      <td>51.702505</td>
      <td>55.234486</td>
      <td>144.799717</td>
      <td>90.754728</td>
      <td>43.745166</td>
      <td>342.656640</td>
      <td>126.458064</td>
      <td>7.006587</td>
      <td>...</td>
      <td>4.473638</td>
      <td>77.762489</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>6.191510</td>
    </tr>
    <tr>
      <th>2014-01-07</th>
      <td>651.805676</td>
      <td>808.35428</td>
      <td>50.973445</td>
      <td>55.112690</td>
      <td>144.034593</td>
      <td>88.760118</td>
      <td>43.577560</td>
      <td>353.026512</td>
      <td>124.408975</td>
      <td>6.883933</td>
      <td>...</td>
      <td>4.461677</td>
      <td>79.743441</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>6.191510</td>
    </tr>
    <tr>
      <th>2014-01-08</th>
      <td>659.091552</td>
      <td>807.26632</td>
      <td>50.001365</td>
      <td>54.138322</td>
      <td>143.652031</td>
      <td>86.338093</td>
      <td>44.080378</td>
      <td>351.448488</td>
      <td>126.165337</td>
      <td>6.853270</td>
      <td>...</td>
      <td>4.473638</td>
      <td>81.865890</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>6.098946</td>
    </tr>
  </tbody>
</table>
<p>5 rows × 488 columns</p>
</div>




```python
import alphalens

#计算目标股票池每只股票的持有期收益，和对应因子值的quantile分类
factor_data = alphalens.utils.get_clean_factor_and_forward_returns(factor, prices, quantiles=5, periods=(1,5,10))
factor_data.head()
```




<div>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th></th>
      <th>1</th>
      <th>5</th>
      <th>10</th>
      <th>factor</th>
      <th>factor_quantile</th>
    </tr>
    <tr>
      <th>date</th>
      <th>asset</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th rowspan="5" valign="top">2014-01-02</th>
      <th>000001.SZ</th>
      <td>-0.024530</td>
      <td>-0.033524</td>
      <td>-0.044154</td>
      <td>1.0563</td>
      <td>1</td>
    </tr>
    <tr>
      <th>000002.SZ</th>
      <td>-0.018773</td>
      <td>-0.066333</td>
      <td>-0.100125</td>
      <td>1.2891</td>
      <td>2</td>
    </tr>
    <tr>
      <th>000008.SZ</th>
      <td>-0.005556</td>
      <td>-0.102222</td>
      <td>-0.054444</td>
      <td>4.8981</td>
      <td>4</td>
    </tr>
    <tr>
      <th>000009.SZ</th>
      <td>-0.026596</td>
      <td>-0.075532</td>
      <td>-0.057447</td>
      <td>3.5794</td>
      <td>4</td>
    </tr>
    <tr>
      <th>000012.SZ</th>
      <td>-0.015951</td>
      <td>-0.093252</td>
      <td>-0.039264</td>
      <td>2.3725</td>
      <td>3</td>
    </tr>
  </tbody>
</table>
</div>



## 如何用Alphalens测试选股因子效果？

* demeaned:是否计算相对收益（减去当日所有assets持有期收益的均值）
* 累计收益计算方法：日化复利再逐日累乘-无法根据该方式复制投资组合


```python
import matplotlib.pyplot as plt
mean_return_by_q, std_err_by_q = alphalens.performance.mean_return_by_quantile(factor_data, by_date=True, demeaned=True)

alphalens.plotting.plot_cumulative_returns_by_quantile(mean_return_by_q, 1)
alphalens.plotting.plot_cumulative_returns_by_quantile(mean_return_by_q, 5)
alphalens.plotting.plot_cumulative_returns_by_quantile(mean_return_by_q, 10)
plt.show()
```

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/5_%E5%9B%A0%E5%AD%90%E7%A0%94%E5%8F%91%E5%B7%A5%E5%85%B7%E5%AE%9E%E6%93%8D/Section_1_%E5%9B%A0%E5%AD%90%E5%88%86%E6%9E%90%EF%BC%88by%2Balphalens%EF%BC%89/output_11_0.png)


![](https://github.com/ChannelCMT/ofo-webshow/blob/master/5_%E5%9B%A0%E5%AD%90%E7%A0%94%E5%8F%91%E5%B7%A5%E5%85%B7%E5%AE%9E%E6%93%8D/Section_1_%E5%9B%A0%E5%AD%90%E5%88%86%E6%9E%90%EF%BC%88by%2Balphalens%EF%BC%89/output_11_1.png)




![](https://github.com/ChannelCMT/ofo-webshow/blob/master/5_%E5%9B%A0%E5%AD%90%E7%A0%94%E5%8F%91%E5%B7%A5%E5%85%B7%E5%AE%9E%E6%93%8D/Section_1_%E5%9B%A0%E5%AD%90%E5%88%86%E6%9E%90%EF%BC%88by%2Balphalens%EF%BC%89/output_11_2.png)



## 什么是信息系数？
度量变量的预测值与实际值之间的相关关系。信息系数是用来评估金融分析师预测技能的一种表现方法。

系数在-1到1之间，越大表示正相关程度强。

这里，我们可以用信息系数来评价一个选股因子效力的好坏。也即，用因子值大小与下一期股票收益大小的相关程度来评估因子。

经验来看，通常|mean(IC)|>0.02可以作为判定一个选股因子有收益预测效力的标准


### 什么是spearman相关系数？
![](https://github.com/ChannelCMT/ofo-webshow/blob/master/5_%E5%9B%A0%E5%AD%90%E7%A0%94%E5%8F%91%E5%B7%A5%E5%85%B7%E5%AE%9E%E6%93%8D/Section_1_%E5%9B%A0%E5%AD%90%E5%88%86%E6%9E%90%EF%BC%88by%2Balphalens%EF%BC%89/spearman%E7%B3%BB%E6%95%B0.png)


其中d为秩次差。

### 什么是秩次差？
A = [1,3,5,7,9]
B = [3,2,4,5,1]

A的排序是1,2,3,4,5

B的排序是3,2,4,5,1

d为排序相减

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/5_%E5%9B%A0%E5%AD%90%E7%A0%94%E5%8F%91%E5%B7%A5%E5%85%B7%E5%AE%9E%E6%93%8D/Section_1_%E5%9B%A0%E5%AD%90%E5%88%86%E6%9E%90%EF%BC%88by%2Balphalens%EF%BC%89/d.png)



接下来我们要计算的因子IC值，即为当期因子值与下期股票收益值的spearman相关系数。


```python
ic = alphalens.performance.factor_information_coefficient(factor_data)
ic.head()
```




<div>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>1</th>
      <th>5</th>
      <th>10</th>
    </tr>
    <tr>
      <th>date</th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2014-01-02</th>
      <td>0.325364</td>
      <td>0.372408</td>
      <td>0.346461</td>
    </tr>
    <tr>
      <th>2014-01-03</th>
      <td>0.094661</td>
      <td>0.233455</td>
      <td>0.287933</td>
    </tr>
    <tr>
      <th>2014-01-06</th>
      <td>0.211379</td>
      <td>0.156397</td>
      <td>0.210309</td>
    </tr>
    <tr>
      <th>2014-01-07</th>
      <td>0.375963</td>
      <td>0.150975</td>
      <td>0.144572</td>
    </tr>
    <tr>
      <th>2014-01-08</th>
      <td>-0.029050</td>
      <td>0.167510</td>
      <td>0.014627</td>
    </tr>
  </tbody>
</table>
</div>



## 如何通过信息系数的可视化呈现进一步观测因子效果？


```python
alphalens.plotting.plot_ic_hist(ic) #因子IC分布
alphalens.plotting.plot_ic_ts(ic) #因子IC时间序列曲线
plt.show()
```

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/5_%E5%9B%A0%E5%AD%90%E7%A0%94%E5%8F%91%E5%B7%A5%E5%85%B7%E5%AE%9E%E6%93%8D/Section_1_%E5%9B%A0%E5%AD%90%E5%88%86%E6%9E%90%EF%BC%88by%2Balphalens%EF%BC%89/output_16_0.png)



![](https://github.com/ChannelCMT/ofo-webshow/blob/master/5_%E5%9B%A0%E5%AD%90%E7%A0%94%E5%8F%91%E5%B7%A5%E5%85%B7%E5%AE%9E%E6%93%8D/Section_1_%E5%9B%A0%E5%AD%90%E5%88%86%E6%9E%90%EF%BC%88by%2Balphalens%EF%BC%89/output_16_1.png)



```python
# 月均IC热度图
mean_monthly_ic = alphalens.performance.mean_information_coefficient(factor_data, by_time='M')
alphalens.plotting.plot_monthly_ic_heatmap(mean_monthly_ic)#因子月均IC表现
plt.show()
```

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/5_%E5%9B%A0%E5%AD%90%E7%A0%94%E5%8F%91%E5%B7%A5%E5%85%B7%E5%AE%9E%E6%93%8D/Section_1_%E5%9B%A0%E5%AD%90%E5%88%86%E6%9E%90%EF%BC%88by%2Balphalens%EF%BC%89/output_17_0.png)



## 将Quantile1的选股结果保存成excel


```python
import numpy as np
excel_data = factor_data[factor_data['factor_quantile']==1]["factor_quantile"].unstack().replace(np.nan, 0)
excel_data.to_excel('./pb_quantile_1_by_alphalens.xlsx')
excel_data.head()
```




<div>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th>asset</th>
      <th>000001.SZ</th>
      <th>000002.SZ</th>
      <th>000024.SZ</th>
      <th>000027.SZ</th>
      <th>000039.SZ</th>
      <th>000059.SZ</th>
      <th>000063.SZ</th>
      <th>000069.SZ</th>
      <th>000157.SZ</th>
      <th>000338.SZ</th>
      <th>...</th>
      <th>601901.SH</th>
      <th>601918.SH</th>
      <th>601939.SH</th>
      <th>601985.SH</th>
      <th>601988.SH</th>
      <th>601991.SH</th>
      <th>601992.SH</th>
      <th>601997.SH</th>
      <th>601998.SH</th>
      <th>603799.SH</th>
    </tr>
    <tr>
      <th>date</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2014-01-02</th>
      <td>1.0</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>0.0</td>
      <td>...</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>1.0</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>0.0</td>
    </tr>
    <tr>
      <th>2014-01-03</th>
      <td>1.0</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>0.0</td>
      <td>...</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>1.0</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>0.0</td>
    </tr>
    <tr>
      <th>2014-01-06</th>
      <td>1.0</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>0.0</td>
      <td>...</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>1.0</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>0.0</td>
    </tr>
    <tr>
      <th>2014-01-07</th>
      <td>1.0</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>0.0</td>
      <td>...</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>1.0</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>0.0</td>
    </tr>
    <tr>
      <th>2014-01-08</th>
      <td>1.0</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>0.0</td>
      <td>...</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>1.0</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>0.0</td>
    </tr>
  </tbody>
</table>
<p>5 rows × 201 columns</p>
</div>



## 更多：因子在不同板块的选股能力比较分析

* 通过groupby参数指定每只股票对应的行业（按行业分组）
* 构造factor_data
* 计算不同行业的平均IC，并可视化呈现


```python
sectors = dv.get_ts("sw1")
sectors = change_index(sectors)
sectors.head()
```




<div>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th>symbol</th>
      <th>000001.SZ</th>
      <th>000002.SZ</th>
      <th>000008.SZ</th>
      <th>000009.SZ</th>
      <th>000012.SZ</th>
      <th>000024.SZ</th>
      <th>000027.SZ</th>
      <th>000039.SZ</th>
      <th>000046.SZ</th>
      <th>000059.SZ</th>
      <th>...</th>
      <th>601998.SH</th>
      <th>603000.SH</th>
      <th>603160.SH</th>
      <th>603288.SH</th>
      <th>603699.SH</th>
      <th>603799.SH</th>
      <th>603833.SH</th>
      <th>603858.SH</th>
      <th>603885.SH</th>
      <th>603993.SH</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2014-01-02</th>
      <td>银行</td>
      <td>房地产</td>
      <td>休闲服务</td>
      <td>综合</td>
      <td>建筑材料</td>
      <td>房地产</td>
      <td>公用事业</td>
      <td>机械设备</td>
      <td>房地产</td>
      <td>化工</td>
      <td>...</td>
      <td>银行</td>
      <td>传媒</td>
      <td>电子</td>
      <td>食品饮料</td>
      <td>机械设备</td>
      <td>有色金属</td>
      <td>轻工制造</td>
      <td>医药生物</td>
      <td>交通运输</td>
      <td>有色金属</td>
    </tr>
    <tr>
      <th>2014-01-03</th>
      <td>银行</td>
      <td>房地产</td>
      <td>休闲服务</td>
      <td>综合</td>
      <td>建筑材料</td>
      <td>房地产</td>
      <td>公用事业</td>
      <td>机械设备</td>
      <td>房地产</td>
      <td>化工</td>
      <td>...</td>
      <td>银行</td>
      <td>传媒</td>
      <td>电子</td>
      <td>食品饮料</td>
      <td>机械设备</td>
      <td>有色金属</td>
      <td>轻工制造</td>
      <td>医药生物</td>
      <td>交通运输</td>
      <td>有色金属</td>
    </tr>
    <tr>
      <th>2014-01-06</th>
      <td>银行</td>
      <td>房地产</td>
      <td>休闲服务</td>
      <td>综合</td>
      <td>建筑材料</td>
      <td>房地产</td>
      <td>公用事业</td>
      <td>机械设备</td>
      <td>房地产</td>
      <td>化工</td>
      <td>...</td>
      <td>银行</td>
      <td>传媒</td>
      <td>电子</td>
      <td>食品饮料</td>
      <td>机械设备</td>
      <td>有色金属</td>
      <td>轻工制造</td>
      <td>医药生物</td>
      <td>交通运输</td>
      <td>有色金属</td>
    </tr>
    <tr>
      <th>2014-01-07</th>
      <td>银行</td>
      <td>房地产</td>
      <td>休闲服务</td>
      <td>综合</td>
      <td>建筑材料</td>
      <td>房地产</td>
      <td>公用事业</td>
      <td>机械设备</td>
      <td>房地产</td>
      <td>化工</td>
      <td>...</td>
      <td>银行</td>
      <td>传媒</td>
      <td>电子</td>
      <td>食品饮料</td>
      <td>机械设备</td>
      <td>有色金属</td>
      <td>轻工制造</td>
      <td>医药生物</td>
      <td>交通运输</td>
      <td>有色金属</td>
    </tr>
    <tr>
      <th>2014-01-08</th>
      <td>银行</td>
      <td>房地产</td>
      <td>休闲服务</td>
      <td>综合</td>
      <td>建筑材料</td>
      <td>房地产</td>
      <td>公用事业</td>
      <td>机械设备</td>
      <td>房地产</td>
      <td>化工</td>
      <td>...</td>
      <td>银行</td>
      <td>传媒</td>
      <td>电子</td>
      <td>食品饮料</td>
      <td>机械设备</td>
      <td>有色金属</td>
      <td>轻工制造</td>
      <td>医药生物</td>
      <td>交通运输</td>
      <td>有色金属</td>
    </tr>
  </tbody>
</table>
<p>5 rows × 488 columns</p>
</div>




```python
factor_data = alphalens.utils.get_clean_factor_and_forward_returns(factor,
                                                                   prices,
                                                                   groupby=sectors.stack(),
                                                                   quantiles=5,
                                                                   periods=(1, 5, 10))
```


```python
factor_data.head()
```




<div>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th></th>
      <th>1</th>
      <th>5</th>
      <th>10</th>
      <th>factor</th>
      <th>group</th>
      <th>factor_quantile</th>
    </tr>
    <tr>
      <th>date</th>
      <th>asset</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th rowspan="5" valign="top">2014-01-02</th>
      <th>000001.SZ</th>
      <td>-0.024530</td>
      <td>-0.033524</td>
      <td>-0.044154</td>
      <td>1.0563</td>
      <td>银行</td>
      <td>1</td>
    </tr>
    <tr>
      <th>000002.SZ</th>
      <td>-0.018773</td>
      <td>-0.066333</td>
      <td>-0.100125</td>
      <td>1.2891</td>
      <td>房地产</td>
      <td>2</td>
    </tr>
    <tr>
      <th>000008.SZ</th>
      <td>-0.005556</td>
      <td>-0.102222</td>
      <td>-0.054444</td>
      <td>4.8981</td>
      <td>休闲服务</td>
      <td>4</td>
    </tr>
    <tr>
      <th>000009.SZ</th>
      <td>-0.026596</td>
      <td>-0.075532</td>
      <td>-0.057447</td>
      <td>3.5794</td>
      <td>综合</td>
      <td>4</td>
    </tr>
    <tr>
      <th>000012.SZ</th>
      <td>-0.015951</td>
      <td>-0.093252</td>
      <td>-0.039264</td>
      <td>2.3725</td>
      <td>建筑材料</td>
      <td>3</td>
    </tr>
  </tbody>
</table>
</div>




```python
ic_by_sector = alphalens.performance.mean_information_coefficient(factor_data, by_group=True)
ic_by_sector.head()
```




<div>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>1</th>
      <th>5</th>
      <th>10</th>
    </tr>
    <tr>
      <th>group</th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>交通运输</th>
      <td>-0.054600</td>
      <td>-0.076287</td>
      <td>-0.101861</td>
    </tr>
    <tr>
      <th>休闲服务</th>
      <td>-0.008219</td>
      <td>-0.047374</td>
      <td>-0.066913</td>
    </tr>
    <tr>
      <th>传媒</th>
      <td>-0.034612</td>
      <td>-0.043479</td>
      <td>-0.047153</td>
    </tr>
    <tr>
      <th>公用事业</th>
      <td>-0.029263</td>
      <td>-0.038912</td>
      <td>-0.046744</td>
    </tr>
    <tr>
      <th>农林牧渔</th>
      <td>-0.023074</td>
      <td>-0.033296</td>
      <td>-0.043930</td>
    </tr>
  </tbody>
</table>
</div>




```python
from matplotlib import pyplot as plt

plt.rcParams['font.sans-serif']=['SimHei']
plt.rcParams['axes.unicode_minus']=False
alphalens.plotting.plot_ic_by_group(ic_by_sector)
plt.show()
```

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/5_%E5%9B%A0%E5%AD%90%E7%A0%94%E5%8F%91%E5%B7%A5%E5%85%B7%E5%AE%9E%E6%93%8D/Section_1_%E5%9B%A0%E5%AD%90%E5%88%86%E6%9E%90%EF%BC%88by%2Balphalens%EF%BC%89/output_25_0.png)


