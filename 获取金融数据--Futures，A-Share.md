
# 获取金融数据
-----------------------------------By Patrick 黄瀚祺
## 1、RESTFul API
## 2、开源数据 JAQS，Tushare
## 3、￥￥￥



可导入品种类型：Oanda、A股、商品期货、OKEX

## Install
vnpy_fxdayu: https://github.com/xingetouzi/vnpy_fxdayu

Mongodb: https://www.mongodb.com/download-center#community

安装说明: https://github.com/xingetouzi/vnpy_fxdayu/wiki/Windows环境安装

建议安装robomongo作为可视化数据库管理

## **导入模块**(request、json、pandas)


```python
import pandas as pd
from datetime import datetime,timedelta
import requests
```

## 注册并获取API :https://www.quantos.org/


```python
# Futures，A Share From JAQS
from jaqs.data import DataView,RemoteDataService
def getCandles(symbol,granularity,start,end):
    data_config = {
                "remote.data.address": "tcp://data.quantos.org:8910",
                "remote.data.username": "18566262672",
                "remote.data.password": "eyJhbGciOiJIUzI1NiJ9.eyJjcmVhdGVfdGltZSI6IjE1MTI3MDI3NTAyMTIiLCJpc3MiOiJhdXRoMCIsImlkIjoiMTg1NjYyNjI2NzIifQ.O_-yR0zYagrLRvPbggnru1Rapk4kiyAzcwYt2a3vlpM"
                }
    ds = RemoteDataService()
    ds.init_from_config(data_config)
    if end:
        end_time = end
    else:
        end_time = datetime.now().strftime('%Y%m%d')

    tradeDays=ds.query_trade_dates(start,end_time)
    i=0
    for trade_date in tradeDays:
        minutebar,msg=ds.bar(symbol=symbol,start_time=190000,end_time=185959,trade_date=trade_date, freq=granularity,fields="")
        trade_datetime = []
        for j in range(0,len(minutebar)):
            stamp = datetime.strptime((str(minutebar['date'][j]) + ' ' + str(minutebar['time'][j]).zfill(6)),"%Y%m%d %H%M%S")
            trade_datetime.insert(j,stamp)

        minutebar['datetime']=trade_datetime
        minute=minutebar[['datetime','open','close','high','low','volume']]
        if i>0:
            result=result.append(minute)
        else:
            result= minute
            i+=1
    return result#.to_dict(orient = 'list')
getCandles('300001.SZ','5M','20181023','20181102').tail(10)
# granularity available: 1M, 5M, 15M
```

    
    Begin: DataApi login 18566262672@tcp://data.quantos.org:8910
        login success 
    
    




