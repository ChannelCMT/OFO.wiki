
# 蜡烛图-3根bar

如果需要调用，调用方式如：ta.CDL2CROWS


## 3根bar

**33、CDL2CROWS （Two Crows 两只乌鸦）** 
简介：三日K线模式，第一天长阳，第二天高开收阴，第三天再次高开继续收阴，收盘比前一日收盘价低，预示股价下跌。 
例子：integer = CDL2CROWS(open, high, low, close) 
integer（values are -100,0 or 100）（以下指标如无特殊说明，返回值均为-100,0,100）

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/33%E3%80%81CDL2CROWS.png)


**34、CDL3BLACKCROWS （Three Black Crows 三只乌鸦）** 
简介：三日K线模式，连续三根阴线，每日收盘价都下跌且接近最低价，每日开盘价都在上根K线实体内，预示股价下跌。 
例子：integer = CDL3BLACKCROWS(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/34%E3%80%81CDL3BLACKCROWS.png)


**35、CDL3INSIDE （Three Inside Up/Down 三内部上涨和下跌）** 
简介：三日K线模式，母子信号+长K线，以三内部上涨为例，K线为阴阳阳，第三天收盘价高于第一天开盘价，第二天K线在第一天K线内部，预示着股价上涨。 
例子：integer = CDL3INSIDE(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/35%E3%80%81CDL3INSIDE.png)


**36、CDL3OUTSIDE （Three Outside Up/Down 三外部上涨和下跌）** 
简介：三日K线模式，与三内部上涨和下跌类似，K线为阴阳阳，但第一日与第二日的K线形态相反，以三外部上涨为例，第一日K线在第二日K线内部，预示着股价上涨。 
例子：integer = CDL3OUTSIDE(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/36%E3%80%81CDL3OUTSIDE.png)


**37、CDL3STARSINSOUTH （Three Stars In The South 南方三星）** 
简介：三日K线模式，与大敌当前相反，三日K线皆阴，第一日有长下影线，第二日与第一日类似，K线整体小于第一日，第三日无下影线实体信号，成交价格都在第一日振幅之内，预示下跌趋势反转，股价上升。, 
例子：integer = CDL3STARSINSOUTH(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/37%E3%80%81CDL3STARSINSOUTH.png)


**38、CDL3WHITESOLDIERS （Three Advancing White Soldiers 三白兵）** 
简介：三日K线模式，三日K线皆阳，每日收盘价变高且接近最高价，开盘价在前一日实体上半部，预示股价上升。 
例子：integer = CDL3WHITESOLDIERS(open, high, low, close)


![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/38%E3%80%81CDL3WHITESOLDIERS.png)

**39、CDLABANDONEDBABY （Abandoned Baby 弃婴）** 
简介：三日K线模式，第二日价格跳空且收十字星（开盘价与收盘价接近，最高价最低价相差不大），预示趋势反转，发生在顶部下跌，底部上涨。 
例子：integer = CDLABANDONEDBABY(open, high, low, close, penetration=0)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/39%E3%80%81CDLABANDONEDBABY.png)


**40、CDLADVANCEBLOCK （Advance Block 大敌当前/推进）** 
简介：三日K线模式，三日都收阳，每日收盘价都比前一日高，开盘价都在前一日实体以内，实体变短，上影线变长。 
例子：integer = CDLADVANCEBLOCK(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/40%E3%80%81CDLADVANCEBLOCK.png)


**41、CDLEVENINGDOJISTAR（Evening Doji Star 黄昏十字星）** 
简介：三日K线模式，基本模式为暮星，第二日收盘价和开盘价相同，预示顶部反转。 
例子：integer = CDLEVENINGDOJISTAR(open, high, low, close, penetration=0)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/41%E3%80%81CDLEVENINGDOJISTAR.png)


**42、CDLEVENINGSTAR （Evening Star 黄昏之星）** 
简介：三日K线模式，与晨星相反，上升趋势中，第一日阳线，第二日价格振幅较小，第三日阴线，预示顶部反转。 
例子：integer = CDLEVENINGSTAR(open, high, low, close, penetration=0)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/42%E3%80%81CDLEVENINGSTAR.png)


**43、CDLHIGHWAVE （High-Wave Candle 风高浪大线/长脚十字线）** 
简介：三日K线模式，具有极长的上/下影线与短的实体，预示着趋势反转。 
例子：integer = CDLHIGHWAVE(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/43%E3%80%81CDLHIGHWAVE.png)


**44、CDLHIKKAKE （Hikkake Pattern 陷阱）** 
简介：三日K线模式，与母子类似，第二日价格在前一日实体范围内，第三日收盘价高于前两日，反转失败，趋势继续。 
例子：integer = CDLHIKKAKE(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/44%E3%80%81CDLHIKKAKE.png)


