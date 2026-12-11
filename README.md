# Sanitized Data · DSH plugin / 数据隐站 · DSH 插件

[English](#english) · [中文](#中文)

---

<a id="english"></a>
## English

DSH plugin for **Sanitized Data (数据隐站)** — a local-first file redaction app. It adds
tool cards, a right-side workbench entry, and a sidebar shortcut for the **Sanitized Data
MCP server** inside DeepSeek Harness (DSH). Redaction happens on the user's machine; files
are not uploaded.

### What it adds

- **Tool cards for the 16 MCP tools** (`sanitize_document`, `sanitize_file`, `redact_text`,
  `get_sanitize_job`, `list_sanitize_jobs`, `get_sanitize_entities`, `update_sanitize_entity`,
  `mark_sanitize_region`, `accept_all_sanitize_entities`, `export_sanitize_job`,
  `get_sanitize_audit`, `rehydrate_sanitize_text`, `restore_sanitize_file`,
  `open_sanitize_workbench`, `check_support`, `list_rules`).
- **Right-side workbench**: opens the app's real local workbench in a DSH browser tab
  (`http://127.0.0.1:<port>/console`), and starts it when needed.
- **Sidebar entry**: a persistent "Sanitized Data workbench" shortcut with the latest job count.
- **Local loopback proxy**: the host plugin registers `/sanitized-data/api` on the DSH web server
  and forwards to the local runtime only. No outbound requests.

### Requirements

- DSH `>=0.2.2-rc.1 <0.3.0` (tested on DSH Desktop 0.2.2-rc.5, Windows x64).
- Sanitized Data desktop app **v1.5.x** (tested with 1.5.6 / 1.5.7) installed and activated
  (3-day full-feature trial or a license). The MCP server is started from the installed app; the
  app can be downloaded from <https://sd.blctek.com/download>.
- Without activation the MCP tools return `license_required`; the connection itself stays healthy.

### Install

```bash
# npm (recommended)
dsh plugin --profile <profile> add dsh-plugin-sanitized-data@0.3.2

# fallback: install from this repository
dsh plugin --profile <profile> add https://github.com/dantetest/dsh-plugin-sanitized-data
```

Restart/refresh DSH after install. Note: `dsh plugin add` may resolve the newest npm version
that is at least 24 hours old; pin the version when testing a fresh release.

### Configuration

The plugin starts the MCP server from the locally installed app:

- Windows: `%LOCALAPPDATA%\Programs\Sanitized_Data\Sanitized_Data_MCP.exe`
- macOS: `/Applications/Sanitized_Data.app/Contents/MacOS/Sanitized_Data_MCP`

Set `YINZHAN_MCP` (full path to the MCP executable) or `YINZHAN_HOME` (install directory) to
override the detected location.

### Privacy

- Files are processed locally by the desktop app; the plugin does not upload files and makes no
  outbound requests.
- The host proxy only listens on the local DSH web server and forwards to `127.0.0.1`.
- No credentials or API keys are required by the plugin.

### Platform notes

- Windows x64 is the primary supported platform.
- macOS support is provided by the desktop app; the MCP path above follows the .app convention but
  has not been verified on a physical Mac by this plugin's maintainers. Use `YINZHAN_MCP` if the
  path differs.
- Linux is not supported by the desktop app.

### License

- Plugin code in this repository: **MIT** (see [LICENSE](LICENSE)).
- Sanitized Data desktop app and its MCP engine: proprietary, governed by
  <https://sd.blctek.com/eula>.

### Links

- Product / download: <https://sd.blctek.com>
- Download page: <https://sd.blctek.com/download>
- Support: contact@blctek.com

---

<a id="中文"></a>
## 中文

数据隐站（Sanitized Data）的 DSH 插件。把**本机文件脱敏**的 16 个 MCP 工具接入 DeepSeek
Harness，并提供定制工具卡、右侧工作台入口和侧边栏快捷入口。所有处理在本机完成，文件不上传。

### 增加了什么

- **16 个 MCP 工具的定制工具卡**（`sanitize_document`、`sanitize_file`、`redact_text`、
  `get_sanitize_job`、`list_sanitize_jobs`、`get_sanitize_entities`、`update_sanitize_entity`、
  `mark_sanitize_region`、`accept_all_sanitize_entities`、`export_sanitize_job`、
  `get_sanitize_audit`、`rehydrate_sanitize_text`、`restore_sanitize_file`、
  `open_sanitize_workbench`、`check_support`、`list_rules`）。
- **右侧真实工作台**：在 DSH 的浏览器标签页打开数据隐站本机工作台
  （`http://127.0.0.1:<端口>/console`），需要时自动拉起。
- **侧边栏常驻入口**：显示最近一次任务的处数，一键打开工作台。
- **本机回环代理**：Host 插件在 DSH WebServer 上注册 `/sanitized-data/api`，只转发到本机
  runtime，不做任何外呼。

### 前置条件

- DSH `>=0.2.2-rc.1 <0.3.0`（已在 DSH Desktop 0.2.2-rc.5 / Windows x64 上验证）。
- 已安装并激活数据隐站桌面端 **v1.5.x**（已在 1.5.6 / 1.5.7 上验证；3 天全功能试用或正式许可证）。
  MCP 服务由桌面端启动，下载地址：<https://sd.blctek.com/download>。
- 未激活时 MCP 工具返回 `license_required`，连接本身正常。

### 安装

```bash
# npm 安装（推荐）
dsh plugin --profile <profile> add dsh-plugin-sanitized-data@0.3.2

# 备用：从本仓库安装
dsh plugin --profile <profile> add https://github.com/dantetest/dsh-plugin-sanitized-data
```

安装后重启/刷新 DSH。注意：`dsh plugin add` 可能只解析发布满 24 小时的最新版本；测试新版本时请写明确版本号。

### 配置

插件从本机已安装的桌面端启动 MCP：

- Windows：`%LOCALAPPDATA%\Programs\Sanitized_Data\Sanitized_Data_MCP.exe`
- macOS：`/Applications/Sanitized_Data.app/Contents/MacOS/Sanitized_Data_MCP`

可用环境变量 `YINZHAN_MCP`（MCP 可执行文件完整路径）或 `YINZHAN_HOME`（安装目录）覆盖探测路径。

### 隐私

- 文件由桌面端在本机处理；插件不上传文件，也不发起任何外呼。
- Host 代理只在 DSH 本机 WebServer 上监听，并转发到 `127.0.0.1`。
- 插件不需要任何账号、API Key 或 Token。

### 平台说明

- Windows x64 为主要支持平台。
- macOS 由桌面端支持；上面是 .app 安装包惯例路径，**尚未在本插件维护者的真机 Mac 上验证**，
  如不一致请用 `YINZHAN_MCP` 覆盖。
- Linux 不受桌面端支持。

### 许可证

- 本仓库插件代码：**MIT**（见 [LICENSE](LICENSE)）。
- 数据隐站桌面端及其 MCP 引擎：商业软件，适用 <https://sd.blctek.com/eula>。

### 链接

- 官网：<https://sd.blctek.com>
- 下载页：<https://sd.blctek.com/download>
- 支持：contact@blctek.com
