# Resojot

<p>
  <a href="https://github.com/jiaoyingxing/resojot/releases"><img alt="Release downloads" src="https://img.shields.io/github/downloads/jiaoyingxing/resojot/total.svg?style=flat-square&label=Release%20downloads&logo=github" height="24" /></a>
  <a href="https://github.com/jiaoyingxing/resojot/releases"><img alt="Last release" src="https://img.shields.io/github/release-date/jiaoyingxing/resojot?style=flat-square&label=Last%20release&logo=github" height="24" /></a>
  <a href="https://community.obsidian.md/plugins/resojot"><img alt="Obsidian Community Plugin" src="https://img.shields.io/badge/Obsidian-Community%20Plugin-7C3AED?style=flat-square&logo=obsidian&logoColor=white" height="24" /></a>
  <img alt="Obsidian version requirement" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fjiaoyingxing%2Fresojot%2Fmain%2Fmanifest.json&query=%24.minAppVersion&label=Obsidian&suffix=%2B&color=7C3AED&logo=obsidian&logoColor=white&style=flat-square" height="24" />
  <a href="./README.md"><img alt="CN 中文版" src="https://img.shields.io/badge/CN-%E4%B8%AD%E6%96%87%E7%89%88-d32f2f?style=flat-square" height="24" /></a>
  <a href="./README-en.md"><img alt="EN English" src="https://img.shields.io/badge/EN-English-2f6fed?style=flat-square" height="24" /></a>
</p>

Resojot helps you record, transcribe, and organize audio in Obsidian, so spoken content becomes searchable, usable notes faster.

<p align="center">
  <img src="./assets/readme/hero-overview.png" alt="Resojot across mobile and desktop" width="900" />
</p>

## 1. Core Capabilities

Features marked 🔒 require a license key; everything else is available right after installation.

| Capability | Description |
|:---|:---|
| Built-in recording | Record right inside Obsidian: start with one click from the Workbench, use shortcuts and commands on desktop, or URL shortcuts on mobile (add the ready-made iOS shortcut from Settings → Tools → Quick launch). On mobile, recording continues when you switch apps or lock the screen (iPhone requires Obsidian 1.15 or later; older versions still stop when the app is hidden). Recording data is protected by a local cache — if saving fails nothing is lost, and it is restored automatically after the plugin restarts. |
| Automatic note library storage | When a recording ends, the audio is saved automatically and a Markdown note is created: transcript, polished text, and Todos are written into the same note in separate sections, and the generated title is written to the file name or outline heading. Where recordings go, how they are named, and which template is used are all configurable. |
| Automatic transcription | Once a transcription service is configured, recordings turn into text automatically. Words that often come out wrong can be added to a local dictionary and are corrected automatically afterwards; the dictionary can be exported and migrated between devices. When one service fails, Resojot automatically tries the next eligible one. |
| Live transcription 🔒 | From the Workbench “+” menu, open “Live translation” and choose “Transcription only”; sentences appear while you speak, and after stopping the complete audio is still saved and follow-up processing continues. |
| Live translation 🔒 | From the Workbench “+” menu, open “Live translation” and pick a target language; translation runs while you record: translated and original lines are written into the note together, with Chinese, English, Japanese, German, French, Korean, Spanish, or Russian as the target. Requires both transcription and polish licenses; a title is generated automatically when you stop. |
| Long-recording transcription 🔒 | Recordings beyond 5 minutes are transcribed automatically with visible progress; Resojot segments the audio when the file is large or the service requires it. Unfinished parts resume after the app reopens; after another interruption the task stops and can be retried manually. |
| AI polish and organization | Finished transcripts are automatically cleaned up into readable notes, with optional one-line titles; extracted Todos are collected into a Todo note 🔒 automatically. You can also polish manually, extract Todos, or correct wording from a note at any time. |
| Diagram generation | From the menu on a transcript or polish block, choose “Generate diagram” and pick a mind map, flowchart, timeline, state diagram, sequence diagram, pie chart, Gantt chart, or class diagram, or let Resojot choose the type automatically. The result is written as a Mermaid diagram rendered directly by Obsidian; regenerating the same type replaces it in place, while different types are kept in order. A working polish service is required. |
| Audio queue | The Workbench shows recent recording notes; the Audio queue shows the state of each recording in one place — retry failures, recover missing notes, and clean up orphan attachments. |

