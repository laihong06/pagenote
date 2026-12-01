# 桌面笔记保存冲突修复验证

编辑同一页笔记时，另一处写入可能先完成。旧版底栏提示草稿已备份，但点“查看保存冲突”时，对话框因被嵌在已关闭的雨课堂对话框内而不可见。修复后可以并排查看草稿和已保存内容，选择重新载入保存版本。原草稿仍可从本页历史找回。

## 操作过程

1. 在空白测试配置里导入合成 Markdown，在第一页输入草稿。让另一写入者先成功保存。
2. 点击底栏“查看保存冲突”。修复前停在阅读器。修复后显示两份内容和恢复按钮。
3. 点击“重新载入已保存内容”。右侧显示另一写入者的版本，底栏提示可到历史找回草稿。回归同时从历史接口读取原草稿，核对内容并验证之后仍可切页和继续编辑。

## 原始运行截图

修复前运行源码对应上游共享 beta `7a30c2ceb1bb7a9d8bcb254150bd502acd9ecfad`。修复后运行源码对应 `50cf199c271199ad006a69b4e53d76d2558f5caa`。同一套测试在各平台使用相同的合成材料、独立用户目录和浅色中文界面。截图为 Electron 应用窗口的原始内容区。

| 平台与环境 | 1. 点击后仍在阅读器 | 2. 修改后显示冲突对照 | 3. 重新载入完成 |
| --- | --- | --- | --- |
| macOS 26.5.1 (25F80)，Apple Silicon，2880 × 1664，Retina 2×，Electron 44.7.2 | [改前](../macos/guide/images/save-conflict/before.png) | [改后](../macos/guide/images/save-conflict/after.png) | [结果](../macos/guide/images/save-conflict/resolved.png) |
| Windows x64，系统构建 10.0.26100.33828，GitHub 托管运行器，1008 × 654，1×，Electron 44.7.2 | [改前](../windows/guide/images/save-conflict/before.png) | [改后](../windows/guide/images/save-conflict/after.png) | [结果](../windows/guide/images/save-conflict/resolved.png) |
| Ubuntu 22.04.5 LTS x64，GitHub 托管虚拟机及 Xvfb，1440 × 931，1×，Electron 44.7.2 | [改前](../linux/guide/images/save-conflict/before.png) | [改后](../linux/guide/images/save-conflict/after.png) | [结果](../linux/guide/images/save-conflict/resolved.png) |

Windows 和 Linux 的 1× 由截图中固定最大宽度 570 CSS 像素的对话框，与原图对应像素范围对照确认。Linux 采集环境安装 Noto CJK 字体以显示中文。两组 CI 对照只替换应用的 `index.html` 并重新构建，使用同一组当前测试前置和断言。修复前的窗口截图在可见性断言失败前取得。

- Windows CI 修复后完成整项 `node tests/note-conflicts.mjs`。修复前的断言得到 hidden。[运行记录与原始对照](https://github.com/obroccolio/pagenote/actions/runs/46684498984)
- Linux CI 修复后完成同一项回归。修复前同样得到 hidden。[运行记录与可读中文原图](https://github.com/obroccolio/pagenote/actions/runs/46685359800)
- macOS 本机完成 `npm run test:platforms` 和 `npm test`，其中保存回归覆盖并发保护、草稿历史、失败重试、重开恢复和中英文保存状态。

本记录覆盖开发源码和上述运行路径。维护者界面审查、安装包及公开发行另行记录。
