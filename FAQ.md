# 常见问题与排错速查（FAQ）

本页汇总 SillyTavern（酒馆）与 WhiteCat 免费管理器日常使用中最常见的问题；更完整的按症状排错清单与图文步骤请查看在线版：[备份、更新与常见问题](https://docs.whcat.top/docs/backup-troubleshooting/)。

---

## 1. 基础概念与费用

### SillyTavern 和 WhiteCat 管理器收费吗？
- **SillyTavern** 是开源免费的前端界面，只负责把角色卡、世界书、预设、聊天记录组装成请求发给大模型，本身不包含模型。
- **WhiteCat Windows / Android 管理器** 同样是免费独立工具，下载和使用均不收费，但**不代表第三方模型 API 免费**；部署好酒馆后需要接入你自己的模型服务（云端 API 或本地模型）。
- API 接入详解：[连接 API 与选择模型](https://docs.whcat.top/docs/api-connection/)。

### 不想自己折腾本地部署怎么办？
可以直接使用免安装的公益服务入门体验，详见 [WhiteCat の SillyTavern（公益）](https://docs.whcat.top/docs/whitecat-public/)。

---

## 2. 安装与设备兼容

### 安卓管理器和官方 Termux 装不上 / 冲突怎么办？
WhiteCat 安卓管理器与官方 Termux 共用同一包名，**两者不可同时安装**。如果手机里已经有官方 Termux 且里面存有旧数据，请先完整备份原数据再决定是否切换，切勿直接卸载。

### 安卓设备有什么要求？
建议 **Android 10 及以上的 64 位设备**（支持 ARM64 手机与 x86_64 模拟器）。不支持 32 位系统、苹果 iOS 设备，华为设备暂不在支持范围。若需手动用 Termux 搭建或处理 32 位设备，见 [手机端搭建教程](https://docs.whcat.top/docs/mobile-setup/)。

### 手机端切后台后酒馆断线怎么办？
安卓系统默认会对后台进程省电杀进程，聊天时请给管理器开启“允许后台运行 / 无限制电池优化”。

---

## 3. 连接 API 与聊天常见报错

### 填了中转站 / OpenAI 兼容接口连不上或拉不到模型？
- 确认端点地址格式正确（通常为 `https://你的域名/v1`，不要多余空格或重复拼接 `/chat/completions`）。
- 检查 API Key 余额、模型名称是否在该渠道可用，以及当前网络环境是否能正常访问目标地址。
- 详细排查步骤见 [连接 API 与选择模型](https://docs.whcat.top/docs/api-connection/)。

### 角色卡导入后感觉“不像”或世界书不触发？
- 先检查 **提示词管理器** 里的组装顺序与系统提示词，以及是否开启了合适的采样参数，见 [预设、提示词与参数](https://docs.whcat.top/docs/presets-and-prompts/)。
- 中文环境下使用世界书，注意检查扫描深度、关键词匹配策略及「仅匹配全词」开关，见 [世界书指南](https://docs.whcat.top/docs/world-info/)。

---

## 4. 数据备份与更新

### 重置、更新或换手机前一定要备份什么？
- 核心数据（角色卡、聊天记录、世界书、预设、设置）全部保存在 SillyTavern 的 `data/` 目录下。
- 安卓管理器 V2.0.0 支持在应用内一键打包备份与导入恢复；电脑端或手动安装建议定期备份整个 `data/` 目录，详见 [备份、更新与常见问题](https://docs.whcat.top/docs/backup-troubleshooting/)。

---

没找到你的问题？欢迎直接在本仓库提交 [Issue](https://github.com/WhiteCat-x1/WhiteCat-SillyTavern-Guide/issues)，或者前往 [https://docs.whcat.top/](https://docs.whcat.top/) 查阅完整文档。
