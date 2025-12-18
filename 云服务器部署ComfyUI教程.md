# 本文档用于介绍如何在服务器上部署ComfyUI并可供本地电脑进行连接

> 注意！
> 需要你对python以及linux系统有一定的了解。
> 最最基本的要求，要会使用终端。

## 一. 使用python部署ComfyUI

可以参考官方链接 - [https://github.com/comfyanonymous/ComfyUI](https://github.com/comfyanonymous/ComfyUI)

### 1.快速开始

```bash
git clone https://github.com/comfyanonymous/ComfyUI.git
cd ComfyUI
pip install -r requirements.txt
python app.py
```

### 2.为避免环境依赖产生的问题，推荐使用uv来管理python项目

- 通过pip安装uv

```bash
pip install uv
```

- 使用uv来创建python虚拟环境

```bash
uv sync
uv add -r requirements.txt
uv run app.py
```

当使用uv来启动python文件时，会自动使用检测该项目的虚拟环境并启动，能够避免许多环境依赖方面的问题。

- 注意

需要你的电脑有NVIDIA的显卡并且安装了CUDA，否则无法正确下载tensor所需要的库。
格外要注意的是即便电脑有NVIDIA的显卡，也可能因为型号不是专业版导致pip仍旧无法安装支持cuda的版本。

---

在python中运行下列代码，检测是否安装了正确的版本。

```python
import torch
print(torch.__version__)
print(torch.cuda.is_available())
print(torch.version.cuda)
```

例如，输出结果为：

```python
2.9.0+cu128
12.8
True
```

如果torch_version未包含`cu`，例如`2.9.0+cpu`。或者`torch.cuda.is_available()`输出为`False`，则说明没有安装支持CUDA的版本，需要重新安装。

去 - [https://pytorch.org/get-started/locally/](https://pytorch.org/get-started/locally/) 下载对应版本的whl文件，然后通过pip安装。

## 二. 远程连接至服务器

使用ssh连接至开放的服务器，这里拿10.1.249.44开放的1028端口中的容器为例

### 1.使用ssh连接至该服务器所开放的端口（容器）

```bash
ssh -p 1028 root@10.1.249.44
```

`root`为在目标计算机中的用户姓名，`10.1.249.44`为目标计算机的IP地址。`-p`指定端口号。
输入完成后提示输入密码，请联系服务器管理员获取密码。

> 注意！
> Linux系统输入密码时不显示字符，看不到位数，输入正确回车即可。
>

- 连接成功后，实例输出

```bash
root@e448f63aea97:~#
```

- 使用`cd`命令切换至ComfyUI项目目录

```bash
cd aihaisi/ComfyUI
```

- 使用`ls`命令查看当前目录下的文件

```bash
ls
>>>
aihaisi  main.py
```

该容器内已有上述项目部署，也可在新创建的目录中进行部署。
使用pip和uv在服务器构建好项目后，可以准备启动。

### 2.启动项目

- 使用uv运行main.py文件，并指定监听地址为0.0.0.0，使其可以被外部访问。

```bash
uv run main.py --listen 0.0.0.0
```

可用`--port`指定端口号，默认为8188，如需其他参数，请参考ComfyUI的源码或者官方文档。

### 3.设置端口转发

为了让本地的电脑能够访问容器内开放的服务，现在需要对服务器进行端口转发。

- 另起一个终端

```bash
ssh -L 7896:localhost:8188 -p 1028 root@10.1.249.44
```

`-L`参数用于端口转发，格式为`本地端口:目标地址:目标端口`。

本地端口为7896，目标地址为`localhost`，目标端口为8188，即本地电脑访问`http://localhost:7896`时，会自动转发至服务器的`http://localhost:8188`。
连接成功后，保持该终端连接状态。

打开浏览器，访问`http://localhost:7896`，加载页面即连接成功

- 为避免ssh连接失效，可以通过`-o`添加参数达到连接保活的目的

```bash
-o ServerAliveInterval=300 -o ServerAliveCountMax=30
```

`ServerAliveInterval=300`表示每5分钟发送一次保活包，`ServerAliveCountMax=30`表示最多发送30次。

---

## 有问题请联系作者

邮箱：1787669829@qq.com

微信：aihaisi0701
