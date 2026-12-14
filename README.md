# Resojot 应声记

<p>
  <a href="https://github.com/jiaoyingxing/resojot/releases"><img alt="Release downloads" src="https://img.shields.io/github/downloads/jiaoyingxing/resojot/total.svg?style=flat-square&label=Release%20downloads&logo=github" height="24" /></a>
  <a href="https://github.com/jiaoyingxing/resojot/releases"><img alt="Last release" src="https://img.shields.io/github/release-date/jiaoyingxing/resojot?style=flat-square&label=Last%20release&logo=github" height="24" /></a>
  <a href="https://community.obsidian.md/plugins/resojot"><img alt="Obsidian 社区插件" src="https://img.shields.io/badge/Obsidian-Community%20Plugin-7C3AED?style=flat-square&logo=obsidian&logoColor=white" height="24" /></a>
  <img alt="Obsidian 版本要求" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fjiaoyingxing%2Fresojot%2Fmain%2Fmanifest.json&query=%24.minAppVersion&label=Obsidian&suffix=%2B&color=7C3AED&logo=obsidian&logoColor=white&style=flat-square" height="24" />
  <a href="./README.md"><img alt="CN 中文版" src="https://img.shields.io/badge/CN-%E4%B8%AD%E6%96%87%E7%89%88-d32f2f?style=flat-square" height="24" /></a>
  <a href="./README-en.md"><img alt="EN English" src="https://img.shields.io/badge/EN-English-2f6fed?style=flat-square" height="24" /></a>
</p>

Resojot 让你在 Obsidian 里轻松完成录音、转写和整理，让语音内容更快变成可查、可用的笔记。

会议、课堂、奇思妙想，一键录好，随时翻找。

<p align="center">
  <img src="./assets/readme/hero-overview.png" alt="Resojot 移动端与桌面端概览" width="900" />
</p>

## 1. 核心功能

标注 🔒 的功能需要授权码，其余安装后即可使用。

| 功能 | 说明 |
|:---|:---|
| 内置录音 | 在 Obsidian 里直接录音：工作台一键开始，桌面端可用快捷键和命令，移动端支持 URL 快捷指令（设置 → 工具 → URL快捷启动里可一键添加现成的 iOS 快捷指令）。手机切到后台或锁屏后录音会继续（iPhone 需 Obsidian 1.15 及以上；更旧版本仍会在切到后台时停止）。录音数据有本地缓存保护，保存失败不丢失，重启插件后自动恢复。 |
| 自动存入笔记库 | 录音结束自动保存音频，并生成一条 Markdown 笔记：转写文本、润色正文、待办分区写进同一条笔记，生成的标题写入文件名或大纲。存到哪里、怎么命名、用什么模板，都可以设置。 |
| 自动转写 | 配好转写服务后，录音自动转成文字。常写错的词加入词典就会自动纠正，词典可导出、在设备间迁移；一条服务失败会自动换下一条可用的。 |
| 实时转写 🔒 | 从工作台「+」→「边录边译」→「仅转写」开始，边录边逐句出字；停止后照常保存音频、继续后续处理。 |
| 边录边译 🔒 | 从工作台「+」→「边录边译」选一种目标语言，录音的同时逐段翻译：译文和原文成对写进笔记，可选中文、英语、日语、德语、法语、韩语、西班牙语、俄语。需要同时具备转写和润色授权；停止录音后按设置自动生成标题。 |
| 长录音转写 🔒 | 超过 5 分钟的录音自动转写并显示进度；音频较大或转写服务需要时会自动分段。应用重开后，没转完的会接着跑，再次中断时会停下，可手动重试。 |
| AI 润色与整理 | 转写完成后自动把口语稿整理成好读的笔记，可以生成一句话标题；提取的待办自动汇集到 Todo 笔记 🔒。也可以在笔记里随时手动润色、提取待办或纠正用词。 |
| 图表生成 | 在转写或润色块的菜单里选「生成图表」，可选思维导图、流程图、时间线、状态图、时序图、饼图、甘特图或类图，也可以按内容自动选型；结果写成 Obsidian 直接渲染的 Mermaid 图，同型原位替换、异型按序保留。使用前需要配置可用的润色服务。 |
| 音频队列 | 工作台显示最近的录音；音频队列集中查看每条录音的状态，失败可重试、笔记缺失可恢复、孤立附件可清理。 |

