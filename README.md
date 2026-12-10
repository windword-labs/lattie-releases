# Lattie Releases

Lattie 桌面端（Wails v3.1.0 + 进程内 Go 核心 + 内嵌前端；macOS Apple 芯片已签名 + 公证；Windows x64 未签名）的下载仓库。这里只放构建 workflow 与 Release 附件，不含源码。

- 下载：见 [Releases](../../releases)
  - 正式版 **Lattie**：`Lattie-<version>-arm64.dmg`
  - 测试版 **Lattie Beta**：`Lattie-Beta-<version>-arm64.dmg`。它是独立应用，可以和正式版同时安装、同时打开，各自更新、数据目录与本地端口（`27180` / `27181`）完全隔离
  - Windows：`Lattie-<version>-x64-setup.exe`（正式版）/ `Lattie-Beta-<version>-x64-setup.exe`（Beta）。安装包**没有代码签名**，SmartScreen 提示时点「更多信息 → 仍要运行」；per-user 安装，不需要管理员权限
- 版本号：`X.Y.Z-beta.N` 为 beta（prerelease），`X.Y.Z` 无后缀为正式版（latest）
- 校验：Release 内附 `SHA256SUMS`（mac）和 `SHA256SUMS-win`（Windows，由另一个 workflow 上传，互不覆盖）
- 应用内自动更新（Go 原生空闲静默更新器）读取 Release 附件中的 `beta-mac.json` / `stable-mac.json`（mac，指向 `.zip`）、`beta-win.json` / `stable-win.json`（Windows，指向 `-setup.exe`），请勿改名或删除

## 触发 macOS 构建（维护者）

```bash
# beta（默认，序号自动递增）
gh workflow run build-mac.yml -R windword-labs/lattie-releases
# 可选：-f source_ref=<分支/SHA> -f beta=<序号>

# stable（必须指定 version；tag 已存在会失败）
gh workflow run build-mac.yml -R windword-labs/lattie-releases -f channel=stable -f version=X.Y.Z -f source_ref=<分支/tag/SHA>
```

## 触发 Windows 构建（维护者）

`build-win.yml` 与 mac 并列，**发一个版本要两个 workflow 都跑**，用同一个 `source_ref` 和同一个版本号 / beta 序号。附件传到同一个 tag 的 Release：已存在（mac 先发）就追加，不存在就创建，不会覆盖或删除已有附件。

```bash
# beta（先跑 mac；不给 beta 序号 = 加入已有的最新 beta Release）
gh workflow run build-win.yml -R windword-labs/lattie-releases
# 可选：-f source_ref=<分支/SHA> -f beta=<序号>（win 先发或双端并发时显式给同一序号）

# stable
gh workflow run build-win.yml -R windword-labs/lattie-releases -f channel=stable -f version=X.Y.Z -f source_ref=<分支/tag/SHA>

# 只验证构建、不碰 Release：产物作为 workflow artifact
gh workflow run build-win.yml -R windword-labs/lattie-releases -f dry_run=true -f source_ref=<分支/SHA>
```
