# FuckAPPX

把闭源 macOS 应用处理成离线可用、更新锁死的版本。

## 仓库

- 仓库名：`Fuck<AppName>`（如 `FuckArcZip`、`FuckLiteBar`）。
- 版本标签：`v<上游版本>`，与上游软件版本对齐（如 `v1.3.0`）。
- 发版分支：`main`。

## 发布二进制命名

处理好的二进制统一命名：

```
<AppName>-<版本>-<Build>-fuck-<fuck版号>.<扩展名>
```

例：`ArcZip-1.3.0-515-fuck-1.3.0.dmg`（ArcZip 1.3.0，build 515，fuck 版号 `1.3.0`）。

- `<AppName>`：上游应用名，大小写保持官方写法（ArcZip、LiteBar）。
- `<版本>`：上游 `CFBundleShortVersionString`（如 `1.3.0`）。
- `<Build>`：上游 `CFBundleVersion`（如 `515`）。
- `fuck-<fuck版号>`：产物自身的三段式版号，首版与上游版本一致（v1.3.0 → `fuck-1.3.0`，v1.6.6 → `fuck-1.6.6`），不能从全 0 起；同一上游版本重发产物时递增（`1.3.0` → `1.3.1` → …）。`-static` 等旧名称不再使用。
- 每次发版附 `SHA256SUMS`、`checksums.txt`（两者内容相同，列出全部附件）。
- 原始安装包、备份、日志、密钥不入库、不挂 Release。

## 发版规则

1. 取上游最新官方安装包，记录版本 / Build / 主程序 SHA256。
2. 校验原版后应用静态修订补丁，重新签名。
3. 打包二进制并计算 SHA256，更新仓库 `CHANGELOG.md`、`README.md`。
4. 本地手动执行 `gh release create v<版本>` 上传附件并设为 latest。
5. **软件版本不变时，Release 与 tag 不变，只更新产物**：不新建 Release、不改版本号；在原 Release 内删旧附件、上传新名附件（`gh release upload --clobber`），fuck 版号递增（首版 = 上游版本号，如 `1.3.0` → `1.3.1` → …），并同步更新 `SHA256SUMS`、`checksums.txt`（必要时同步 CHANGELOG / Release 正文）。
6. **不使用 GitHub Actions 发版**：release 工作流已移除，tag 推送不触发任何发布流程；Actions 只用于 Pull Request 检查和手动触发，不在 push / tag 时自动消耗额度。
7. Release 标题为 `v<版本>`，正文取自仓库 `CHANGELOG.md` 对应版本的段落。

## 处理原则

- 优先静态修订：把补丁直接写入二进制并重新签名，不注入 dylib。
- 只重签改过的组件（主程序、XPC 等）；Sparkle、FinderSync、QuickLook 等嵌套组件保留官方签名。
- 每个上游版本单独核对偏移，不跨版本复用；未核对的新版本一律不发。

### 更新锁死（每个版本发版前逐项确认）

- **全部关闭**：自动检查更新、自动下载更新、自动安装更新全部为关闭状态。
- **把链接处理掉**：移除更新源（feed URL）、更新公钥、检查间隔；「检查更新」入口（菜单项、设置页按钮、更新链接）禁用或移除，点击不能发起任何请求。
- **禁止开关点击**：自动更新开关为禁用态，不能点开，保持关闭。
- 手动检查、自动检查、后台检查、下载与安装更新都必须失败，不留下可安装新版的路径。
- 处理后要实测：点击检查更新不写检查时间（如 Sparkle 的 `SULastCheckTime`）、不发网络请求。
