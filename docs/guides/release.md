# 桌面版发布

[发布工作流](../../.github/workflows/release.yml) 在推送正式版本标签时复用 macOS 和 Windows CI。两个平台都成功后创建 GitHub Release 草稿，公开发布由维护者确认。

## 准备版本

1. 修改 `pubspec.yaml` 的 `version`，例如 `0.1.0+1`。每次发布递增构建号，标签不含构建号。
2. 在 [更新日志](../../CHANGELOG.md) 顶部添加 `## v0.1.0` 形式的标题。正文写变化、安装说明和已知限制。工作流取第一节作为发布说明。
3. 按 [README](../../README.md#从源码运行) 执行检查。首版以 [Schema 1](../../drift_schemas/drift_schema.json) 为基线，后续结构变更需保留旧快照并验证迁移，见[数据模型](../architecture/data-model.md)。
4. 将变更合入 master，确认待发布提交的两平台 CI 通过、工作区干净且 HEAD 指向该提交。为该提交打标签并推送，例如：

```bash
git tag -a v0.1.0 -m "Mochi Player v0.1.0"
git push origin v0.1.0
```

## 验收草稿

在 [Releases](https://github.com/sen-to/mochi_player/releases) 下载草稿中的两个 ZIP 和 SHA256SUMS.txt，在同一目录执行 `shasum -a 256 -c SHA256SUMS.txt`。

- macOS 检查签名、公证状态和实际支持的架构，确认下载后的应用能启动。Windows x64 在无开发工具的环境完整解压，检查 DLL 和运行库。
- 验证首次启动、添加本地 / WebDAV / SMB 媒体源、扫描、播放、切换字幕和音轨、小窗、退出后续播。升级时复查收藏、凭据和播放进度。
- 检查日志和包内文件无个人配置、密钥或开发数据库。核对随包原生依赖、许可证声明与对应源码获取方式。
- 核对说明和附件后点击 Publish release，再检查官网与 README 下载入口。已公开版本需要修复时发布新版本，不移动旧标签。
