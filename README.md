# 快手TV · 公网更新仓库（kuaishoutv-updates）

这是「快手TV（`com.kuaishoutv.tv`）」的公开更新服务器：不运行后端进程，只放版本清单 `latest.json`、历史记录和签名 APK，客户端通过 GitHub / jsDelivr / gh-proxy 多线路读取并下载更新。

- **下载页（Releases）**：<https://github.com/wangyi81/kuaishoutv-updates/releases>
- 最新版 v2.5.28：<https://github.com/wangyi81/kuaishoutv-updates/releases/tag/v2.5.28>
- 更新清单：<https://raw.githubusercontent.com/wangyi81/kuaishoutv-updates/main/latest.json>
- 仓库地址：<https://github.com/wangyi81/kuaishoutv-updates>

## 文件结构

| 文件 | 说明 |
|---|---|
| `latest.json` | 客户端读取的更新清单（版本号、大小、SHA-256、APK 路径、下载线路、更新日志） |
| `history.json` | 历史版本记录 |
| `apk/kuaishoutv-<版本>.apk` | 每个版本的已签名安装包 |
| `apk/kuaishoutv-latest.apk` | 始终等于最新版，固定下载链接 |
| `.github/workflows/publish-kuaishoutv.yml` | 云端发布工作流：下载 APK → 校验 → 更新清单/历史 → 推送 → 建 Release |

## 更新方式

客户端启动时自动请求公网 `latest.json`，或在「设置 → 关于与更新 → 检查更新」手动检查；发现 `versionCode` 更高时弹更新窗，从多条镜像依次下载，校验文件大小和 SHA-256 后直接调起系统安装器。

> 第一次需要手动安装带新更新地址的 v2.5.28；之后新版本发布到本仓库后，应用内检查更新即可直接下载安装。
