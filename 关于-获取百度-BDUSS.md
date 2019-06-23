如果本页面图片显示不出来, 请刷新页面

### 百度BDUSS 简介

浏览器登录百度帐号成功以后, 百度服务器会在浏览器本地存储 Cookie 数据, 这样每次打开百度网站的时候, 就不需要重新登录百度帐号了.

百度BDUSS 属于这些 Cookie 数据的一部分, 所以, 我们可以通过 百度BDUSS, 来实现模拟登录百度帐号.

### 获取百度 BDUSS

#### 1. 使用我另外一个作品, 百度BDUSS获取工具, 来获取
[iikira/Baidu-Login](https://github.com/iikira/Baidu-Login)

#### 2. 手动获取
原理: 找到百度服务器储存在本地的Cookie数据, 并从其中提取百度BDUSS.

以360极速浏览器为例：(Chrome 操作类似)

1. 进入隐身模式：

![](https://git.oschina.net/linode_776/image/raw/master/2016-07-15-openshift/hide1.png)

2. 进入baidu.com

![](https://git.oschina.net/linode_776/image/raw/master/2016-07-15-openshift/enter1.png)

3. 登录百度账号：

![](https://git.oschina.net/linode_776/image/raw/master/2016-07-15-openshift/login2.png)

4. 登录成功，点击https://www.baidu.com/ 前面的绿色小锁头

![](https://git.oschina.net/linode_776/image/raw/master/2016-07-15-openshift/cl1.png)

5. 跳出窗口，点击“显示cookie和网站数据”

![](https://git.oschina.net/linode_776/image/raw/master/2016-07-15-openshift/cl2.png)

6. 按图示标号操作 (依次选择 passport.baidu.com, Cookie, BDUSS, 内容, 鼠标右键全选复制)，完整的复制百度BDUSS

![](https://git.oschina.net/linode_776/image/raw/master/2016-07-15-openshift/copy1.png)

7. 打开记事本，粘贴BDUSS进去，**头部一定要去掉** `BDUSS=`,如图

![](https://git.oschina.net/linode_776/image/raw/master/2016-07-15-openshift/paste2.png)

成功获取百度BDUSS，最好把它保存在电脑硬盘或网盘里面，方便以后调用。

最后直接关闭浏览器的隐身窗口，**不要点退出百度账号**!!!