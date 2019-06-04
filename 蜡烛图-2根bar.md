
# 蜡烛图-2根bar

如果需要调用，调用方式如：ta.CDL2CROWS

## 2根bar

**17、CDLBELTHOLD （Belt-hold 捉腰带线**） 
简介：两日K线模式，下跌趋势中，第一日阴线，第二日开盘价为最低价，阳线，收盘价接近最高价，预示价格上涨。 
例子：integer = CDLBELTHOLD(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/17%E3%80%81CDLBELTHOLD.png)


**18、CDLCOUNTERATTACK （Counterattack 反击线）** 
简介：二日K线模式，与分离线类似。

看涨反击线模式是具有以下特征的烛台模式：

市场处于下行趋势。
第一根蜡烛是黑色的，有一个很长的实体。
第二根蜡烛是白色的，有一个实体，其大小与第一支蜡烛的大小相近，并且在第一支蜡烛的收盘点附近。

看跌反击线模式是具有以下特征的烛台模式：

市场处于上升趋势。
第一支蜡烛是白色的，具有长实体。
第二根蜡烛是黑色的，有一个实体，其大小与第一根蜡烛的大小相近，接近第一根蜡烛。

例子：integer = CDLCOUNTERATTACK(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/18%E3%80%81CDLCOUNTERATTACK.png)


**19、CDLDARKCLOUDCOVER （Dark Cloud Cover 乌云盖顶）** 
简介：二日K线模式，第一日长阳，第二日开盘价高于前一日最高价，收盘价处于前一日实体中部以下，预示着股价下跌。 
例子：integer = CDLDARKCLOUDCOVER(open, high, low, close, penetration=0)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/19%E3%80%81CDLDARKCLOUDCOVER.png)


**20、CDLENGULFING （Engulfing Pattern 吞没模式）** 
简介：二日K线模式，分多头吞噬和空头吞噬，以多头吞噬为例，第一日为阴线，第二日阳线，第一日的开盘价和收盘价在第二日开盘价收盘价之内，但不能完全相同。 
例子：integer = CDLENGULFING(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/20%E3%80%81CDLENGULFING.png)


**21、CDLGAPSIDESIDEWHITE （Up/Down-gap side-by-side white lines 向上/下跳空并列阳线）** 
简介：二日K线模式，上升趋势向上跳空，下跌趋势向下跳空，第一日与第二日有相同开盘价，实体长度差不多，则趋势持续。

市场处于上升趋势：
第一支蜡烛是白色蜡烛。
第二根蜡烛在第一根蜡烛的上方开口（间隙向上）。
第三根蜡烛有一个与第二根蜡烛长度相同的实体，其开盘价处于与第一支蜡烛的实体相同或更高的水平。

市场处于下行趋势：
第一根蜡烛是黑色蜡烛。
第二根蜡烛是一根白色蜡烛，在第一根蜡烛的下方（间隙向下）下方开口。
第三根蜡烛是一根白色蜡烛，其实体与第二根蜡烛的长度相同，并且在第一根蜡烛的实体的同一水平或下方打开。


例子：integer = CDLGAPSIDESIDEWHITE(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/21%E3%80%81CDLGAPSIDESIDEWHITE.png)


**22、CDLHARAMI （Harami Pattern 母子线/阴阳线）** 
简介：二日K线模式，分多头母子与空头母子，两者相反，以多头母子为例，在下跌趋势中，第一日K线长阴，第二日开盘价收盘价在第一日价格振幅之内，为阳线，预示趋势反转，股价上升。 
例子：integer = CDLHARAMI(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/22%E3%80%81CDLHARAMI.png)


**23、CDLHARAMICROSS ( Harami Cross Pattern 十字孕线 )** 
简介：二日K线模式，与母子线类似，若第二日K线是十字线，便称为十字孕线，预示着趋势反转。 
例子：integer = CDLHARAMICROSS(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/23%E3%80%81CDLHARAMICROSS.png)


**24、CDLHOMINGPIGEON （Homing Pigeon 家鸽）** 
简介：二日K线模式，与母子线类似，不同的的是二日K线颜色相同，第二日最高价、最低价都在第一日实体之内，预示着趋势反转。 
例子：integer = CDLHOMINGPIGEON(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/24%E3%80%81CDLHOMINGPIGEON.png)


**25、CDLINNECK （In-Neck Pattern 颈内线）** 
简介：二日K线模式，下跌趋势中，第一日长阴线，第二日开盘价较低，收盘价略高于第一日收盘价或在第一天收盘价附近。，阳线，实体较短，预示着下跌继续。
例子：integer = CDLINNECK(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/25%E3%80%81CDLINNECK.png)


**26、CDLKICKING （Kicking 反冲形态）** 
简介：二日K线模式，与分离线类似，两日K线为秃线，颜色相反，存在跳空缺口。 
例子：integer = CDLKICKING(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/26%E3%80%81CDLKICKING.png)


**27、CDLKICKINGBYLENGTH （Kicking - bull/bear determined by the longer marubozu 由较长光头光脚决定的反冲形态）** 
简介：二日K线模式，与反冲形态类似，较长缺影线决定价格的涨跌。 
例子：integer = CDLKICKINGBYLENGTH(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/27%E3%80%81CDLKICKINGBYLENGTH.png)


**28、CDLMATCHINGLOW （Matching Low 相同低价/匹配低价）** 
简介：二日K线模式，下跌趋势中，第一日长阴线，第二日阴线，收盘价与前一日相同，预示底部确认，该价格为支撑位。交易者应该在匹配的低位模式之后寻找价格反弹，同时将前一天的收盘作为支撑位，或者可能是止损点用于该位置。然而，交易者寻找逆转的其他迹象而不是完全依赖匹配的低点是很重要的，因为它没有最好的预测能力。
例子：integer = CDLMATCHINGLOW(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/28%E3%80%81CDLMATCHINGLOW.png)


**29、CDLONNECK （On-Neck Pattern 颈上线）** 
简介：二日K线模式，下跌趋势中，第一日长阴线，第二日开盘价较低，收盘价与前一日最低价相同，阳线，实体较短，预示着延续下跌趋势。 
例子：integer = CDLONNECK(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/29%E3%80%81CDLONNECK.png)


**30、CDLPIERCING （Piercing Pattern 刺透形态）** 
简介：二日K线模式，下跌趋势中，第一日阴线，第二日收盘价低于前一日最低价，收盘价处在第一日实体中点处或之上，预示着底部反转。 
例子：integer = CDLPIERCING(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/30%E3%80%81CDLPIERCING.png)


**31、CDLSEPARATINGLINES （Separating Lines 分离线/分割线）** 
简介：二日K线模式，上涨趋势中，第一日阴线，第二日阳线，第二日开盘价与第一日相同且为最低价，预示着趋势继续。 
例子：integer = CDLSEPARATINGLINES(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/31%E3%80%81CDLSEPARATINGLINES.png)


**32、CDLTHRUSTING （Thrusting Pattern 插入形态）** 
简介：二日K线模式，与颈上线类似，下跌趋势中，第一日长阴线，第二日开盘价跳空，收盘价略低于前一日实体中部，与颈上线相比实体较长，预示着趋势持续看跌。 
例子：integer = CDLTHRUSTING(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/32%E3%80%81CDLTHRUSTING.png)

