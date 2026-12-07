# 连接 API 与选择模型

> 在线图文版（国内直连）：[https://docs.whcat.top/docs/api-connection/](https://docs.whcat.top/docs/api-connection/) · [返回总目录](../README.md)

SillyTavern 自己不会生成文字，它只是把提示词组织好发给某个模型服务，再把回复显示出来。所以搭建完成后的第一件事就是**连接一个 API**。本页先解释两种接口类型的区别，再按“云端服务 → 中转/自定义端点 → 本地模型”的顺序给出具体步骤。

打开 SillyTavern，点击顶部第二个图标 **API 连接**（插头图标），所有操作都在这个面板里完成。

> [!TIP]
> **只想最快开始聊天？**
>
> - 使用 [WhiteCatのSillyTavern（公益）](./whitecat-public.md) 时已经预置了 API，只需选择模型并点击连接。
> - 自己搭建的用户，最省事的路线是 **OpenRouter** 或 **Google AI Studio**：一个账号就能用到多家模型，前者有免费模型，后者有免费额度。下文都有步骤。

## 两种接口类型：聊天补全与文本补全

面板最上方的 **API** 下拉框决定了 SillyTavern 用什么“格式”把提示词发给模型。最常用的是这两种：

| | 聊天补全（Chat Completion） | 文本补全（Text Completion） |
| --- | --- | --- |
| 提示词的形态 | 一组带角色标签的消息：系统（system）、用户（user）、助手（assistant） | 一整段连续的文本，模型负责“接着写” |
| 典型服务 | OpenAI、Claude、Gemini、DeepSeek、OpenRouter、各种 OpenAI 兼容中转 | KoboldCpp、llama.cpp、Ollama、Oobabooga、TabbyAPI 等本地后端，以及少数云端服务 |
| 提示词怎么管理 | **AI 响应配置** 里的“提示词管理器” | **高级格式化** 里的上下文模板、指令模板、系统提示词 |
| 可调参数 | 温度、Top P、频率/存在惩罚等少数几个，由服务商决定 | 几乎所有采样器（Min P、DRY、XTC、Mirostat……） |
| 适合谁 | 绝大多数使用云端模型的用户 | 运行本地模型或追求精细控制的用户 |

一个常见的误解是“聊天补全 = 云端、文本补全 = 本地”。实际上这只是**发送格式**的区别：很多本地后端同时提供两种接口，OpenRouter 这类云服务也两种都支持。选哪种取决于服务提供了什么，以及你想用哪一套提示词管理方式。

对于文本补全，模型通常有推荐的“指令模板”（Instruct Template，写在模型下载页里），需要在高级格式化里选对，模型才会像聊天一样回答而不是胡乱续写。这部分见 [预设、提示词与参数](./presets-and-prompts.md)。

除了这两种，下拉框里还有 KoboldAI 经典接口、NovelAI、AI Horde 等，它们是为特定服务准备的，普通用户很少用到。

## 云端 API（聊天补全）通用流程

不管用哪家服务，步骤都是一样的：

1. 到服务商网站注册账号，创建一个 **API 密钥**（API Key）。绝大多数平台只在创建时显示一次完整密钥，务必当场复制保存；丢了只能重新创建。
2. 在 SillyTavern 的 API 连接面板，把 **API** 设为“聊天补全”。
3. 在 **聊天补全来源**（Chat Completion Source）里选择对应的服务商。
4. 把密钥粘贴到 **API 密钥** 框里，点击 **连接**（Connect）。连接成功后指示灯变绿，密钥会被保存到本地的 `secrets.json`，下次不用再填。
5. 在 **模型** 下拉框选择要用的模型。有些服务会自动拉取当前可用的模型列表。
6. 点击 **测试消息**（Test Message），SillyTavern 会发送一句简短的提示词；能收到回复就说明整条链路通了。

勾选面板里的 **自动连接到上次的服务器**（Auto-connect to Last Server），以后每次打开页面会自动连接。

> [!WARNING]
> **密钥就是钱包**
>
> 密钥一旦泄露，别人就能用你的额度。不要把密钥发到聊天群、写进角色卡或截图里；怀疑泄露时立刻在服务商后台删除该密钥并重新创建。SillyTavern 界面默认会隐藏已保存的密钥，这是有意为之。

### OpenAI

- 官网 [platform.openai.com](https://platform.openai.com/) 注册后，在 **API keys** 页面创建密钥。需要先充值（预付费），按用量扣费。
- 来源选择 **OpenAI**。模型以 GPT 系列为主，新模型通常支持发送图片（多模态）。
- 特点是逻辑严谨、指令遵循好，但文风相对固定。

### Claude（Anthropic）

- 在 [console.anthropic.com](https://console.anthropic.com/) 注册，进入 **API Keys** 创建密钥。同样是预付费。
- 来源选择 **Claude**。
- Claude 以文笔和创造力著称，是角色扮演用户最喜欢的模型之一。它对提示词格式比较敏感，社区预设经常配合“预填充”（让助手的回复以指定文字开头）来引导输出；具体见 [预设、提示词与参数](./presets-and-prompts.md)。

### Google AI Studio（Gemini）

- 打开 [aistudio.google.com/apikey](https://aistudio.google.com/apikey)，用 Google 账号登录，点击 **Get API Key** → **Create API Key**，复制生成的密钥。
- 来源选择 **Google AI Studio**，粘贴密钥，连接。
- 有免费额度（速率受限），部分地区需要绑定账单信息。AI Studio 一般最先上线新模型。

### Google Vertex AI

Vertex AI 是 Google Cloud 的企业级入口，比 AI Studio 稳定但配置更繁琐。来源选择 **Google Vertex AI** 后，有两种认证方式：

- **快速模式（Express Mode，API Key）**：用一个从未创建过 Google Cloud 项目的 Google 账号，在 [Vertex AI Studio](https://cloud.google.com/generative-ai-studio) 点击“Try it free”开通，然后在左侧 **API Keys** 创建密钥，在 SillyTavern 里把认证方式切到“Express Mode (API Key)”粘贴即可。
- **服务账号（Service Account）**：在 Google Cloud 控制台为项目启用 Vertex AI API，创建一个角色为 “Vertex AI User” 的服务账号，为它生成 **JSON** 密钥并下载；用记事本打开这个 JSON 文件，全选复制，粘贴到 SillyTavern 的 “Service Account JSON Content” 框里，点击 **Validate JSON** 验证，再点连接。这个 JSON 文件等同于密码，不要泄露。

### DeepSeek

- 在 [platform.deepseek.com](https://platform.deepseek.com/) 注册并充值后，在 **API keys** 页面创建密钥。价格便宜，国内可直接访问。
- 来源选择 **DeepSeek**。模型名 `deepseek-chat` 对应 V3 系列对话模型，`deepseek-reasoner` 对应带思维链的 R1 系列推理模型。
- 使用推理模型时请阅读 [推理模型设置](./presets-and-prompts.md)，否则可能出现回复被截断或思考内容混进正文的情况。

### OpenRouter

OpenRouter 用一个账号、一份余额访问市面上几乎所有主流模型，还提供若干每日限量的免费模型，非常适合新手。

1. 在 [openrouter.ai](https://openrouter.ai/) 注册。
2. 来源选择 **OpenRouter**，点击 **授权**（Authorize）按钮走一遍网页授权，密钥会自动填好；也可以在 [openrouter.ai/keys](https://openrouter.ai/keys) 手动创建密钥粘贴。
3. 点击连接，然后在模型列表里选择。模型名后带 `:free` 的是免费模型。
4. 点击测试消息确认。

免费模型有每日请求次数限制；一次性充值 10 美元以上，免费模型的每日额度会大幅提高。OpenRouter 也可以作为**文本补全**来源使用，但图片输入和工具调用只在聊天补全下可用。

### Mistral AI

在 [console.mistral.ai](https://console.mistral.ai/) 注册，选择套餐（有免费层）后在 **API keys** 创建密钥。刚创建的密钥可能要等几分钟才生效。来源选择 **Mistral AI**。

### 其他内置来源

| 来源 | 说明 |
| --- | --- |
| Cohere | 在 [dashboard.cohere.com/api-keys](https://dashboard.cohere.com/api-keys) 创建密钥，试用密钥（Trial Key）有够日常使用的免费额度。 |
| Perplexity | 提供联网搜索的 Sonar 系列模型，需要先在账户里购买额度再创建密钥。 |
| AI21 | Jamba 系列模型，在 AI21 Studio 的 Settings → API Keys 创建密钥。 |
| Fireworks AI | 开源模型托管平台，速度快，OpenAI 兼容。 |
| Electron Hub、AI/ML API | 聚合平台，一把密钥访问多家模型，有少量每日免费额度。 |
| xAI（Grok） | 使用 xAI 平台的密钥。 |
| Pollinations | 无需密钥即可使用的免费服务，输出中偶尔会夹带广告链接。 |
| AI Horde | 志愿者用自己的显卡提供算力的公益网络，不需要注册就能用，但排队时间和可用模型不可控。 |

各来源的密钥获取页面可能会随平台改版而变化，找不到时在平台的“设置 / 开发者 / API Keys”附近找。

## 自定义 OpenAI 兼容端点（中转站、公益站、LM Studio）

很多第三方服务（模型中转站、公益站、企业内部网关）以及 LM Studio、LiteLLM、LocalAI 之类的本地工具，都提供“OpenAI 兼容”的接口。它们的连接方法相同：

1. **API** 选“聊天补全”，**聊天补全来源** 选 **自定义 (OpenAI 兼容)**（Custom (OpenAI-compatible)）。
2. **自定义端点（基础 URL）** 填服务方给的地址。填写规则：
   - 通常需要以 `/v1` 结尾，例如 `https://api.example.com/v1`。如果连不上，试着加上或去掉 `/v1`。
   - **不要**加 `/chat/completions`，SillyTavern 会自己补全。
   - 本地工具填 `http://127.0.0.1:端口/v1`，例如 LM Studio 默认是 `http://127.0.0.1:1234/v1`。
3. **自定义 API 密钥** 填服务方给的密钥；本地工具通常不需要，可留空或随便填。
4. 点击 **连接**。如果端点实现了 `/v1/models`，模型下拉框会自动列出可用模型；没有的话，在 **输入模型 ID** 文本框里手动填写服务方提供的模型名，一个字都不能错。
5. 点击 **测试消息** 验证。

面板里还有两个和自定义端点相关的选项：

- **绕过 API 状态检查**（Bypass API status check）：有些端点没有实现状态接口，SillyTavern 会误报“API 不可用”。端点明明能用却一直报警时勾选它。
- **提示词后处理**（Prompt Post-Processing）：有的端点对消息格式有限制，例如只允许一条系统消息、要求用户和助手消息严格交替。出现 400 错误时按从宽到严依次尝试：
  1. **无**：不做处理。
  2. **合并连续同角色消息**。
  3. **半严格**：合并同角色消息，并且只保留一条系统消息。
  4. **严格**：在半严格基础上要求第一条必须是用户消息（没有的话会自动插入一条占位消息）。
  5. **单条用户消息**：把所有内容合并成一条用户消息。

  合并、半严格和严格模式默认会去掉提示词里的工具调用，需要工具调用时选择带“（含工具）”的变体。

> [!WARNING]
> **使用中转站的风险**
>
> 中转站相当于把你的请求内容和密钥都交给了第三方：对方可以看到你发送的全部提示词和聊天内容，也可能随时跑路或限流。只使用你信任的来源，用单独的密钥（不要把 OpenAI 等官方密钥填到中转站里），不要在中转站上发送隐私信息。公益站的模型列表和额度以其公告为准。

## 本地模型（文本补全）

本地模型完全免费、离线可用、没有内容审核，但需要一块显存足够的显卡（或者忍受用 CPU 运行的慢速），而且质量普遍不如顶级云端模型。这一节帮你理清思路并给出最常用的接入方法。

### 先了解几个概念

- **模型文件**：从 [Hugging Face](https://huggingface.co/) 下载，普通用户选 **GGUF** 格式，它可以用 CPU 运行，也可以把一部分“层”放到显卡上加速。搜索时可以先看 [bartowski](https://huggingface.co/bartowski) 等知名量化作者的页面。
- **参数量**：模型名里的 7B、8B、12B、24B、70B 表示参数规模，越大越聪明也越占内存。
- **量化**：`Q4_K_M`、`Q5_K_M`、`Q6_K`、`Q8_0` 等后缀表示压缩程度，数字越小占用越少但质量略降。一般 `Q4_K_M` 是显存紧张时的平衡点，`Q6_K` 以上接近无损。
- **需要多少显存/内存**：粗略估算，模型文件多大就要占多少内存，再加上上下文缓存。可以用 [模型大小计算器](https://huggingface.co/spaces/NyxKrage/LLM-Model-VRAM-Calculator) 精确估算。8 GB 显存可以流畅运行 7B～9B 的 Q4 模型，12～16 GB 可以尝试 12B～24B。
- **上下文长度**：越长越占显存。本地模型建议从 8192 起步，够用再加。

### KoboldCpp（最推荐的入门后端）

KoboldCpp 是一个单文件程序，不用安装，支持 GGUF，CPU 和显卡混合运行，Windows / macOS / Linux 都有版本。

1. 到 [KoboldCpp 发布页](https://github.com/LostRuins/koboldcpp/releases) 下载对应系统的可执行文件。NVIDIA 显卡选带 `cu12` 的版本；其他显卡或纯 CPU 用普通版本；老 CPU 加载崩溃时试 `oldcpu` 版本。
2. 运行后在 **Quick Launch** 标签页里，**Model** 选择你的 `.gguf` 文件，**Context Size** 设为想要的上下文长度（KoboldCpp 默认只有 4096，SillyTavern 里设得再大也不会超过这里的值）。
3. NVIDIA 用户勾选 **Use CuBLAS**，确认 GPU ID 旁边显示的是你的显卡；**GPU Layers** 会自动填充，先保持默认。不要勾 Low VRAM。
4. 点击 **Save** 保存配置，再点击 **Launch**。终端里出现 `Please connect to custom endpoint at http://localhost:5001` 就表示加载完成，同时会打开一个自带的网页界面。
5. 回到 SillyTavern：**API** 选“文本补全”，**API 类型** 选 **KoboldCpp**，**API URL** 填 `http://127.0.0.1:5001/`，点击 **连接**。连接成功后会自动识别出模型名。
6. 到 **高级格式化** 里选择和模型匹配的指令模板（模型页面一般会写明是 ChatML、Llama 3、Mistral 还是别的格式），然后开始聊天。

想让它跑得更快，观察终端里的 `offloaded X/Y layers to GPU`：如果显存还有富余，就把 GPU Layers 往上加，直到显存快用满为止；反之则减少。Flash Attention 能减少显存占用；量化 KV 缓存可以进一步省显存，但会略微影响质量。

### Ollama

Ollama 安装最简单，`ollama run 模型名` 就能下载并运行模型库里的模型。在 SillyTavern 里：**API** 选“文本补全”，**API 类型** 选 **Ollama**，URL 填 `http://127.0.0.1:11434`，连接后在模型下拉框里选择已经下载的模型。注意 Ollama 默认上下文只有几千 Token，需要在 Ollama 侧或模型参数里调大。

### llama.cpp

运行 `llama-server -m 模型.gguf -c 8192 --port 8080` 之类的命令启动后，SillyTavern 里 **API 类型** 选 **llama.cpp**，URL 填 `http://127.0.0.1:8080`。

### Oobabooga Text Generation WebUI

功能最全的一体化界面，支持 GGUF、GPTQ、EXL2 等所有格式，但更新频繁偶尔会和 SillyTavern 不兼容。

1. 克隆或下载 [text-generation-webui](https://github.com/oobabooga/text-generation-webui)，运行对应系统的 `start_windows.bat` / `start_linux.sh`，按提示选择显卡类型。
2. 把模型放进 `user_data/models` 目录；打开 `user_data/CMD_FLAGS.txt`，写入 `--api` 后重启。
3. 在它的网页界面（`http://127.0.0.1:7860`）的 **Model** 标签页加载模型。
4. SillyTavern 里 **API** 选“文本补全”，**API 类型** 选 **Default (Oobabooga)**，URL 填 `http://127.0.0.1:5000/`（不要勾选 Legacy API），点击连接。

### TabbyAPI

基于 ExLlamaV2 的轻量后端，速度快但不支持把模型放到内存里，需要显存装得下整个模型。**API 类型** 选 **TabbyAPI**，URL 通常是 `http://127.0.0.1:5000`，并填写它配置文件里设置的 API 密钥。有官方扩展可以在 SillyTavern 里直接加载/卸载模型。

### LM Studio

LM Studio 是带图形界面的本地模型工具。在它的 **Developer** 页面启动本地服务器后，用上文的 [自定义 OpenAI 兼容端点](#custom-endpoint) 方式连接（URL `http://127.0.0.1:1234/v1`）；或者 **API** 选“文本补全”后在 API 类型里选择 LM Studio。

> [!NOTE]
> **SillyTavern 运行在 Docker 里时**
>
> 容器的网络和宿主机是隔离的，`127.0.0.1` 指向容器自己。连接运行在宿主机上的本地模型时，URL 要写成 `http://host.docker.internal:端口`（Docker Desktop）或宿主机在 Docker 网络中的网关地址（Linux）。

## 连接配置文件：一键切换多套连接

经常在多个服务、多个模型之间切换的话，每次手动改来源、密钥、预设很麻烦。**连接配置文件**（Connection Profiles）可以把当前的一整套选择保存下来，之后在下拉框里一选即可切换。它在 API 连接面板的最上方。

一个配置文件会记录：

- API 类型、来源、模型、服务器地址和对应的密钥；
- 当前选中的采样预设；
- “回复以……开头”和自定义停止字符串（可以显式保存为空）；
- 推理格式设置；
- 文本补全专属：系统提示词、指令模式开关和模板、上下文模板、分词器；
- 聊天补全专属：提示词后处理方式、代理预设。

使用方法：

1. 把所有设置调整到位，点击配置文件旁边的 **新建**（Create），确认列表后起一个唯一的名字。
2. 之后修改了设置想保存回去，点击 **更新**（Update）；想放弃修改回到保存的状态，点击 **重新加载**（Reload）。
3. 点击 **信息** 图标可以查看该配置文件保存了哪些内容；**删除** 不可撤销。

注意配置文件只记录“选了哪个预设/模板”，不记录预设本身的内容。如果你改了预设却没有保存预设，切换配置文件后这些改动会丢失，所以改完预设记得先点保存。

也可以用斜杠命令操作：`/profile 名称` 切换，`/profile-create 名称` 新建，`/profile-update` 更新当前配置，`/profile-list` 列出全部。

## 密钥保存在哪里

所有密钥保存在数据目录的 `secrets.json` 里（默认 `data/default-user/secrets.json`），不会随角色卡或聊天记录导出。界面默认不显示已保存的密钥；确实需要查看时，把 `config.yaml` 里的 `allowKeysExposure` 改为 `true` 并重启，然后点击 API 面板右下角的 **查看隐藏的 API 密钥**。

同一来源可以保存多个密钥：点击密钥框旁的钥匙图标可以管理和切换。

## 常见问题

### 点击连接后没有反应或一直转圈

- 先看运行 SillyTavern 的命令行窗口，报错信息通常直接写在那里。
- 自建用户检查电脑本身能否访问该服务商（OpenAI、Claude、Gemini 在部分地区无法直接访问，需要在 `config.yaml` 的 `requestProxy` 里配置代理，或使用中转）。
- 自定义端点检查 URL 是否漏了或多了 `/v1`。

### 401 / 403：密钥无效或没有权限

密钥复制错了（前后多了空格）、已被删除、账号未充值，或者当前地区不允许访问。重新创建密钥再试。

### 429：请求过于频繁 / 额度用完

免费额度或速率限制触发。等待一段时间、降低请求频率、换一个模型，或者充值。OpenRouter 的免费模型每天有次数限制。

### 400：请求格式错误

常见于自定义端点或不支持某些参数的模型。尝试更换 **提示词后处理** 方式，去掉预设里模型不支持的参数（例如某些推理模型不支持温度），确认模型 ID 正确。

### 404：找不到端点或模型

URL 写错（多数情况是 `/v1` 的问题）或模型名不存在。

### 能连接但回复是空的或只有一个标点

- 模型输出被服务商的内容过滤拦截了，换个说法或换模型。
- 回复长度设得太小，或者推理模型把额度全用在了思考上，见 [推理模型设置](./presets-and-prompts.md)。
- 文本补全模式下指令模板不匹配，模型不知道该在哪里停下来，重新选择模板。

### 回复到一半就停了

是流式传输被中断或达到了 **回复长度** 上限。调大回复长度，或在用户设置里开启“自动继续”。

### 本地模型很慢

- 显存不够，模型被放到了内存里；换更小的量化或减少上下文长度。
- KoboldCpp 的 GPU Layers 太少，按上文调整。
- 关闭其他占用显卡的程序（游戏、录屏、图片生成）。

连接成功后，去 [界面与聊天基础](./chatting-basics.md) 熟悉聊天界面，再到 [预设、提示词与参数](./presets-and-prompts.md) 让模型按你想要的方式回复。
