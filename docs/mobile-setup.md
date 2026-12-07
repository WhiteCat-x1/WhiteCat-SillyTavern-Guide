# 手机端搭建教程

> 在线图文版（国内直连）：[https://docs.whcat.top/docs/mobile-setup/](https://docs.whcat.top/docs/mobile-setup/) · [返回总目录](../README.md)

> [!TIP]
> **安卓用户也可以使用一体化 APK**
>
> [WhiteCat 管理器（Android）](./android-manager.md) 已内置运行环境，可以按按钮完成初始化、安装依赖、部署和启动。本页介绍的是另装 Termux 的手动路线，二者选一种即可。管理器与官方 Termux 使用同一包名，不可共存；已有 Termux 数据时先阅读安装冲突和备份说明，不要直接卸载。

SillyTavern 的服务端是一个 Node.js 程序，安卓手机可以通过 **Termux**（一个 Linux 终端模拟器）原生运行它，所有数据都保存在手机里，不依赖任何第三方服务。iPhone 和 iPad 无法直接运行服务端，但可以用浏览器连接运行在电脑或服务器上的 SillyTavern，页面末尾有专门说明。

> [!TIP]
> **先想清楚要不要自己搭**
>
> 手机端搭建的优点是数据完全在自己手里、离线也能打开界面、可以自由安装扩展；缺点是每次使用前要先打开 Termux 启动服务，系统清理后台后服务会停止，占用 1～2 GB 存储空间。如果你只是想先体验，直接使用 [WhiteCatのSillyTavern（公益）](./whitecat-public.md) 更省事；两条路线的数据格式完全通用，以后随时可以迁移。

## 准备工作

- **系统**：Android 7 以上，建议 Android 10 以上。绝大多数近几年的手机都是 64 位系统；老旧的 32 位设备也能用，但需要多装一个依赖（见下文）。
- **存储空间**：预留至少 2 GB 可用空间（Termux 本身几百 MB，SillyTavern 及其依赖约 1 GB，之后聊天记录和角色卡会逐渐增加）。
- **内存**：4 GB 以上即可流畅运行；2 GB 的设备也能跑，但建议做下文的性能优化。
- **网络**：安装阶段需要下载几百 MB 的软件包和依赖，请在 Wi-Fi 下进行。

## 第一步：安装 Termux

Termux 有多个来源，**不要从 Google Play 安装**——Play 商店里的版本早已停止维护，无法正常安装软件包。

1. 从 [F-Droid](https://f-droid.org/en/packages/com.termux/) 或 [GitHub Releases](https://github.com/termux/termux-app/releases) 下载 APK。GitHub 页面里选择文件名以 `universal.apk` 结尾的那个即可，它兼容所有架构。
2. 安装 APK。系统可能提示“不允许安装未知来源应用”，在设置里允许浏览器或文件管理器安装即可。
3. 打开 Termux，会看到一个黑色的命令行界面。屏幕下方有一排额外按键（<kbd>ESC</kbd>、<kbd>CTRL</kbd>、<kbd>TAB</kbd>、方向键等），后面编辑文件时会用到。

> [!NOTE]
> **输入命令的小技巧**
>
> - 在 Termux 里长按屏幕可以选择“粘贴”。建议先在手机浏览器里复制本页的命令，再回到 Termux 粘贴，避免手打出错。
> - 按 <kbd>↑</kbd> 方向键可以调出上一条命令。
> - 命令执行过程中如果要确认（出现 `[Y/n]`），输入 `y` 后回车。

## 第二步：更换软件源并更新

Termux 默认的软件源在国内访问很慢，先换成就近的镜像：

```bash
termux-change-repo
```

会弹出一个文本菜单：用方向键或触摸选择 **Mirror group**（镜像组），按空格勾选，回车确认；然后选择离你最近的镜像组（国内一般选 `Mirrors in Chinese Mainland`，或者直接选清华 TUNA / 阿里云等镜像），空格勾选，回车确认。

换源完成后更新软件包：

```bash
pkg update && pkg upgrade
```

过程中如果询问是否覆盖配置文件，直接回车选择默认即可；询问 `Do you want to continue? [Y/n]` 时输入 `y` 回车。

## 第三步：安装 Git、Node.js 和编辑器

```bash
pkg install git nodejs-lts nano
```

三个包的作用：`git` 用来下载和更新源码，`nodejs-lts` 是 SillyTavern 的运行环境，`nano` 是后面编辑配置文件用的文本编辑器。安装完成后可以用 `node -v` 和 `git --version` 检查，能显示版本号就没问题。

> [!WARNING]
> **32 位设备额外步骤**
>
> 如果你的手机是 32 位系统（多为 2018 年以前的低端机），启动 SillyTavern 时会报错 `Unsupported platform: android arm LEtime-web`。这是因为一个依赖无法通过 npm 安装到 32 位安卓上，需要用 Termux 的包管理器单独安装：
>
> ```bash
> pkg install esbuild
> ```
>
> 安装后再重新启动即可。不确定自己是不是 32 位，可以先不管，遇到这条报错再执行。

## 第四步：下载 SillyTavern

```bash
git clone https://github.com/SillyTavern/SillyTavern -b release
```

这条命令会把稳定版（`release` 分支）下载到 Termux 的主目录，也就是 `~/SillyTavern`。想使用开发分支把 `-b release` 改成 `-b staging`，但手机上不建议这么做——开发分支更新频繁，出问题的概率也更高。

下载体积约 100～200 MB。国内如果下载很慢或失败，可以参考 [国内网络加速](./desktop-setup.md) 里的方法，思路在手机上完全一样。

## 第五步：启动

```bash
cd ~/SillyTavern && bash start.sh
```

首次启动会自动安装依赖，屏幕上会滚动很多文字，耗时 3～10 分钟，取决于网络和手机性能。看到类似下面的提示就表示启动成功：

```text
SillyTavern is listening on IPv4: 127.0.0.1:8000
Go to: http://127.0.0.1:8000 to open SillyTavern
```

Termux 通常会自动拉起浏览器；如果没有，手动打开手机浏览器（推荐 Chrome、Edge 或 Firefox，不建议用微信/QQ 内置浏览器）访问：

```text
http://127.0.0.1:8000
```

或者 `http://localhost:8000`。第一次打开会有引导页，输入你的名字即可。界面是英文时，打开 **用户设置**（人物齿轮图标），在 **UI Language** 中选择“简体中文”。

> [!TIP]
> **添加到主屏幕**
>
> 在 Chrome 中打开页面后，点击右上角菜单 → “添加到主屏幕”，之后从桌面图标打开会以全屏方式显示，没有地址栏，体验接近原生 App。注意它仍然需要 Termux 在后台运行。

### 之后每次怎么用

1. 打开 Termux。
2. 输入 `cd ~/SillyTavern && bash start.sh`（或者下文配置的快捷命令 `st`）。
3. 等出现 `listening on` 提示后，打开浏览器或主屏幕图标。
4. 用完后回到 Termux，按 <kbd>CTRL</kbd> + <kbd>C</kbd> 停止服务；或者直接在通知栏点击 Termux 的“Exit”退出。

Termux 只要没有退出，就算切到后台，服务也会继续运行，可以随时切回浏览器继续聊天。

## 第六步：防止后台被杀

安卓系统对后台进程管理得很严格，尤其是国产定制系统。服务突然“断开”“打不开页面”十有八九是 Termux 被系统清理了。建议做下面几项设置：

1. **获取唤醒锁**：在通知栏下拉，找到 Termux 的常驻通知，点击 **Acquire wakelock**。这样系统不会让 Termux 进入深度休眠。也可以在 Termux 里执行 `termux-wake-lock`。
2. **关闭电池优化**：系统设置 → 应用 → Termux → 电池 → 选择“不限制 / 无限制 / 允许后台活动”。不同品牌的叫法略有差异（小米叫“省电策略 → 无限制”，华为叫“启动管理 → 手动管理，全部打开”，OPPO / vivo 叫“后台运行 → 允许”）。
3. **锁定后台**：在最近任务界面下拉 Termux 卡片或点击锁形图标，防止“一键清理”把它关掉。
4. **允许自启动**（可选）：有的系统会在 Termux 被杀后阻止它重新拉起，允许自启动可以缓解。

做完以上设置后，通常可以稳定挂几个小时甚至一整天。如果仍然经常被杀，可以在 Termux 的官方 wiki 查看 [Termux-wake-lock](https://wiki.termux.com/wiki/Termux-wake-lock) 页面的更多建议。

## 第七步：性能优化（推荐）

手机的 CPU、存储和内存都比电脑弱，建议改几项 `config.yaml`。用 Termux 自带的 nano 编辑器打开配置文件：

```bash
nano ~/SillyTavern/config.yaml
```

用方向键移动光标，找到并修改下面几项（找不到就直接在文件末尾追加，注意缩进要用**两个空格**，不要用 Tab）：

```yaml
performance:
  # 角色卡按需加载，减少内存占用（新版本默认已开启）
  lazyLoadCharacters: true
  # 关闭磁盘缓存，节省存储空间
  useDiskCache: false
backups:
  chat:
    # 可选：关闭聊天自动备份以节省空间。关掉后请自己定期导出聊天记录
    enabled: false
```

改完按 <kbd>CTRL</kbd> + <kbd>X</kbd>，输入 `y`，回车保存退出。然后重新启动 SillyTavern 生效。

界面层面也有几个能明显减轻卡顿的开关，都在 **用户设置** 里：

- 勾选 **无模糊效果（Fast UI）**，去掉半透明毛玻璃。
- 在 **UI 主题** 里勾选 **减少动效（Reduced motion）**。
- 如果开启了流式传输，把 **流式 FPS** 调到 10～15。
- 手机上聊天记录很长时，适当减小“聊天中保留的消息数量”（`# 加载的消息数`），滚动会更流畅。

## 第八步：创建快捷命令（可选但强烈推荐）

每次都要输入一长串命令很麻烦，可以给它们起个别名。打开 shell 配置文件：

```bash
nano ~/.bashrc
```

在文件末尾加入：

```bash
# 更新 Termux 软件包
alias pkgup="pkg update && pkg upgrade"
# 启动 SillyTavern
alias st='cd ~/SillyTavern && bash start.sh'
# 更新 SillyTavern
alias stup='cd ~/SillyTavern && git pull --rebase --autostash'
```

<kbd>CTRL</kbd> + <kbd>X</kbd>，`y`，回车保存，然后让配置立即生效：

```bash
source ~/.bashrc
```

以后就可以直接用：

| 命令 | 作用 |
| --- | --- |
| `st` | 启动 SillyTavern |
| `stup` | 更新 SillyTavern |
| `pkgup` | 更新 Termux 的软件包（包括 Node.js） |

## 更新 SillyTavern

先停止正在运行的服务（<kbd>CTRL</kbd> + <kbd>C</kbd>），然后：

```bash
cd ~/SillyTavern && git pull --rebase --autostash
```

再用 `bash start.sh` 启动，启动脚本会自动安装新版本需要的依赖。

- 更新报“unresolved conflicts”之类的冲突提示时，依次执行 `git merge --abort`、`git reset --hard`、`git pull --rebase --autostash`，这会丢弃你对仓库文件的改动，但 `data/` 目录和 `config.yaml` 不受影响。
- 启动时提示 `Cannot find module`，删除依赖后重装：`rm -rf ~/SillyTavern/node_modules`，然后重新 `bash start.sh`。
- SillyTavern 新版本可能要求更新的 Node.js，执行 `pkg update && pkg upgrade nodejs-lts` 即可升级。

## 在手机上连接模型

手机端和电脑端的界面是同一套，连接 API 的方法完全一样：点击顶部 **API 连接**（插头图标），选择接口类型，填入密钥或地址，点击连接。详细步骤和各家服务的差异见 [连接 API 与选择模型](./api-connection.md)。

- 手机上填写长长的 API 密钥时，建议从密码管理器或备忘录复制粘贴，不要手打。
- 使用本地模型（Ollama、KoboldCpp 等）时，它们通常运行在电脑上，手机需要填电脑的局域网地址，例如 `http://192.168.1.10:11434`，并保证两台设备在同一 Wi-Fi 下。
- 输入法弹出时页面可能会挤在一起，横屏或收起键盘后即恢复。

## 备份与迁移

手机上的数据都在 `~/SillyTavern/data/default-user/` 目录里。

- **导出到手机存储**：先执行一次 `termux-setup-storage` 并允许存储权限，之后 `~/storage/shared` 就对应手机的内部存储。把数据目录打包复制过去：

  ```bash
  cd ~/SillyTavern && tar -czf ~/storage/shared/Download/st-backup.tgz data config.yaml
  ```

  之后可以在“下载”文件夹找到 `st-backup.tgz`，上传到网盘或复制到电脑。

- **恢复**：把备份文件放回手机的“下载”文件夹，然后：

  ```bash
  cd ~/SillyTavern && tar -xzf ~/storage/shared/Download/st-backup.tgz
  ```

- **只备份角色和聊天**：也可以直接在界面里用导出功能，一张卡一份文件，方法见 [备份、更新与常见问题](./backup-troubleshooting.md)。

## 常见问题

### 输入 `pkg` 相关命令报错 “Unable to locate package” 或下载失败

软件源没换好或网络不通。重新执行 `termux-change-repo` 换一个镜像，再 `pkg update` 试试。

### 提示 `Unsupported platform: android arm LEtime-web`

32 位设备，执行 `pkg install esbuild` 后重新启动，见上文。

### 启动时报 `EADDRINUSE`（端口被占用）

上一个 SillyTavern 还在运行。在 Termux 里按 <kbd>CTRL</kbd> + <kbd>C</kbd>，或者打开一个新会话执行 `pkill node` 后再启动。

### 浏览器打不开 `127.0.0.1:8000`

- 回到 Termux 确认服务还在运行（有没有 `listening on` 那行，是否已经被系统杀掉）。
- 确认地址是 `http://` 而不是 `https://`。
- 有些浏览器会把 `127.0.0.1:8000` 当成搜索词，输完地址后选择“访问网址”而不是“搜索”。
- 开了 VPN / 代理应用时，个别应用会拦截本地回环地址，可以先暂时关掉测试。

### 页面能打开但很卡

按上文“性能优化”一节调整；同时不要在手机上导入上千张角色卡。

### 手机重启后什么都没了？

数据不会丢，只是服务停了。重新打开 Termux 执行 `st`（或完整的启动命令）即可。

### 卸载 Termux 会怎样

Termux 的全部数据（包括 SillyTavern 和你的聊天记录）都会随之删除。卸载前务必按上文备份。

## iPhone / iPad 用户怎么办

iOS 没有 Termux 这样能运行 Node.js 的环境，所以 iPhone 和 iPad **不能直接运行** SillyTavern 服务端。但 SillyTavern 的界面只是一个网页，Safari 里打开的体验和安卓完全相同，有三种常见做法：

1. **连接家里的电脑**：在电脑上按 [电脑端搭建教程](./desktop-setup.md) 安装，然后按 [局域网与远程访问](./desktop-setup.md) 开启监听并配置白名单。iPhone 连接同一 Wi-Fi，在 Safari 里打开 `http://电脑IP:8000`，点击“分享”→“添加到主屏幕”即可当 App 用。出门在外想用，可以给电脑和手机都装上 Tailscale，通过它的虚拟局域网访问。
2. **使用公益服务**：无需任何搭建，直接在 Safari 打开 [WhiteCatのSillyTavern](https://sillytavern.whcat.top)，见 [WhiteCatのSillyTavern（公益）](./whitecat-public.md)。
3. **部署到云服务器**：租一台最低配置的 VPS，按电脑端教程里的 Linux 或 Docker 方式安装，并**务必**配置白名单或账号密码，最好再加上 HTTPS 或隧道。适合有一定运维经验的用户。

搭建完成后，下一步是 [连接 API 与选择模型](./api-connection.md)。
