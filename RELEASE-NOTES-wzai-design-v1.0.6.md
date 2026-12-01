## 玩赚AI设计工作台 v1.0.6（内置渠道版）正式发布

玩赚 AI 设计工作台（无限画布）1.0.6 正式版，覆盖 Windows / Linux / macOS（x64 与 arm64）。

### 主要更新

- **修复 Gemini / Nano Banana 2.1 通过 LiteLLM 及自定义网关出图 4K 失效问题**：
  - LiteLLM 网关（`custom openai` + `gemini` 提供商，含 `drop_params`）在 `/images/generations` 与 `/images/edits` 下会丢弃 `quality` 并校验 `imageConfig`，现与官方字段同步传入 `imageConfig: { imageSize, aspectRatio }`，并在比例选择 `auto` 时同样确保下发 `imageConfig`，解决选择 4K 仍退回 1K 的问题；
  - 大小写归一化 Gemini 图像档位解析（`"4k"` / `"4K"` / `"2k"` / `"512px"`），区分 `gemini-2.5-flash-image` / `nano-banana` 的 1K 档位能力；
  - 兼容 Gemini Interactions API `Api-Revision: 2026-05-20` 的 `steps[]` / `outputs[]` 出图解析，保留 `chat` 图像协议的 `imageConfig` 及 `generateContent` `googleSearch` 联网搜索支持。
- **优化上游配额与错误分类提示**：
  - 精确识别 HTTP 402 / `credits depleted` / `prepayment credits` / `payment required` 等额度耗尽错误并给出明确充值提示；
  - 修复 LiteLLM 返回模型名含 `gemini-3.1-flash-image` 时被误判为「缺少参考图」的问题。

### 安装包

| 系统 | 安装包 |
| --- | --- |
| Windows x64 | `Wanzhuan-AI-Design-Setup-1.0.6-x64.exe` |
| Linux x64 | `Wanzhuan-AI-Design-1.0.6-linux-x86_64.AppImage`（零 `libfuse2` 依赖） |
| Linux arm64 | `Wanzhuan-AI-Design-1.0.6-linux-arm64.AppImage`（零 `libfuse2` 依赖） |
| macOS Intel | `Wanzhuan-AI-Design-1.0.6-macos-x64.dmg` |
| macOS Apple Silicon | `Wanzhuan-AI-Design-1.0.6-macos-arm64.dmg` |

### 校验值（SHA-256）

```
bac79b1cfbfdbfc21cb7d28772e8a16250a262da59beb00d17dbbc37e015a28c  Wanzhuan-AI-Design-Setup-1.0.6-x64.exe
ee6baeaa6941c2fc63f7853e607a3b1f03090d1f9bad3b8ab30b1bdb951d4bcd  Wanzhuan-AI-Design-1.0.6-linux-x86_64.AppImage
39167b9dc50cbe24e4bf8dbf27b288d537d1cbadf01e68e9fe0676fc22b1089f  Wanzhuan-AI-Design-1.0.6-linux-arm64.AppImage
06f271dd7ad8e0b0098928e9cb2db3b3f255653919f07a6fafb5d5af604001bc  Wanzhuan-AI-Design-1.0.6-macos-x64.dmg
6a1d587be34fa649d0c4ce9a322c81fdf2fa74547167eaffae1829d20e54a526  Wanzhuan-AI-Design-1.0.6-macos-arm64.dmg
```

每个安装包同时附有 `.sha256` 文件，供升级入口自动校验使用。