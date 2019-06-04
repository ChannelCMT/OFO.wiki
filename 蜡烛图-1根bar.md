
# 蜡烛图-1根bar

如果需要调用，调用方式如：ta.CDL2CROWS

## 1根bar

**1、CDLCLOSINGMARUBOZU （Closing Marubozu 收盘光头光脚）** 
简介：一日K线模式，以阳线为例，最低价低于开盘价，收盘价等于最高价，预示着趋势持续。 
例子：integer = CDLCLOSINGMARUBOZU(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/1%E3%80%81CDLCLOSINGMARUBOZU.png)

**2、CDLDOJI （Doji 十字）** 
简介：一日K线模式，开盘价与收盘价基本相同。 
例子：integer = CDLDOJI(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/2%E3%80%81CDLDOJI.png)


**3、CDLDOJISTAR （Doji Star 十字星）** 
简介：一日K线模式，开盘价与收盘价基本相同，上下影线不会很长，预示着当前趋势反转。分为Evening Doji Star 和Morning Doji Star。 
例子：integer = CDLDOJISTAR(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/3%E3%80%81CDLDOJISTAR.png)


**4、CDLDRAGONFLYDOJI （Dragonfly Doji 蜻蜓十字/T形十字）** 
简介：一日K线模式，开盘后价格一路走低，之后收复，收盘价与开盘价相同，预示趋势反转。 一种长尾巴没有上尾的十字星（预示着看涨逆转）
例子：integer = CDLDRAGONFLYDOJI(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/4%E3%80%81CDLDRAGONFLYDOJI.png)


**5、CDLGRAVESTONEDOJI （Gravestone Doji 墓碑十字/倒T十字）** 
简介：一日K线模式，开盘价与收盘价相同，上影线长，无下影线，预示底部反转。一种上尾长而没有下尾的十字星（预示着看跌逆转） 
例子：integer = CDLGRAVESTONEDOJI(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/5%E3%80%81CDLGRAVESTONEDOJI.png)


**6、CDLHAMMER （Hammer 锤头）** 
简介：一日K线模式，实体较短，无上影线，下影线大于实体长度两倍，处于下跌趋势底部，预示反转，是一个看涨信号。 如果蜡烛的主体是白色的，那么信号会带来更多的看涨影响。如果蜡烛的主体是黑色的，则会有更多的看跌影响。下阴影越长，反转的可能性就越大。如果蜡烛从前一天的收盘价下跌，那么假设Hammer开盘后的一天开盘走高，则更有可能发生强烈逆转。
例子：integer = CDLHAMMER(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/6%E3%80%81CDLHAMMER.png)


**7、CDLHANGINGMAN （Hanging Man 上吊线）** 
简介：一日K线模式，形状与锤子类似，处于上升趋势的顶部，预示着趋势反转。是一个看跌信号，出现在上升趋势中并警告潜在的趋势逆转。 
例子：integer = CDLHANGINGMAN(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/7%E3%80%81CDLHANGINGMAN.png)


**8、CDLINVERTEDHAMMER （ Inverted Hammer 倒锤头）** 
简介：一日K线模式，上影线较长，长度为实体2倍以上，无下影线，在下跌趋势底部，预示着趋势反转。上影的时间越长，反转的可能性就越大。与前一天收盘价相比的跌幅创下了更强劲的逆转。
例子：integer = CDLINVERTEDHAMMER(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/8%E3%80%81CDLINVERTEDHAMMER.png)


**9、CDLLONGLEGGEDDOJI （Long Legged Doji 长脚十字）** 
简介：一日K线模式，开盘价与收盘价相同居当日价格中部，上下影线长，长长的阴影表明市场在交易期间大幅上涨并且大幅下挫，但由于市场在开盘时收盘，因此没有持仓。这表明存在很大的不确定性和缺乏方向。 
例子：integer = CDLLONGLEGGEDDOJI(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/9%E3%80%81CDLLONGLEGGEDDOJI.png)