## 2. 快速开始

**安装**（三选一）：

1. **Obsidian 社区插件（推荐）**：设置 → 第三方插件 → 浏览 → 搜索 **Resojot**，安装并启用
2. **BRAT**：安装 BRAT 后选择 **Add Beta plugin**，输入 `https://github.com/jiaoyingxing/resojot`，之后可自动从 GitHub Releases 更新
3. **手动**：从 [GitHub Releases](https://github.com/jiaoyingxing/resojot/releases) 下载 `main.js`、`manifest.json`、`styles.css` 放入 vault 的 `.obsidian/plugins/resojot/`，重新加载插件并启用

**首次使用**：

1. **配置服务**：工作台「近期录音片段」的第一行是新手引导，填一个硅基流动 API Key，插件会把转写和润色一起配好并各校验一次，再选好保存位置即可开始；完成一次转写和润色后，只要两侧服务仍然可用，这一行不再出现；服务被删除或校验失效时会重新出现。也可以在插件设置中自行选择转写服务，参考知识库的[部署指南与免费 API 指南](https://my.feishu.cn/wiki/WvpJwybn6iOJXUkCiODcs1d0nIe)
2. **开始录音**：从工作台底部按钮开始第一段录音，保存后按设置自动完成转写和润色

不配置授权码也可以使用录音、笔记，以及 5 分钟以内的普通录音和笔记音频转写、润色；电脑音频可以录制，但转写需要授权。完整边界见下方「授权与隐私」。

## 3. 支持的服务

| 类型 | 已支持 |
|:---|:---|
| 转写（ASR） | 本地转写（内置引擎，无需另装服务；桌面 Windows / macOS，手机为实验性）<br>云端 OpenAI-compatible 接口<br>硅基流动<br>豆包 ASR<br>腾讯云 ASR<br>阿里云 DashScope ASR<br>小米 MiMo ASR<br>Cloudflare Workers AI<br>OpenAI<br>Azure Speech<br>Google Speech-to-Text<br>Google Gemini |
| 润色（LLM） | 硅基流动<br>豆包<br>通义千问<br>DeepSeek<br>小米 MiMo<br>OpenCode<br>Command Code<br>OpenAI / ChatGPT<br>Gemini<br>Anthropic / Claude<br>Ollama<br>自定义 OpenAI-compatible 接口 |

> [!NOTE]
> 插件授权不包含第三方云服务额度。服务是否可用、模型权限、费用和请求限制由用户配置的服务商决定。

## 4. 进阶与桌面端

标注 🔒 的功能需要授权码，其余安装后即可使用。

| 功能 | 说明 |
|:---|:---|
| 本地转写（启用、下载与管理）🔒 | 桌面端（Windows / macOS）与手机端（iPhone / iPad / Android，实验性）可在「设置 → 更多 → 本地转写服务」里启用内置本地转写：桌面用原生引擎，手机用插件内引擎；首次启用按需下载引擎与模型，启用需要转写授权。 |
| 日记辅助 | 把录音写进 Daily Notes、Periodic Notes、Journals 等工具已经建好的当天日记。Resojot 负责找到日记并写入，不接管日记创建。 |
| 录音显示 | 录音提示全局悬浮显示，录音时可以照常记笔记：可选顶部横条、全屏浮窗或不提示，普通录音和电脑声音录制共用这套设置。 |
| 桌面听写 🔒 | Windows：按住快捷键说话，松开后文字自动输入到当前应用。录音可以按设置保留，失败的条目会回到音频队列。 |
| 电脑声音录制 | 录制电脑正在播放的声音，戴耳机也可以录；macOS 15+ 还能同时录麦克风。录制本身免费，这段录音的转写需要授权。 |
| 话者识别 🔒 | 转写完成后按说话人区分，正文逐句以「发言人 N：」写回。部分服务商（如阿里云百炼）会直接采用其返回的识别结果，不需要下载组件；其他情况首次使用要在「设置 → 工具 → 发言人识别」获取识别组件（约 38MB，每个 vault 只需下载一次）。很长的录音不会启用：识别组件上限约 90 分钟，阿里云百炼上限 2 小时。 |
| 已有音频 🔒 | 从当前设备导入音频、处理当前笔记里的音频，或重新转写已完成的结果。 |
| 从 B 站链接导入 🔒 | 桌面工作台「+」→「导入音频」→「从 B 站链接导入」粘贴公开单视频的 B 站链接，确认标题、作者、时长和来源后下载音频、创建笔记，随后自动开始转写。需要本机装好 yt-dlp（ffmpeg 可选），插件只检测和调用，不代为安装；多 P 视频默认导入第 1 P，链接里带 `?p=序号` 可指定其他分 P；手机端不提供。 |

## 5. 平台与版本

| 能力 | 要求 |
|:---|:---|
| Resojot 常规功能 | Obsidian `1.13.0+`；支持 Windows、macOS、iPhone 和 Android；界面提供简体中文和 English |
| 多端布局 | 手机、平板、电脑各有专门设计的界面；平板和桌面多窗口下，工作台与设置页按窗口宽度自动调整。 |
| Windows 听写 | 仅 Windows 桌面端 |
| 电脑声音录制 | Windows 与 macOS 13+ 桌面端；macOS 15+ 可同时录制麦克风 |
| 本地转写（内置引擎） | 桌面 Windows / macOS；手机 iPhone / iPad / Android（实验性）；启用与下载需要转写授权 |
| 从 B 站链接导入 | 桌面端；需要本机安装 yt-dlp，ffmpeg 可选 |
| Resojot CLI | Obsidian 桌面端 1.13.0+（插件最低版本；CLI 功能自 1.12.7+ 提供），并启用 Command line interface |

## 6. 界面预览

> 下面的桌面端截图所示功能同样支持移动端；Resojot 会根据屏幕调整布局。

### 6.1 桌面端截图

**转写与润色动作菜单**<br>
打开「AI润色」，或使用「用词纠错」、复制和删除。

<p align="center">
  <img src="./assets/readme/readme-desktop-callout-actions.png" alt="转写与润色动作菜单" width="900" />
</p>

**存储与写入**<br>
选择笔记写入方式、音频与笔记文件夹、模板和追加顺序。

<p align="center">
  <img src="./assets/readme/readme-desktop-storage.png" alt="存储与笔记写入设置" width="900" />
</p>

**桌面端音频队列**<br>
集中查看失败原因、重试状态和单条录音详情。

<p align="center">
  <img src="./assets/readme/readme-desktop-management.png" alt="桌面端音频队列" width="900" />
</p>

### 6.2 移动端截图

| 场景 | 预览 |
|:---|:---|
| **移动端工作台**<br>查看最近录音笔记，并从底部录音按钮开始记录。 | <img src="./assets/readme/readme-mobile-workbench.png" alt="Resojot 移动端录音工作台" width="240" /> |
| **工作台快速菜单**<br>从移动端工作台直接进入音频队列、设置、四种写入方式和从当前设备导入。 | <img src="./assets/readme/readme-mobile-workbench-menu.png" alt="移动端工作台快速菜单" width="240" /> |
| **日记辅助模式**<br>按目录、日期命名规则和板块标题定位已有日记。 | <img src="./assets/readme/readme-mobile-journal-assist.png" alt="日记辅助模式设置" width="240" /> |
| **AI 润色与附加处理**<br>从内容动作菜单打开「AI润色」，选择或新建润色方案、提取待办和生成标题。 | <img src="./assets/readme/readme-mobile-polish-settings.png" alt="AI 润色与附加处理" width="240" /> |
| **Todo 笔记**<br>控制自动汇集、笔记位置、显示大小和任务行末操作。 | <img src="./assets/readme/readme-mobile-todo-settings.png" alt="Todo 笔记设置" width="240" /> |
| **音频播放条操作**<br>调整播放速度、转写这段音频，或删除录音（仍被笔记引用时保留音频文件）。 | <img src="./assets/readme/readme-mobile-audio-menu.png" alt="音频播放条操作菜单" width="240" /> |
| **移动端音频队列**<br>在手机上查看取消、无语音、笔记缺失和孤立附件等状态。 | <img src="./assets/readme/readme-mobile-management.png" alt="移动端音频队列" width="240" /> |

## 7. Resojot CLI（测试功能）

Codex、Claude Code 等外部 Agent 可以通过官方 Obsidian CLI 调用 Resojot。Agent 可以检查当前环境和插件能力，发起或停止录音、处理 vault 中已有的音频，查询、重试或取消任务，并取得结果笔记和 artifact；也可以读取存储与润色设置、查看本地转写状态、读写术语词典、审计音频队列，以及预览选定录音的有限片段。

修改设置、恢复笔记、重试任务或清理条目前，Resojot 会先生成一份精确计划；Agent 需要把计划和影响说明给用户，得到本次确认后才能提交，执行前还会重新检查对象和设置是否发生变化。

- 需要 Obsidian 桌面端 1.13.0+（插件最低版本），并在 **设置 → 通用** 中启用 **Command line interface**（CLI 功能本身自 1.12.7+ 提供）；调用时 Obsidian 与目标 vault 需要保持打开，移动端不提供
- 预览没有现成转写的录音时，选定片段可能会发送到当前转写服务，并产生相应费用
- CLI 不公开 API Key、授权码或插件内部队列；测试期间命令参数和可执行范围仍可能调整

最小能力发现：

```shell
obsidian vault="<vault-name-or-id>" resojot
obsidian vault="<vault-name-or-id>" resojot:capabilities
obsidian vault="<vault-name-or-id>" resojot:schema command=resojot:process-audio
```

终端当前目录已经是目标 vault 时，可以省略 `vault=...`。完整参数以当前版本返回的 `resojot:schema` 为准。

## 8. 授权与隐私

### 8.1 授权状态

| 状态 | 可用功能 |
|:---|:---|
| 免费 | 录音（含电脑音频）、保存音频、基础 Markdown 笔记与模板；5 分钟以内的普通录音 / 笔记音频转写、自动润色与标题生成；对已有转写手动发起润色与提取待办；使用已有润色方案。电脑音频可以录制，转写需要授权 |
| 🔒 需要授权 | 超过 5 分钟的录音转写、电脑音频与导入音频（含 B 站链接）的转写、桌面听写、实时转写（边录边出字）、边录边译、本地转写的启用（含引擎与模型下载）、Todo 收集、话者识别（发言人补标）、润色方案的管理 |

- 获取授权码：小红书搜索 **焦应行**
- 授权码在本地进行签名校验；授权期限与适用版本以插件「授权信息」中显示的内容为准

### 8.2 数据与存储

| 数据 | 存储位置 |
|:---|:---|
| 🎙️ 音频文件、Markdown 笔记 | Obsidian vault（本地） |
| ⚙️ 插件设置、词典、授权状态、待处理状态 | Obsidian 本地插件数据 |
| 🔑 Provider API key、润色 API key、授权码 | Obsidian SecretStorage（设备与 vault 隔离） |

- 插件本身不包含客户端遥测
- 启用云端转写或云端润色时，音频或文字会发送至用户配置的第三方服务
- 导出的词典 Markdown 是明文迁移文件，可能被同步、备份或搜索工具读取；导入前会由用户确认，不会静默替换正在使用的词典

> [!CAUTION]
> 请勿公开 `.obsidian/plugins/resojot/data.json`。该文件可能包含设置、队列状态、授权状态及旧版本遗留的 provider 凭据。

### 8.3 网络使用披露

- **启动时检查更新**：只查询一次版本号。先访问 `raw.githubusercontent.com`，失败再试 `data.jsdelivr.com`，仍失败才用 `gh-proxy.com`、`ghfast.top`、`wget.la` 镜像；只读取最新版本号用于提醒，不会自动下载或安装更新。是否更新由你通过官方插件目录、BRAT 或 GitHub Releases 决定。
- **获取话者识别组件**（设置 → 工具 → 发言人识别，手动点击）：从本插件 Releases 页（`github.com`）下载模型与运行组件（约 38MB，每个仓库一次）；主源不可用时尝试 `gh-proxy.com`、`ghfast.top`、`wget.la`，模型另有 `hf-mirror.com` 备用。多个来源并行，先完成的生效；下载后逐件校验哈希，防止内容损坏或被篡改。
- **获取本地转写引擎与模型**（设置 → 更多 → 本地转写服务，手动点击）：引擎从本插件 Releases 页（`github.com`）下载，主源不可用时尝试 `gh-proxy.com`、`ghfast.top`；桌面模型与手机语言包从 `huggingface.co` 下载，主源不可用时尝试 `hf-mirror.com`；手机标点用的运行时从 `cdn.jsdelivr.net` 获取。所有文件下载后按 SHA-256 校验。
- **云端转写 / 云端润色**（配置服务商后自动进行）：把待转写的音频或待润色的文字发送到你在设置中填写的服务商接口地址，不经过任何中转服务器。服务商清单见第 3 节。

除上面所列，插件不连接任何其他远程服务：没有遥测、统计上报或广告。上面列出的镜像与备用源只是同一份公开文件的下载与版本查询通道，用于在网络受限时提高成功率。

### 8.4 文件写入位置

- **音频文件、Markdown 笔记、词典导出**：写入仓库内你设置的文件夹；使用对应功能时写入。
- **诊断报告**：写入仓库根目录，文件名以「Resojot 诊断报告」开头；仅在你主动生成时写入。
- **转写临时文件、诊断滚动记录、待办元数据、iOS 密钥镜像**（仅 iOS，经你同意后写入）：写入仓库内隐藏目录 `.resojot-temp/`；使用对应功能时写入，删除后会在需要时自动重建。
- **听写辅助程序（Windows，.exe）、电脑音频录制辅助程序（macOS）**：写入仓库内插件目录 `.obsidian/plugins/resojot/`；首次使用听写或电脑音频录制、以及程序更新时写入。程序内置于插件，写出前会校验哈希。
- **本地转写引擎与模型（桌面）**：写入**仓库之外**的用户数据目录 `%LOCALAPPDATA%\Resojot\local-asr`（Windows）或 `~/Library/Application Support/Resojot/local-asr`（macOS）；在设置里点下载时写入，删模型或不再使用可直接删除该文件夹。手机端模型存在插件本地缓存，不写入仓库。

除本地转写引擎与模型外，插件的一切写入都发生在你的仓库内，不写系统其他位置。

### 8.5 发布文件说明

- 插件以闭源形式分发。为保护授权机制不被破解定位，发布文件在打包时经过压缩与轻量混淆处理；这只是对授权校验逻辑的保护，不隐藏插件功能，也不收集任何数据。
- 插件不包含第三方统计、上报或广告组件。

## 9. 反馈与支持

- 部署指南、免费 API 指南与使用技巧：[Resojot 应声记知识库](https://my.feishu.cn/wiki/WvpJwybn6iOJXUkCiODcs1d0nIe)
- Bug、可复现问题和功能建议：[GitHub Issues](https://github.com/jiaoyingxing/resojot/issues)
- 使用交流与产品动态：小红书搜索 **焦应行**

## 10. 许可

- 闭源分发，源码不公开
- 本插件内含以下第三方开源组件，各组件保留其原始许可与版权：
  - [mediabunny](https://github.com/Vanilagy/mediabunny) 1.66.5 — Mozilla Public License 2.0（MPL-2.0）。本插件未改动该库源码，构建时仅做打包与压缩；其源码可从上述上游仓库取得。
  - [@noble/ed25519](https://github.com/paulmillr/noble-ed25519)、[@noble/hashes](https://github.com/paulmillr/noble-hashes) — MIT License
  - [fflate](https://github.com/101arrowz/fflate) 0.8.3（vendored，裁剪的 gzip 解压实现）— MIT License，Copyright (c) Arjun Barrett
  - [onnxruntime-web](https://github.com/microsoft/onnxruntime) — MIT License，Copyright (c) Microsoft Corporation
  - [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) 1.13.2 — Apache License 2.0。本地转写引擎（桌面原生与手机 WASM 构建）
  - [ONNX Runtime](https://github.com/microsoft/onnxruntime) — MIT License，Copyright (c) Microsoft Corporation。桌面本地转写引擎与手机标点运行时
  - 本地转写模型：Paraformer-zh-small（Apache-2.0，上游 iic；ONNX 转换 crazyant）、CT-Transformer 标点（Apache-2.0，上游 iic）、Moonshine tiny（MIT，Useful Sensors）——由插件在首次使用时从发布方下载，本仓库不再分发模型文件
- 本地转写引擎与模型的完整许可、来源与修改声明，见每个版本 Release 附带的 `THIRD-PARTY-NOTICES.md`
- MIT License 全文：

  Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

  The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

  THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

- 话者识别模型来自各发布方的公开版本，其许可与使用条款以发布方说明为准
- 安装与更新可通过 Obsidian 社区插件、BRAT 或 GitHub Releases 进行
- 详见 [LICENSE](./LICENSE)
