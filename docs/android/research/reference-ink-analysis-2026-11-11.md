# 参考 App 笔迹实现分析（2026-11-11）

## 分析对象与证据范围

- 参考项目：维护者提供的本地 `note` 工作区。主要依据为已脱壳的 `decompiled-real/com/newskyer/paint` 和 `com/newskyer/draw` 源码，以及现有 `CODE_GUIDE.md`。
- APK：`base.apk`，包名 `com.newskyer.draw`，版本 7.0.3（142510），SHA-256 `2483e5326363a86af8677b6efcf0fc4eb3d5d0f3e0901e75dc699b49989c416b`。REA 包检查证据 `ev_c21aeabb8ed9887f3fec6b534ff23a0ffb8484ff0d4274d198b2a818bf57d157`；原 APK 有加固，业务源码取自用户已提供的脱壳结果，不是从这次 APK 静态检查中恢复。
- 分析是静态源码和有限原生函数核对。本轮没有做真机压力曲线采集、端到端延迟测量、功耗或帧率对比，也没有证明每个分支在所有设备运行。源码为反编译结果，混淆名、缺失上下文和控制流反编译错误需要谨慎；`SteelPen.java`、`BasePenExtend.java` 等本地文件末尾明确标注 60 KB 截断，不能据此重建其完整算法。
- 本报告描述 2026-11-11 的 PageNote 工作树 `1ec00a3`。当前整合修改及验收范围见[分支整合记录](../BRANCH-INTEGRATION-2026-11-14.md)。

## 总体架构

参考 App 的普通笔迹链路不是简单的“手写事件 → 一条固定粗细线条”。源码同时存在 `PenAction` 和 `FunPenAction` 两条处理路径，具体选择受画笔类型、配置和设备条件影响。可追踪到的变宽笔迹路径主要是：

1. `PanelManager` 保存画布、笔型、笔宽、颜色、缩放及动作实例；`FunPenAction.onTouch` 分发触摸，按指针管理当前正在书写的笔。
2. 对支持的轨迹，从 `MotionEvent` 读取坐标和压力，并处理历史采样；坐标从屏幕空间换算到页面/图像空间。输入还会根据条件做距离筛选，不能概括为无损保留每个原始点。
3. `FunPenAction` 创建 `SteelPen` 或 `MarkPen`，把样本送到 `BasePen.onTouchEvent`；`BasePenExtend.getVelWidth` 可见压感及固定宽度等分支。笔迹内部控制点包含 x、y 和 width。
4. 轨迹经过插值、贝塞尔处理和笔迹轮廓生成；活动笔迹使用工作画布，已有内容保存在页面材料及渲染缓存中，再按需要刷新受影响区域。
5. 抬笔后，笔迹作为材料加入页面并记录动作，供后续绘制、选择、擦除、撤销重做与保存；预测部分用于当前显示，不能直接视为真实采样。

源码入口：`paint/action/FunPenAction.java:285–425, 1104–1170`、`paint/action/PenAction.java:210–425, 538–660`、`paint/core/PanelManager.java:535–536`、`paint/drawable/FunPen.java:124–125`。

## 1. 输入、历史点、坐标与压感

- `FunPenAction` 通过 pointer id 和 action 区分笔的生命周期，限制是否接受手指书写，并有多笔输入分支；它读取 `getHistorySize()`、历史坐标、压力和历史事件时间，再将样本交给笔对象。历史点处理包含距离筛选及特定分支，不应声称所有历史点一律原样保存。
- 输入坐标经过 `toImagePosX/Y` 等坐标转换；显示阶段通过 `ShapeMatrix` 映射回屏幕。笔宽还受屏幕密度及“缩放时笔宽是否变化”设置影响。
- `ControllerPoint` 包含坐标和每点宽度；`BasePenExtend` 的 smali 可见 `getPressure`、前几个点的特殊处理、固定宽度和其他笔型分支。`NoteUserData` 包含压力灵敏度、速度灵敏度及是否使用速度曲线的设置。但因关键文件截断和混淆，不应声称已完整恢复最终宽度公式或全部笔型的效果。
- `PenAction` 中存在刷新率高于 90 Hz 时对一部分 MOVE 事件进行 13 ms 时间筛选的条件分支；这不是通用刷新率，也不能直接判断它对所有输入的最终采样率。

证据：`paint/action/FunPenAction.java:345–425`；`paint/action/PenAction.java:210–305, 538–590`；`paint/pen/ControllerPoint.java:12–20`；`paint/pen/BasePenExtend.java:2127–2320`；`paint/gson/note/NoteUserData.java:135–164, 467–468`。

## 2. 笔迹平滑、粗细及轮廓

