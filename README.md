# Mini Desk

Mini Desk 是一款 macOS 菜单栏工具：在每块显示器的桌面图标层级嵌入一个全屏网页窗口，把闲置屏幕变成桌面信息看板、本地开发预览或实时仪表盘。

## 核心亮点

- **多显示器独立看板，配置跟屏走** — 自动识别每块物理显示器并绑定基于 EDID 的稳定硬件标识，插拔或重启后 URL 配置仍对应同一台显示器；新接入显示器自动套用默认网页地址。
- **桌面级沉浸网页，不抢工作窗口** — 网页窗口位于桌面图标之上、普通窗口之下，支持鼠标点击与键盘输入；支持显示器「连接池」，拔掉的屏幕保留配置、插回自动恢复，瞄准镜图标可一键高亮识别物理屏幕。
- **内存监控与冻结省资源** — 实时显示主进程与各网页进程内存和趋势曲线，支持单屏冻结/解冻（快照保留画面、释放 WebView 内存）以及超阈值/内存压力时自动冻结后台屏幕。
- **自动刷新、失败重试与缓存管理** — 支持按屏幕或全局定时刷新、加载失败自动重试（带上限防死循环）、URL 连通性测试、全局或单屏清缓存刷新，以及锁屏挂起加载减少无效请求。
- **菜单栏常驻与中英双语** — 状态栏一键打开设置（⌘,）、显示所有窗口、清缓存刷新（⌘R）或打开 Web 检查器（F12）；界面支持跟随系统 / 中文 / 英文切换与 macOS 开机自启。

## 系统要求

- **macOS 14.0 (Sonoma) 或更高版本**
- **Apple Silicon（arm64）**（M 系列芯片 Mac）

## 下载哪个文件？

- **`Mini.Desk.dmg`（推荐）**：双击安装器磁盘镜像，窗口里内嵌真实应用，双击即装到 `/Applications`。
- **`Mini.Desk.zip`**：真正的应用本体压缩包，解压得到 `Mini Desk.app` 后可手动拖入 `/Applications`。

## DMG 安装（双击安装器，不要拖进 Applications）

1. 下载并打开 **`Mini.Desk.dmg`**。窗口里唯一的 **Mini Desk** 图标是**安装器**（真实 App 已内嵌在它的 `InstallPayload` 里），**不要把它拖进 Applications**（窗口里也没有 Applications 快捷方式）。
2. 在 DMG 窗口内**双击 Mini Desk** 图标启动安装（若首次提示无法验证开发者，请在该图标上**右键 → 打开**）。
3. 若本机已安装过 Mini Desk，会弹出 **Mini Desk Is Already Installed**（是否替换 Applications 中的现有副本）窗口：点 **Replace** 覆盖安装（默认按钮），或点 **Cancel** 取消。
4. 安装器复制文件时 macOS 会弹出**管理员权限提示**：输入本机管理员用户名和密码以允许写入 `/Applications`（内部使用 `ditto` 复制到 `/Applications/Mini Desk.app` 并自动执行 `xattr -cr` 清除隔离属性）。
5. 完成后弹出 **Installation Complete**（已安装到应用程序文件夹）：点击默认按钮 **Open Mini Desk** 立即启动，或点击 **Close** 稍后自行从应用程序打开。

> **注意**：如果不小心把 DMG 窗口里的图标拖进了 `/Applications` 并在那里双击，它会弹窗 **Double-Click to Install** 提醒它只是安装器。请把它移到废纸篓，重新打开 `Mini.Desk.dmg` 并在原 DMG 窗口里双击运行。

## ZIP 安装与首次打开 Gatekeeper 提示

1. 解压 **`Mini.Desk.zip`**，得到应用本体 **`Mini Desk.app`**。
2. 把 **`Mini Desk.app`** 拖入 `/Applications`（若已有旧版先替换）。

如果应用未经 Apple Developer ID 签名与公证，首次打开可能出现「无法验证开发者」「已损坏，无法打开」等 Gatekeeper 提示（DMG 安装器已自动清除隔离属性，ZIP 手动拖入较常见）。任选一种方式解决：

- 在 Finder 的 `/Applications` 中找到 **Mini Desk.app**，**右键 → 打开**（按提示确认打开，通常仅首次需要）；
- 或在「终端」执行以下命令清除隔离属性后再打开：

```bash
xattr -cr "/Applications/Mini Desk.app"
```

## 快速上手

