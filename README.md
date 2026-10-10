# iCode++ 正式版

这里是 iCode++ 的公开安装包与自动更新源。应用源码位于独立的私有仓库；GitHub 自动生成的 `Source code` 压缩包仅包含本发布仓库的说明文件，**不是应用源码，也不是安装包**。

## 1.0.0 下载与安装

前往 [Releases](https://github.com/pigonekilo/icodeplusplus-releases/releases/tag/v1.0.0) 下载：

| 系统 | 安装包 | 校验文件 |
| --- | --- | --- |
| macOS / Apple Silicon (arm64) | `iCode++-1.0.0-macos-arm64.dmg` | `SHA256SUMS` |

退出旧版 iCode++，打开 DMG，将 `iCode++.app` 拖入 `Applications` 并替换旧版。现有用户数据保存在本机应用支持目录，覆盖 App 不会删除。安装包采用本地 ad-hoc 签名，**未经过 Apple Developer ID 签名及公证**；首次打开可能需要按 macOS 安全提示手动确认。请只从本仓库正式 Release 下载，并核对 `SHA256SUMS`。

当前正式版不提供 Windows、Linux 或 Intel Mac 安装包。旧版 Release 已归档下线，安装及升级请使用 1.0.0；不要使用旧版安装包或本仓库的源码快照。