- `PathHelp` 维护前一点、中间点、控制点及起点，用二次贝塞尔连接，抬笔时让终点到实际采样位置；对较短变化使用线段。源码默认 `midFactor=0.58`，`PenAction` 的一种路径将其设置为 `0.6`。这只是该路径的具体参数，不代表所有笔刷相同。
- `Bezier` 实现二次贝塞尔点计算，宽度在相邻节点之间插值。`SteelPenBuildHelp.calPoints` 根据相邻点方向和宽度计算笔迹两侧的顶点，说明至少有构造变宽轮廓的几何基础。
- `MarkPen` 保存并绘制填充轮廓 `mFillPath`，使用 winding 填充，绘制前按页面变换调整；首点可绘制圆形。`SteelPen` 中可见切线、外轮廓和传统三种枚举，以及 `RenderNode` 字段；由于文件截断，不能据此断言各模式的选择条件、硬件渲染缓存的生命周期或量化效果。
- 钢笔、普通笔、荧光笔、激光笔等的效果、透明度和实现分支不同。荧光笔是覆盖层混合问题，不能简单地把所有压感线段逐段以半透明叠画，否则重叠处容易变深。

证据：`paint/utils/PathHelp.java:35–55, 123–180`；`paint/bezier/Bezier.java:48–90, 135–177`；`paint/pen/SteelPenBuildHelp.java:53–79`；`paint/pen/MarkPen.java:438–490`；`paint/pen/SteelPen.java:94–132`。

## 3. 实时预览、预测与局部刷新

- `PenAction` 为正在绘制的轨迹使用 `workingCanvas`，生成预览路径，抬笔时把结果加入页面材料；绘制流程携带脏矩形并调用 `drawScreen(rect)`。`MaterialRender` 存在按页面、裁剪矩形及材料遍历的重绘逻辑，`PanelGlView` 存在页面 Bitmap 缓存。`PanelGlView` 虽有 Gl 命名，类本身继承普通 `View`，不能仅凭名称推断手写主链由 OpenGL 绘制。
- `PathPrediction` 明确含联想、vivo、OPPO、小米、华为/荣耀相关接口和通用算法；有设备检测和特性开关，不能推断某一个设备一定启用某一种 SDK。通用分支维护最多 9 个近期点，结合运动方向等估计尾部；有的厂商分支还处理历史点、压力和时间。
- `PenAction` 的预测尾巴画在工作画布；参考代码表明显示预测和真实轨迹是可区分的，但未对所有笔型完整验证预测点是否绝不落盘。迁移时应显式保证预测点只用于显示。
- 局部重绘、缓存与预测是不同层次的优化：前两者减少重复绘制，预测改善主观跟手感；不能把视觉预测当作系统真实延迟或实际输入数据。

证据：`paint/action/PenAction.java:288–401, 538–660`；`paint/utils/PathPrediction.java:18–75, 318–370, 458–490, 674–725`；`paint/core/MaterialRender.java:737–824, 942–968`；`paint/views/PanelGlView.java:59, 268–313, 733–742`。

## 4. 笔盒和每支笔的设置

- `PenBoxData` 是笔配置列表，记录当前激活项和笔盒位置；每项 `PenBoxPenInfo` 包含类型、颜色、宽度、透明度、子类型、是否置底、自动识形和平滑开关。
- 保存笔盒条目时获取当前笔的参数；再次使用该条目时将对应类型、颜色、透明度、子类型和宽度应用到画布。笔盒代码多处调用 `saveNoteUserData()`，而压力灵敏度/速度灵敏度属于用户设置，是否每项都能在所有启动路径恢复仍应通过重启实测。
- 这与当前 PageNote 的差别很直接：我们有滑杆和固定快捷档位，但当前 `penColor`、`penWidth` 是阅读器级单一状态，尚非独立笔槽；应用完全退出后选择恢复默认。已保存的旧笔迹自带宽度和颜色，不应因设置切换而变化。

证据：`paint/gson/note/PenBoxPenInfo.java:6–15`；`paint/gson/note/PenBoxData.java:9–14`；`draw/padActivityFeatures/PenBox.java:306–328, 340–391, 607–634, 696–727`；PageNote `android/app/src/main/java/io/pagenote/android/MainActivity.kt:566–571`。

## 5. 保存、擦除、撤销和识形

- `FunPen` 委托其内部笔对象绘制和读写；`PenAction` 在结束时把笔迹加入页面材料并记录动作。源码存在按图层/页面管理、区域测试以及擦除动作，并不能从这几处推断所有擦除是对象级还是逐点切割。
- 已查看的 `MarkPen` 存储路径将控制点的 x、y、width 以浮点数据写入，并有版本相关读取及元信息；这能证明该类有可重新构造的几何数据，不能把它推广为整个 `.note` 文件格式都已完整掌握。
- `ManagerHandler` 有 quick auto shape 和 `recogniseShape` 路由，`GraphUtils` 的 smali 包含线/箭头等几何方法及参数。由于关键处理代码不完整，仅能确认识形机制存在，不能断言其完整分类、触发时长、后台线程或保存时序。
- PageNote 当前识形采用后台执行、手势代次检查和预览，已在本地加入后台排队保存及失败回退；模拟器覆盖不等于真实平板的流畅度测量。

