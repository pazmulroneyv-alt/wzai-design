## 玩赚AI设计工作台 v1.0.5（内置渠道版）正式发布

玩赚 AI 设计工作台（无限画布）1.0.5 正式版，覆盖 Windows / Linux / macOS（x64 与 arm64）。

### 主要更新

- **无限画布大规模节点性能与交互重构（Phase 1 + Phase 2）**：
  - 引入视口空间索引裁剪（`CanvasSpatialIndex`），仅挂载视口及缓冲区内的画布节点，百级以上大规模项目保持高帧率缩放与平移；
  - 新增 2D Canvas 连线渲染层（`CanvasConnectionsCanvas`）替换大 DOM SVG 连线节点，并优化高缩放倍/远距浏览下的 LOD 降级渲染；
  - 缩略图与视频封面缓存（`video-poster.ts`）、视频播放实例池管控（最多 4 个并发 `<video>`），降低内存与解码压力；
  - 按项目分桶存储与旧版数据自动迁移，保障历史画布无缝升级；
  - 修复指针捕获导致框选结束后 `selectionBox` 残留及选中工具栏未弹出的交互问题。
- **Linux `.AppImage` 零 `libfuse2` 改造**：
  - 全架构（`x86_64` / `arm64`）切换为静态 `static-pie` FUSE3 `type2-runtime`，Debian 13 / Ubuntu 24.04+ 等无 `libfuse2` 发行版无需额外装库即可直接双击运行；
  - Linux 安装包统一精简为 `.AppImage`（不再提供 `.deb`）。

### 安装包

| 系统 | 安装包 |
| --- | --- |
| Windows x64 | `Wanzhuan-AI-Design-Setup-1.0.5-x64.exe` |
| Linux x64 | `Wanzhuan-AI-Design-1.0.5-linux-x86_64.AppImage`（零 `libfuse2` 依赖） |
| Linux arm64 | `Wanzhuan-AI-Design-1.0.5-linux-arm64.AppImage`（零 `libfuse2` 依赖） |
| macOS Intel | `Wanzhuan-AI-Design-1.0.5-macos-x64.dmg` |
| macOS Apple Silicon | `Wanzhuan-AI-Design-1.0.5-macos-arm64.dmg` |

### 校验值（SHA-256）

```
4b4ad01419c41a049aa8acba7aef35be0ac2729885a410b1f6374df945a3de33  Wanzhuan-AI-Design-Setup-1.0.5-x64.exe
f50a1f84762d333e6e3da3e85d351b23014cc47073e5631804b2d46825b34ea6  Wanzhuan-AI-Design-1.0.5-linux-x86_64.AppImage
835a0f4952e520e08b2deaefd3e5438c3617233f9d21a9df3465b0bea21ca59d  Wanzhuan-AI-Design-1.0.5-linux-arm64.AppImage
5221e30c75de2c15e4e8687aee77f11652ecef53df35aef7ef448cd83f8ffc00  Wanzhuan-AI-Design-1.0.5-macos-x64.dmg
266a8cd23cbc7bc1b60adadfc4deb6526a5f61dc065e33ee7355c2fa17cbf646  Wanzhuan-AI-Design-1.0.5-macos-arm64.dmg
```

每个安装包同时附有 `.sha256` 文件，供升级入口自动校验使用。
