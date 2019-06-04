
# 蜡烛图-4、5根bar

如果需要调用，调用方式如：ta.CDL2CROWS


## 4根bar

**56、CDL3LINESTRIKE （Three-Line Strike 三线震荡）** 
简介：四日K线模式，前三根阳线，每日收盘价都比前一日高，开盘价在前一日实体内，第四日市场高开，收盘价低于第一日开盘价，预示股价下跌。 
例子：integer = CDL3LINESTRIKE(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/56%E3%80%81CDL3LINESTRIKE.png)

**57、CDLCONCEALBABYSWALL （Concealing Baby Swallow 藏婴吞没）** 
简介：四日K线模式，下跌趋势中，前两日阴线无影线，第二日开盘、收盘价皆低于第二日，第三日倒锤头，第四日开盘价高于前一日最高价，收盘价低于前一日最低价，预示着底部反转。 
例子：integer = CDLCONCEALBABYSWALL(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/57%E3%80%81CDLCONCEALBABYSWALL.png)


## 5根bar

**58、CDLBREAKAWAY （Breakaway 脱离）** 
简介：五日K线模式，以看涨脱离为例，下跌趋势中，第一日长阴线，第二日跳空阴线，延续趋势开始震荡，第五日长阳线，收盘价在第一天收盘价与第二天开盘价之间，预示价格上涨。 
例子：integer = CDLBREAKAWAY(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/58%E3%80%81CDLBREAKAWAY.png)


**59、CDLLADDERBOTTOM （Ladder Bottom 梯底）** 
简介：五日K线模式，下跌趋势中，前三日阴线，开盘价与收盘价皆低于前一日开盘、收盘价，第四日倒锤头，第五日开盘价高于前一日开盘价，阳线，收盘价高于前几日价格振幅，预示着底部反转。 
例子：integer = CDLLADDERBOTTOM(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/59%E3%80%81CDLLADDERBOTTOM.png)


**60、CDLMATHOLD （Mat Hold 铺垫）** 
简介：五日K线模式，上涨趋势中，第一日阳线，第二日跳空高开影线，第三、四日短实体影线，第五日阳线，收盘价高于前四日，预示趋势持续。 
例子：integer = CDLMATHOLD(open, high, low, close, penetration=0)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/60%E3%80%81CDLMATHOLD.png)


**61、CDLRISEFALL3METHODS （Rising/Falling Three Methods 上升/下降三法）** 
简介： 五日K线模式，以上升三法为例，上涨趋势中，第一日长阳线，中间三日价格在第一日范围内小幅震荡，第五日长阳线，收盘价高于第一日收盘价，预示股价上升。 
例子：integer = CDLRISEFALL3METHODS(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/61%E3%80%81CDLRISEFALL3METHODS.png)

