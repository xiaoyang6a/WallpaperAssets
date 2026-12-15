# WallpaperAssets

修仙桌面壁纸（XianxiaDesktopWallpaper）的远程资源仓库。GitHub 与 Gitee 两个仓库内容保持一致，程序检测更新时同时请求两个源，两者都可用时优先 Gitee。

## 结构

- `manifest.json` —— 资源清单：每个资源的 id、名称、版本、大小、SHA-256 与双源下载地址。
- `Wallpapers/` —— 资源 ZIP 包（游戏主题包，单包不超过 5MB）。

## 新增资源

1. 把 ZIP 放入 `Wallpapers/`，计算 SHA-256 与文件字节数。
2. 在 `manifest.json` 的 `wallpapers` 数组追加条目，`sources.github` 与 `sources.gitee` 分别填两个仓库的 raw 下载地址。
3. 提交并推送到两个远端，确认两边内容一致。
