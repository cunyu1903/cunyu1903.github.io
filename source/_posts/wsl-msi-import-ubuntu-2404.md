---
title: 这次没用微软商店，我重新装了一遍 WSL
date: 2026-12-04 16:13:00
categories:
  - 折腾
tags:
  - WSL
  - Ubuntu
  - Windows
description: 记录用官方 MSI 和 Ubuntu 24.04 rootfs 导入 WSL2 的过程，以及 systemd、代理和常用命令。
---

这次我把 WSL 整个重装了一遍。

没用 Microsoft Store 那条路，而是用官方 MSI 安装 WSL 本体，再导入 Ubuntu 24.04 的根文件系统。装完以后，`systemd`、默认用户和 apt 镜像都已经能用。

## 为什么这次不用商店版

| 对比项 | 微软商店版 | 这次的方式 |
| --- | --- | --- |
| 安装来源 | 商店下载 | 官方 MSI + Ubuntu rootfs |
| 发行版管理 | 商店应用管理 | 导入到指定磁盘目录 |
| 开始菜单图标 | 通常有 | 没有，需要从命令行进入 |
| 离线重装 | 依赖商店缓存 | MSI 和 rootfs 都在本地 |

我选后者，主要是因为安装包、根文件系统、脚本和日志都留在本机。以后换机器或者环境坏了，不用再猜当时装了哪个版本。

## 实际装下来的结果

现在 WSL 本体是 3.0.5.0，内核是 6.18.58.1-microsoft-standard-WSL2。发行版叫 `Ubuntu-24.04`，版本为 Ubuntu 24.04.5 LTS，运行在 WSL2 下。

Linux 用户是 `cunyu1903`，属于 `sudo` 组，并且是默认登录用户。`systemd` 已经启用，系统状态检查返回 `running`。apt 也换成了阿里云 HTTPS 镜像，CA 证书已经补齐。

装完后，我先跑了这几条命令确认状态：

```powershell
wsl --version
wsl -l -v
wsl -d Ubuntu-24.04 -- bash -lc "cat /etc/os-release && id && systemctl is-system-running"
```

虚拟磁盘放在用户目录下，大约 1 GB，后续会随着软件和数据增加而增长。MSI 与 rootfs 的 SHA256 都核对过，安装脚本和日志也保留着，重装时按顺序执行即可。

## 装完先改密码

安装过程生成了一个临时密码。它只适合第一次进入环境，不适合长期留着。

先进入系统：

```powershell
wsl
```

然后马上修改密码：

```bash
passwd
```

我在公开这篇文章时没有保留临时密码的明文。看到这里的话，也先检查一下自己的环境是否还在用安装时设置的弱密码。

## 日常命令不用记太多

下面几条已经够处理大多数情况：

```powershell
wsl                                  # 进入默认发行版
wsl -l -v                            # 查看发行版和 WSL 版本
wsl -d Ubuntu-24.04                  # 进入指定发行版
wsl --terminate Ubuntu-24.04         # 停掉这个发行版
wsl --shutdown                       # 关闭所有 WSL 实例
wsl -e lsb_release -a                # 不进入交互终端，直接执行命令
```

Linux 里的 `/mnt/c` 对应 Windows 的 C 盘。在 Linux 当前目录执行下面这条命令，就能用资源管理器打开这里：

```bash
explorer.exe .
```

## 两处提示，其实不算故障

启用代理后，启动 WSL 可能看到“检测到 localhost 代理配置，但未镜像到 WSL”。NAT 模式下，WSL 访问不到宿主机的那份 localhost 代理。

如果确实需要 Linux 也走代理，可以在 `C:\Users\hb\.wslconfig` 里加：

```ini
[wsl2]
networkingMode=mirrored
```

保存后执行：

```powershell
wsl --shutdown
```

另一个问题是开始菜单里没有 Ubuntu 图标。这是导入式发行版的正常表现，不是没装好，从命令行进入就行。

## 容易踩的坑

**临时密码别一直用。** 第一次进入系统就修改登录密码，别等部署了服务再回头改。

**systemd 要单独确认。** 配置文件里需要有：

```ini
[boot]
systemd=true

[user]
default=cunyu1903
```

改完关闭并重启 WSL，再检查一次，避免只改配置却没重启。

**没有开始菜单图标不代表安装失败。** 导入式发行版本来就不走商店应用那一套，发行版列表里能看到它就行。

**代理提示只说明网络模式不匹配。** 不折腾代理可以忽略；需要时再切到镜像网络，不要看到一行提示就以为 WSL 坏了。

**CA 证书和 apt 镜像要一起处理。** 改成 HTTPS 源后如果证书没装全，更新会直接失败，所以这两步别拆开。

这次安装最值钱的地方不是几条命令，而是把安装包、脚本、日志和校验结果都留下来了。以后再装一遍，照着记录走就行。
