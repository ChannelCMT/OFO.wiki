# Windows64位环境安装
 环境安装

---

## 安装Anaconda3

如果已经成功安装了Anaconda3可以跳过此步骤。


点击下面的链接下载windows64位版的Anaconda3

https://mirrors.tuna.tsinghua.edu.cn/anaconda/archive/Anaconda3-5.0.0-Windows-x86_64.exe


https://raw.githubusercontent.com/ChannelCMT/ofo-webshow/master/win/win.png
下载完成后直接双击应用程序安装。

如果失效，可以到官网下载
https://www.anaconda.com/distribution/#download-section

**注意**：当安装运行到该步骤时两个选项都要勾选，否咋不会添加环境变量，将导致在命令行中无法使用conda

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/win/%E6%89%93%E5%8B%BE.png)



## 命令行与环境变量

***命令行(命令提示符)*** 是在操作系统中，提示进行命令输入的一种工作提示符。在windows环境下，命令行程序为cmd.exe。

***环境变量*** 一般是指在操作系统中用来指定操作系统运行环境的一些参数，如：临时文件夹位置和系统文件夹位置等。

一般地，在命令行中运行命令时系统会在环境变量中寻找对应的文件并执行。

以刚刚安装的**anaconda**为例：

### 打开命令行

第一种方式：同时按下**windows**+**R**键，然后在弹出的窗口中输入**cmd**，回车执行，即可打开一个命令行窗口。在命令行中输入命令按下回车即可执行。下面的代码均为在打开的命令行窗口中输入。

windows键

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/win/win.png)

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/win/cmd2.png)

第二种方式：也可以从开始菜单中输入cmd，如图所示。
![](https://github.com/ChannelCMT/ofo-webshow/blob/master/win/cmd.png)


第三种方式：还是打开你课件所在位置的文件夹，在空白的地方，按Shift+鼠标右键，也能点击打开PowerShell（PowerShell可以看作是cmd的升级版、补充版）或命令行。
同样cmd打开后，所在位置也在这个文件夹
![](https://github.com/ChannelCMT/ofo-webshow/blob/master/win/PowerShell.png)
  
安装完后打开命令行并输入：

`conda -V`

如下图所示说明Anaconda安装完成。

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/win/conda.png)


如果以前有安装Anaconda但担心版本太老，可以用一下命令更新conda到最新版本：

`conda update conda `

命令执行时会要求确认，此时输入y并回车确认。

## 使用pip安装python第三方包

可以用以下命令在python环境中安装第三方包(**packagename**代表**包名**或者**本地文件路径**)：
> 
pip install packagename 


以下包需要从**下面的网站**下载并安装：
> 
ta-lib  
python_snappy


大部分包可以通过输入包名从网络直接下载并安装，但某些包在安装时需要 **c++ compiler** ，如果没有安装 **c++ compiler** ， 可以从下面的网站直接下载编译好的版本并安装：

https://www.lfd.uci.edu/~gohlke/pythonlibs/


### 安装 ta-lib 

进入后搜索“ TA_lib ”，你应该知道搜索的快捷键是“Ctrl+F”吧，这能帮你省不少力气

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/win/talib.png)

图片里面有很多版本，我们该如何确定合适的版本？

在命令行窗口界面输入：
`python -V`

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/win/python-v.png)

可以看到此时的Python的3.6版本，又因为是64位操作系统，所以下载cp36，win64的版本。
如果你的版本是3.7的，下载cp37，win64的版本。

下载完成后按照使用 **pip install** 命令安装 （将文件拖到install后面，注意空格）
例：
> 
`pip install D:/environments/win64/TA_Lib‑0.4.17‑cp36‑cp36m‑win_amd64.whl`


### 安装 python_snappy

安装网址仍然是：https://www.lfd.uci.edu/~gohlke/pythonlibs/

搜索“python_snappy”，下载对应版本。

下载完成后按照使用 **pip install** 命令安装 （将文件拖到install后面，注意空格）
例：
> 

`pip install D:/environments/win64/python_snappy‑0.5.3‑cp36‑cp36m‑win_amd64.whl`


用下面的命令可以查看是否安装了对应的包：

`pip show packagename`

注释：pacakagename要替换成具体的工具包名称

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/win/show.png)




## 安装git

安装了git后可以通过pip直接从github仓库中下载项目源码并安装到python环境中。
点击下面链接下载安装程序：
https://github.com/git-for-windows/git/releases/download/v2.16.2.windows.1/Git-2.16.2-64-bit.exe
下载完成后直接双击打开安装即可。

安装完成后可以在开始栏中找到**git bash**

## 安装jaqs


`pip install jaqs==0.6.11`

`pip install jaqs-fxdayu`

下载需要稍微等待一段时间，如果安装失败，则检查是否安装安装了 **python_snappy** (python第三方包)。

如果出现retrying的报错：

![](https://github.com/ChannelCMT/ofo-webshow/blob/master/win/retrying.png)

解决方法：

`pip install jaqs==0.6.11 -i https://pypi.douban.com/simple`

`pip install jaqs_fxdayu -i https://pypi.douban.com/simple`

### jaqs-fxdayu
大鱼金融在jaqs官方版本的基础上,重点改进和优化了股票多因子研究部分的功能,帮助使用者更方便的去设计/评估和分析因子表现,优化因子效果，进行因子组合研。了解更多：https://github.com/xingetouzi/jaqs-fxdayu 。

## 安装mpl_finance


`pip install mpl_finance`





# 下载链接
|名称|链接|
|:---:|:---:|
|Anaconda3|https://www.anaconda.com/distribution/#download-section|
|py_install|https://pan.baidu.com/s/1XZaLhKnhvXppxoShHL2z8w|
|git|https://github.com/git-for-windows/git/releases/download/v2.16.2.windows.1/Git-2.16.2-64-bit.exe|
|Windows binaries for python extension packages|https://www.lfd.uci.edu/~gohlke/pythonlibs/|


 