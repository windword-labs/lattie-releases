# Lattie Releases

Lattie 桌面端（macOS Apple 芯片，已签名 + 公证；Windows x64，未签名）的下载仓库。这里只放构建 workflow 与 Release 附件，不含源码。

- 下载：见 [Releases](../../releases)
  - 正式版 **Lattie**：`Lattie-<version>-arm64.dmg`
  - 测试版 **Lattie Beta**（v0.1.0-beta.6 起）：`Lattie-Beta-<version>-arm64.dmg`。它是独立应用，可以和正式版同时安装、同时打开，各自更新、数据目录分开
  - Windows：`Lattie-<version>-x64-setup.exe`（正式版）/ `Lattie-Beta-<version>-x64-setup.exe`（Beta）。安装包**没有代码签名**，SmartScreen 提示时点「更多信息 → 仍要运行」；per-user 安装，不需要管理员权限
- 版本号：`0.1.0-beta.N` 为 beta（prerelease），`0.1.0` 这类无后缀为正式版（latest）
- 校验：Release 内附 `SHA256SUMS`（mac）和 `SHA256SUMS-win`（Windows，由另一个 workflow 上传，所以分开放）
- 应用内自动更新（electron-updater）读取 Release 附件中的 `beta-mac.yml` / `latest-mac.yml`（mac）、`beta.yml` / `latest.yml`（Windows）与 `.blockmap`，请勿改名或删除

## 触发构建（维护者）

```
# beta（默认，序号自动递增）
gh workflow run build-mac.yml -R windword-labs/lattie-releases
# 可选：-f source_ref=<分支/SHA> -f beta=<序号>

# stable（版本取源码 apps/desktop/package.json 的 version；tag 已存在会失败，需先改版本）
gh workflow run build-mac.yml -R windword-labs/lattie-releases -f channel=stable -f source_ref=<分支/tag/SHA>
```

## 触发 Windows 构建（维护者）

`build-win.yml` 与 mac 并列，**发一个版本要两个 workflow 都跑**，用同一个 `source_ref` 和同一个版本号 / beta 序号。附件传到同一个 tag 的 Release：已存在（mac 先发）就追加，不存在就创建，不会覆盖或删除已有附件。

```
# beta（先跑 mac；不给 beta 序号 = 加入已有的最新 beta Release）
gh workflow run build-win.yml -R windword-labs/lattie-releases
# 可选：-f source_ref=<分支/SHA> -f beta=<序号>（win 先发时必须给序号，且之后 mac 也要 -f beta=<同一序号>）

# stable
gh workflow run build-win.yml -R windword-labs/lattie-releases -f channel=stable -f version=X.Y.Z -f source_ref=<分支/tag/SHA>

# 只验证构建、不碰 Release：产物作为 workflow artifact
gh workflow run build-win.yml -R windword-labs/lattie-releases -f dry_run=true -f source_ref=<分支/SHA>
```
