# INTERSTELLAR 桌面版

## 当前状态

桌面前端已完成构建，8 项更新状态/发布配置测试通过。新版深黑与铂金光学图标已生成 macOS ICNS、Windows ICO 及多尺寸 PNG。桌面版直接编译当前网页的 React 界面和同一套物理/渲染代码；它不是加载在线网页的壳。公式字体、兼容渲染 workers、模型说明都随程序打包，观察功能可离线运行。

源码已提交至公开仓库 [boyuhappy2018-eng/interstellar-observatory](https://github.com/boyuhappy2018-eng/interstellar-observatory)。[0.1.0 Desktop Preview 下载](https://github.com/boyuhappy2018-eng/interstellar-observatory/releases/tag/desktop-v0.1.0-preview.1) 已公开发布，包含 Universal DMG、Windows x64 NSIS EXE、SHA256SUMS 和对应源代码。

[Desktop build checks #3](https://github.com/boyuhappy2018-eng/interstellar-observatory/actions/runs/37181012162) 两平台全部通过，构建源码为 `6fb159cdc58caf4455c65b96c3c205e867d6dfbc`。Mac 完成 DMG 挂载、ad-hoc 签名校验、arm64 / x86_64 架构检查和 8 秒启动存活检查；Windows 完成静默安装、8 秒启动存活和卸载程序退出检查。测试版缺少更新公钥导致的启动退出已修复。两平台首次生成的 Rust 依赖锁文件完全一致，已提交 `Cargo.lock`；后续构建使用 `--locked` 并缓存原生依赖。

下载完整性：

| 文件 | SHA-256 |
| --- | --- |
| `INTERSTELLAR-Observatory_0.1.0_universal.dmg` | `aaa9098d5b1cd4e798e2f6fc4bf4da6d062819b08ff9f2e11a431f95bf6410b2` |
| `INTERSTELLAR-Observatory_0.1.0_x64-setup.exe` | `45c9196e6dbf335db4382b014e99f453727f91dedc4d2ad3d8a313696282c11f` |

正式签名和自动更新尚未启用。截至 2026-10-17，仓库 Actions Secrets 为空，缺少更新签名密钥及 Apple Developer ID / notarization 凭据。测试版 Mac 采用 ad-hoc 签名，Windows 没有 Authenticode 签名，系统信任提示可能阻止普通安装。不得把这些测试安装包称为已公证正式版。

## 安装与更新设计

| 平台 | 安装文件 | 安装方式 |
| --- | --- | --- |
| macOS 12+ / Apple Silicon 与 Intel | Universal `.dmg` | 拖到 Applications |
| Windows x64 | NSIS `-setup.exe` | 当前用户安装；缺失 WebView2 时联网下载运行时 |

实际兼容性仍需原生测试确认。WebGL2 及 GPU 驱动决定是否启用主渲染器；应用继续使用网页的 AUTO / HIGH / ULTRA 质量和诊断系统，没有另行降低渲染预算。

正式版本启动后 5 秒检查更新，此后每 6 小时检查一次。小型 APP UPDATES 按钮提供手动检查、版本说明、下载进度和安装/重启。更新需用户点击安装。Tauri 在安装之前验证更新签名；网络或签名失败不应重启应用。更新重启会重置当前观察，界面明确说明这一点。开发/测试构建没有已配置的发布频道，不假装能自动更新。测试版没有嵌入正式更新公钥；首次正式版需要重新下载安装，之后才能使用同一密钥签名的更新。

## 本地开发

安装平台所需 Rust/Tauri 依赖后，在项目根目录运行：

```sh
pnpm install --frozen-lockfile
npm --prefix desktop ci
npm --prefix desktop test
npm --prefix desktop run tauri -- dev
```

`npm --prefix desktop run build` 只构建离线前端，不生成安装包。原生命令应在 `desktop` 中执行；macOS 使用 `npm run tauri -- build --target universal-apple-darwin --bundles app,dmg`，Windows 使用 `npm run tauri -- build --target x86_64-pc-windows-msvc --bundles nsis`。

## 首次 GitHub 配置

1. 独立的 **public** GitHub 仓库和完整源代码已就绪。公开 Releases 可供没有 GitHub / ChatGPT 账号的用户直接下载和更新。
2. **Desktop build checks** 已运行并生成两平台安装文件；`desktop/src-tauri/Cargo.lock` 已取回、比较并提交。工作流还会挂载 Mac DMG、检查两种架构及 ad-hoc 签名、启动程序；Windows 会静默安装、启动并调用卸载程序。启动存活检查不是 GPU 画质或完整实机验收。测试构建没有正式更新频道。
3. 在自己的可信电脑上生成更新签名密钥：在 `desktop` 中运行 `npm run tauri -- signer generate --write-keys <自己的安全目录>/interstellar.key`。永久保存私钥和密码；后续版本需同一密钥。不要发送到聊天，不要提交进仓库。
4. GitHub 仓库 Settings → Secrets and variables → Actions：把 `.pub` 文件内容放进 variable `TAURI_UPDATER_PUBLIC_KEY`；私钥内容放进 secret `TAURI_SIGNING_PRIVATE_KEY`；私钥密码放进 secret `TAURI_SIGNING_PRIVATE_KEY_PASSWORD`。
5. 配置下面的平台签名，再运行 **Signed desktop release draft**，输入稳定版本号，例如 `0.1.0`。脚本将该版本和真实公开更新地址嵌入程序，不写入私钥。

更新签名与系统代码签名不同。前者验证软件更新，后者用于操作系统的发行者信任。

### macOS 正式发行

需要自己的 Apple Developer ID Application 证书和 notarization 配置：

| GitHub 类型 | 名称 | 内容 |
| --- | --- | --- |
| Secret | `APPLE_CERTIFICATE` | Base64 编码的 Developer ID Application `.p12` |
| Secret | `APPLE_CERTIFICATE_PASSWORD` | `.p12` 密码 |
| Variable | `APPLE_SIGNING_IDENTITY` | 完整 Developer ID Application 身份名称 |
| Secret | `APPLE_ID` | Apple 开发者账号 |
| Secret | `APPLE_PASSWORD` | Apple 的 app-specific password |
| Variable | `APPLE_TEAM_ID` | Apple Team ID |

正式 Mac job 缺失上述配置时会失败，不生成一个假装已公证的包。使用 Apple API key 的账号可按 Tauri 官方说明调整凭证方式。

### Windows 正式发行

工作流支持在可用的证书提供方式下导入 `WINDOWS_CERTIFICATE`（Base64 PFX）和 `WINDOWS_CERTIFICATE_PASSWORD`（Secrets），自动取得 thumbprint，再由 Tauri 签名。现代商业证书可能需要硬件或云签名服务；这种情况应改用提供方的签名命令，不能用这套 PFX 导入代替。没有证书时可生成未 Authenticode 签名的测试安装包，下载和执行可能出现 Windows 信任提示。签名也不保证立即取得 SmartScreen 信誉。

## 正式发行前剩余的真实测试

- macOS 与 Windows 都能安装、启动、卸载，图标及全屏正常；Mac `codesign`、`spctl` 与 notarization 通过。
- 无网络情况下观察六种天体；公式/说明、音频、摄影机、恢复出厂设置均可用。检查 WebView 原生控制台和 shader compile 状态。
- 实机比较网页与桌面画面；检查 AUTO 适应、原生像素、ULTRA 上限、近距离和窗口缩放。发布前以实际设备结果为准。
- `0.1.0 → 0.1.1` 的真实签名更新：自动发现、手动检查、下载、安装、重启、版本改变。另验证离线和错误签名；状态单元测试不能代替原生更新测试。
- 工作流 `channel-check` 核对 Universal Mac 两种架构与 Windows x64 的 `latest.json`、签名文件和下载完整性。通过不等于原生安装已验收。

两个平台都通过后再发布 release draft。公开发布使 `releases/latest/download/latest.json` 成为生效的自动更新频道。后续修改源代码、增加版本号、运行相同发布工作流并完成检查，即可把更新推送给已安装用户。

## 文件

- `desktop/assets/icon-source.png`：新版原始图标；品牌艺术标志，不是科学模拟截图。
- `desktop/src-tauri/icons/`：已转换的安装图标，包含 16–256 像素 ICO 与 Mac ICNS。
- `desktop/src/update-controller.ts`：检查、下载、错误和重启状态机。
- `desktop/src/main.tsx`：原生全屏、外部链接、模型文档和更新面板。
- `.github/workflows/desktop-build.yml`：原生构建验证。
- `.github/workflows/desktop-release.yml`：签名发行草稿及频道核对。

官方参考：[Tauri Updater](https://v2.tauri.app/plugin/updater/)、[Tauri GitHub Action](https://github.com/tauri-apps/tauri-action)、[macOS signing](https://v2.tauri.app/distribute/sign/macos/)、[Windows signing](https://v2.tauri.app/distribute/sign/windows/)。
