# Windows 更新日志

## Unreleased

升级文件接收和请求解析依赖，修复 Multer、body-parser 与 qs 的生产依赖漏洞；Windows 安装包尚未构建。

旧预览生命周期测试在最小化前主动显示并聚焦窗口，保留最小化后停止预览的原有断言。

共享原生 Markdown S 全屏切换增加操作防重入；macOS 等待系统完成窗口切换后退出。Windows 行为需以本平台验证为准。

补充原生 Markdown S 专注模式的 Windows CI 运行截图，记录全屏与返回笔记状态及对应运行提交；本轮 Windows、macOS、Android 和平台元数据 CI 全部通过。源码尚未发布。

共享 Markdown S 全屏退出会等待 macOS 原生窗口切换完成；超时提示可重试，Windows 行为保持现状。

稳定旧版 Markdown S 预览最小化测试，等待窗口状态完成切换；运行行为不变。

修复多页笔迹自动保存失败后的重试，保留未写入页面与期间的新笔迹，文档切换等待保存结果。

- 同步共享集成线 6388245 到 Windows 测试线，包含已在 Windows CI 和本地打包验证的原生 Markdown S 与 AI 表达路由；本分支根 README 改为 Windows 专属入口，不修改已发布版本或下载。

## 1.1.0-beta.4

沿用此前已发布制品；[版本说明](releases/1.1.0-beta.4.md)。
