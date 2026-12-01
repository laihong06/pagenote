# Mac 原生交互笔记的逐步操作

[教程目录](README.md) · [功能表](../features.md) · [完整环境](capture.md)

本页使用仓库自编示例 [markdown-s-native.md](../../../examples/markdown-s-native.md) 的 `genetic-lab` 模板。图形由 PageNote 在笔记 DOM 中绘制，交互数据写在原有 Markdown 围栏中。这不是通用任意脚本引擎；旧 HTML iframe 兼容功能也不作为本页的原生证据。

这些是同一 Mac 应用上的编号操作，布局与色彩未经重排。四种显示模块各有单独图片。没有给定改前的历史 Mac 画面；这里的“前／后”只表示**同一次运行的交互状态变化**。

## SVG基因

1. 在作品中点击“专注作品”。
2. 初始编码为 `100001010000`。
3. 点击“基因 1”，该位由 1 变 0，编码变为 `000001010000`。
4. 点击“返回笔记”可退出专注模式。此用户路径在本轮实际操作成功。

![SVG 操作前](images/markdown-native/native-svg-before.jpg)

![点击基因 1 后](images/markdown-native/native-svg-after.jpg)

## Canvas采样

通过“03 适应度地形”章节定位，调整“采样位置”。本轮将 50 改为 51，当前值由 22.79 变为 20.79；这表示在同一条函数曲线上换了采样点，不是模型生成结果。

![Canvas 位置 50](images/markdown-native/native-canvas-before.jpg)

![Canvas 位置 51](images/markdown-native/native-canvas-after.jpg)

## 原生数据图表

通过“07 演化记录”定位，调整“查看世代”。本轮从第 0 代切到第 1 代，最佳适应度显示由 67.22 变成 73.02。图表和数值随实际控件变化。

![图表第 0 代](images/markdown-native/native-chart-before.jpg)

![图表第 1 代](images/markdown-native/native-chart-after.jpg)

## Three.js三维课件

通过“08 三维染色体”定位。点击“继续旋转”，按钮变为“暂停旋转”；再点击暂停，按钮恢复为“继续旋转”，模型停在新的朝向。下图包含完整窗口和真正的三维绘制结果。

![三维模型初始暂停状态](images/markdown-native/native-three-before.jpg)

![开始旋转，按钮显示暂停旋转](images/markdown-native/native-three-running.jpg)

![再次暂停后的模型](images/markdown-native/native-three-after.jpg)

本轮没有验收所有拖拽／点选、GPU 丢失恢复、暂停状态重启保真或长时间资源释放。

## 保存证据和退出

实际项目的 Markdown 文件已读回并保留[保存后的自编样例](images/markdown-native/saved-notes.md)：首个基因为 0、`position` 为 51、`generation` 为 1。这里只据此确认这三个值已进入同一文件；不扩大为全部组件状态或完整重启恢复已通过。

![返回双栏笔记](images/markdown-native/native-return-to-note.jpg)

本轮仓库原有自动采集脚本在快速进入／退出全屏的等待处超时，未完成其后续自动断言；上述实际界面操作另行采集成功。这个脚本结果保留在[审查记录](https://github.com/laihong06/pagenote/blob/4b3947473e2bc1418c6345299909f6326ab7865a/docs/review/PR13-evidence-2026-10-30.md)，没有改写成自动专项全绿。

## macOS 测试线补交版本复验

2026-12-01 在 macOS 26.5.1（25F80，Darwin 25.5.0）、Apple Silicon、Node 22.23.3、Electron 44.7.2 上重新采集。运行源码 7bc1beaff7e8354b23871a5c7d018f5e98fc08dc，工作树干净。素材为独立测试目录中的合成笔记，浅色中文，内容视口 1440×833、全屏 1470×923，Retina 2×。源码应用显示公共开发版本 1.1.0-beta.5-dev.2，Mac 打包配置仍为 1.1.0-beta.5-dev.1。逐图参数见[采集记录](images/native-resubmission/provenance.json)。

- [SVG 基因](images/native-resubmission/native-svg.png)、[Canvas 采样](images/native-resubmission/native-canvas.png)、[第 40 代图表](images/native-resubmission/native-chart.png)、[拖动后的 Three.js 模型](images/native-resubmission/native-three.png)。
- [种群](images/native-resubmission/native-population.png)、[轮盘拖动及键盘选择](images/native-resubmission/native-wheel.png)、[交叉](images/native-resubmission/native-crossover.png)、[变异](images/native-resubmission/native-mutation.png)、[划动](images/native-resubmission/native-brush.png)、[GPU 诊断状态](images/native-resubmission/native-gpu-fallback.png)。

使用现有采集脚本真实操作笔记侧各组件，等待应用写入原笔记，再关闭并重启应用。脚本核对重开状态与保存值一致，且原生组件没有 iframe。原文侧全屏修复及文件读回见[历史回归](fullscreen-transition.md)。此记录不涵盖安装包签名、Intel、外部 AI 调用或长时间性能。
