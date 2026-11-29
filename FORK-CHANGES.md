# Pulse fork：相对上游的改动

上游仓库：[jimmgreen/pulse](https://github.com/jimmgreen/pulse)

本文件只记录 **本 fork 自己新增或修改的部分**。没有提到的功能、构建方式、
目录结构、配置项，一律以上游原仓库为准，这里不重复。

---

## 红绿灯窗口按钮

### 背景

Pulse 的主窗口使用 `WS_EX_NOREDIRECTIONBITMAP` + DirectComposition 绘制，
客户区覆盖整个窗口（`WM_NCCALCSIZE` 返回 0）。这种窗口没有 DWM 重定向表面，
**DWM 画的系统标题栏按钮无法显示在客户区之上**——它一直在，只是被 Pulse 的
表面盖住，只在切换窗口效果（backdrop 重建）的瞬间露出一下。

因此窗口按钮改为自绘，位置沿用上游原本就预留好的右侧 `46 × 3 DIP` 区域
（`MakeTitleChrome` 的 `chrome_left = window_w - ctrlW * 3`）。

### 行为

- 主窗口右上角三个圆点，从左到右：**最小化（绿）、最大化/还原（黄）、关闭（红）**
  —— 即 Windows 的按钮顺序，配色是 macOS 红绿灯。
- 悬停时显示对应符号，符号用各自颜色的深色版（不是黑色）。
- 黄点的符号随窗口状态切换：
  - 普通状态 → 两个实心三角**尖端朝外**（展开）
  - 已最大化 → 两个实心三角**尖端朝内**（还原）
- 所有自绘对话框（picker / 保存 / 重命名 / 确认 / 连接服务器 / 扩展面板等）的
  标题栏按钮走同一个 `Painter::DrawTitleBarButton`，也改为红点等对应样式。

### 参数

主窗口（`ui_renderer.cpp`，数值为 DIP，实际乘以 `scale_`）：

| 项 | 值 |
|---|---|
| 圆点半径 | `7.2` |
| 三角长度（x 方向） | `2.4` |
| 三角半高（扁度） | `2.4` |
| 最大化：尖端距中心 | `3.4` |
| 还原：尖端距中心 | `1.2` |

对话框（`fluent_components.cpp`，以圆点半径 `r` 为基准）：

| 项 | 值 |
|---|---|
| 圆点半径 | `Px(7.2f)`，与主窗口一致 |
| 三角长度 | `r * 0.33` |
| 三角半高 | `r * 0.33` |
| 最大化：尖端距中心 | `r * 0.47` |
| 还原：尖端距中心 | `r * 0.17` |

颜色：

| 圆点 | 填充 | 悬停提亮 | 符号深色 |
|---|---|---|---|
| 绿（最小化） | `#30D158` | `#4FE077` | `#0B6E2A` |
| 黄（最大化/还原） | `#FFD60A` | `#FFE14F` | `#8A6D00` |
| 红（关闭） | `#FF453A` | `#FF6F66` | `#99160F` |

关闭的 `×`：半长 `2.6`、线宽 `1.8`（比原来的更长更粗的版本短而粗）。

### 涉及文件

| 文件 | 改动 |
|---|---|
| `src/app/window_factory.h` | `kMainWindowStyle` 增加 `WS_SYSMENU` |
| `src/app/app_main.cpp` | 对应的 `static_assert` 改为要求 `WS_SYSMENU` |
| `src/ui/ui_renderer.cpp` | 主窗口三个圆点的绘制与悬停符号 |
| `src/ui/ui_hit_test.cpp` | 三个按钮的命中区域顺序（左 最小化 / 中 最大化 / 右 关闭） |
| `src/ui/ui_compositor.h` | 新增 `D2DFactory()` 访问器（实心三角需要 factory 创建几何） |
| `src/ui/fluent_components.cpp` | `Painter::DrawTitleBarButton` 的 `Minimize/Maximize/Restore/Close` 角色改为红绿灯圆点 |

### 下次合并上游时的注意事项

1. 上游若再次调整标题栏布局（`MakeTitleChrome` 的 `ctrlW` 或 `chrome_left`
   计算方式），上表的位置基准要重新核对——圆点中心取的是
   `right - (3 - cell) * ctrlW + ctrlW / 2`。
2. `WS_SYSMENU` 要保持与 `static_assert` 一致：断言现在要求存在，如果上游把
   它改回「不要」，两处都要跟着改，否则编译不过（这是有意留的护栏）。
3. `DrawTitleBarButton` 是**所有对话框共用**的入口，上游如果新增别的
   `TitleBarButtonRole` 值，需要在上面的 `switch` 里补对应颜色。
4. 实心三角用 `ID2D1Factory1::CreatePathGeometry`（不是 device context 上的
   方法），这是 `ui_compositor.h` 增加 `D2DFactory()` 的原因。
5. 三角的几何约束：**尖端朝外时底边朝内**，两个三角的底边会在中心交汇，
   所以 `最大化的 off` 必须大于 `len × 0.707`（否则糊成一个点）；
   **尖端朝内时底边朝外**，不占用中心，`还原的 off` 可以很小。

---

## 工具栏「打开」按钮

见提交 `0e805f2`，包含：

- 选中文件时在排序/筛选/分组左侧显示「打开」按钮，点击用默认程序打开；
  `⌄` 选择按扩展名记住的默认打开程序。
- Electron 应用（Photon Studio 等）通过其自带 CLI 打开，新增
  `src/ops/app_cli_open.cpp`。
- `CMakeLists.txt` 末尾有一段自动检测：任何编译 `ops_manager.cpp` 的目标
  都会补上 `src/ops/app_cli_open.cpp`（含 `PulsePickerUiProof.dll`）。

---

## 打开方式菜单：按类型排除

「打开」按钮的 `⌄` 菜单里，每个程序行右侧有一个**悬停才显示**的 `×`。
点它把该程序从**当前扩展名**的打开方式里移除，记录在
`toolbar_open_hidden_apps`（格式 `".jpg=C:\...\DoubaoWork.exe"`）。

- 排除只对当前类型生效：在 `.jpg` 排除 Photoshop，`.png` 的菜单仍会列出它。
- 旧格式（只有 exe、没有 `=` 的条目）视为对所有类型生效。
- 点 `×` 后菜单**不关闭**：`FluentMenu::SetCommandHook` 把它交给调用方，
  该行就地变成灰色「（已排除）」，可以接着排除下一行。重新打开菜单时它才消失
  （`ReplaceItems` 从不缩小已打开的菜单）。
- 菜单底部「已排除的程序…」弹出第二个菜单列出所有排除项（`类型 · 程序名`
  + 程序图标），点任意一条即恢复。

涉及文件：`toolbar_apps.*`（`SuggestToolbarApps` 的 `hidden_apps` 参数、
`ToolbarOpenHiddenFor`）、`app_prefs.*`、`app_toolbar_apps.cpp`（菜单与排除逻辑）、
`fluent_menu.*`（`SetCommandHook`）、`app_model.*`/`app_runtime.cpp`/`ui_view_model.h`
（设置页数据通路）。

## 保存到网络路径（UNC）

**症状**：用 Pulse 的保存对话框把文件存到 `\\192.168.0.113\...` 时，对话框
左下角显示「不支持该请求」，保存不执行；系统自带对话框正常。

**原因**：`file_save_access_policy.cpp` 的 `Scope()` 是「本地保存」访问策略的入口，
只接受 `X:\` 形式的本地固定盘：

```cpp
if (path[1] != L':') return ERROR_NOT_SUPPORTED;          // UNC 直接命中
return GetDriveTypeW(...) == DRIVE_FIXED ? OK : ERROR_NOT_SUPPORTED;
```

UNC 路径第 2 个字符是 `\`，于是**在任何写入之前**就返回 `ERROR_NOT_SUPPORTED`
→ 对话框显示系统文案「不支持该请求」。

**修复**：`ValidateLocalSaveAccessV1` 入口对 `\\` 开头的路径直接判为 `Ready`，
跳过盘符/祖先句柄这条本地策略（网络路径的安全由 SMB 服务器负责）。本地盘
（`C:\`、`D:\` 等）的检查完全不变。

> 排查提示：`ERROR_NOT_SUPPORTED` 在该文件里出现两次（`Scope` 的盘符检查与
> `GetDriveTypeW` 的固定盘检查），网络保存要先看第一处。

## 卡顿：移除阻塞的 `CancelSynchronousIo`

**症状**：界面偶尔「点哪都没反应」但 fps 无波动、进程 `Responding=True`；
频率高且与操作无规律关联。

**诊断**：`--hang-watch` 采样（`Diagnostics/Perf/frame-<pid>.log`）在卡顿时抓到
固定栈：`ntdll` + `KERNELBASE` + `pulse.exe+0x8aca01`，对应
`KERNEL32!CancelSynchronousIo`，`elapsed` 400 ms–1.1 s。

**原因**：`CancelSynchronousIo` 会**等待目标线程响应取消**。工作线程正在做
同步 IO（读目录、读托盘元数据、读缩略图、访问网络盘）时，调用方（通常是 UI
线程）就被卡住。而这些 worker 本来都已经有 `stop`/`running_` 标志 + 唤醒事件，
不取消也会自己退出。

**修复**：删除 16 处调用（保留 `network_agent_client.cpp` 的
`Deadline::OnTimer`——它在定时器线程，且是超时机制本身）：

| 文件 | 原触发场景 |
|---|---|
| `fs/bounded_enumeration.h`、`fs/fs_enum.cpp`、`fs/fs_watch.cpp` | 浏览目录、取消枚举、目录监视停止 |
| `folder_sizes.cpp`（3 处） | 文件夹大小：暂停/取消/关闭 |
| `tray_compare_metadata.cpp`（3 处） | 托盘元数据每次读取 |
| `thumbnail_cache.cpp`、`quick_preview_size_probe.h`、`picker_save_draft_probe.h` | 预览窗口关闭、尺寸探测、保存草稿探测 |
| `network_agent_client.cpp`、`network_index.cpp`、`content_task_search.cpp` | 网络搜索/索引停止 |
| `cloud_download.cpp`、`store_trust_watch.cpp`、`development_reload.cpp` | 云下载取消、扩展监视/重载停止 |

> 合并提示：上游若在这些位置新增同类取消逻辑，按同样理由**不要**恢复
> `CancelSynchronousIo`；需要主动中断 IO 时应改用异步 IO + `CancelIoEx`（按句柄，
> 不等待调用方）。

## 通过自带 CLI 打开的程序不抢前台

**症状**：用 Photon Studio 打开文件后，它的窗口停在后面不激活
（工具栏「应用」按钮和打开方式菜单是同一个 `OpsManager::OpenWithApp`，两者一致）。

**原因**：`TryOpenWithBundledCli` 用 `SW_HIDE` + `CREATE_NO_WINDOW` 启动 CLI
（避免黑框闪一下），Windows 因此把它拉起的 GUI 当作后台启动，不给前台。

**修复**：CLI 返回成功后，按 exe 名找到进程、再找它带标题的无属主顶层窗口，
`ShowWindow(SW_RESTORE)` + `SetForegroundWindow`；冷启动窗口还没建好时重试
6 次 × 120 ms。



## 其它上游对齐

以下是上游 1.0.62 合并时产生的适配，不含独立功能：

- 上下文菜单的 `CMF_EXPLORE` 标志与火绒目录动词折叠（`src/shell_host/main.cpp`）。
- 托盘「立即重启 Pulse」（`WM_RESTART_PULSE`）。
- 扩展清单接受 `contributes`，资源上限与 `manifest.schema.json` 对齐（15 项）。