<div>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>datetime</th>
      <th>open</th>
      <th>close</th>
      <th>high</th>
      <th>low</th>
      <th>volume</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>38</th>
      <td>2018-11-02 14:15:00</td>
      <td>13.82</td>
      <td>13.84</td>
      <td>13.84</td>
      <td>13.80</td>
      <td>45900.0</td>
    </tr>
    <tr>
      <th>39</th>
      <td>2018-11-02 14:20:00</td>
      <td>13.84</td>
      <td>13.83</td>
      <td>13.84</td>
      <td>13.82</td>
      <td>31300.0</td>
    </tr>
    <tr>
      <th>40</th>
      <td>2018-11-02 14:25:00</td>
      <td>13.83</td>
      <td>13.84</td>
      <td>13.84</td>
      <td>13.82</td>
      <td>39900.0</td>
    </tr>
    <tr>
      <th>41</th>
      <td>2018-11-02 14:30:00</td>
      <td>13.84</td>
      <td>13.90</td>
      <td>13.90</td>
      <td>13.84</td>
      <td>139539.0</td>
    </tr>
    <tr>
      <th>42</th>
      <td>2018-11-02 14:35:00</td>
      <td>13.90</td>
      <td>13.85</td>
      <td>13.91</td>
      <td>13.85</td>
      <td>92700.0</td>
    </tr>
    <tr>
      <th>43</th>
      <td>2018-11-02 14:40:00</td>
      <td>13.87</td>
      <td>13.84</td>
      <td>13.87</td>
      <td>13.83</td>
      <td>32400.0</td>
    </tr>
    <tr>
      <th>44</th>
      <td>2018-11-02 14:45:00</td>
      <td>13.84</td>
      <td>13.84</td>
      <td>13.87</td>
      <td>13.84</td>
      <td>35400.0</td>
    </tr>
    <tr>
      <th>45</th>
      <td>2018-11-02 14:50:00</td>
      <td>13.84</td>
      <td>13.79</td>
      <td>13.84</td>
      <td>13.78</td>
      <td>151900.0</td>
    </tr>
    <tr>
      <th>46</th>
      <td>2018-11-02 14:55:00</td>
      <td>13.79</td>
      <td>13.87</td>
      <td>13.88</td>
      <td>13.78</td>
      <td>258700.0</td>
    </tr>
    <tr>
      <th>47</th>
      <td>2018-11-02 15:00:00</td>
      <td>13.88</td>
      <td>13.95</td>
      <td>13.95</td>
      <td>13.87</td>
      <td>406460.0</td>
    </tr>
  </tbody>
</table>
</div>




```python
getCandles('rb.SHF','1M','20181101','20181106').tail(5)
```

    
    Begin: DataApi login 18566262672@tcp://data.quantos.org:8910
        Already login as 18566262672, skip init_from_config
    




<div>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>datetime</th>
      <th>open</th>
      <th>close</th>
      <th>high</th>
      <th>low</th>
      <th>volume</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>550</th>
      <td>2018-11-05 14:56:00</td>
      <td>4061.0</td>
      <td>4062.0</td>
      <td>4063.0</td>
      <td>4059.0</td>
      <td>12864.0</td>
    </tr>
    <tr>
      <th>551</th>
      <td>2018-11-05 14:57:00</td>
      <td>4062.0</td>
      <td>4066.0</td>
      <td>4068.0</td>
      <td>4061.0</td>
      <td>40838.0</td>
    </tr>
    <tr>
      <th>552</th>
      <td>2018-11-05 14:58:00</td>
      <td>4066.0</td>
      <td>4068.0</td>
      <td>4069.0</td>
      <td>4066.0</td>
      <td>21708.0</td>
    </tr>
    <tr>
      <th>553</th>
      <td>2018-11-05 14:59:00</td>
      <td>4069.0</td>
      <td>4073.0</td>
      <td>4073.0</td>
      <td>4066.0</td>
      <td>48024.0</td>
    </tr>
    <tr>
      <th>554</th>
      <td>2018-11-05 15:00:00</td>
      <td>4073.0</td>
      <td>4072.0</td>
      <td>4073.0</td>
      <td>4069.0</td>
      <td>46496.0</td>
    </tr>
  </tbody>
</table>
</div>



## 导入数据到mongodb


```python
symbol = 'rb.SHF'
data =getCandles(symbol,'1M','20181101','20181106')

import pymongo
client = pymongo.MongoClient('localhost', 27017)
collection = client['FinData'][symbol]
collection.create_index([('datetime', pymongo.ASCENDING)], unique=True)
for index, row in data.iterrows():
    bar = {}
    bar['open'] = row.open
    bar['close'] = row.close
    bar['high'] = row.high
    bar['low'] = row.low
    bar['volume'] = row.volume
    bar['symbol'] = symbol
    bar['datetime'] = row.datetime
    bar['date'] = bar['datetime'].date().strftime('%Y%m%d')
    bar['time'] = bar['datetime'].time().strftime('%H:%M:%S')
    flt = {'datetime': bar['datetime']}
    collection.update_one(flt, {'$set':bar}, upsert=True)
```
