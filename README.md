# 番外录apk

这里是番外录 Android 版的公开公告与版本信息仓库。应用通过 GitHub 读取以下文件。

| 内容 | 入口 |
| --- | --- |
| 公告索引 | [announcements/index.json](announcements/index.json) |
| 欢迎公告 | [欢迎使用番外录](announcements/001.md) |
| 当前版本信息 | [updates/latest.json](updates/latest.json) |
| 完整更新日志 | [CHANGELOG.md](CHANGELOG.md) |
| 正式安装包 | [GitHub Releases](https://github.com/wTTcis/fanwailu-apk/releases) |

当版本信息中的 `available` 为 `false` 时，当前没有可供应用内升级的正式安装包。请仅使用此仓库的正式发布页。

## 公告

公告包含唯一编号、修订号、类型、时间、状态和 Markdown 正文。修订已发布公告时递增 `revision`，并同步更新正文和校验值。已过期或停用的公告不再显示。四种类型分别为普通、重要、维护和版本公告。

## 版本

正式安装包经过包名、版本和签名检查后上传至 Releases。确认文件可下载且大小及 SHA-256 一致后，才会更新版本信息和日志。调试安装包不通过本渠道发布。

应用的阅读记录、书库和设置保存在设备上。遇到问题时，请勿将私人内容、用户数据、账号凭据或密钥提交到公开仓库。
