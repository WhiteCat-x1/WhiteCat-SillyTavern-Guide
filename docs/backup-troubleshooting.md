# 备份、更新与常见问题

> 在线图文版（国内直连）：[https://docs.whcat.top/docs/backup-troubleshooting/](https://docs.whcat.top/docs/backup-troubleshooting/) · [返回总目录](../README.md)

SillyTavern 把你的一切——角色卡、聊天记录、预设、世界书、密钥——都以普通文件的形式存在本地。这既是优点（完全归你所有，随时能复制走），也是责任（没有云端替你保存，磁盘一坏就全没了）。本页讲清楚数据在哪里、怎么备份和恢复、怎么在不弄丢数据的前提下更新，最后按症状整理了一份排错清单。

> [!TIP]
> **只记住三件事**
>
> 1. **备份 = 复制整个 `data/` 文件夹加上 `config.yaml`**，其他文件都能重新下载。
> 2. **更新 = 在 SillyTavern 目录里 `git pull`**，更新不会动 `data/` 里的东西。
> 3. **出了问题先看运行 SillyTavern 的那个命令行窗口**，报错原因基本都写在那里。

## 数据都存在哪里

默认（“独立模式”）下，所有东西都在 SillyTavern 安装目录里：

```text
SillyTavern/
├─ config.yaml              服务端配置（端口、监听、白名单、自动备份等）
├─ data/
│  ├─ default-user/         你的全部数据（多用户模式下每个用户一个文件夹）
│  ├─ _cache/               服务端下载的模型和分词器缓存，可删
│  ├─ _webpack/             前端编译缓存，更新后界面异常时可删
│  ├─ _storage/             用户账户信息，不要手改
│  ├─ _uploads/             上传临时文件，每次启动自动清空
│  ├─ access.log            访问日志
│  └─ cookie-secret.txt     Cookie 签名密钥
├─ public/scripts/extensions/third-party/   “为所有用户安装”的扩展
└─ node_modules/            依赖，可随时删除重装
```

`data/default-user/` 里的重要子项：

| 位置 | 内容 |
| --- | --- |
| `characters/` | 角色卡（`.png`），以及同名文件夹里的表情立绘 |
| `chats/角色名/` | 每个角色的聊天记录，一段聊天一个 `.jsonl` 文件 |
| `group chats/`、`groups/` | 群聊记录和群组定义 |
| `worlds/` | 世界书 `.json` |
| `OpenAI Settings/`、`TextGen Settings/`、`KoboldAI Settings/`、`NovelAI Settings/` | 各类预设 |
| `context/`、`instruct/`、`sysprompt/`、`reasoning/` | 上下文模板、指令模板、系统提示词、推理模板 |
| `QuickReplies/` | 快速回复集 |
| `themes/`、`movingUI/` | UI 主题、面板布局 |
| `backgrounds/`、`User Avatars/`、`user/images/` | 背景图、用户角色头像、聊天里的图片 |
| `user/files/`、`vectors/` | 数据库文档和附件、向量索引 |
| `extensions/` | 只为你安装的扩展和它们的设置 |
| `backups/` | 自动备份（见下文） |
| `settings.json` | 界面设置、用户角色、正则脚本、扩展设置等**几乎所有开关** |
| `secrets.json` | **API 密钥**。泄露等于泄露账号，永远不要发给别人 |

> [!NOTE]
> **全局模式**
>
> 用 `npx sillytavern` 安装或者启动时加了 `--global` 参数的话，`config.yaml` 和 `data/` 不在安装目录，而在系统目录：Windows `%APPDATA%\SillyTavern\`，macOS `~/Library/Application Support/SillyTavern/`，Linux `~/.local/share/SillyTavern/`。备份时到这里找。

## 备份

### 最省事：整个目录

关闭 SillyTavern（避免文件写到一半），把 `data/` 文件夹和 `config.yaml` 复制到 U 盘、网盘或另一块硬盘。想省空间可以先删掉 `data/_cache/` 和 `data/_webpack/`。恢复时把它们放回**同一位置**覆盖即可。这份备份包含一切，换电脑、重装系统、迁移到手机都靠它。

Windows 可以用系统自带的“文件历史记录”或任何同步软件对 `data/` 目录做持续备份；手机 Termux 用户的打包命令见 [手机端搭建 → 备份与迁移](./mobile-setup.md)。

**多久备份一次**：每次准备更新之前一定备份一次；平时按你能接受损失的时间决定，一周一次是不错的习惯。

### 界面内的“下载备份”和“设置快照”

打开 **用户设置**（人物齿轮图标）→ **账户**（Account）：

- **下载备份**（Download Backup）：把你整个用户数据文件夹打成一个压缩包下载。适合没有文件系统访问权限的情况（例如别人搭的服务器、公益站，前提是服务方开着 `backups.allowFullDataBackup`）。
- **设置快照**（Settings Snapshots）：查看 `settings.json` 的历史备份，可以手动创建一个快照，也可以一键恢复到某个快照。改主题、改扩展设置之前先拍一张快照，改坏了就能回去。
- **重置设置**：把 `settings.json` 恢复出厂，角色和聊天不受影响。

### 逐项导出

想只备份某几样东西、或者把东西分享给别人、或者从公益站搬到自己的 SillyTavern，用各面板的导出按钮。导出的文件和 `data/` 里的原始文件是通用格式，在任何 SillyTavern 里都能导入。

| 项目 | 怎么导出 | 怎么导入 |
| --- | --- | --- |
| 角色卡 | 角色编辑页 📤 **导出** → PNG（含头像和全部设定，**含内嵌的主世界书**）或 JSON | 角色面板 📥 **导入角色**，可多选 |
| 聊天记录 | ☰ 选项 → **管理聊天文件** → 该聊天右侧的导出按钮，选 `.jsonl` | 同一对话框的 **导入**；文件要导到**同名角色**下 |
| 群聊 | 群聊里 ☰ 选项 → 管理聊天文件 → 导出 | 先建好同样成员的群组再导入 |
| 预设 | AI 响应配置 → 预设旁的 📤 **导出** | 同处的 📥 **导入** |
| 上下文 / 指令模板、系统提示词 | 高级格式化各下拉框旁的导出按钮 | 同处导入 |
| 世界书 | 世界书面板 → 编辑器里选中书 → **导出** | 世界书面板 **导入**；也可直接把 JSON 放进 `worlds/` 后刷新 |
| 用户角色 | 用户角色面板 → **备份**（不含头像图片） | 同处 **恢复** |
| 正则脚本 | 扩展 → 正则 → 每条脚本的导出按钮 | 同处 **导入** |
| 快速回复集 | 扩展 → 快速回复 → 集合旁的导出 | 同处导入 |
| 连接配置文件 | API 连接 → 配置文件旁的导出 | 同处导入 |
| 主题 | 用户设置 → UI 主题 → 主题管理 → 导出 | 同处导入 |

`.jsonl` 聊天文件也可以直接复制到 `data/default-user/chats/角色名/` 目录里，重启或刷新后就能在“管理聊天文件”里看到。

### 自动备份是怎么工作的

SillyTavern 自带两套自动备份，都保存在 `data/default-user/backups/`：

- **聊天备份**：每次聊天保存时（有 10 秒的节流间隔）都会把整个聊天文件复制一份，文件名带角色名和时间戳。保存前会先做完整性检查，损坏的聊天不会覆盖好的备份。`config.yaml` 里的 `backups.chat.maxTotalBackups` 决定最多保留多少份，默认 -1 不限制；磁盘紧张可以改成 100 之类的数字。
- **设置备份**：`settings.json` 每次变动都会存一份，`backups.common.numberOfBackups` 决定保留数量（默认 50）。“设置快照”看到的就是这些文件。

**恢复一段被误删或搞坏的聊天**：关闭 SillyTavern，到 `backups/` 里按时间找到对应的备份（文件名类似 `chat_胡桃_20260903-213015.jsonl`），复制到 `chats/胡桃/` 下并改个正常的名字（例如 `恢复.jsonl`），重新启动后在“管理聊天文件”里就能看到。

**清理**：用户设置最下面的 **清理**（Clean-Up）可以扫描并删除没被引用的图片、附件、已删除角色的聊天记录和旧备份。删除不可恢复，操作前先做一次整体备份。

## 更新 SillyTavern

更新只会替换程序文件，**不会碰 `data/` 和 `config.yaml`**（新版本新增的配置项会自动补进 `config.yaml`，你的旧设置保留）。尽管如此，更新前备份一次是好习惯。

### 电脑端（Git 安装）

- **Windows**：双击安装目录里的 `UpdateAndStart.bat`。它先 `git pull` 再启动，依赖也会自动安装。或者在 SillyTavern 目录打开命令提示符执行 `git pull`，再运行 `Start.bat`。装了 GitHub Desktop 的话也可以在里面点 Repository → Pull。
- **macOS / Linux**：

  ```bash
  cd SillyTavern && git pull && ./start.sh
  ```

- **SillyTavern Launcher**：在启动器里选择更新即可，本质上也是 `git pull`。

### 手机端（Termux）

先按 <kbd>CTRL</kbd> + <kbd>C</kbd> 停止服务，然后：

```bash
cd ~/SillyTavern && git pull --rebase --autostash && bash start.sh
```

### Docker

```bash
cd SillyTavern/docker
docker compose down
docker rmi ghcr.io/sillytavern/sillytavern:latest
docker compose up -d
```

用 staging 分支的把 `latest` 换成 `staging`。数据在映射出来的卷里，只要 `docker-compose.yml` 里的卷映射没改就不会丢。Docker 镜像自带最新的 Node.js，不需要单独更新。

### ZIP 安装怎么更新

如果当初是下载 ZIP 解压安装的，没有 `.git` 目录，`git pull` 用不了。**建议趁这次换成 Git 安装**：按 [电脑端搭建](./desktop-setup.md) 用 Git 在**另一个文件夹**装一份新的，启动一次让它生成 `data/default-user/`，然后关闭，把旧安装的 `data/` 和 `config.yaml` 复制过去覆盖（“为所有用户安装”过扩展的话再复制 `public/scripts/extensions/third-party/`），启动新版本确认一切都在，最后删掉旧文件夹。以后就能一条命令更新了。

**绝对不要**把旧安装的整个 `public/` 文件夹复制到新安装里，会把新版本的程序文件覆盖回旧版本。

### 更新后必做

1. 浏览器 <kbd>Ctrl</kbd> + <kbd>F5</kbd> 强制刷新一次，避免旧的前端缓存。
2. 用户设置右上角看版本号是否变了。
3. 扩展面板 → **管理扩展** 里更新第三方扩展（或让 `extensions.autoUpdate` 保持开启自动更新）。
4. 看一眼启动窗口有没有黄色 / 红色的警告。

### 更新失败：常见报错与处理

**“There are unresolved conflicts in the working directory”** 或 **“Your local changes would be overwritten by merge”**：你改过仓库自带的文件（常见的是默认预设、`package-lock.json`，或者把角色卡直接扔进了 `public/` 目录）。在 SillyTavern 目录执行：

```bash
git merge --abort
git reset --hard
git pull --rebase --autostash
```

这会丢弃你对**程序文件**的所有修改（`data/` 和 `config.yaml` 不受影响，但为保险先备份）。以后自定义预设、模板都在界面里“另存为”新文件，不要直接改默认文件。

**启动时 “Error: Cannot find module 'xxx'”**：新版本加了新依赖。`Start.bat` / `start.sh` 会自动 `npm install`；仍然报错就彻底重装依赖：

Windows（命令提示符）：

```bash
rmdir /s /q node_modules && npm cache clean --force && npm install
```

macOS / Linux / Termux：

```bash
rm -rf node_modules && npm cache clean --force && npm install
```

**提示 Node.js 版本过低**：见下文更新 Node.js。

**界面能打开但功能异常、样式错乱、白屏**：删除 `data/_webpack/` 让前端重新编译，再强制刷新浏览器。

**Docker 更新后数据不见了**：卷映射和数据目录不一致，通常是从老版本（1.12.0 之前）升级时没有按迁移指南改 `docker-compose.yml`。检查映射是否指向包含 `default-user` 的那个目录。

### 切换分支：release 与 staging

- **release**：稳定版，通常每月更新一次。**绝大多数人用这个。**
- **staging**：开发版，一天更新好几次，随时可能坏。想尝鲜最新功能或帮忙测试时才用。

查看和切换（在 SillyTavern 目录）：

```bash
git branch --show-current
```

```bash
git checkout staging && git pull
```

换回 release 就 `git checkout release && git pull`。两个分支共用同一个 `data/`，从 staging 换回 release 时，如果 staging 期间用了新格式的数据，旧版本可能读不出来——所以切到 staging 之前先备份。

## 更新 Node.js

SillyTavern 新版本会要求较新的 Node.js LTS。先看当前版本：

```bash
node -v
```

| 平台 | 方法 |
| --- | --- |
| Windows | 到 [nodejs.org](https://nodejs.org/) 下载 LTS 安装包覆盖安装；或 PowerShell 执行 `winget install --id=OpenJS.NodeJS.LTS -e`；用 Launcher 的在 Toolbox → App Installer → Core Utilities 里装 |
| macOS | 官网下载 `.pkg` 覆盖安装，或 `brew update && brew upgrade node` |
| Linux | 发行版仓库的版本往往太旧，建议用 nvm 或 NodeSource 仓库 |
| nvm（各平台） | `nvm install --lts` 然后 `nvm use --lts`（Windows 版 nvm 是 `nvm install lts` / `nvm use lts`） |
| Termux | `pkg update && pkg upgrade nodejs-lts` |
| Docker | 不需要，镜像自带 |

更新 Node.js 之后重新打开命令行窗口，再删除 `node_modules` 重装一次依赖最稳妥。

## 迁移到新设备

1. 在新设备上按教程装好 SillyTavern，启动一次再关闭。
2. 把旧设备的 `data/` 整个复制过去，覆盖新设备的 `data/`。
3. `config.yaml` 建议**不要**直接覆盖——两台设备的端口、监听、白名单可能不同——而是打开旧的，把你改过的项手动抄到新的里面。
4. 启动，检查角色、聊天、预设都在；API 密钥在 `secrets.json` 里也会一起过去，如果不想带走密钥就删掉这个文件重新填。

电脑 ↔ 手机之间迁移也是一样的，`data/` 的结构在所有平台上完全相同。手机上的路径是 `~/SillyTavern/data/`，打包和解包命令见 [手机端搭建](./mobile-setup.md)。

从**公益站**搬到自己的 SillyTavern：用上面的逐项导出把角色、聊天、预设、世界书导出来，再在自己的 SillyTavern 里导入。密钥和扩展设置需要重新配置。

## 多用户模式下的备份

开启 `enableUserAccounts` 后，每个用户的数据在 `data/用户名/`，备份 `data/` 整个目录就包含所有人。用户账户本身（用户名、密码、头像）存在 `data/_storage/`，也在备份范围内。

几点提醒：

- 用户密码只是防误入的“隐私开关”，**不是安全措施**——所有人的聊天和密钥都是明文存在服务器上的，谁能碰到文件谁就能看。不要把 SillyTavern 开放给不信任的人。
- 管理员可以在 **用户设置 → 管理面板** 里创建、禁用、重置用户；`default-user` 不能删除但可以禁用。
- 忘记密码：登录页点“找回密码”到服务端窗口看 4 位恢复码，或者关闭服务后执行 `node recover.js 用户名 新密码`。
- 每个用户目录下的 `content.log` 记录了哪些默认内容已经复制过；删掉它可以让下次启动重新补齐默认角色、预设。

## 安全须知

- **`secrets.json` 和 `settings.json` 里有密钥和你的所有配置**，分享截图、导出预设、发角色卡时都不会带上它们，但请不要把整个 `data/` 打包发给别人。
- **不要把 SillyTavern 直接暴露在公网**。它没有为公网访问做过安全加固。想在外面用，走 [远程访问](./desktop-setup.md) 里的 Tailscale / Cloudflare Tunnel 方案，并且开启白名单或基础认证。
- 定期更新 SillyTavern 和 Node.js，安全修复都在新版本里。
- 只从官方仓库和可信来源安装扩展；角色卡里的外链和脚本导入前看一眼。
- 定期看看 `data/access.log`，有陌生 IP 就该检查网络设置了。

## 排错清单

按“先看服务端窗口，再看浏览器控制台（<kbd>F12</kbd> → Console）”的顺序找报错，然后对照下面的症状。安装和连接阶段的问题分别见 [电脑端搭建 → 常见问题](./desktop-setup.md)、[手机端搭建 → 常见问题](./mobile-setup.md) 和 [连接 API → 常见问题](./api-connection.md)。

### 启动与界面

| 症状 | 原因与处理 |
| --- | --- |
| 双击 `Start.bat` 窗口一闪而过 | Node.js 没装或不在 PATH；在命令提示符里运行 `Start.bat` 看报错 |
| 端口被占用 `EADDRINUSE` | 另一个 SillyTavern 还在运行；关掉它或改 `config.yaml` 的 `port` |
| 浏览器白屏、一直转圈 | <kbd>Ctrl</kbd> + <kbd>F5</kbd>；禁用广告拦截、翻译、密码管理器等浏览器扩展；删 `data/_webpack/` |
| 界面很卡、打字延迟 | 用户设置开启 **无模糊效果（Fast UI）** 和 **减少动效**；流式 FPS 调到 10～15；**加载的消息数** 设为 100 左右；禁用有问题的浏览器扩展（iCloud 密码、DeepL、语法检查类扩展是已知元凶）；确认浏览器开了硬件加速 |
| 角色很多后变慢 | 保持 `performance.lazyLoadCharacters: true`；内存充足可调大 `performance.memoryCacheCapacity` |
| 更新后样式错乱 | 强制刷新；删 `data/_webpack/`；确认 `git pull` 真的成功了 |
| 手机能打开但 Forbidden | IP 不在白名单，见 [远程访问](./desktop-setup.md) |
| 页面打开是登录页但没有用户 | 开了 `enableDiscreetLogin`，手动输入用户名（默认 `default-user`） |

### 聊天与生成

| 症状 | 原因与处理 |
| --- | --- |
| 点发送没反应、一直转圈 | API 没连上：看 API 连接面板的状态灯；看服务端窗口的报错；本地模型确认后端已启动 |
| 回复为空或只有一个标点 | 模型拒答、被内容过滤，或推理模型把回复长度用光了；调大回复长度，换模型或预设 |
| 回复半截就停 | 回复长度太小；文本补全检查停止字符串；网络中断时关闭流式再试 |
| 回复里出现 `{{char}}` 原文 | 宏拼写错误（中文括号、少括号）；见 [宏](./presets-and-prompts.md) |
| 模型忘了前面的事 | 上下文长度不够，聊天区的虚线以上模型看不到；调大上下文、精简角色卡、用 [摘要](./extensions.md) 或 [聊天向量化](./extensions.md) |
| 模型替我说话、推着剧情跑 | 作者注释里加“`{{char}}` 只描写自己的言行，绝不替 `{{user}}` 说话或行动”；检查示例对话和开场白有没有替用户行动的写法；见 [作者注释](./characters.md) |
| 回复太短 | 调大回复长度；开场白写长一点作示范；描述里加“健谈”；最后才用自动继续 |
| 回复太长 | 反过来：减小回复长度、开场白写短、描述里加“寡言”、关掉自动继续 |
| 本地模型自言自语、格式混乱 | 指令模板选错，见 [指令模式](./presets-and-prompts.md) |
| 世界书不触发 | 中文关键词请关闭 **全词匹配**；其余见 [世界书 → 常见问题](./world-info.md) |
| 某条消息半透明 | 被“排除”了，再点一次 👁 图标 |
| 聊天记录“消失” | 误新建了聊天，去 ☰ 选项 → 管理聊天文件找回 |

### 数据与文件

| 症状 | 原因与处理 |
| --- | --- |
| 导入 PNG 角色卡提示无效 | 图片被聊天软件压缩洗掉了数据，要原文件；或者是改了扩展名的 WEBP |
| 聊天打开报错 / 内容损坏 | 从 `backups/` 里找最近一份 `chat_角色名_时间.jsonl` 复制回 `chats/角色名/` |
| 看不到已保存的 API 密钥 | 默认隐藏；`config.yaml` 设 `allowKeysExposure: true` 后重启，在 API 连接面板右下角点“查看隐藏的 API 密钥” |
| 密钥、设置突然全没了 | 多半是启动到了另一份安装或另一个用户；确认安装目录和用户名 |
| 想恢复默认预设 / 模板 | 见 [恢复默认模板](./presets-and-prompts.md)：确认 `skipContentCheck: false`，删除对应文件和 `content.log` 后重启 |
| 磁盘被占满 | `backups/` 无限增长：设置 `backups.chat.maxTotalBackups`；用 **清理** 删除无引用文件；删 `data/_cache/` |

### 去哪里求助

- 官方文档（英文）：[docs.sillytavern.app](https://docs.sillytavern.app/)
- GitHub 仓库与 Issues：[github.com/SillyTavern/SillyTavern](https://github.com/SillyTavern/SillyTavern)
- 官方 Discord 和 Reddit 社区 r/SillyTavernAI
- 使用 WhiteCat 公益服务的用户，先看 [公益酒馆](./whitecat-public.md) 页面和服务公告

提问时带上：SillyTavern 版本号（用户设置右上角）、操作系统、使用的 API 和模型、服务端窗口和浏览器控制台里的报错原文。**截图前遮住密钥和个人信息。**

到这里，教程的全部内容就结束了。回到 [教程总览](./intro.md) 可以查看完整的学习路线。
