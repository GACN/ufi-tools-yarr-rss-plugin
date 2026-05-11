# UFI-TOOLS Yarr RSS Plugin

一个给 UFI-TOOLS 随身 WiFi 后台使用的本地 RSS 阅读器插件。

它不使用 PHP，也不需要 MySQL。插件会下载并运行 [yarr](https://github.com/nkanaev/yarr) 的 Linux ARM 二进制，使用 SQLite 保存数据，默认监听 `8090` 端口。

## 文件

- `Yarr本地RSS插件.txt`: UFI-TOOLS 插件文件，直接在后台 TXT 插件里导入。
- `feeds_2026-05-09.opml.xml`: 我自用的 OPML 订阅源，可选导入。
- `ufi-tools-yarr-rss-plugin.zip`: 打包文件。

## 功能

- 安装/修复 yarr
- 启动、停止、重启
- 打开面板
- 开机自启
- 查看日志
- 导入 OPML
- 默认每 60 分钟自动刷新文章

## 默认路径

- 数据目录: `/data/yarr`
- 默认端口: `8090`
- 面板地址: `http://192.168.0.1:8090/`
- 默认 OPML 路径: `/storage/emulated/0/Download/feeds_2026-05-09.opml.xml`

如果你的 OPML 文件不在这个路径，可以先在面板里手动导入，或者把文件放到对应路径后再点插件里的“导入OPML”。

## 使用方法

1. 下载 `Yarr本地RSS插件.txt`。
2. 在 UFI-TOOLS 后台导入 TXT 插件。
3. 点“安装/修复Yarr”。
4. 安装完成后点“打开面板”。
5. 需要开机启动时点“开机自启”。

## 说明

这个插件是我用 Codex 辅助开发的，主要目标是轻量、本地可用、少依赖。FreshRSS 在我的随身 WiFi 环境里 PHP 会话和 cookie 配置一直不稳定，所以换成了 yarr 这种单文件服务。