证据：`paint/drawable/FunPen.java:302–342, 438–448`；`paint/action/PenAction.java:350–401`；`paint/pen/MarkPen.java:343–365, 900–945`；`paint/core/ManagerHandler.java:1815–1870`；`paint/misc/GraphUtils.java:33, 2473`；PageNote `PenCanvasView.kt:443–485` 和 `MainActivity.kt:1220–1329, 1380–1417`。

## 6. 与当前 PageNote 的关键差距

| 项目 | 参考 App 可见实现 | PageNote 当前实现 | 优先方向 |
| --- | --- | --- | --- |
| 采样 | 支持历史点、压感、按条件筛选和多指针分支 | 读取当前指针历史坐标和压力，支持手写笔/橡皮 | 在真机比较高速、慢速、拐角和丢点，不盲目减少采样 |
| 平滑 | 二次贝塞尔及多种笔型的独立处理 | 中点二次贝塞尔，分段使用相邻压力平均值 | 为钢笔单独构造连续变宽轮廓，统一实时和回放 |
| 书写显示 | 工作画布、受影响矩形、材料及页面缓存 | 已完成笔迹位图缓存；活动笔迹 `onDraw` 每帧复制点并重绘整笔 | 分段增量缓存活动笔迹，只重建尾段，测长笔划与密集页帧耗时 |
| 预测 | 通用启发式及多个厂商适配 | 9 点窗口启发式预测，预测尾巴只用于显示 | 用真机轨迹评估过冲；SDK 集成须单独验证设备、API 和维护成本 |
| 笔盒 | 笔槽单独存类型、色、宽等并保存用户设置 | 单一当前色和粗细，退出后恢复默认 | 实现多笔槽持久化、独立切换；保留既有笔迹格式 |
| 缩放 | 页面变换、缓存/局部刷新 | 缩放期间可复用整页位图，特殊边界内容回退重建 | 对大量笔迹、页边和页外内容测帧时间、清晰度和内存 |
| 识形 | Handler + 图形分析，细节尚不完整 | 后台识形、预览、后台写入和失败回退 | 用手写笔测长笔划停顿，确认输入链、识别和写盘各自耗时 |

PageNote 对照代码：`PenCanvasView.kt:131–173, 177–210`；`PenStrokeSmoother.kt:19–52`；`PenStrokePainter.kt:75–120`；`PenStrokeCache.kt:13–115`；`PenPredictor.kt:15–65`。

## 7. 原有逆向说明的校正

`CODE_GUIDE.md` 把 `PaintView` JNI 门面概括为完整 native 绘图内核，但该概括不能成立于已检查的两个 APK ARM64 库。REA 检查结果：

- `libdraw_c.so` 中 `PaintView_setPenWidth`、`addPage`、`savePage` 都是直接返回 0；`touch` 有其他回调逻辑，不能据此认定完整手写渲染均在该库。证据 `ev_b96442737c20e3413879b5a1c3069eb0fd9759415a8c89e680f419f917ddb839`、`ev_2eb5c215545eba25ed884708e6c2a1d3c6a0797e34e1e36dccee15351da5f206`、`ev_62d6d772f989c677f8197c86657a78c6f6fd0e4c961e450d5c462d2050bd2449`。
- `libdraw_811.so` 的 `setPenWidth` 与 `addPage` 也直接返回 0。证据 `ev_bc75933b7277670cb4eca0b56331530edc92d1ac81fb0ec23d9da6060131213c`、`ev_4dc92bafd9c5ed865c98b852977e75b2c1f6510b9c8ab738f40c9d0978312b21`。
- 这只覆盖指定 APK、ARM64、上述函数和当前静态分析；不排除其他库、动态加载或厂商设备路径。脱壳后的 Java 源码本身清楚显示了 Canvas、笔对象、预测与页面材料链路。

## 8. 建议实施顺序与验收

1. **先测量**：同一台平板、相同 PDF 和画布尺寸，采集短笔画、长笔画、快速折返、密集笔记、缩放及识形前后的帧耗时、UI 线程任务、内存和保存耗时；分别记录显示延迟与真实输入，不用模拟器代替真机。
2. **完善笔盒**：每个笔槽保存类型、颜色、粗细与必要选项，切换和重启后恢复；旧笔迹及桌面格式不变化。
3. **优化实时笔迹**：真实采样与临时预测分离；长笔画采用可撤销的增量缓存，稳定尾段再提交，抬笔结果和重开回放一致。
4. **完善笔型**：压力曲线、速度响应、连续轮廓与透明笔分别实现，并进行固定轨迹/压感样本的像素或几何对比，确保点击、拐角、零压感和倍率变化正确。
5. **修复重载场景**：密集页缓存、页外书写、缩放、识形并发和写入失败分别压测；保持输入可响应、笔迹不可丢失。

以上是针对现有源码的设计建议，不代表已经移植、测量通过或达到参考 App 的真实体验。
