## BaiduPCS-Go依赖项安装
- homebrew(通过homebrew安装BaiduPCS-Go和go语言)
- go语言

## 安装步骤

- homebrew的安装
   - 首先安装最基本的homebrew，执行以下指令
     ```bash
     ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
     ```

   - 由于homebrew的包更新需要使用git，所以在homebrew安装完成后使用homebrew安装git
     ```bash
     brew install git
     ```
- go语言的安装
  使用homebrew按照以下顺序进行安装。
  ```bash
  brew update && brew upgrade
  ```
  ```bash
  brew install go
  ```

- 激动人心的BaiduPCS-GO安装
  - 方案一、使用go进行安装
    ```bash
    go get -u -v github.com/iikira/BaiduPCS-Go
    ```
    之后根据安装时的提示，一般将会安装在`~/go/bin`目录下，之后需要手动添加到环境变量中，分以下两种情况。

    *注：修改zshrc和bashrc文件，需要重启终端后才能生效*
    1. 使用Oh my zsh的用户,在`~/.zshrc`最后一行中添加如下指令,将其中`deamov`换为自己的用户名。
    ```bash
    export PATH="/Users/deamov/go/bin:$PATH"
    ```
    2. 使用Bash，即默认的终端没有更改过的用户，在`~/.bashrc`最后一行中添加如下指令，并将`deamov`换为自己的用户名。
    ```bash
    export PATH="/Users/deamov/go/bin:$PATH"
    ```
  - 方案二、使用HomeBrew进行安装
    ```bash
    brew install iikira/homebrew-baidupcs/baidupcs-go
    ```
    
