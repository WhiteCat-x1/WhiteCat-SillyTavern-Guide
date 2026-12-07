# 认识 SillyTavern

> 在线图文版（国内直连）：[https://docs.whcat.top/docs/intro/](https://docs.whcat.top/docs/intro/) · [返回总目录](../README.md)

SillyTavern（社区常简称“酒馆”或 ST）是一个运行在浏览器里的**大语言模型聊天前端**。它把角色卡、预设、上下文管理、世界书、聊天记录和各种扩展整合在一个界面里，让你可以用同一套工具连接不同的模型服务，进行角色扮演、创作、陪聊或者日常问答。

它本身**不是模型，也不提供模型**。安装好 SillyTavern 之后，你仍然需要连接一个可用的模型后端——可以是 OpenAI、Claude、Gemini、DeepSeek 这类云端 API，也可以是运行在你自己电脑上的本地模型。整个体系可以概括为下面这张图：

```text
你（浏览器）  ⇄  SillyTavern 服务端（本地或远程运行的 Node.js 程序）  ⇄  模型 API（云端或本地）
```

> [!TIP]
> **一句话理解**
>
> SillyTavern 负责“怎么组织提示词、怎么保存记录、怎么呈现对话”；模型 API 负责“真正生成文字”。两者缺一不可，教程也会围绕这两部分展开。

## 你可以用它做什么

- **角色扮演与故事创作**：导入或自制角色卡，让 AI 扮演固定人设，保持长期一致的性格与说话方式。
- **多模型自由切换**：同一个界面里保存多个 API 连接，随时在不同厂商、不同模型之间切换，聊天记录不会丢。
- **精细控制提示词**：通过预设、系统提示词、作者注释、世界书等手段，决定模型“看见什么、以什么身份回答”。
- **管理长对话**：自动裁剪超出上下文的旧消息，配合“总结”和“向量化”扩展让长期记忆更稳定。
- **本地保存一切**：角色卡、聊天记录、设置全部保存在你自己的数据目录里，随时备份、迁移。
- **扩展能力**：翻译、语音朗读、图片生成、表情立绘、正则替换、快速回复等，都可以按需启用。

## 核心概念速览

第一次接触 SillyTavern 时，下面这些词会反复出现。先大致知道它们指什么，后面的教程会逐一展开。

| 概念 | 含义 | 详细教程 |
| --- | --- | --- |
| API / 后端 | 真正生成文字的模型服务。分为“聊天补全（Chat Completion）”和“文本补全（Text Completion）”两大类接口。 | [连接 API 与选择模型](./api-connection.md) |
| 角色卡（Character Card） | 描述一个角色的名字、设定、开场白、示例对话等信息的文件，通常是 PNG 图片或 JSON。 | [角色卡与群聊](./characters.md) |
| 用户角色（Persona） | 你在对话中扮演的身份，包括名字、头像和自我描述。 | [角色卡与群聊](./characters.md) |
| 预设（Preset） | 一整套“提示词结构 + 采样参数”的保存方案，决定模型以什么方式生成回复。 | [预设、提示词与参数](./presets-and-prompts.md) |
| 上下文（Context） | 每次生成时实际发送给模型的全部文字，包括系统提示、角色设定、世界书、聊天记录等。它有长度上限，用 Token 计量。 | [预设、提示词与参数](./presets-and-prompts.md) |
| Token | 模型处理文字的最小单位。英文大约 4 个字母一个 Token，中文大约 1～2 个汉字一个 Token。 | [预设、提示词与参数](./presets-and-prompts.md) |
| 世界书（World Info / Lorebook） | 按关键词触发插入的背景设定库，用来给模型补充世界观、人物关系等信息，而不必一直占用上下文。 | [世界书](./world-info.md) |
| 作者注释（Author's Note） | 插入到对话固定位置的一段短提示，用于随时纠正模型的行为或推动剧情。 | [角色卡与群聊](./characters.md) |
| 采样参数（Samplers） | 温度、Top P、重复惩罚等影响生成随机性与多样性的数值。 | [预设、提示词与参数](./presets-and-prompts.md) |
| 扩展（Extensions） | 内置或第三方安装的附加功能，例如翻译、总结、正则、语音等。 | [扩展功能](./extensions.md) |

## 界面总览

SillyTavern 的顶部有一排图标按钮，几乎所有功能入口都在这里。从左到右依次是：

1. **AI 响应配置**（滑块图标）：预设、采样参数、上下文长度和提示词管理器。
2. **API 连接**（插头图标）：选择接口类型、填写密钥、连接模型。
3. **高级格式化**（字母“A”图标）：系统提示词、上下文模板、指令模式、推理设置、分词器。
4. **世界书**（书本图标）：管理全局和角色绑定的设定库。
5. **用户设置**（人物齿轮图标）：界面语言、主题、聊天行为、快捷键等。
6. **背景**：更换聊天背景图。
7. **扩展**（方块堆叠图标）：启用、安装和配置扩展。
8. **用户角色**（笑脸图标）：管理你自己的身份。
9. **角色**（名片图标）：角色卡列表、导入、创建群聊。

聊天区底部左侧的“汉堡菜单”是**选项**面板（新建聊天、作者注释、管理聊天文件、重新生成等），右侧是输入框和发送按钮。[界面与聊天基础](./chatting-basics.md) 会逐一介绍这些按钮。

## 两种使用方式

### 使用公益服务：最快上手

如果你只想先体验，不想安装任何环境，可以直接使用 WhiteCat 提供的公益服务 [WhiteCatのSillyTavern](https://sillytavern.whcat.top)。用浏览器打开即可，手机、平板、电脑都能用，而且已经预置了可用的 API 配置。

- 优点：零安装、零配置，几分钟内就能开始聊天。
- 需要注意：数据保存在服务方，模型列表和额度以页面公告为准；重要的角色卡和聊天记录要自己定期导出。

具体流程见 [WhiteCatのSillyTavern（公益）](./whitecat-public.md)。

### 自己搭建：完全掌控

在自己的电脑或手机上运行 SillyTavern，所有数据都在本地，可以自由安装扩展、连接任何 API、控制更新节奏。搭建过程并不难，按教程操作大约 10～20 分钟。

- **Windows 一键搭建**：[WhiteCat 管理器（Windows）](./windows-manager.md)，通过界面安装依赖、部署和启动酒馆。
- **Android 一键搭建**：[WhiteCat 管理器（Android）](./android-manager.md)，APK 内置运行环境，不必另外安装 Termux。先阅读下载页的设备范围和安装冲突说明。
- 喜欢自己操作命令，或使用 macOS / Linux / Docker：[电脑端手动搭建教程](./desktop-setup.md)。
- 使用独立 Termux 手动搭建，以及 iPhone / iPad 的浏览器访问方案：[手机端手动搭建教程](./mobile-setup.md)。

> [!NOTE]
> **两条路线可以并行**
>
> 很多人会先用公益服务熟悉界面，再在自己的设备上搭建一份，把角色卡和聊天记录导出、导入即可迁移。SillyTavern 的所有数据文件格式是通用的。

## 学习路线

这套教程按“先能用，再用好”的顺序编排。建议新手从上到下阅读；已经有经验的读者可以直接跳到需要的页面。

1. **拥有一个酒馆**：[公益服务](./whitecat-public.md)，或使用 [Windows 管理器](./windows-manager.md) / [Android 管理器](./android-manager.md) 在本机一键搭建；也可以选择 [电脑端](./desktop-setup.md) / [手机端](./mobile-setup.md) 手动搭建。
2. **连接模型并开始聊天**：[连接 API 与选择模型](./api-connection.md) → [界面与聊天基础](./chatting-basics.md)。
3. **让对话更好**：[角色卡与群聊](./characters.md) → [预设、提示词与参数](./presets-and-prompts.md) → [世界书](./world-info.md)。
4. **进阶与维护**：[扩展功能](./extensions.md) → [备份、更新与常见问题](./backup-troubleshooting.md)。

## 安全须知

- **API 密钥等同于钱包**。不要把密钥粘贴到来源不明的网页、角色卡、聊天记录或截图里；SillyTavern 会把密钥保存在本地的 `secrets.json` 中，界面里默认隐藏。
- **角色卡来源要可信**。角色卡可能内嵌脚本、正则或外部链接，导入前先检查内容。
- **不要把自己的 SillyTavern 直接暴露到公网**。需要远程访问时使用 Tailscale、Cloudflare Tunnel 之类的方案，详见 [电脑端搭建教程](./desktop-setup.md)。
- **定期备份**。数据目录 `data/` 里包含你所有的角色、聊天和设置，备份方法见 [备份、更新与常见问题](./backup-troubleshooting.md)。

## 官方资源

- 官方文档（英文）：[docs.sillytavern.app](https://docs.sillytavern.app/)
- 源码仓库：[github.com/SillyTavern/SillyTavern](https://github.com/SillyTavern/SillyTavern)
- 官方 Discord 社区：[discord.gg/sillytavern](https://discord.gg/sillytavern)

教程中的操作步骤以 SillyTavern 官方 `release` 分支的最新版本为准；界面文字以中文界面显示为主，必要时会附上英文原名以便对照。不同版本的按钮位置和名称可能略有差异，但整体思路是一致的。