1. 启动后，屏幕右上角菜单栏会出现 Mini Desk 状态栏图标。
2. 点击状态栏图标 → **设置**（快捷键 ⌘,）打开配置面板。
3. 在左侧 **屏幕（Screen）** 分组选择 **显示器（Displays）**，为当前连接的显示器填入网页 URL，打开 **「在此屏幕显示网页桌面」** 开关（启用前会先验证 URL 连通性）。
4. 有多块屏分不清时，点配置卡片上的瞄准镜（scope）图标，对应屏幕底部会短暂出现高亮浮层。

## 设置面板与菜单栏

设置面板左侧 Sidebar 共 6 个页面（分组与顺序如下）：

| 位置 | 标签（中文 / English） | 内容 |
|------|------------------------|------|
| 屏幕（Screen）分组 | 显示器 / Displays | 当前已连接显示器的 URL、显示开关、单屏清缓存与连通性测试 |
| 屏幕（Screen）分组 | 连接池 / Connection Pool | 曾连接但当前未接入的显示器配置，可预编辑 URL 或移除条目 |
| 独立项 | 内存 / Memory | 实时内存仪表与历史趋势、按屏冻结/解冻、自动冻结后台策略、清除站点数据 |
| 分隔线下方 | 设置 / Settings | 语言、开机自启、默认网页地址、加载超时、自动刷新、失败重试、数据库与备份目录（Data Source） |
| 分隔线下方 | 日志 / Logs | 日志目录路径、当前日志文件、实时日志、日志文件列表与 Finder 打开入口 |
| 分隔线下方 | 关于 / About | 更新（Updates）区、版本/作者/AI 支持信息、Bundle Identifier |

菜单栏图标菜单：**显示窗口**、**设置**（⌘,）、**清空缓存并刷新**（⌘R）、**Web 检查器**（F12）、**退出**（⌘Q）。

## 应用内自动更新

更新源为公开 Release 仓的 GitHub Releases（`wxyy-org/mini-desk-release`）。

1. 打开入口：**菜单栏 Mini Desk 图标 → 设置（⌘,）→ 左侧底部「关于（About）」→ 顶部「更新（Updates）」区域**。
2. 该区域提供 **「自动检查更新」** 开关（默认开启，每 24 小时检查一次 GitHub Releases 最新版本）和 **「检查更新…」** 手动检查按钮。
3. 检测到新版本后：
   - 自动检查会弹出系统提示框，可直接点安装或稍后提醒；
   - 若当前 App 所在目录可写且不在 `DerivedData` 内（例如 `/Applications/Mini Desk.app`），会显示 **「安装更新」** 按钮：点击后确认 **「安装并重启」**，应用自动下载 `Mini.Desk.dmg`、挂载并取出内嵌的真实 App、退出当前进程、用 `ditto` 替换当前运行的 App 路径并执行 `xattr -cr`，最后重新打开应用；
   - 若当前构建无法原地替换（如直接从构建目录运行），会提示手动安装并显示 **「打开发布页」** 按钮，引导你到 Release 页面下载。

## 数据与文件位置

- **界面偏好与屏幕配置**：保存在 macOS `UserDefaults`（偏好域 `wxyy.MiniDesk`，对应 `~/Library/Preferences/wxyy.MiniDesk.plist`；屏幕配置 JSON 存在 `savedScreens` 键，语言、自启、自动更新开关等也在此）。卸载前如需保留配置请注意备份。
- **运行日志**：默认 `~/Library/Logs/MiniDesk/MiniDesk-YYYY-MM-DD.log`（最多自动清理保留最近 7 个日志文件；可在 **设置 → 日志** 中更改日志目录或在 Finder 打开）。
- **内存历史数据库**：`~/Library/Application Support/MiniDesk/memory_history.sqlite3`（路径可在 **设置 → 设置（Settings）** 页底部的数据源区域查看并复制；可选配备份文件夹与备份间隔定期备份该数据库）。
- **应用内更新临时文件**：下载与安装脚本放在系统临时目录（`$TMPDIR` / `/tmp` 下 `MiniDeskUpdate-*`、`minidesk-update.*` 等），安装过程自动清理。

## 关于本仓库

本仓库为 Mini Desk 的**公开发行下载仓**（托管 GitHub Releases 安装包与本说明文档，默认分支 `main`），源码仓为私有仓库，不提供公开源码链接。Mini Desk 为私有许可软件（Private）。
