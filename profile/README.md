# FuckAPPX

把闭源 macOS 应用处理成离线可用、更新锁死的版本。

## 仓库

- 仓库名：`Fuck<AppName>`（如 `FuckArcZip`、`FuckLiteBar`）。
- 版本标签：`v<上游版本>`，与上游软件版本对齐（如 `v1.3.0`）。
- 发版分支：`main`。

## 发布二进制命名

处理好的二进制统一命名：

```
<AppName>-<版本>-<Build>-fuck.<扩展名>
```

例：`ArcZip-1.3.0-515-fuck.dmg`（ArcZip 1.3.0，build 515）。

- `<AppName>`：上游应用名，大小写保持官方写法（ArcZip、LiteBar）。
- `<版本>`：上游 `CFBundleShortVersionString`（如 `1.3.0`）。
- `<Build>`：上游 `CFBundleVersion`（如 `515`）。
- 后缀固定 `-fuck`；`-static` 等旧名称不再使用。
- 每次发版附 `SHA256SUMS`、`checksums.txt`（两者内容相同，列出全部附件）。
- 原始安装包、备份、日志、密钥不入库、不挂 Release。

## 发版规则

1. 取上游最新官方安装包，记录版本 / Build / 主程序 SHA256。
2. 校验原版后应用静态修订补丁，重新签名。
3. 打包二进制并计算 SHA256，更新仓库 `CHANGELOG.md`、`README.md`。
4. 本地手动执行 `gh release create v<版本>` 上传附件并设为 latest。
5. **不使用 GitHub Actions 发版**：release 工作流已移除，tag 推送不触发任何发布流程；Actions 只用于 Pull Request 检查和手动触发，不在 push / tag 时自动消耗额度。
6. Release 标题为 `v<版本>`，正文取自仓库 `CHANGELOG.md` 对应版本的段落。

## 处理原则

- 优先静态修订：把补丁直接写入二进制并重新签名，不注入 dylib。
- 更新必须锁死：移除更新源（feed URL、更新公钥、检查间隔），禁用「检查更新」入口，不留下可下载安装新版的路径。
- 只重签改过的组件（主程序、XPC 等）；Sparkle、FinderSync、QuickLook 等嵌套组件保留官方签名。
- 每个上游版本单独核对偏移，不跨版本复用；未核对的新版本一律不发。
