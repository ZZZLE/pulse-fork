# 更新日志（本 fork）

← **[返回 README](README.md)**

本文件按**时间倒序**记录本 fork 的每一次改动，面向「这个版本修了什么、加了什么」。
功能原理与参数细节看 [FORK-CHANGES.md](FORK-CHANGES.md)，这里只记改动事实与影响面。

- 上游：<https://github.com/jimmgreen/pulse>
- 本 fork：<https://github.com/ZZZLE/pulse-fork>
- 基线：上游 `main`（本地 `origin/main`），本 fork 提交在 `feature-only` 分支，推送目标 `fork/main`

图例：**新增** 功能 · **修复** 缺陷 · **变更** 行为调整 · **文档** 说明 · **回退** 撤销既有改动

---

## 2026-12-08

### 网络驱动器全面支持（保存 / 打开 / 列举）

**修复** — 提交 `54c04c1d`（3 文件，+143/−96）

映射网络驱动器（如 `Z:` → `\\10.10.10.1\移动固态`）上，**保存和打开全部报「不支持该请求」**。

根因不在盘类型判断，而在路径一致性校验：`GetFinalPathNameByHandleW` 对映射盘返回的是 UNC 目标
`\\server\share\...`，而请求方传的是 `Z:\...`，`SamePath` 直接字符串比较必然不等 → `ERROR_NOT_SUPPORTED`。
由于打开、列举、保存三条链路都调用它，所以同时失效。

| 位置 | 改动 |
|---|---|
| `common/picker_user_storage.h` | `SamePath` 增加映射盘分支：一侧盘符、一侧 UNC 时用 `WNetGetConnectionW` 翻译盘符后比较 UNC 形式 |
| `ui/file_save_access_policy.cpp` | 本地 `SamePath` 改调上面的统一实现；新增 `IsNetworkTarget`；`Scope` 接受 `DRIVE_REMOTE` |
| `ui/file_save_model.cpp` | `NormalizeLocalSaveDirectory` 不再拒绝 UNC 根 |

> 踩坑记录：`WNetGetConnectionW` 成功时会把**缓冲区容量（1024）**写回 `length`，若按该长度构造
> `std::wstring` 会得到 1024 个字符的串，比较永远失败。必须按 `\0` 终止符测量。

影响：QQ / Ghost Downloader 等第三方程序经 Pulse 接管的另存为、打开对话框，均可正常访问映射盘与 UNC 共享。

### 侧边栏分组：整行跳转，仅三角折叠

**变更** — 提交 `6a64e3f0`（6 文件，+64/−21）

可跳转分组（此电脑、网络位置）原先只有标题文字是链接、其余整行都折叠，导致折叠命中区过大、
跳转目标过小。

- 整行成为跳转链接，折叠区收缩为右侧三角带（`right-24dip`；分组带加号按钮时 `right-54dip`）；
- 悬停高亮同步拆分：整行高亮 vs 三角独立高亮，新增 `Painter::DrawSidebarSectionChevron()` 单独重绘箭头；
- **网络位置**分组也设为可跳转（目标 `pulse:networks`），行为与此电脑一致；
- 另存为对话框默认视图由「详细信息」改为「大图标」。

---

## 2026-12-05

### 卡顿修复保持回退状态

**文档 / 回退** — 提交 `73b20892`、`dce810f3`

明确本 fork **不启用** `CancelSynchronousIo` 阻塞修复：该修复曾于 `6b054480` 实现，后为生成
feature-only 对比构建被 `dce810f3` 整体撤销。`FORK-CHANGES.md` 对应章节改为「已回退」说明，
避免后续维护者误以为修好又坏。

> 若将来要恢复：从 `6b054480` 取回实现即可（14 个文件，删除 16 处阻塞取消）。

---

## 2026-12-01

### 同名冲突横幅措辞

**变更** — 提交 `ae38dddf`（2 文件，+5/−5）

picker 保存时同名冲突横幅由原文改为「替换 / Replace」。

---

## 2026-11-29

