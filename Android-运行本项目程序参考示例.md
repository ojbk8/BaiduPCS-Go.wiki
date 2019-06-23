# **前言**

移动设备上操作不便，不建议在移动设备上使用本程序。

本示例仅供参考、学习用途。

# **注意**

每一步操作成功后都会返回$等待输入命令，可以以此判断操作是否完成，如果有哪一个步骤卡住不动可以按Ctrl+C结束重新执行命令。

# **运行Termux**

## 下载并安装Termux，初次运行稍等片刻。可在酷安搜索下载，或者F-Droid，或者Google Play。
![Example_01](https://raw.githubusercontent.com/wiki/iikira/BaiduPCS-Go/images/Android/Example_01.png)

## 在Termux界面从左边缘向右滑显示隐藏导航栏，长按"KEYBOARD"即可调出扩展键盘键。
![Example_02](https://raw.githubusercontent.com/wiki/iikira/BaiduPCS-Go/images/Android/Example_02.png)

# 安装方式一: 通过软件源安装

此方式仅适用于 Termux!

## 添加软件源

添加软件源: [http://termux.iikira.com]()

```
echo "deb [trusted=yes] http://termux.iikira.com stable main" >> /data/data/com.termux/files/usr/etc/apt/sources.list
```

## 更新软件源
```
apt update
```

## 安装程序
```
apt install baidupcs-go
```

## 运行程序
```
BaiduPCS-Go
```

## 更新程序
```
apt update
apt install baidupcs-go
```

## 卸载程序
```
apt remove baidupcs-go
```

# 安装方式二: 手动安装

## 更新源
```
apt update && apt upgrade -y
```
![Example_03](https://raw.githubusercontent.com/wiki/iikira/BaiduPCS-Go/images/Android/Example_03.png)

## 安装``zip``和``wget``扩展
```
apt install zip wget -y
```
![Example_04](https://raw.githubusercontent.com/wiki/iikira/BaiduPCS-Go/images/Android/Example_04.png)

## 为Termux申请使用储存权限，后面自定义下载路径时需要，并点击"始终允许"

>（注：Android 5.X不会弹窗提示，输入命令回车即可，Android 6以上会弹窗提示）

```
termux-setup-storage
```
![Example_05](https://raw.githubusercontent.com/wiki/iikira/BaiduPCS-Go/images/Android/Example_05.png)
![Example_06](https://raw.githubusercontent.com/wiki/iikira/BaiduPCS-Go/images/Android/Example_06.png)

## 下载``BaiduPCS-Go``

### 以下命令意思为下载``BaiduPCS-Go-v3.3.3-android-21-arm64.zip``并将其重命名为``1.zip``，[在这里](https://github.com/iikira/BaiduPCS-Go/releases)寻找符合自己手机CPU类型的版本

```
wget -O 1.zip https://github.com/iikira/BaiduPCS-Go/releases/download/v3.3.3/BaiduPCS-Go-v3.3.3-android-21-arm64.zip
```
![Example_07](https://raw.githubusercontent.com/wiki/iikira/BaiduPCS-Go/images/Android/Example_07.png)

## 解压并删除``1.zip``
```
unzip 1.zip && rm 1.zip
```
![Example_08](https://raw.githubusercontent.com/wiki/iikira/BaiduPCS-Go/images/Android/Example_08.png)

## 将解压出来的文件夹重命名为``BaiduPCS-Go``

>（减短后期使用时输入的命令长度）

```
mv BaiduPCS-Go-v3.3.3-android-21-arm64 BaiduPCS-Go
```
![Example_09](https://raw.githubusercontent.com/wiki/iikira/BaiduPCS-Go/images/Android/Example_09.png)

## 进入``BaiduPCS-Go``目录并运行``BaiduPCS-Go``

>（建议保存下面命令到手机输入法剪贴板，后期使用粘贴回车即可快速运行BaiduPCS-Go）

```
cd ~/BaiduPCS-Go && ./BaiduPCS-Go
```
![Example_10](https://raw.githubusercontent.com/wiki/iikira/BaiduPCS-Go/images/Android/Example_10.png)

## 自定义``BaiduPCS-Go``下载路径

>（上面的步骤5一定要给Termux权限，如此一来``BaiduPCS-Go``下载的文件将会保存在手机内置闪存根目录下的``Download``文件夹里，方便取用，可按需改成其他路径）

```
config set -savedir /sdcard/download
```
![Example_11](https://raw.githubusercontent.com/wiki/iikira/BaiduPCS-Go/images/Android/Example_11.png)

