---
title: "个人 APT 软件仓库上线"
slug: "personal-apt-repository"
lang: zh-Hans
created: 2026-12-05
updated: 2026-12-05
description: "宣布个人 APT 软件仓库 apt.richardqin.org 正式上线，介绍其设计思路以及在 Debian 系统上的配置与使用方法。"
license: CC-BY-SA-4.0
---

今天把自己的个人 APT 软件仓库搭起来了，地址为 [https://apt.richardqin.org](https://apt.richardqin.org)。

一直以来，自己写的小工具和项目大多以源码形式放在 Git 仓库里，换一台机器或想让别人试用时，往往还得从头拉代码、装依赖、手动编译。现在有了个人 APT 仓库，后续打包好的 `.deb` 软件包就可以直接通过 `apt` 安装和升级，省心不少。

## 设计思路

整个仓库延续了这台服务器一贯的轻量风格：

- **本地签名、静态分发**：仓库的维护与 GPG 签名完全在本地通过 `reprepro` 完成，再通过 `rsync` 仅将公开的 `dists/`、`pool/` 和公钥同步到服务器。服务器上不存放任何 GPG 私钥，也不运行额外的后台服务，完全由现有的 Nginx 直接托管静态文件。
- **HTTPS 与 GPG 双重校验**：所有包索引均由我的 OpenPGP 密钥（指纹 `0D08 88B1 AC2E D6B8 29F5 D211 AEB3 28BC 83BC 2EDA`）签名，客户端使用 DEB822 格式的 `Signed-By` 隔离信任范围。
- **面向 Debian 13 (`trixie`)**：目前先开放 `trixie` 通道（`main` 组件），后续按需要逐步扩展更多软件包、架构或发行版。

关于使用 `reprepro` 维护个人仓库的完整步骤，我也单独整理成了一篇笔记：[reprepro 个人 APT 仓库搭建与使用指南](/notes/reprepro-guide.html)。

## 如何使用

如果你运行的是 Debian 13（`trixie`），可以按以下步骤添加本仓库：

### 1. 下载并安装仓库公钥

```bash
sudo curl -fsSL https://apt.richardqin.org/richardqin-archive-keyring.gpg \
  -o /usr/share/keyrings/richardqin-archive-keyring.gpg
```

（可选）如果你想核对公钥指纹，可以执行：

```bash
gpg --show-keys /usr/share/keyrings/richardqin-archive-keyring.gpg
```

确认指纹为：

```text
0D08 88B1 AC2E D6B8 29F5 D211 AEB3 28BC 83BC 2EDA
```

### 2. 添加软件源配置（DEB822 格式）

```bash
sudo tee /etc/apt/sources.list.d/richardqin.sources >/dev/null <<'EOF'
Types: deb
URIs: https://apt.richardqin.org
Suites: trixie
Components: main
Signed-By: /usr/share/keyrings/richardqin-archive-keyring.gpg
EOF
```

### 3. 更新索引并安装软件包

```bash
sudo apt update
```

之后就可以直接查看和安装仓库中发布的软件包了：

```bash
# 查看该仓库提供的软件包列表
apt list | grep '/trixie'

# 安装指定软件包
sudo apt install <包名>
```

### 移除本仓库

如果以后不再需要，删除软件源配置和公钥并刷新索引即可：

```bash
sudo rm -f /etc/apt/sources.list.d/richardqin.sources \
  /usr/share/keyrings/richardqin-archive-keyring.gpg
sudo apt update
```

目前仓库基础设施已经就绪，接下来我会陆续把自己的几个小工具打包放上去。