### 保存到 UNC 网络路径

**修复** — 提交 `f0dc54f8`（1 文件，+15）

`ValidateLocalSaveAccessV1` 的 `Scope()` 只接受盘符 + 固定盘，`\\server\share\...` 在任何写入前
就返回 `ERROR_NOT_SUPPORTED`（Photon Studio 显示「不支持该请求」）。UNC 目标现直接判定为可用，
本地固定盘的逐级祖先守卫保持不变。

> 注：本次只覆盖 UNC；**映射网络驱动器（`Z:`）当时仍不可用**，2026-12-08 才彻底修复。

### 打开方式菜单：按类型排除

**新增** — 提交 `d6c7f3ed`（11 文件，+211/−10）

- 菜单每行悬停出现 **×**，一点即从**当前扩展名**的列表移除该程序；
- 排除按类型记录（`toolbar_open_hidden_apps` 存 `".jpg=C:\...\Ps.exe"`），排除 `.jpg` 不影响 `.png`；
- 点 × 时菜单不关闭，该行就地变「（已排除）」，可连续排除多个；
- 菜单底部新增「已排除的程序…」，打开图形化列表，点击任意项即可恢复。

### CLI 启动的程序不抢前台

**修复** — 提交 `8e133b58`（1 文件，+52）

用 Photon Studio 打开文件后窗口停在后面不激活。原因是 CLI 以 `SW_HIDE` + `CREATE_NO_WINDOW` 启动，
Windows 把其拉起的 GUI 当作后台启动。现于 CLI 返回后按 exe 名找到带标题的无属主顶层窗口，
`ShowWindow(SW_RESTORE)` + `SetForegroundWindow`，冷启动窗口未就绪时重试 6 次 × 120 ms。

### 卡顿修复（后已回退）

**性能** — 提交 `6b054480`（14 文件，+46/−28），**已于 2026-12-01 回退**

删除 16 处阻塞的 `CancelSynchronousIo` 调用（保留 `network_agent_client.cpp` 的 `Deadline::OnTimer`，
它在定时器线程且是超时机制本身）。涉及目录枚举、文件夹大小、托盘元数据、缩略图、网络搜索、云下载。
详见 [FORK-CHANGES.md](FORK-CHANGES.md) 的「卡顿修复（已回退）」一节。

---

## 2026-11-28

### 工具栏「打开」按钮与打开方式菜单

**新增** — 提交 `0e805f24`（32 文件，+858/−45）

- 工具栏「打开」按钮：在视图标签左侧，用文件类型的默认程序打开选中项，下拉框记住按扩展名的选择
  （仅 Pulse 内生效，不改 Windows 文件关联）；
- Electron 应用（如 Photon Studio）改为走其自带 CLI 打开，避免直接传路径被忽略；
- 右键菜单设置 `CMF_EXPLORE` 标志，并把火绒的扁平目录动词折叠为单个带品牌图标的子菜单。

### 红绿灯窗口按钮

**新增** — 提交 `c7f1e140`（8 文件，+292/−38）

主窗口与所有自绘对话框的标题栏按钮改为自绘圆点：最小化（绿）、最大化/还原（黄）、关闭（红），
即 Windows 按钮顺序配 macOS 配色。原因见 [FORK-CHANGES.md](FORK-CHANGES.md)：主窗口使用
`WS_EX_NOREDIRECTIONBITMAP` + DirectComposition，DWM 无法在其上绘制系统按钮。

### 仓库与图标

**文档** — 提交 `5e27fc88`（README 精简，+23/−169）、`3cd6a335`（图标与截图）

README 改为介绍本 fork 自身，补上 fork 图标与功能截图。

---

## 维护约定

- 每次改动先更新本文件（按日期新增小节），再到 `FORK-CHANGES.md` 补原理细节；
- 提交信息格式：`<类型>: <一句话>`，类型取 `feat` / `fix` / `perf` / `docs` / `revert`；
- 提交后 `git push fork feature-only:main` 同步到 fork。
