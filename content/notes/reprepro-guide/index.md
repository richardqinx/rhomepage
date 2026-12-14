---
title: "reprepro 个人 APT 仓库搭建与使用指南"
slug: "reprepro-guide"
lang: zh-Hans
created: 2026-12-05
updated: 2026-12-05
description: "详细介绍使用 reprepro 搭建与维护 Debian APT 软件仓库的配置结构、GPG 签名、多发行版与多架构管理、日常发包命令以及静态同步发布流程。"
license: CC-BY-SA-4.0
---

## 1. reprepro 简介

`reprepro`（Manage a Repository of Debian Packages）是 Debian 生态中一款轻量、可靠的 APT 软件仓库管理工具。它能够根据配置自动维护软件包池（`pool/`）、生成各发行版与各架构的索引目录（`dists/`），并调用 GnuPG 为元数据文件（`InRelease`、`Release.gpg`）签名。

与自带 Web 服务或后台守护进程的仓库方案不同，`reprepro` 生成的是一组纯粹的静态文件。这意味着：

- **服务器端零常驻进程**：任意静态 Web 服务器（如 Nginx）即可直接提供 APT 下载服务。
- **私钥无需上服务器**：可以在本地开发机上完成打包、入库与 GPG 签名，仅将公开的静态文件同步到远程服务器。
- **天然具备本地副本**：本地仓库目录本身就是完整的仓库镜像与数据库。

需要注意，`reprepro` 的默认设计是**同一发行版通道下，每个包名只保留一个最新版本**。对于个人仓库或常规发行版维护而言，这正好符合大多数场景的需求；如果确有在同一通道内并存多个历史版本的需求，则需要考虑 `aptly` 等其他工具。

## 2. 安装与目录结构

在 Debian 及其衍生发行版上直接安装即可：

```bash
sudo apt install reprepro gnupg
```

建议在本地建立一个独立目录作为仓库根目录（例如 `~/apt-repo`）：

```bash
mkdir -p ~/apt-repo/conf
```

使用一段时间后，仓库根目录的典型结构如下：

```text
~/apt-repo/
├── conf/                       # 仓库配置文件（仅保留在本地，不要公开）
│   ├── distributions           # 发行版、架构、组件与签名密钥定义
│   └── options                 # 默认命令行选项
├── db/                         # reprepro 内部数据库（仅保留在本地，不要公开）
├── dists/                      # 各发行版的索引与签名文件（需要公开）
│   └── trixie/
│       ├── InRelease
│       ├── Release
│       ├── Release.gpg
│       └── main/
│           ├── binary-amd64/
│           ├── binary-arm64/
│           └── source/
├── pool/                       # 实际存放 .deb 与源码包的目录（需要公开）
│   └── main/
└── archive-keyring.gpg         # 导出的 GPG 公钥（需要公开）
```

## 3. 核心配置

### 3.1 `conf/distributions`

`conf/distributions` 是 `reprepro` 最核心的配置文件，用于声明仓库支持哪些发行版（Suite/Codename）、架构（Architectures）、组件（Components）以及签名密钥。

一个面向 Debian 13（`trixie`）的典型配置如下：

```text
Origin: Richard Qin
Label: Richard's Personal APT Repo
Codename: trixie
Architectures: amd64 arm64 source
Components: main
Description: Personal APT repository for Debian 13 (trixie)
SignWith: <你的 GPG 密钥指纹>
```

各字段含义如下：

- `Origin` / `Label` / `Description`：仓库元信息，会写入 `Release` / `InRelease` 文件中，供客户端展示或 `apt-pinning` 匹配。
- `Codename`：发行版代号（如 `trixie`、`bookworm`、`noble`），客户端配置中的 `Suites:` 与之对应。
- `Architectures`：仓库支持的所有架构列表。
  - 可以按需列出多个架构，例如 `amd64 arm64 riscv64 source`。
  - **不同软件包不必支持全部架构**：`reprepro` 会为每个架构生成独立的 `binary-<arch>/Packages` 索引，客户端 `apt update` 时只会拉取与本机匹配的架构索引。
  - 纯脚本类 `Architecture: all` 的包会自动写入所有已声明架构的索引中，无需单独在 `Architectures` 中写 `all`。
- `Components`：组件名称，个人仓库通常只需 `main`；若需要区分稳定与测试通道，也可拆分为 `main testing` 或新增单独的 `Codename` 段落。
- `SignWith`：用于签署 `Release` / `InRelease` 的 GPG 密钥指纹或 Key ID。

若希望同一个仓库同时支持多个发行版，只需在 `conf/distributions` 中用空行分隔，追加多个段落即可：

```text
Origin: Richard Qin
Label: Richard's Personal APT Repo
Codename: trixie
Architectures: amd64 arm64 source
Components: main
Description: Personal APT repository for Debian 13 (trixie)
SignWith: <你的 GPG 密钥指纹>

Origin: Richard Qin
Label: Richard's Personal APT Repo
Codename: bookworm
Architectures: amd64 arm64 source
Components: main
Description: Personal APT repository for Debian 12 (bookworm)
SignWith: <你的 GPG 密钥指纹>
```