**45、CDLHIKKAKEMOD （Modified Hikkake Pattern 改良的陷阱）** 
简介：三日K线模式，与陷阱类似，上升趋势中，第三日跳空高开；下跌趋势中，第三日跳空低开，反转失败，趋势继续。 
例子：integer = CDLHIKKAKEMOD(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/45%E3%80%81CDLHIKKAKEMOD.png)


**46、CDLIDENTICAL3CROWS （Identical Three Crows 三胞胎乌鸦）** 
简介：三日K线模式，上涨趋势中，三日都为阴线，长度大致相等，每日开盘价等于前一日收盘价，收盘价接近当日最低价，预示价格下跌。 
例子：integer = CDLIDENTICAL3CROWS(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/46%E3%80%81CDLIDENTICAL3CROWS.png)


**47、CDLMORNINGDOJISTAR （Morning Doji Star 十字晨星/早晨十字星）** 
简介：三日K线模式，基本模式为晨星，第二日K线为十字星，预示底部反转。 
例子：integer = CDLMORNINGDOJISTAR(open, high, low, close, penetration=0)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/47%E3%80%81CDLMORNINGDOJISTAR.png)


**48、CDLMORNINGSTAR （Morning Star 晨星）** 
简介：三日K线模式，下跌趋势，第一日阴线，第二日价格振幅较小，第三天阳线，预示底部反转。 
例子：integer = CDLMORNINGSTAR(open, high, low, close, penetration=0)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/48%E3%80%81CDLMORNINGSTAR.png)


**49、CDLSTALLEDPATTERN （Stalled Pattern 停顿形态）** 
简介：三日K线模式，上涨趋势中，第二日长阳线，第三日开盘于前一日收盘价附近，短阳线，预示着上涨结束。
例子：integer = CDLSTALLEDPATTERN(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/49%E3%80%81CDLSTALLEDPATTERN.png)


**50、CDLSTICKSANDWICH （Stick Sandwich 条形三明治）** 
简介：三日K线模式，第一日长阴线，第二日阳线，开盘价高于前一日收盘价，第三日开盘价高于前两日最高价，收盘价于第一日收盘价相同。 
例子：integer = CDLSTICKSANDWICH(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/50%E3%80%81CDLSTICKSANDWICH.png)


**51、CDLTASUKIGAP （Tasuki Gap 跳空并列阴阳线）** 
简介：三日K线模式，分上涨和下跌，以上升为例，前两日阳线，第二日跳空，第三日阴线，收盘价于缺口中，上升趋势持续。 
例子：integer = CDLTASUKIGAP(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/51%E3%80%81CDLTASUKIGAP.png)


**52、CDLTRISTAR （Tristar Pattern 三星形态）** 
简介：三日K线模式，由三个十字组成，第二日十字必须高于或者低于第一日和第三日，预示着反转。 
例子：integer = CDLTRISTAR(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/52%E3%80%81CDLTRISTAR.png)


**53、CDLUNIQUE3RIVER （Unique 3 River 独特三河）** 
简介：三日K线模式，下跌趋势中，第一日长阴线，第二日为锤头，最低价创新低，第三日开盘价低于第二日收盘价，收阳线，收盘价不高于第二日收盘价，预示着反转，第二日下影线越长可能性越大。 
例子：integer = CDLUNIQUE3RIVER(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/53%E3%80%81CDLUNIQUE3RIVER.png)

**54、CDLUPSIDEGAP2CROWS （Upside Gap Two Crows 向上跳空的两只乌鸦/双飞乌鸦）** 
简介：三日K线模式，第一日阳线，第二日跳空以高于第一日最高价开盘，收阴线，第三日开盘价高于第二日，收阴线，与第一日比仍有缺口,第三天蜡烛的实体吞没了第二天蜡烛的实体。 
例子：integer = CDLUPSIDEGAP2CROWS(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/54%E3%80%81CDLUPSIDEGAP2CROWS.png)


**55、CDLXSIDEGAP3METHODS （Upside/Downside Gap Three Methods 上升/下降跳空三法）** 
简介：三日K线模式，以上升跳空三法为例，上涨趋势中，第一日长阳线，第二日跳空短阳线，第三日阴线，开盘价与收盘价于前两日实体内。 它是Upside Tasuki Gap模式的变体，但两个白色蜡烛之间的价格差距已经关闭，该模式被归类为看涨延续。应该确认模式，即价格应该高于第二行收盘价。换句话说，第三条线是黑色蜡烛需要被否定。最后两条线可能形成看跌Tasuki线图案，这是一个看跌逆转模式。如果发生这种情况，那么市场背景应该是最重要的因素。下降趋势中，第一日长阴线，第二日跳空短阴线，第三日阳线，开盘价与收盘价于前两日实体内。
例子：integer = CDLXSIDEGAP3METHODS(open, high, low, close)


![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/55%E3%80%81CDLXSIDEGAP3METHODS.png)

