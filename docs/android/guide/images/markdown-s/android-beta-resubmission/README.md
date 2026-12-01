# Android Markdown S 补交运行证据

- 平台与环境：Android 14／API 34，Android Emulator `root34`，arm64-v8a、SwiftShader，竖屏 1080 × 2400，420 dpi，浅色主题。
- 运行代码：`4b8ff0b0c65247889544ee8fab232b78522e476f` 的 Android Debug 运行文件，包名 `io.pagenote.android.debug`，版本 `1.0.0-beta.6-dev.1`。
- 采集方式：`UiAutomation.takeScreenshot()` 的完整设备屏幕。使用合成笔记和触摸，不请求外部服务。
- 八章图对应 `MarkdownSNoteRendererTest.nativeLabInteractionUpdatesOnlyItsFenceAndHtmlFenceStaysSource` 通过的运行。两张笔记面板图出自测试修正 `4f0c972bb323f95dfc80bdcec6e580788f081a78` 后的文件读回验证。主阅读器图来自 `MarkdownSMainActivity3dTest.saved3dStateSurvivesLeavingReaderAndActivityRecreation` 的独立复验。测试适配期间的 Android 运行代码相同。

## 模块与操作结果

| 模块 | 操作和可见结果 | 原图 |
| --- | --- | --- |
| Canvas 编码与种群 | 点按和拖刷后翻转多个基因位并更新染色体字符串；种群网格显示当前选中个体 | [编码](01-chromosome.png) · [种群](02-population.png) |
| Canvas 适应度地形与选择轮盘 | 移动采样滑块并拖动轮盘，继续用方向键移动选择 | [适应度地形](03-fitness-landscape.png) · [选择轮盘](04-selection-wheel.png) |
| Canvas 交叉、变异和代际图表 | 调整交叉切点与变异率，拖动到第 40 代时图表显示最佳适应度 99.97 | [交叉](05-crossover.png) · [变异](06-mutation.png) · [代际图表](07-generation-chart.png) |
| Filament 三维染色体 | 拖动旋转并暂停，旋转角与暂停状态进入 Markdown；同屏的 `mds-html` 样例仍显示源码 | [三维场景](08-chromosome-3d.png) |
| 笔记保存和重渲染 | 进入预览，改基因、滑块及三维角度，等待自动保存。重新读取项目 Markdown 后角度、基因和采样位置一致，第二页仍在原位 | [交互前笔记面板](note-panel-before.png) · [拖动后笔记面板](note-panel-after-interaction.png) |
| 手机主阅读器重开 | 切换到笔记预览，拖动旋转并等自动保存；重开时角度恢复。系统触控再次旋转和纵向滚动，预览外的界面保持稳定 | [主阅读器重开与旋转](main-activity-3d.png) |

Android 的遗传实验仅支持 `version: 1`、`genetic-lab`。这组图覆盖代表操作和项目文件读回。系统主题、无障碍和真实设备 GPU 未验收。Filament 的黑色场景底色和材质与桌面 Three.js 仍有差异。独立渲染夹具的三维章节截图中，“继续旋转”按钮在章节底部部分被裁切，笔记面板图可看到完整按钮。[Android Markdown S 范围与历史图](../../../markdown-s.md)。

## 原图校验

| 文件 | SHA-256 |
| --- | --- |
| `01-chromosome.png` | `55988a3d4883934754d5c309863d46be9ba91a4137ccb4b2157544b2cdafe848` |
| `02-population.png` | `5103f44cdd4a39f10b5f56832c0b43cb5397b1a9c922a35c2de5dbbb9acd32cd` |
| `03-fitness-landscape.png` | `4408049682bedd7b3ed76263bd80c15b9199f0375f30f911c1d95ab5bd9c112f` |
| `04-selection-wheel.png` | `65e256368a38bf6c6ad38c2302508a815f404368c855b8ff43ada835cda0d65d` |
| `05-crossover.png` | `1d278d59a62a5cad54fdfbd59f11c6dcfe3fc86101c3c2e429bac6d00d403061` |
| `06-mutation.png` | `566290d9cd9bbce5a36eba48fcd55241dc09a8350e8e0dfc0e9d9afac4f706e8` |
| `07-generation-chart.png` | `d3a4f8684b6b6656a1fb3057adde48a93feaffddebd451bd2fad3e1dcfbf40e9` |
| `08-chromosome-3d.png` | `f08e3381a5684b1b062046a2e1000a0c25279a3ab7882f3023840f00db8cad39` |
| `note-panel-after-interaction.png` | `580147a94e2a10760cc9529b79c38927c819f502d8baa5867d382b13e0265f37` |
| `note-panel-before.png` | `fc6f3ffd718ffc2a6524ca3b71ce184a8cfb47cad6fe01f94bf7948b589c6b32` |
| `main-activity-3d.png` | `f762ea944da8357ea95998e01fbcb97a0ffb2133f147389736d864f75207ecda` |
