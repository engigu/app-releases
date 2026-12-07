# App Releases

统一公开安装包发布与版本清单仓库，集中托管多个私有项目的 Release 产物与版本元数据。

## 应用列表

| 应用 | Tag 前缀 | 版本清单 | 下载入口 |
| :--- | :--- | :--- | :--- |
| **openML** | `openml-` | `manifests/openml.json` | [查看 openML 版本](https://github.com/engigu/app-releases/releases?q=openml-) |
| **WebViewBliTvLive (WVBTV)** | `wvbtv-` | `manifests/wvbtv.json` | [查看 WVBTV 版本](https://github.com/engigu/app-releases/releases?q=wvbtv-) |
| **WebViewTV (webtv)** | `webtv-` | `manifests/webtv.json` | [查看 WebViewTV 版本](https://github.com/engigu/app-releases/releases?q=webtv-) |

## 清单字段说明

各应用每次发版时由 CI 自动更新 `manifests/<app>.json`：

```json
{
  "app": "webtv",
  "version": "v1.6.1",
  "tag": "webtv-v1.6.1",
  "fileName": "WebViewTvLive-v1.6.1.apk",
  "downloadUrl": "https://github.com/engigu/app-releases/releases/download/webtv-v1.6.1/WebViewTvLive-v1.6.1.apk",
  "sha256": "...",
  "updatedAt": "2026-12-07T09:15:00Z"
}
```
