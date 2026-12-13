# ZeQi macOS 构建说明（Apple Silicon / arm64）

本 `macos` 分支基于上游 `main`（v1.1.9），只包含让 ZeQi 能在 macOS 上正确运行的最小改动，其余源码与上游保持一致，方便后续跟随上游升级。

## 改动内容

| 文件 | 改动 |
|---|---|
| `desktop/src-tauri/src/backend/discovery.rs` | macOS 便携模式下，把可写数据目录从 `.app` 内部改到 `~/Library/Application Support/ZeQi`，保证 `/Applications` 中的 bundle 保持只读 |
| `desktop/src-tauri/src/backend.rs` | macOS 下禁用上游仅适用于 Windows 的自更新（ZeQi.exe/JAR 热替换）；启动时把 `ZEQI_BROWSER_EXECUTABLE` 指向内置的 Chrome for Testing |
| `desktop/src-tauri/tauri.conf.json` | bundle 图标加入 `icons/icon.icns` |
| `scripts/build-mac.sh` | 可复现的一键构建脚本（见下） |
| `BUILD_MAC.md` | 本说明 |

`icon.icns` 不入库，由构建脚本用 `sips` + `iconutil` 从仓库已有的 `icons/icon.png` 现场生成。

## 前置条件

- Apple Silicon Mac（arm64），macOS 12+
- JDK 21（把 `JAVA_HOME` 指向 JDK Home，如 `.../Contents/Home`）
- Node.js 20+ 与 npm；Rust stable；Tauri CLI 2（`npm i -g @tauri-apps/cli@2`）
- 与 Patchright 驱动匹配的 Chrome for Testing（本项目用 151）
- 干净的模板数据库：从官方 `zeqi-update-v1.1.9.zip` 里取出 `app/template/zeqi.db`

## 构建

```bash
export JAVA_HOME=/path/to/jdk-21/Contents/Home
export TAURI_CLI=/path/to/tauri
export CHROME_APP=/path/to/Google\ Chrome\ for\ Testing.app
export TEMPLATE_DB=/path/to/zeqi.db

bash scripts/build-mac.sh
```

产物输出在 `${OUT:-../zeqi-mac}`：`ZeQi.app` 与 `ZeQi-<version>-mac-arm64.dmg`。

## 说明

- 安装包内置 JRE 21、Node、Patchright 驱动、Chrome for Testing 与模板库，用户无需另装浏览器或 Java。
- 应用未做 Apple 开发者签名。若被 Gatekeeper 拦截：右键 →「打开」，或执行 `xattr -cr /Applications/ZeQi.app`。
- 本项目采用 PolyForm Noncommercial 1.0.0 许可，仅限非商业使用。
