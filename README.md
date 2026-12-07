# WhiteCat の SillyTavern 中文教程与免费管理器指南

一套面向中文用户的 **SillyTavern（酒馆）** 完整实战教程索引，覆盖从零安装、连接模型 API，到角色卡、预设、世界书、扩展插件以及数据备份与排错的全流程，同时提供免费的 Windows / Android 一键部署管理器使用说明。

> **在线完整图文版（国内直连，推荐阅读）**：[https://docs.whcat.top/](https://docs.whcat.top/)  
> **常见问题速查**：[FAQ.md](./FAQ.md) · **问题反馈与文档勘误**：欢迎直接提交 [Issues](https://github.com/WhiteCat-x1/WhiteCat-SillyTavern-Guide/issues)

---

## 学习路线与完整章节目录

### 0. 入门总览
- [认识 SillyTavern](https://docs.whcat.top/docs/intro/) — SillyTavern 是什么、不是什么、核心概念速览与推荐学习路线。

### 1. 第一步：拥有一个酒馆
| 方式 | 适用人群 | 教程与入口 |
| :--- | :--- | :--- |
| **公益酒馆（免部署）** | 不想折腾安装，想直接登录体验 | [WhiteCat の SillyTavern（公益）](https://docs.whcat.top/docs/whitecat-public/) |
| **Windows 一键管理器（免费）** | Windows 10/11 64 位电脑，不想敲命令行 | [WhiteCat 管理器（Windows）](https://docs.whcat.top/docs/windows-manager/) |
| **Android 一键管理器（免费）** | Android 10+ 64 位手机，内置 Termux 运行环境 | [WhiteCat 管理器（Android）](https://docs.whcat.top/docs/android-manager/) |
| **电脑端手动搭建** | Windows / macOS / Linux / Docker 自行部署 | [电脑端搭建教程](https://docs.whcat.top/docs/desktop-setup/) |
| **手机端手动搭建** | 使用官方 Termux 手动安装（含 32 位修复与保活） | [手机端搭建教程](https://docs.whcat.top/docs/mobile-setup/) |

### 2. 第二步：连接模型并开始聊天
- [连接 API 与选择模型](https://docs.whcat.top/docs/api-connection/) — 聊天补全与文本补全区别；OpenAI、Claude、Gemini、DeepSeek、OpenRouter、OpenAI 兼容中转站，以及 Ollama / KoboldCpp 本地模型接入与常见连接报错排查。
- [界面与聊天基础](https://docs.whcat.top/docs/chatting-basics/) — 聊天界面按钮、滑动重生成、分支与检查点、常用斜杠命令与用户设置建议。

### 3. 第三步：角色、预设与世界书
- [角色卡与群聊](https://docs.whcat.top/docs/characters/) — 角色卡导入与编写字段详解、Token 占用、用户角色（Persona）、作者注释、群聊设置与数据库（Data Bank）。
- [预设、提示词与参数](https://docs.whcat.top/docs/presets-and-prompts/) — 提示词组装顺序、采样参数、上下文模板、推理模型（思维链）专门设置与常用宏。
- [世界书（World Info / Lorebook）](https://docs.whcat.top/docs/world-info/) — 关键词与正则触发、插入位置与深度、中文用户关键配置、角色书 / 聊天书绑定与向量匹配。

### 4. 进阶与维护
- [扩展](https://docs.whcat.top/docs/extensions/) — 内置与第三方扩展用法：正则、翻译、摘要、向量存储、生图、TTS、快速回复、Token 计数等。
- [备份、更新与常见问题](https://docs.whcat.top/docs/backup-troubleshooting/) — 数据目录结构、完整备份与迁移、各平台安全更新与切换分支、按症状分类的排错清单。

---

## 免费管理器简介

WhiteCat 提供的两款一键管理器均为**免费独立工具**（非 SillyTavern 或 Termux 官方客户端），下载和使用均不收费：

- **WhiteCat 管理器（Windows · V1.0.0）**：支持 Windows 10/11 64 位，自动安装 Node.js 与 Git，一键部署、启停、查看日志、在线检查更新与重置酒馆。详见 [Windows 管理器文档与视频教程](https://docs.whcat.top/docs/windows-manager/)。
- **WhiteCat 管理器（Android · V2.0.0）**：建议 Android 10+ 64 位设备（不支持 32 位、苹果及华为设备），内置 Termux 运行环境，一键完成初始化、装依赖、部署与无损更新，支持多酒馆切换、局域网共享、数据打包备份恢复与国内镜像加速。详见 [安卓管理器文档与下载](https://docs.whcat.top/docs/android-manager/)。

> **注意**：管理器本身免费，不代表第三方模型 API 免费；搭好酒馆后请按 [连接 API 教程](https://docs.whcat.top/docs/api-connection/) 配置自己的模型服务。安卓管理器与官方 Termux 包名相同不可共存，已有 Termux 数据请先备份。

---

## 反馈与勘误

如果发现教程里的步骤已过期、截图/链接失效，或者使用免费管理器时遇到问题，欢迎在本仓库提交 [Issue](https://github.com/WhiteCat-x1/WhiteCat-SillyTavern-Guide/issues)，我们会同步更新到 [docs.whcat.top](https://docs.whcat.top/)。
