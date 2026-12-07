# 电脑端搭建教程

> 在线图文版（国内直连）：[https://docs.whcat.top/docs/desktop-setup/](https://docs.whcat.top/docs/desktop-setup/) · [返回总目录](../README.md)

> [!TIP]
> **Windows 用户也可以直接点按钮部署**
>
> 不想逐条输入命令，可以使用免费的 [WhiteCat 管理器（Windows）](./windows-manager.md)，按按钮完成依赖安装、部署和启动。本页保留手动搭建方式，也适用于 macOS、Linux 和 Docker。

本页带你在自己的电脑（或服务器）上安装并运行 SillyTavern。整个过程不需要编程基础，按顺序复制命令即可。完成后你会得到一个运行在本机 `http://127.0.0.1:8000` 的酒馆，所有数据保存在你自己的硬盘上。

> [!TIP]
> **预计耗时**
>
> 网络正常的情况下，安装 Node.js 和 Git 约 5 分钟，下载并首次启动 SillyTavern 约 5～10 分钟。大部分时间花在下载依赖上。

## 准备工作

### 系统要求

- **操作系统**：Windows 10 / 11（64 位）、macOS、主流 Linux 发行版。Windows 7 无法运行所需的 Node.js 版本，不受支持。
- **硬件**：SillyTavern 本身非常轻量，任何近十年的电脑都能运行。只有当你打算在本机运行本地模型时，才需要显卡（建议 6 GB 以上显存）——那是模型后端的要求，不是 SillyTavern 的要求。
- **网络**：安装阶段需要访问 GitHub（下载源码）和 npm 官方源（下载依赖）。国内网络如果访问困难，见下文的 [国内网络加速](#china-network)。

### 需要安装的两个工具

| 工具 | 作用 | 下载地址 |
| --- | --- | --- |
| Node.js（LTS 版本） | SillyTavern 的运行环境 | [nodejs.org](https://nodejs.org/) |
| Git | 下载源码，以及后续一键更新 | [git-scm.com](https://git-scm.com/downloads) |

选择 Node.js 时认准 **LTS**（长期支持版）。安装完成后，打开一个新的终端窗口执行 `node -v` 和 `git --version`，能看到版本号即表示安装成功。

> [!WARNING]
> **Windows 用户注意**
>
> - **不要**把 SillyTavern 安装到 `C:\Program Files`、`C:\Windows` 等受系统保护的目录。
> - **不要**用管理员身份运行 `Start.bat`，否则生成的文件权限会出问题。
> - 如果桌面或文档目录被 OneDrive 同步，建议另外新建一个不被同步的文件夹（例如 `D:\SillyTavern`），避免同步软件锁定文件导致启动或更新失败。

### 选择分支

SillyTavern 有两个分支：

- `release`：**推荐所有人使用**。稳定版本，大约每月更新一次。
- `staging`：开发分支，每天可能更新多次，包含最新功能但随时可能出问题。只建议有经验并愿意折腾的用户使用。

下文所有命令都以 `release` 为例；想用开发分支，把命令里的 `-b release` 改成 `-b staging` 即可。

## Windows 安装

### 方法一：使用 Git 安装（推荐）

1. 安装 [Node.js LTS](https://nodejs.org/) 和 [Git for Windows](https://git-scm.com/download/win)。安装过程中保持默认选项即可，一路“下一步”。
2. 按 <kbd>Win</kbd> + <kbd>E</kbd> 打开文件资源管理器，进入或新建一个用来存放 SillyTavern 的文件夹，例如 `D:\AI`。
3. 点击资源管理器顶部的地址栏，输入 `cmd` 后按回车，会在当前文件夹打开一个命令提示符窗口。
4. 在命令提示符中输入下面的命令并回车，等待下载完成：

   ```bash
   git clone https://github.com/SillyTavern/SillyTavern -b release
   ```

5. 下载完成后，文件夹里会多出一个 `SillyTavern` 目录。进入该目录，双击 `Start.bat`。
6. 首次启动会自动安装依赖（黑色窗口里会滚动很多文字，耐心等待 1～5 分钟）。安装完成后浏览器会自动打开 `http://127.0.0.1:8000`，看到 SillyTavern 的界面就成功了。

> [!NOTE]
> **如果文件名看起来是“Start”而不是“Start.bat”**
>
> Windows 默认隐藏文件扩展名，看到的“Start”就是 `Start.bat`。同目录下的 `UpdateAndStart.bat` 是“先更新再启动”的脚本，后面会用到。

### 方法二：使用 SillyTavern Launcher

Launcher 是官方提供的图形化安装/管理工具，可以帮你自动安装 Git、Node.js、SillyTavern，甚至一并安装本地模型后端。

1. 按 <kbd>Win</kbd> + <kbd>R</kbd>，输入下面的命令并回车，安装 Git：

   ```bash
   cmd /c winget install -e --id Git.Git
   ```

2. 按 <kbd>Win</kbd> + <kbd>E</kbd> 打开资源管理器，进入想要安装的文件夹，在地址栏输入 `cmd` 回车，然后运行：

   ```bash
   git clone https://github.com/SillyTavern/SillyTavern-Launcher.git && cd SillyTavern-Launcher && start installer.bat
   ```

3. 按安装向导的提示选择要安装的组件。之后每次运行 `SillyTavern-Launcher` 目录里的 `launcher.bat` 即可启动、更新或管理 SillyTavern。

### 方法三：使用 GitHub Desktop

不习惯命令行的用户可以用图形界面的 GitHub Desktop 来下载和更新源码（不需要注册 GitHub 账号）：

1. 安装 [Node.js LTS](https://nodejs.org/) 和 [GitHub Desktop](https://desktop.github.com/)。
2. 打开 GitHub Desktop，选择 **Clone a repository from the Internet...**，切换到 **URL** 标签，填入 `https://github.com/SillyTavern/SillyTavern`，选择本地保存路径后点击 **Clone**。
3. 克隆完成后，在 GitHub Desktop 顶部的 **Current branch** 下拉框中切换到 `release` 分支。
4. 打开克隆得到的文件夹（默认在 `C:\Users\你的用户名\Documents\GitHub\SillyTavern`），双击 `Start.bat`。
5. 以后要更新时，在 GitHub Desktop 中点击 **Fetch origin** → **Pull origin** 即可。

### 启动与关闭

- **启动**：双击 `Start.bat`。黑色命令行窗口必须保持打开，关掉它 SillyTavern 就停止了。可以把它最小化。
- **关闭**：在命令行窗口按 <kbd>Ctrl</kbd> + <kbd>C</kbd>，或直接关闭窗口。
- **再次打开界面**：只要服务在运行，随时在浏览器访问 `http://127.0.0.1:8000`（或 `http://localhost:8000`）。
- **创建快捷方式**：右键 `Start.bat` → 发送到 → 桌面快捷方式。之后从桌面双击即可启动。

## macOS 安装

1. 打开“终端”（在启动台搜索 Terminal）。
2. 安装 Homebrew（已安装可跳过）：

   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```

3. 用 Homebrew 安装 Git 和 Node.js：

   ```bash
   brew install git node
   ```

   也可以到 [nodejs.org](https://nodejs.org/) 下载 macOS 安装包（`.pkg`）安装 LTS 版本。

4. 进入想要存放 SillyTavern 的目录（例如用户主目录），克隆源码：

   ```bash
   cd ~ && git clone https://github.com/SillyTavern/SillyTavern -b release
   ```

5. 进入目录并启动：

   ```bash
   cd ~/SillyTavern && ./start.sh
   ```

   如果提示没有执行权限，先运行 `chmod +x start.sh`，或者改用 `bash start.sh`。

6. 首次启动会安装依赖并自动打开浏览器。以后每次启动都重复第 5 步。

Apple Silicon（M 系列芯片）和 Intel 芯片的 Mac 都可以直接使用，无需额外设置。

## Linux 安装

1. 用发行版的包管理器安装 Git：

   ```bash
   # Debian / Ubuntu
   sudo apt update && sudo apt install -y git curl
   ```

   ```bash
   # Fedora / RHEL
   sudo dnf install -y git curl
   ```

   ```bash
   # Arch / Manjaro
   sudo pacman -S git curl
   ```

2. 安装 Node.js LTS。发行版仓库自带的 Node.js 往往版本过旧，推荐用 nvm 安装：

   ```bash
   curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/master/install.sh | bash
   ```

   安装完成后**重新打开终端**（或执行 `source ~/.bashrc`），然后：

   ```bash
   nvm install --lts && nvm use --lts
   ```

   也可以使用 [NodeSource 仓库](https://github.com/nodesource/distributions) 安装系统级的 Node.js。

3. 克隆并启动：

   ```bash
   git clone https://github.com/SillyTavern/SillyTavern -b release && cd SillyTavern && ./start.sh
   ```

4. 在桌面环境下浏览器会自动打开；在没有图形界面的服务器上，请参考下文的 [局域网与远程访问](#remote-access) 配置后，从其他设备访问。

### 让 SillyTavern 在后台常驻（可选）

在服务器上使用时，关闭 SSH 会话会导致 `start.sh` 退出。可以用 `tmux` / `screen` 保持会话，或者创建一个 systemd 服务让它开机自启。下面是一个 systemd 单元文件示例（把路径和用户名改成你自己的）：

```ini
# /etc/systemd/system/sillytavern.service
[Unit]
Description=SillyTavern
After=network.target

[Service]
Type=simple
User=你的用户名
WorkingDirectory=/home/你的用户名/SillyTavern
ExecStart=/usr/bin/env bash start.sh
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

保存后执行：

```bash
sudo systemctl daemon-reload && sudo systemctl enable --now sillytavern
```

用 `sudo systemctl status sillytavern` 查看运行状态，用 `journalctl -u sillytavern -f` 查看日志。如果 Node.js 是通过 nvm 安装的，`ExecStart` 需要使用 nvm 安装目录下的 node 完整路径（可用 `which node` 查看）。

## Docker 安装

适合已经熟悉 Docker 的用户，尤其是在 NAS 或 Linux 服务器上部署。官方提供了预构建镜像 `ghcr.io/sillytavern/sillytavern`。

1. 新建一个目录（例如 `sillytavern`）并进入，把官方仓库中的 [docker-compose.yml](https://github.com/SillyTavern/SillyTavern/blob/release/docker/docker-compose.yml) 保存到这个目录。或者直接克隆仓库使用其中的 `docker` 目录：

   ```bash
   git clone https://github.com/SillyTavern/SillyTavern -b release && cd SillyTavern/docker
   ```

2. 启动容器（首次会自动拉取镜像）：

   ```bash
   docker compose up -d
   ```

3. 浏览器访问 `http://服务器IP:8000`。

compose 文件会把下面几个目录映射到当前目录，数据都保存在宿主机上：

| 宿主机目录 | 容器内路径 | 内容 |
| --- | --- | --- |
| `./config` | `/home/node/app/config` | `config.yaml` 配置文件 |
| `./data` | `/home/node/app/data` | 全部用户数据（角色、聊天、设置） |
| `./plugins` | `/home/node/app/plugins` | 服务端插件 |
| `./extensions` | `/home/node/app/public/scripts/extensions/third-party` | 全局安装的第三方扩展 |

常用操作：

- 修改 `./config/config.yaml` 后需要重启容器：`docker compose restart`。
- 想使用开发分支，把 compose 文件里的镜像标签 `latest` 改为 `staging`。
- 容器默认以 root 运行；如果希望生成的文件属于宿主机的普通用户，在 `environment` 里加上 `PUID=1000` 和 `PGID=1000`（改成你的 UID/GID）。
- 更新镜像：`docker compose pull && docker compose up -d`。

> [!WARNING]
> **Docker 下的白名单问题**
>
> Docker 容器默认开启监听，并依赖 `whitelistDockerHosts` 自动把 Docker 网关加入白名单。这个机制只在 Docker Desktop（Windows / macOS）下有效；在 Linux 的 Docker CE 上会看到 `Failed to resolve whitelist hostname host.docker.internal` 之类的日志，并且浏览器访问时被拒绝（Forbidden）。解决方法：用 `docker network inspect` 找到 Docker 网络的 Gateway 地址（例如 `172.18.0.1`），把它加进 `config.yaml` 的 `whitelist` 列表，或者直接把访问设备的 IP 段加进去，然后重启容器。

## 国内网络加速

如果 `git clone` 很慢或失败、`Start.bat` 卡在安装依赖，通常是访问 GitHub 或 npm 官方源不畅。可以尝试：

1. **切换 npm 源**：在安装依赖之前（也就是第一次运行 `Start.bat` / `start.sh` 之前），在终端执行一次：

   ```bash
   npm config set registry https://registry.npmmirror.com
   ```

   这个设置是全局的，以后所有 `npm install` 都会走国内镜像。想改回官方源：`npm config set registry https://registry.npmjs.org`。

2. **下载 Node.js 安装包**：如果官网下载慢，可以从 [npmmirror 的 Node.js 镜像](https://npmmirror.com/mirrors/node/) 下载对应版本。

3. **克隆源码**：如果你有代理软件，让终端走代理即可（`git config --global http.proxy http://127.0.0.1:端口`，用完后 `git config --global --unset http.proxy` 取消）。如果使用第三方的 GitHub 加速地址克隆，克隆完成后建议把远程地址改回官方仓库，避免以后更新失败：

   ```bash
   git remote set-url origin https://github.com/SillyTavern/SillyTavern
   ```

4. **依赖安装到一半失败**：删除 `node_modules` 目录后重新运行启动脚本，它会重新安装。

## 首次启动之后

### 初始设置向导

第一次打开界面时会出现引导页，让你输入自己的名字（这就是你的“用户角色”名，之后可以随时改），并可以直接选择一位默认角色开始聊天。SillyTavern 自带一位示例角色 **Seraphina**，用她测试连接最方便。

界面如果是英文，打开 **用户设置**（人物齿轮图标），在 **UI Language** 中选择“简体中文”。

### 目录结构

安装目录里最重要的几项：

```text
SillyTavern/
├─ Start.bat / start.sh        启动脚本
├─ UpdateAndStart.bat          先更新再启动（Windows）
├─ config.yaml                 服务端配置文件（首次启动后生成）
├─ default/config.yaml         默认配置模板，不要修改这个
└─ data/
   └─ default-user/            你的全部数据
      ├─ characters/           角色卡
      ├─ chats/                聊天记录（按角色分文件夹）
      ├─ group chats/          群聊记录
      ├─ worlds/               世界书
      ├─ OpenAI Settings/      聊天补全预设
      ├─ TextGen Settings/     文本补全预设
      ├─ backups/              自动备份
      ├─ settings.json         界面与功能设置
      └─ secrets.json          API 密钥（请妥善保管，不要分享）
```

备份时只需要复制整个 `data/` 目录和 `config.yaml`。更多说明见 [备份、更新与常见问题](./backup-troubleshooting.md)。

## config.yaml 常用设置

`config.yaml` 位于 SillyTavern 根目录（**不是** `default/config.yaml`），用记事本、VS Code 等任何文本编辑器打开即可。修改后需要重启 SillyTavern 才会生效。下面是最常用的几项：

```yaml
# 监听端口，默认 8000。被占用时可以改成别的，例如 8080
port: 8000

# 是否允许其他设备访问（局域网/远程访问时设为 true）
listen: false

# 白名单模式：开启后只有列表中的 IP 能访问
whitelistMode: true
whitelist:
  - ::1
  - 127.0.0.1

# HTTP 基础认证：访问时弹出用户名密码框（仅在 listen: true 时有意义）
basicAuthMode: false
basicAuthUser:
  username: "user"
  password: "password"

# 启动时自动打开浏览器
browserLaunch:
  enabled: true

# 自动备份
backups:
  chat:
    enabled: true            # 聊天自动备份
    maxTotalBackups: -1      # 保留的聊天备份总数，-1 表示不限制；磁盘紧张时可改为 50 之类的数值
  common:
    numberOfBackups: 50      # 设置文件（settings.json 等）的备份数量

# 性能相关
performance:
  lazyLoadCharacters: true    # 默认开启：角色卡按需加载，几千张卡也不卡；个别旧扩展不兼容时改为 false
  memoryCacheCapacity: 100mb  # 角色卡内存缓存大小
```

其他常用项：

- `enableUserAccounts: true` 开启多用户模式（见下文）。
- `requestProxy` 段可以让 SillyTavern 连接 API 时走代理：把 `enabled` 设为 `true`，`url` 填 `http://127.0.0.1:端口` 或 `socks5://127.0.0.1:端口`。
- `allowKeysExposure: true` 允许在界面里查看已保存的 API 密钥（默认隐藏）。
- `skipContentCheck: true` 跳过启动时对默认内容（默认角色、预设等）的检查和补齐。
- `extensions.autoUpdate` 控制是否在启动时自动更新已安装的第三方扩展（默认 `true`）。
- `enableServerPlugins: true` 允许加载 `plugins/` 目录里的服务端插件（默认关闭）。

所有配置项也可以用环境变量覆盖，格式是 `SILLYTAVERN_` 加上大写的键名，嵌套用下划线连接，例如 `SILLYTAVERN_LISTEN=true`、`SILLYTAVERN_PORT=8080`。命令行参数则是 `node server.js --port 8080 --listen`。

## 局域网与远程访问

最常见的需求是：电脑上运行 SillyTavern，手机在同一个 Wi-Fi 下打开使用。步骤如下。

### 1. 开启监听

编辑 `config.yaml`，把 `listen` 改为 `true`：

```yaml
listen: true
```

重启后，命令行窗口会显示 `SillyTavern is listening on IPv4: 0.0.0.0:8000`，表示已经对外监听。如果显示的是 `127.0.0.1:8000`，说明 `listen` 没有生效，检查是否改错了文件。

### 2. 配置访问控制

开启监听后**必须**至少配置一种访问控制，否则服务会拒绝启动。最简单的做法是白名单：允许整个局域网访问。

```yaml
whitelistMode: true
whitelist:
  - ::1
  - 127.0.0.1
  - 10.0.0.0/8
  - 172.16.0.0/12
  - 192.168.0.0/16
```

也可以只放行特定设备（例如 `192.168.1.23`），或者用通配符 `192.168.1.*`。`127.0.0.1` 和 `::1` 必须保留，否则本机自己都连不上。

另一种方式是账号密码（HTTP 基础认证），可以和白名单同时使用：

```yaml
basicAuthMode: true
basicAuthUser:
  username: "你的用户名"
  password: "你的密码"
```

> [!WARNING]
> **不要把 SillyTavern 直接暴露到公网**
>
> 不要在路由器上做端口转发把 8000 端口开放到互联网。基础认证没有防暴力破解机制，并且密码是明文传输的。需要在外网访问时，使用 Tailscale、ZeroTier 这类虚拟局域网，或者 Cloudflare Tunnel、ngrok 这类隧道服务，让流量经过加密通道再进入你的电脑。

### 3. 放行防火墙

- **Windows**：首次启动时如果弹出防火墙提示，勾选“专用网络”并允许。Windows 11 还需要确认当前 Wi-Fi 的网络配置文件是“专用网络”（设置 → 网络和 Internet → 当前连接的属性），否则即使放行了也连不上。如果没有弹窗，可以重新安装 Node.js 触发提示，或者在“Windows Defender 防火墙 → 允许应用通过防火墙”中手动为 `node.exe` 勾选专用网络。
- **Linux**：`sudo ufw allow 8000`（使用 ufw 时）。
- **macOS**：系统设置 → 网络 → 防火墙，允许 node 接受传入连接。

### 4. 从其他设备访问

查看电脑的局域网 IP：Windows 在命令提示符输入 `ipconfig`，看 “IPv4 地址”；macOS / Linux 输入 `ip addr` 或 `ifconfig`。然后在手机浏览器打开 `http://电脑IP:8000`，例如 `http://192.168.1.10:8000`。注意是 `http://` 而不是 `https://`。

连接被拒绝时，命令行窗口会显示 `Forbidden: Connection attempt from 192.168.x.x`，这说明网络是通的，只是 IP 不在白名单里；如果命令行完全没有任何新连接的记录，问题出在防火墙或网络。

### HTTPS（可选）

需要加密时，可以在 `config.yaml` 的 `ssl` 段填入证书路径并设 `enabled: true`，或者用 `node server.js --ssl --certPath 证书 --keyPath 私钥` 启动。证书可以用 certbot 免费申请，也可以用 mkcert 生成本地自签证书。

## 多用户模式（可选）

一台电脑给多个人用（例如家人各自有一份角色和聊天记录）时，可以开启多用户：

```yaml
enableUserAccounts: true
enableDiscreetLogin: false   # true 时登录页不显示用户列表
```

重启后，界面会先显示登录页。默认用户 `default-user` 是管理员；在 **用户设置 → 管理面板**（Admin Panel）中可以新建用户、设置密码、分配管理员权限。每个用户的数据保存在 `data/用户名/` 目录下。

忘记密码时有两种办法：一是在登录页点击“找回密码”，然后到运行 SillyTavern 的命令行窗口查看一次性的 4 位恢复码；二是先关闭 SillyTavern，在安装目录执行 `node recover.js 用户名 新密码`（例如 `node recover.js default-user 123456`）直接重置。

## 更新 SillyTavern

- **Windows**：双击 `UpdateAndStart.bat`，它会先拉取最新代码再启动。或者在 SillyTavern 目录打开命令提示符执行 `git pull`。
- **macOS / Linux**：`cd SillyTavern && git pull`，然后 `./start.sh`。
- **Docker**：`docker compose pull && docker compose up -d`。

更新失败时最常见的提示是“There are unresolved conflicts in the working directory”，通常是因为你修改过仓库自带的文件（例如默认预设）。在 SillyTavern 目录执行下面三条命令可以强制同步（会丢弃对**仓库文件**的修改，`data/` 目录和 `config.yaml` 不受影响，但建议先备份）：

```bash
git merge --abort
git reset --hard
git pull --rebase --autostash
```

更新后启动报 `Cannot find module` 时，说明新增了依赖，重新运行启动脚本会自动安装；仍然不行就删除 `node_modules` 目录后再启动。

Node.js 本身也需要定期更新，SillyTavern 的新版本会要求较新的 Node.js。Windows 到官网重新下载 LTS 安装包覆盖安装；macOS 用 `brew upgrade node`；nvm 用户执行 `nvm install --lts && nvm use --lts`。

## 常见问题

### 双击 Start.bat 后窗口一闪而过

通常是 Node.js 没装好或没有加入系统 PATH。在命令提示符执行 `node -v`，如果提示“不是内部或外部命令”，重新安装 Node.js（安装时保持默认勾选“Add to PATH”），然后**重新打开**命令提示符再试。

### 提示 `'git' 不是内部或外部命令`

Git 没安装，或者安装后没有重新打开命令提示符。安装 Git for Windows 后关闭所有命令行窗口重新打开。

### 提示端口被占用（EADDRINUSE）

8000 端口被其他程序占用（常见于同时开了两个 SillyTavern）。先关闭其他实例；仍然冲突就把 `config.yaml` 里的 `port` 改成其他数字，例如 8080，然后用 `http://127.0.0.1:8080` 访问。

### 依赖安装失败、npm 报错 ECONNRESET / ETIMEDOUT

网络问题，见 [国内网络加速](#china-network)。切换 npm 源后删除 `node_modules` 目录重新启动。

### 提示 Node.js 版本过低

SillyTavern 需要较新的 LTS 版本。执行 `node -v` 查看版本，到官网下载最新 LTS 覆盖安装。

### 浏览器打开是白屏或一直转圈

- 先按 <kbd>Ctrl</kbd> + <kbd>F5</kbd> 强制刷新，或清除该站点的浏览器缓存。
- 临时禁用浏览器扩展，尤其是广告拦截、翻译插件、密码管理器（iCloud 密码、DeepL 等已知会干扰界面）。
- 换一个浏览器测试（Chrome、Edge、Firefox）。
- 看命令行窗口有没有红色报错，报错内容通常能直接说明原因。

### 手机能打开页面但提示 Forbidden

IP 不在白名单里，参考 [局域网与远程访问](#remote-access) 把手机所在的网段加入 `whitelist`，然后重启 SillyTavern。

### 杀毒软件或 Windows Defender 报警

Node.js 和 SillyTavern 都是开源软件，误报时把安装目录加入信任列表即可。请只从官方仓库下载源码。

### 更新后界面出现奇怪的问题

先 <kbd>Ctrl</kbd> + <kbd>F5</kbd> 刷新页面；仍然异常时在用户设置里查看版本号是否已经更新，并检查命令行是否有报错。极少数情况下需要删除 `node_modules` 重新安装依赖。

搭建完成后，下一步是 [连接 API 与选择模型](./api-connection.md)。