**10、CDLLONGLINE （Long Line Candle 长蜡烛线）** 
简介：一日K线模式，K线实体长。它们是具有长或非常长实体的蜡烛，因此开盘价（公开价）和收盘价（收盘价）之间存在很大差异; 这意味着在Candle代表的时间段内价格大幅上涨或下降。长线可以是当前趋势反转的信号，如果它很长并且颜色与之前的蜡烛相反。
例子：integer = CDLLONGLINE(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/10%E3%80%81CDLLONGLINE.png)


**11、CDLMARUBOZU （Marubozu 光头光脚/缺影线）** 
简介：一日K线模式，上下两头都没有影线的实体，阴线预示着熊市持续或者牛市反转，阳线相反。 白色marubozu蜡烛表明买家控制股票价格从开盘到当天收盘，并被认为看涨。黑色marubozu蜡烛有一个长黑色的身体，当开盘价等于最高价，而收盘价等于最低价。黑色marubozu表示卖家控制从开盘到当天收盘的价格，被认为看跌。

根据Marubozu的位置和颜色，您可以进行预测(但是，由于这些猜想未能提供100％的确定性，因此最好通过观看Marubozu之后出现的蜡烛来确认您的怀疑)：

如果白色Marubozu在上升趋势结束时发生，则可能继续。

如果白色Marubozu在下降趋势结束时发生，则可能出现逆转。

如果黑色Marubozu在下降趋势结束时出现，则可能会延续。

如果黑色Marubozu在上升趋势结束时发生，则可能发生逆转。

在不同蜡烛图中，白色=绿色，黑色=红色 
例子：integer = CDLMARUBOZU(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/11%E3%80%81CDLMARUBOZU.png)


**12、CDLRICKSHAWMAN （Rickshaw Man 黄包车夫）** 
简介：一日K线模式，与长腿十字线类似，若实体正好处于价格振幅中点，称为黄包车夫。是市场犹豫不决的信号。 
例子：integer = CDLRICKSHAWMAN(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/12%E3%80%81CDLRICKSHAWMAN.png)


**13、CDLSHOOTINGSTAR （Shooting Star 射击之星/流星**） 
简介：一日K线模式，上影线至少为实体长度两倍，没有下影线，预示着股价下跌。射击之星看起来与倒立锤完全相同，但它不是在下降趋势中被发现，而是在上升趋势中发现，因此具有不同的含义。当天最低价格与收盘价之间的距离必须非常小或不存在。
例子：integer = CDLSHOOTINGSTAR(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/13%E3%80%81CDLSHOOTINGSTAR.png)


**14、CDLSHORTLINE （Short Line Candle 短蜡烛线）** 
简介：一日K线模式，实体短，无上下影线。因此开盘价（公开价）和收盘价（收盘价）之间的差异很小; 这意味着在蜡烛代表的时间段内价格略有上升或下降。 
例子：integer = CDLSHORTLINE(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/14%E3%80%81CDLSHORTLINE.png)


**15、CDLSPINNINGTOP （Spinning Top 纺锤）** 
简介：一日K线模式，纺锤实体小，类似于十字星。两种图案都有一个烛台，从顶部和底部延伸出一根长芯。然而，很容易区分这两者，因为一个有实体（Spinning Top）而另一个没有（Doji）。它既不看跌也不看涨而只是中性，它出现在上升趋势和下行趋势中。尽管买家和卖家都未能获得控制权，但他们一直在进行拔河比赛，双方在特定时期内都有这样的优势。由于这种犹豫不决和不确定性，很难知道市场接下来会走向何方。 
例子：integer = CDLSPINNINGTOP(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/15%E3%80%81CDLSPINNINGTOP.png)


**16、CDLTAKURI （Takuri (Dragonfly Doji with very long lower shadow) 探水竿）** 
简介：一日K线模式，大致与蜻蜓十字相同，下影线长度长。 Hammer的阴影长度不能超过其体长的两倍，而Takuri的阴影不能短于其身体的三倍。
例子：integer = CDLTAKURI(open, high, low, close)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/%E8%9C%A1%E7%83%9B%E5%9B%BE%E7%B4%A0%E6%9D%90/16%E3%80%81CDLTAKURI.png)


