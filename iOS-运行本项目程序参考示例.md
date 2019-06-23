# 介绍

设备必须越狱, 并且装上了 Cyida

演示设备: `iPad3`, 系统: `iOS 7.1.2`, 32位设备.

如果64位设备无法运行, 请提交 [Issue](https://github.com/iikira/BaiduPCS-Go/issues)

# 添加软件源

## 打开 Cydia

添加软件源: [http://ios.iikira.com](#)

![add_repo](https://raw.githubusercontent.com/wiki/iikira/BaiduPCS-Go/images/ios/add_repo.png)

![adding_repo](https://raw.githubusercontent.com/wiki/iikira/BaiduPCS-Go/images/ios/adding_repo.png)

![added_repo](https://raw.githubusercontent.com/wiki/iikira/BaiduPCS-Go/images/ios/added_repo.png)

# 安装

## 进入刚刚添加的软件源

找到 `baidupcs-go-darwin-arm`

如果里面没有任何软件, 请尝试刷新软件源.

![baidupcs_info](https://raw.githubusercontent.com/wiki/iikira/BaiduPCS-Go/images/ios/baidupcs_info.png)

![baidupcs_installed](https://raw.githubusercontent.com/wiki/iikira/BaiduPCS-Go/images/ios/baidupcs_installed.png)

# 运行程序

## 先安装 `MobileTerminal`, 或者其他提供终端环境的软件, 或者使用 ssh 登录方式.

![mobile_terminal_info](https://raw.githubusercontent.com/wiki/iikira/BaiduPCS-Go/images/ios/mobile_terminal_info.png)

## 运行程序

打开 `MobileTerminal`, 切换 root 用户, root用户默认密码为 `alpine`
```
su
```

运行程序
```
BaiduPCS-Go
```

![baidupcs_running](https://raw.githubusercontent.com/wiki/iikira/BaiduPCS-Go/images/ios/baidupcs_running.png)
