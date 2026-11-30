# Markdown S 原生交互与保存

这是开发分支功能，公开 beta.4 安装包尚不包含。本轮截图和差距分析见 [逐模块审查](../../markdown-s/VISUAL-REVIEW.zh-CN.md)，数据格式见 [原生规范](../../markdown-s/NATIVE-MARKDOWN.zh-CN.md)。

本页沿用已有 Windows 操作记录和截图，原始基线、环境和工作区修改情况见[采集来源](capture.md)；本轮作者没有 Windows 主机，不将以下既有验证写成本轮重跑。当前原生能力仅为 `genetic-lab` 模板。

1. 在开发目录运行 `npm run demo:markdown-s`，打开独立原生示例项目。
2. 直接操作基因、采样滑块、种群、轮盘、交叉、变异概率和代际图表，不需要点“运行 HTML”。
3. 三维染色体也由 PageNote 直接绘制：拖动、点击基因或暂停／继续。
4. 修改自动进入当前 Markdown。等待“已保存到本地”，或使用软件原有保存操作；无需另存 HTML。
5. 关闭并重新打开项目，组件参数和状态继续保留。可展开“Markdown 数据”查看当前持久化数据。
6. 通过原有“导入笔记”选择提供的遗传算法实验室 HTML，可转换为原生模板；自定义网页尚不支持通用转换。

## 专注模式的 Windows 运行记录

在示例组件上点击“专注作品”进入全屏，再点击“返回笔记”回到阅读与笔记双栏。CI 操作随后继续点击基因并修改采样位置，确认状态写回原 Markdown 文件；完整测试和运行来源见 [采集记录](images/fullscreen-transition/provenance.json)。下图是同一组顺序操作的全屏和退出后截图。

![Windows 原生 Markdown S 专注模式全屏](images/fullscreen-transition/fullscreen-active.png)

![Windows 退出专注模式后返回笔记](images/fullscreen-transition/returned-to-note.png)

示例：[原生 Markdown](../../../../examples/markdown-s-native.md)。所有示例和临时配置位于仓库 tmp 内，不覆盖已有笔记。

示例：[原生 Markdown](../../../examples/markdown-s-native.md)。演示脚本的临时项目和配置位于仓库 tmp 内，不覆盖已有笔记。
![原生 SVG](images/markdown-native/native-svg.png)

![原生 Canvas](images/markdown-native/native-canvas.png)

![原生代际图表](images/markdown-native/native-chart.png)

![原生三维染色体](images/markdown-native/native-three.png)

旧 [HTML 沙盒截图](images/markdown-s/provenance.json) 只是历史原型记录，不能作为原生交付证据。