## 2. Quick Start

**Installation** (choose one):

1. **Obsidian Community Plugins (recommended)**: Settings → Community plugins → Browse → search **Resojot**, then install and enable
2. **BRAT**: install BRAT, choose **Add Beta plugin**, and enter `https://github.com/jiaoyingxing/resojot`; it then updates automatically from GitHub Releases
3. **Manual**: download `main.js`, `manifest.json`, and `styles.css` from [GitHub Releases](https://github.com/jiaoyingxing/resojot/releases), put them into `.obsidian/plugins/resojot/` in your vault, reload community plugins, and enable Resojot

**First use**:

1. **Set up a service**: the first row under Recordings is a first-run guide. Enter one SiliconFlow API key and Resojot configures and validates both transcription and polish, then lets you choose where to save and start; the row disappears after one completed transcription and polish as long as both sides remain usable; it returns if a service is removed or fails validation. You can also choose a transcription service yourself in the plugin settings; the [setup guides and free API guides](https://my.feishu.cn/wiki/WvpJwybn6iOJXUkCiODcs1d0nIe) in the knowledge base can help
2. **Start recording**: start your first recording from the button at the bottom of the Workbench; after saving, transcription and polish run automatically based on your settings

Without a license key you can still use recording and notes, and transcribe and polish ordinary recordings and note audio up to 5 minutes; computer audio can be recorded, but its transcription requires a license. See License and Privacy below for the full boundary.

## 3. Supported Services

| Type | Supported |
|:---|:---|
| Transcription (ASR) | Local transcription (built-in engine, no separate service needed; Windows and macOS desktop, experimental on phones)<br>Cloud OpenAI-compatible endpoint<br>SiliconFlow<br>Doubao ASR<br>Tencent Cloud ASR<br>Aliyun DashScope ASR<br>Xiaomi MiMo ASR<br>Cloudflare Workers AI<br>OpenAI<br>Azure Speech<br>Google Speech-to-Text<br>Google Gemini |
| Polish (LLM) | SiliconFlow<br>Doubao<br>Qwen<br>DeepSeek<br>Xiaomi MiMo<br>OpenCode<br>Command Code<br>OpenAI / ChatGPT<br>Gemini<br>Anthropic / Claude<br>Ollama<br>Custom OpenAI-compatible endpoint |

> [!NOTE]
> A Resojot license does not include any third-party cloud service quota. Service availability, model access, costs, and request limits are determined by the provider you configure.

## 4. Advanced and Desktop

Features marked 🔒 require a license key; everything else is available right after installation.

| Capability | Description |
|:---|:---|
| Local transcription (enabling, downloads, and management) 🔒 | On desktop (Windows and macOS) and on phones (iPhone, iPad, and Android; experimental), enable the built-in local transcription under Settings → More → Local transcription service: desktop uses a native engine, phones use an in-plugin engine. Engines and models download on demand on first use; enabling requires a transcription license. |
| Journal assist | Write recordings into the current day's note already created by Daily Notes, Periodic Notes, Journals, or similar tools. Resojot finds the note and writes into it; it does not take over journal creation. |
| Recording display | The recording indicator floats globally, so you can keep taking notes while recording: choose a top strip, a full-screen overlay, or no indicator. Regular and computer-audio recording share the same display settings. |
| Windows dictation 🔒 | On Windows, hold a hotkey to speak and release to insert the text into the current app. Recordings can be retained per settings; failed entries return to the Audio queue. |
| Computer audio | Record the sound your computer is playing, including through headphones; on macOS 15+ the microphone can be recorded at the same time. Recording is free; transcribing this recording requires a license. |
| Speaker labeling 🔒 | After transcription, Resojot distinguishes speakers and writes the text back with per-sentence “Speaker N:” prefixes. Some providers, such as Aliyun DashScope ASR, return their own speaker labels and are used directly without downloading components; otherwise get the recognition components from Settings → Tools → Speaker recognition on first use (about 38 MB, once per vault). Very long recordings are not covered: the components handle up to about 90 minutes, and Aliyun DashScope up to 2 hours. |
| Existing audio 🔒 | Import audio from the current device, process audio in the current note, or re-transcribe completed results. |
| Bilibili link import 🔒 | On desktop, open the Workbench “+” menu → “Import audio” → “Import from a Bilibili link” and paste a public single-video Bilibili link; confirm the title, author, duration, and source, and Resojot downloads the audio, creates a note, and starts transcription. Requires yt-dlp on the machine (ffmpeg optional); Resojot only detects and calls it and does not install or update it. Multi-part videos import part 1 by default; add ?p=N to the link for another part. Not available on mobile. |

## 5. Platforms and Versions

| Capability | Requirement |
|:---|:---|
| Standard Resojot features | Obsidian `1.13.0+`; Windows, macOS, iPhone, and Android; Simplified Chinese and English interfaces |
| Multi-device layout | Phones, tablets, and computers each get a purpose-designed interface; on tablets and desktop multi-window, the Workbench and Settings adjust to the window width |
| Windows dictation | Windows desktop only |
| Computer-audio recording | Windows and macOS 13+ desktop; macOS 15+ can include the microphone |
| Local transcription (built-in engine) | Windows and macOS desktop; iPhone, iPad, and Android (experimental); enabling and downloads require a transcription license |
| Bilibili link import | Desktop; yt-dlp installed on the machine, ffmpeg optional |
| Resojot CLI | Obsidian desktop 1.13.0+ (plugin minimum; CLI itself from 1.12.7+) with Command line interface enabled |

## 6. Interface Previews

> The features shown in the desktop screenshots below are also available on mobile. Resojot adapts the layout to the screen.

### 6.1 Desktop Screenshots

**Transcript and polish actions**<br>
Open “AI polish,” or use “Correct wording,” copy, and delete.

<p align="center">
  <img src="./assets/readme/readme-desktop-callout-actions.png" alt="Transcript and polish action menu" width="900" />
</p>

**Storage and writing**<br>
Choose the writing mode, audio and note folders, templates, and append order.

<p align="center">
  <img src="./assets/readme/readme-desktop-storage.png" alt="Storage and note writing settings" width="900" />
</p>

**Desktop Audio queue**<br>
Review failure reasons, retry status, and per-recording details in one place.

<p align="center">
  <img src="./assets/readme/readme-desktop-management.png" alt="Desktop Audio queue" width="900" />
</p>

### 6.2 Mobile Screenshots

| Scenario | Preview |
|:---|:---|
| **Mobile Workbench**<br>Review recent recording notes and start recording from the button at the bottom. | <img src="./assets/readme/readme-mobile-workbench.png" alt="Resojot mobile recording workbench" width="240" /> |
| **Workbench quick menu**<br>Open the Audio queue and settings, switch among four writing modes, or import from the current device on the mobile Workbench. | <img src="./assets/readme/readme-mobile-workbench-menu.png" alt="Mobile Workbench quick menu" width="240" /> |
| **Journal assist mode**<br>Locate an existing journal by folder, date format, and target heading. | <img src="./assets/readme/readme-mobile-journal-assist.png" alt="Journal assist mode settings" width="240" /> |
| **AI polish and add-on processing**<br>Open “AI polish” from a note's content action menu to apply or create polish profiles, extract Todos, or generate titles. | <img src="./assets/readme/readme-mobile-polish-settings.png" alt="AI polish and add-on actions" width="240" /> |
| **Todo notes**<br>Control automatic collection, note location, display size, and line-end task actions. | <img src="./assets/readme/readme-mobile-todo-settings.png" alt="Todo note settings" width="240" /> |
| **Audio bar menu**<br>Adjust playback speed, transcribe this audio, or delete the recording; the audio file is kept while the note still references it. | <img src="./assets/readme/readme-mobile-audio-menu.png" alt="Audio bar action menu" width="240" /> |
| **Mobile Audio queue**<br>Review cancelled, no-speech, missing-note, and orphan-attachment states on mobile. | <img src="./assets/readme/readme-mobile-management.png" alt="Mobile Audio queue" width="240" /> |

## 7. Resojot CLI (Testing feature)

Codex, Claude Code, and other external agents can call Resojot through the official Obsidian CLI. An agent can check the current environment and plugin capabilities, start or stop recordings, process existing audio in the vault, query, retry, or cancel jobs, and retrieve result notes and artifacts. It can also read storage and polish settings, inspect local transcription status, read and update the terminology dictionary, audit the Audio queue, and preview a bounded segment from a selected recording.

Before changing settings, restoring notes, retrying tasks, or cleaning up items, Resojot generates an exact plan. The agent needs to explain the plan and impact to the user and submit it only after confirmation; before execution, Resojot checks again whether the target objects or settings have changed.

- Requires Obsidian desktop 1.13.0+ (the plugin minimum) with **Settings → General → Command line interface** enabled (the CLI feature itself is available from 1.12.7+); Obsidian and the target vault must stay open while it is used, and CLI is unavailable on mobile
- Previewing a recording without an existing transcript may send the selected segment to the current transcription service and may incur service costs
- CLI does not expose API keys, license keys, or internal queues; its public contract and operation scope may still change during testing

Minimal capability discovery:

```shell
obsidian vault="<vault-name-or-id>" resojot
obsidian vault="<vault-name-or-id>" resojot:capabilities
obsidian vault="<vault-name-or-id>" resojot:schema command=resojot:process-audio
```

If the terminal is already inside the target vault, `vault=...` can be omitted. Treat the current `resojot:schema` output as the source of truth for command parameters.

## 8. License and Privacy

### 8.1 License status

| Status | Available features |
|:---|:---|
| Free | Recording (including computer audio), audio saving, basic Markdown notes and templates; transcription of ordinary recordings and note audio up to 5 minutes with automatic polish and title generation; manual polish and todo extraction on existing transcripts; using existing polish profiles. Computer audio can be recorded, but its transcription requires a license |
| 🔒 License required | Transcribing recordings beyond 5 minutes, computer-audio and imported-audio (including Bilibili links) transcription, desktop dictation, real-time transcription, live translation, enabling local transcription and downloading its engines and models, Todo collection, speaker labeling, and managing polish profiles |

- To get a license key, search RedNote for **焦应行**
- License keys are verified locally through signature validation; license duration and supported versions are shown in the plugin's License details

### 8.2 Data and storage

| Data | Stored in |
|:---|:---|
| 🎙️ Audio files and Markdown notes | Your Obsidian vault (local) |
| ⚙️ Plugin settings, dictionary, license state, and pending task state | Local Obsidian plugin data |
| 🔑 Provider API keys, polish API keys, and license key | Obsidian SecretStorage, separated by device and vault |

- Resojot does not include client-side telemetry
- If you enable cloud transcription or cloud polish, the processed audio or text will be sent to your configured provider
- An exported dictionary Markdown file is a plain-text transfer file that may be read by sync, backup, or search tools; import requires confirmation and never silently replaces the active dictionary

> [!CAUTION]
> Do not publish `.obsidian/plugins/resojot/data.json`. It may contain settings, queue state, license state, and legacy provider credentials from older versions.

### 8.3 Network use disclosure

- **Update check at startup**: Queries the latest version once. `raw.githubusercontent.com` first, then `data.jsdelivr.com`, then mirrors `gh-proxy.com`, `ghfast.top`, and `wget.la` only if needed. Reads only the version number for notifications; the plugin never downloads or installs updates by itself. Updating is your choice via the official Community Plugins directory, BRAT, or GitHub Releases.
- **Fetching speaker recognition components** (Settings → Tools → Speaker recognition, manual click): Downloads models and runtime components from this plugin's Releases page on `github.com` (about 38 MB, once per vault), with `gh-proxy.com`, `ghfast.top`, and `wget.la` as mirrors and `hf-mirror.com` for models. Sources are tried in parallel, the first to finish wins, and each file is hash-verified.
- **Fetching local transcription engines and models** (Settings → More → Local transcription service, manual click): Engines download from this plugin's Releases page on `github.com`, with `gh-proxy.com` and `ghfast.top` as fallbacks; desktop models and phone language packs download from `huggingface.co`, with `hf-mirror.com` as a fallback; the runtime used for phone punctuation comes from `cdn.jsdelivr.net`. Every downloaded file is SHA-256 verified.
- **Cloud transcription / cloud polish** (automatic once a provider is configured): Sends audio or text to the provider endpoint you set in Settings; no relay server is involved. See section 3 for the provider list.

Beyond the list above, the plugin connects to no other remote services: no telemetry, analytics or ads. The mirrors and fallback sources only serve the same public files, improving download success on restricted networks.

### 8.4 File write locations

- **Audio files, Markdown notes, dictionary exports**: Written to folders you configure inside the vault; when you use the feature.
- **Diagnostic reports**: Written to the vault root, filename starting with "Resojot 诊断报告"; only when you generate one.
- **Transcription temp files, rolling diagnostics, Todo metadata, iOS key mirror** (iOS only, after your consent): Written to the hidden in-vault folder `.resojot-temp/`; when you use the feature, and recreated automatically if deleted.
- **Dictation helper (Windows, .exe) and computer-audio recording helper (macOS)**: Written to the in-vault plugin folder `.obsidian/plugins/resojot/`; on first use of dictation or computer-audio recording and on helper updates. The helpers are bundled with the plugin and hash-verified before being written.
- **Local transcription engines and models (desktop)**: Written **outside the vault** to the user data directory `%LOCALAPPDATA%\Resojot\local-asr` (Windows) or `~/Library/Application Support/Resojot/local-asr` (macOS); written when you click download in Settings, and the folder can be deleted if you remove the models or stop using them. Phone models live in the plugin's local cache and are not written to the vault.

Except for the local transcription engines and models, everything the plugin writes stays inside your vault.

### 8.5 Release file note

- The plugin is distributed as closed source. To protect the licensing mechanism from being located and cracked, release files are minified and lightly obfuscated at packaging time; this only guards the license-verification logic — it does not hide features and collects no data.
- The plugin contains no third-party analytics, reporting or advertising components.

## 9. Feedback and Support

- Setup guides, free API guides, and usage tips: [Resojot 应声记 knowledge base](https://my.feishu.cn/wiki/WvpJwybn6iOJXUkCiODcs1d0nIe)
- Bugs, reproducible issues, and feature requests: [GitHub Issues](https://github.com/jiaoyingxing/resojot/issues)
- Community and product updates: search RedNote for **焦应行**

## 10. License

- Distributed as a closed-source plugin
- This plugin includes the following third-party open-source components; each retains its original license and copyright:
  - [mediabunny](https://github.com/Vanilagy/mediabunny) 1.66.5 — Mozilla Public License 2.0 (MPL-2.0). The library source is not modified; the build only bundles and minifies it. Its source code is available from the upstream repository above.
  - [@noble/ed25519](https://github.com/paulmillr/noble-ed25519), [@noble/hashes](https://github.com/paulmillr/noble-hashes) — MIT License
  - [fflate](https://github.com/101arrowz/fflate) 0.8.3 (vendored, trimmed gzip decompressor) — MIT License, Copyright (c) Arjun Barrett
  - [onnxruntime-web](https://github.com/microsoft/onnxruntime) — MIT License, Copyright (c) Microsoft Corporation
  - [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) 1.13.2 — Apache License 2.0. The local transcription engine (native desktop and WASM phone builds)
  - [ONNX Runtime](https://github.com/microsoft/onnxruntime) — MIT License, Copyright (c) Microsoft Corporation. Used by the desktop local engine and the phone punctuation runtime
  - Local transcription models: Paraformer-zh-small (Apache-2.0, upstream iic; ONNX conversion by crazyant), CT-Transformer punctuation (Apache-2.0, upstream iic), and Moonshine tiny (MIT, Useful Sensors) — downloaded by the plugin from their publishers on first use; this repository does not redistribute the model files
- Full licenses, sources, and modification notes for the local transcription engines and models ship with each release as `THIRD-PARTY-NOTICES.md`
- Full MIT License text:

  Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

  The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

  THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

- Speaker recognition models come from each publisher's public release; their licenses and terms follow the publisher's documentation
- Installation and updates are available through Obsidian Community Plugins, BRAT, or GitHub Releases
- See [LICENSE](./LICENSE)