### 3.2 `conf/options`

`conf/options` 可以保存常用参数，避免每次执行命令都重复输入：

```text
verbose
basedir /home/yourname/apt-repo
```

### 3.3 准备与导出 GPG 公钥

先查看本机已有的 GPG 私钥指纹：

```bash
gpg --list-secret-keys --keyid-format=long
```

如果没有现成密钥，可使用 `gpg --full-generate-key` 生成一把。随后导出**二进制格式公钥**放到仓库根目录，供客户端作为 `Signed-By` 密钥环使用：

```bash
gpg --export <你的 GPG 密钥指纹> > ~/apt-repo/archive-keyring.gpg
```

> 请注意妥善备份 GPG 私钥。只要不执行 `--export-secret-keys`，上述操作只会导出公开分发的公钥。

## 4. 日常管理命令

以下示例均通过 `-b ~/apt-repo` 显式指定仓库路径（若已在 `~/apt-repo` 目录内或配置了 `conf/options` 中的 `basedir`，也可省略 `-b`）。

### 4.1 导入软件包

导入单个二进制 `.deb` 包：

```bash
reprepro -b ~/apt-repo includedeb trixie ./foo_1.0-1_amd64.deb
```

导入源码包（`.dsc`）：

```bash
reprepro -b ~/apt-repo includedsc trixie ./foo_1.0-1.dsc
```

导入一次完整构建生成的 `.changes` 文件（会同时处理其中列出的二进制包与源码包）：

```bash
reprepro -b ~/apt-repo include trixie ./foo_1.0-1_amd64.changes
```

每次导入新包或新版本时，`reprepro` 会自动更新 `pool/`、`dists/` 中的索引文件，并调用 `gpg` 重新生成签名后的 `InRelease` 与 `Release.gpg`。如果新导入的包版本号高于旧版本，旧版本会自动被替换。

### 4.2 查看仓库内容

列出指定发行版中的所有包：

```bash
reprepro -b ~/apt-repo list trixie
```

按包名查询某个包在所有发行版和架构中的分布：

```bash
reprepro -b ~/apt-repo ls foo
```

### 4.3 删除软件包

从指定发行版中移除某个包（及其所有架构版本）：

```bash
reprepro -b ~/apt-repo remove trixie foo
```

若仅需移除某个特定架构的包，可配合 `-A` 参数：

```bash
reprepro -b ~/apt-repo -A arm64 remove trixie foo
```

### 4.4 修改配置后重新导出索引

当你在 `conf/distributions` 中新增了架构、修改了描述信息，或更换了签名密钥后，可以手动触发一次重新导出与签名：

```bash
reprepro -b ~/apt-repo export
```

日常维护还可以偶尔运行一致性检查：

```bash
reprepro -b ~/apt-repo check
reprepro -b ~/apt-repo checkpool
```

## 5. 发布到静态服务器

采用“本地签名 + 静态同步”模式时，服务器端只需要一个普通的 Nginx 静态站点，例如：

```nginx
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    server_name apt.example.org;

    root /srv/www/apt.example.org;

    # 防止本地内部目录被误同步后对外暴露
    location ~ ^/(conf|db|incoming|logs|tmp)(/|$) {
        return 404;
    }

    location / {
        autoindex on;
        autoindex_exact_size off;
        autoindex_localtime on;
        try_files $uri $uri/ =404;
    }
}
```

在本地编写一个简单的 `sync.sh` 脚本，用 `rsync` 仅同步公开内容（`dists/`、`pool/` 和公钥文件）：

```bash
#!/usr/bin/env bash
set -euo pipefail

REPO_DIR="$HOME/apt-repo"
REMOTE="your-server:/srv/www/apt.example.org/"

rsync -avz --delete \
  --include='/dists/***' \
  --include='/pool/***' \
  --include='/archive-keyring.gpg' \
  --exclude='*' \
  "$REPO_DIR/" "$REMOTE"
```

这样一来，每次发包的完整流程就只有两步：

```bash
reprepro -b ~/apt-repo includedeb trixie ./foo_1.0-1_amd64.deb
~/apt-repo/sync.sh
```

## 6. 客户端配置（DEB822 格式）

现代 Debian / Ubuntu 推荐使用 `/etc/apt/sources.list.d/*.sources` 的 DEB822 格式，并通过 `Signed-By` 将信任范围严格限制在当前仓库，而不是使用早已废弃的全局 `apt-key`：

```bash
sudo curl -fsSL https://apt.example.org/archive-keyring.gpg \
  -o /usr/share/keyrings/example-archive-keyring.gpg

sudo tee /etc/apt/sources.list.d/example.sources >/dev/null <<'EOF'
Types: deb
URIs: https://apt.example.org
Suites: trixie
Components: main
Signed-By: /usr/share/keyrings/example-archive-keyring.gpg
EOF

sudo apt update
```

配置完成后，就可以像使用官方源一样通过 `sudo apt install <包名>` 安装和更新自定义软件包。
