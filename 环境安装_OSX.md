# macos环境安装
环境安装

---


## 安装Anaconda3

如果已经成功安装了Anaconda3可以跳过此步骤。

点击下面链接下载macos版**Anaconda3** :
https://repo.anaconda.com/archive/Anaconda3-2019.03-MacOSX-x86_64.pkg

如果网站失效，到官网上下载：https://www.anaconda.com/distribution/#download-section

下载完成后可以双击打开：

* 下面的步骤都选择继续，以默认方式安装。

* 在**目的卷宗**，选择仅为我安装

* 下面的步骤都选择继续直到安装完成。


## 安装xcode-select

在**终端(terminal)**中用以下命令安装：


```python
xcode-select --install

```

使用下面命令查看是否安装成功：
```python
xcode-select -p
```
* 输出：`/Libray/Developer/CommandLineTools` 表示安装成功。


## 安装homebrew

homebrew是macos的包管理软件，可以用来从网络直接下载并安装macos程序。
在**终端(terminal)**中用以下命令安装：

```python
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
安装过程中会提示输入密码(一般为登录密码)，输入后回车继续。

注：如果安装homebrew的过程中出现问题，可以参考以下链接中的mac部分进行下载homebrew:
https://shimo.im/docs/TjGed3PsJNoT6Wn1

## 使用pip安装python第三方包

可以用以下命令在python环境中安装第三方包(**packagename**代表**包名**或者**文件路径**)：
```python
pip install packagename 
```


## 安装jaqs

先用**brew**安装**snappy**, 这与**jaqs**的依赖包相关， 然后再安装**jaqs**。
```python
brew install snappy
pip install python_snappy
pip install jaqs==0.6.11
pip install jaqs-fxdayu
```
### jaqs-fxdayu
大鱼金融在jaqs官方版本的基础上,重点改进和优化了股票多因子研究部分的功能,帮助使用者更方便的去设计/评估和分析因子表现,优化因子效果，进行因子组合研究。了解更多：https://github.com/xingetouzi/jaqs-fxdayu 。

## 安装ta-lib

先用**brew**安装**ta-lib**:
```python
brew install ta-lib
```
再用**pip**安装

```python
pip install TA-Lib
```
## 安装mpl_finance

```python
pip install mpl_finance 
```