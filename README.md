# WallpaperAssets

修仙桌面壁纸（XianxiaDesktopWallpaper）的远程资源仓库。GitHub 与 Gitee 两个仓库内容保持一致，程序检测更新时同时请求两个源，两者都可用时优先 Gitee。

## 结构

- `manifest.json` —— 资源清单：每个资源的 id、名称、版本、大小、SHA-256 与双源下载地址。
- `Wallpapers/` —— 资源 ZIP 包（游戏主题包，单包不超过 5MB）。
- `host-manifest.json` —— 宿主程序更新清单：版本、更新包大小与 SHA-256、文件列表与双源下载地址。
- `HostUpdates/` —— 宿主程序更新累计包 `host-update-<version>.zip`（仅保留最新版，发布时自动清理旧包）。

## 新增资源

1. 把 ZIP 放入 `Wallpapers/`，计算 SHA-256 与文件字节数。
2. 在 `manifest.json` 的 `wallpapers` 数组追加条目，`sources.github` 与 `sources.gitee` 分别填两个仓库的 raw 下载地址。
3. 提交并推送到两个远端，确认两边内容一致。

## 宿主程序更新包发布

宿主程序（月亮壁纸引擎 / Moon Wallpaper Engine）的更新包同样由本仓库分发，采用**仓库内 raw 直链**，无需 Release：

1. 在开发机运行 `DesktopWallpaper\tools\host-update.ps1 -Version <版本> -Notes "<更新说明>" -Push`。
2. 工具自动完成发布、自固定基线（v0.1.0）的累计更新包与 `host-manifest.json` 生成、提交本仓库并推送双远端。
3. 客户端「检查程序更新」从双源读取 `host-manifest.json`，下载 `HostUpdates/host-update-<version>.zip` 后文件级替换到安装目录。

详见 `DesktopWallpaper\docs\Six\25-宿主程序更新-文件级替换.md`。首个完整安装包（v0.1.0）由开发者自行分发，不在本仓库。
