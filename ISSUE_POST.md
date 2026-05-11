大家好，我做了一个 UFI-TOOLS 用的本地 RSS 阅读器插件，主要是给随身 WiFi 上轻量跑 RSS 服务用。

这个插件是我用 Codex 辅助开发的。之前试过 FreshRSS，但是在我的设备环境里 PHP session/cookie 一直不稳定，所以换成了更轻的 yarr。yarr 是单文件 Go 程序，SQLite 存储，不需要 PHP、MySQL 这些环境。

功能大概是：

- 一键安装/修复 yarr
- 启动、停止、重启
- 打开 Web 面板
- 开机自启
- 日志查看
- 导入 OPML
- 默认每 60 分钟自动刷新文章

默认面板地址：

`http://192.168.0.1:8090/`

我也把自己正在用的 OPML 订阅源一起放到了仓库里，大家喜欢的话可以直接导入，或者换成自己的 OPML。

仓库地址：

https://github.com/GACN/ufi-tools-yarr-rss-plugin

Release 下载：

https://github.com/GACN/ufi-tools-yarr-rss-plugin/releases/tag/v1.0.0

直接下载 `Yarr本地RSS插件.txt`，在 UFI-TOOLS 后台导入 TXT 插件就可以用。
