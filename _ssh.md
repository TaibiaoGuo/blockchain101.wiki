# Secure Shell

## 简介
Secure Shell（安全外壳协议，简称SSH）是一种加密的网络传输协议，可在不安全的网络中为网络服务提供安全的传输环境。SSH通过在网络中创建安全隧道来实现SSH客户端与服务器之间的连接。虽然任何网络服务都可以通过SSH实现安全传输，SSH最常见的用途是远程登录系统，人们通常利用SSH来传输命令行界面和远程执行命令。SSH使用频率最高的场合是类Unix系统，但是Windows操作系统也能有限度地使用SSH，Windows 10 1809 版本已提供可手动安装的 OpenSSH工具。

## 查看是否安装有SSH
Mac和Linux一般都以安装SSH，Windows从`Windows 10`开始默认安装SSH，可以通过`Win + R`组合键打开运行窗口，输入`powershell`打开Powershell。更多细节可参见[如何打开Powershell](https://www.windows10.pro/run-open-windows-powershell/) [2][3]。

打开对应系统的终端窗口输入`ssh`，若出现
```shell
ssh
usage: ssh [-46AaCfGgKkMNnqsTtVvXxYy] [-B bind_interface]
           [-b bind_address] [-c cipher_spec] [-D [bind_address:]port]
           [-E log_file] [-e escape_char] [-F configfile] [-I pkcs11]
           [-i identity_file] [-J [user@]host[:port]] [-L address]
           [-l login_name] [-m mac_spec] [-O ctl_cmd] [-o option] [-p port]
           [-Q query_option] [-R address] [-S ctl_path] [-W host:port]
           [-w local_tun[:remote_tun]] destination [command]
```
则说明已经安装了SSH。

## 使用方法

**本课程中你可能会使用以下几个ssh命令**：

#### ssh连接服务器
- 格式：`ssh 用户名@IP地址`。

例如`ssh root@123.123.123.123`
连接后，输入此用户对应的密码，即可进入服务器。

 第一次连接时，会有如下提示文字，，输入`yes`即可通过。
```
The authenticity of host 'jarvispi (192.168.50.170)' can't be established.
ECDSA key fingerprint is SHA256:7****************sqFLM57g2D3GlGgPewMGQ4.
Are you sure you want to continue connecting (yes/no)?
```

> 如果你修改了远程主机的ssh监听地址，请使用命令 `ssh 用户名@IP地址 -p 端口号`，例如：`ssh root@123.123.123.123 -p 2222`

#### scp发送文件到服务器
- 格式：`scp 用户名@IP地址:本地目录 远程目录`。

例如`scp root@10.6.159.147:/opt/soft/demo.tar /opt/soft/`。其中，在类Unix系统下，文件的绝对地址可以通过在终端输入`pwd`获取到。

如果要复制整个文件夹，则需要添加参数`-r`,例子是:`scp -r root@10.6.159.147:/opt/soft /opt/`,则会将本地的`soft`文件夹复制到远程的`opt`目录下。

#### scp拉取服务器文件到本机
- 格式：`scp 用户名@IP地址:远程目录 本地目录`。

例如`scp /opt/soft/demo.tar root@10.6.159.147:/opt/soft/scptest`。同上，添加`-r`参数即可进行文件夹复制。

## 高级工具
上述的`ssh`和`scp`命令通常被用于临时连接服务器，实际生产过程中，我们常常使用带图形界面的ssh工具来管理远程服务器。本课程推荐的工具如下：
|系统|推荐工具|
|---|---|
|Windows |Xshell 5|
|Mac|Termius|
|ios|Termius|
|安卓|Termius|

此外，阿里云手机APP已内置ssh工具，方便实时监控服务器状态。

---
## 参考文献：

[1] https://zh.wikipedia.org/wiki/Secure_Shell

[2] https://www.windows10.pro/run-open-windows-powershell/