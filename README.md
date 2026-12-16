# Genshin Tools

使用 Go + Win32 重构 FufuLauncher 的 Windows 原生轻量启动器。

当前正在按照既定顺序实施。项目不会实现米游社/HoYoLAB/BBS、登录与账号切换、抽卡统计、签到、资讯、数据中心、帮助文档、养成计算器、附加程序和内置浏览器等已排除功能。

当前版本为 `1.7.1`，对应产品源码提交记录在便携包的 `build-info.json` 中。最新版便携包固定输出到 `artifacts/release/`，项目根目录不再保留旧版本 ZIP。

从 1.7.1 起，主插件配置中的所有 `key` 字段显示并接受按键名称（例如 `F10`、`Insert`、`Space`），保存时自动转换为插件原有数字键码。数字行、小键盘和左右修饰键保持不同身份；无效输入或保存失败会恢复原值，已有 INI 无需迁移。

已对照 FufuLauncher `1.7.2.2` 至 `1.7.3.0` 的非插件改动，未发现本项目必须同步的变更，因此不调整本地功能或版本号。当前已记录的游戏适配基线仍是原神 `7.2`；`7.3` 的游戏识别与纯净启动尚待实测。

## 许可证

本项目原创代码与文档采用 [MIT License](LICENSE)。第三方依赖、FufuLauncher、商店插件和按需下载的二进制仍分别受其自身许可证约束，详见[许可政策](docs/LICENSE_POLICY.md)与[第三方声明](docs/THIRD_PARTY_NOTICES.md)。

从 1.1.0 起主程序请求管理员权限，以便与游戏和输入工具保持相同完整性级别。Windows 会在主程序启动时显示一次 UAC。
点击“纯净启动”或“注入启动”后，启动器保持当前窗口状态，不会因游戏进程进入 Running 而隐藏到系统托盘或退出。

输入增强页提供“AHK随游戏启动/关闭”选项。启用后，程序不会在刚发现游戏进程时立即启动 AHK，而是等待注入 helper 完成全部审计 DLL 的远程 `LoadLibrary` 并与游戏 Running 信号汇合；支持主动就绪协议的模块还必须发出与本次游戏 PID 绑定的命名事件。以上注入工作完成后，AHK 与捕获到的外部输入工具继续保持关闭并单独等待 5 秒；五秒到期且游戏位于前台时，程序先重装主程序观察 Hook、恢复注入前关闭的外部输入工具，最后启动便携包内由项目所有者制作并明确授权随项目分发的旧版编译成品 `AHK_F.exe`。切出窗口不会重新计算这五秒，但到期前不会加载键盘连发 Hook。游戏进程全部退出后只结束本次记录的准确 PID/路径/创建时间，游戏仍存活而 AHK 意外关闭时会自动重新拉起。热键只在游戏窗口位于前台时生效，切到其他窗口会通过 AHK 自身的暂停命令失活，界面以绿色/红色显示状态。该成品按固定 SHA-256 审计，不使用独立 `.ahk` 脚本；其内嵌的 AutoHotkey v1.0.48.05 运行时仍按 GPL-2.0 提供许可证和对应源码。

从 1.4.8 起，产品界面和运行链路已停用内置键盘连发。旧配置中的键盘模式会在启动时迁移为禁用的左键连点模式，旧键盘连发开关热键被忽略。1.4.9 起退役的 `GenshinTools-input.exe` 不再构建或进入便携包，升级后首次启动也会清理安装根目录中的同名旧文件。用户不再需要为了 Genshin Tools 的产品功能安装 Interception 驱动。仓库保留旧实现和测试记录仅用于历史审计，不构成可用功能入口。键盘连发只使用便携包内的 `AHK_F.exe`。

鼠标 down/up 继续使用与开源 [QuickInput](https://github.com/ChiyukiGana/Quickinput) 一致的逐事件 `SendInput` 形态。注入启动前会按精确 PID、创建时间和完整路径捕获并停止用户已经运行的 `AHK_F.exe` 或 `quickinput.exe`；注入 helper/Running 屏障与其后的独立五秒延时完成后才按原路径重启。等待被新的游戏生命周期打断时，工具所有权会保留到下一轮而不会提前恢复；若重启后才发生取消，则精确停止新实例并以新 PID/创建时间重新排队。注入失败且没有游戏进程时才恢复原工具。

从 1.5.6 起，停止兼容输入工具时使用同一个已打开进程句柄核验映像路径、创建时间和退出状态，避免 PID 重开及自然退出与 `TerminateProcess` 并发造成的误报。若终止调用返回错误但该句柄已确认退出，则按目标已达成处理；仍在运行时保留原错误。注入审计、启动预检、输入准备及 helper 失败会写入 `data\logs\genshin-tools.log`，后台任务错误包含 `kind`、`taskID` 和完整错误文本。

从 1.5.7 起，注入 helper 在 DLL 加载后的模块快照检查中，仅对 `ERROR_BAD_LENGTH` 做有截止时间的重试，并复用原注入超时预算。其他错误立即返回；失败日志补充具体 API、PID 和快照尝试次数，避免模块列表瞬时变化被直接判为注入失败。

从 1.6.0 起，FuFuPlugin 下载改用其迁移后的 FufuLauncher 组织仓库与 GitHub Contents API raw 媒体接口，并已用游戏 7.1、FuFuPlugin 1.7.0 官方包完成在线安装审计。插件修复、兼容审计和注入启动都会先重新检查当前游戏路径、版本与渠道，避免启动器跨游戏更新保持运行时继续使用旧候选；刷新后的游戏版本仍必须与插件安装时生成的显式兼容清单一致。

从 1.7.0 起，跟进 FufuLauncher 1.7.2.2 / FuFuPlugin 1.7.2（构建 1.7.2.2）与游戏 7.2。动态 INI 支持新版 62 项设置，修复时保留兼容用户值；安装及启动前同时复核插件声明的游戏版本和本地精确版本清单。新版主插件要求有效的嵌入式 Authenticode 签名，使用现有 Windows 信任库离线验证，不自动安装证书，不代表已查询实时吊销状态；信任检查失败时保留原安装并显示错误。资源进度显示已校验复用量，切回官服清理新增的旧渠道 SDK 文件且不依赖网络。详见 [上游适配记录](docs/upstream-adoption-2026-11-05.md)。

## 使用

### 首页与托盘启动

主窗口首页提供“注入启动”和“纯净启动”。Win11 通知区域的 Genshin Tools 图标右键菜单也提供同名入口，两处调用完全相同的启动流程、配置校验和运行状态判定。

托盘右键菜单顺序如下：

1. 显示主窗口
2. 注入启动
3. 纯净启动
4. 退出

“注入启动”使用当前已启用且已通过审计的注入模块；“纯净启动”不加载注入模块。如需查看配置不完整、游戏已运行或启动失败等详细状态，可从托盘恢复主窗口查看。

### 构建便携包

在仓库根目录构建、校验并生成 [config/VERSION](config/VERSION) 对应的 Windows x64 便携 ZIP：

```powershell
./scripts/test.ps1
./scripts/build.ps1 -Configuration Both
./scripts/verify-artifact.ps1
./scripts/package-portable.ps1
```

默认输出为 `artifacts/release/GenshinTools-<VERSION>-windows-amd64-portable.zip`，同时生成 SHA-256 校验文件。压缩包可解压到普通可写目录中使用；运行时配置、日志、缓存及模块数据保存在主程序同级的 `data/` 目录。完整工具链与发布规则见 [构建与验证](docs/build.md)。

当前版本便携包输出名为 `GenshinTools-1.7.1-windows-amd64-portable.zip`，生成后 SHA-256 见同目录的 `.zip.sha256` 文件；包内 `release.json` 记录各产品文件的大小与校验值。

## 仓库目录

- `cmd/`、`internal/`、`tools/`：程序入口、内部实现与维护工具。
- `assets/`：应用清单和图标源图；`config/`：产品版本与上游审计基线。
- `docs/`、`LICENSES/`：项目文档、许可政策、第三方声明与许可原文。
- `scripts/`：构建、测试和打包；`artifacts/release/`：本地生成的便携包。

`go.mod` 和 `go.sum` 留在根目录，便于直接运行 `go test ./...`。仓库整理不改变便携包内的文件路径。

## FufuLauncher 致敬与引用

本项目是对 [FufuLauncher/FufuLauncher](https://github.com/FufuLauncher/FufuLauncher) 的独立 Go + Win32 重构。衷心感谢 FufuLauncher Dev Team 及其贡献者公开项目、产品思路和插件生态；本项目的范围梳理、上游行为对照以及插件商店协议适配都以该项目为重要参考。

- FufuLauncher 采用 [MIT License](https://github.com/FufuLauncher/FufuLauncher/blob/master/LICENSE)；本仓库保留了对应许可证副本和第三方声明。
- 插件模块包与商店数据固定使用 FufuLauncher 当前公开的官方来源；本项目不自建、不运营另一套插件商店，也不发布自有商店目录协议。
- `data\plugins\catalog.json` 只是 Fufu 商店 API 响应的本地校验缓存，不是独立商店或可供第三方托管的目录格式。
- 插件目录约定参考 Fufu 的开源 [FufuLauncher.UnlockerIsland](https://github.com/FufuLauncher/FufuLauncher.UnlockerIsland)：识别 `Plugins\<id>\config.ini` 的 `File=*.dll`。本项目不复制其 Launcher 二进制，而由现有隔离 helper 在加载前增加路径、ZIP、SHA-256、PE、依赖和当前游戏版本复核。
- “配置目标”中的 FuFuPlugin 主插件按 Fufu 当前源码声明的 [FuFuPlugin.zip 官方 GitHub 路径](https://github.com/FufuLauncher/FufuLauncher--Plugins/blob/main/FuFuPlugin.zip)按需下载，本仓库不随包再分发该二进制。界面读取上游 `config.ini`，一次性生成全部 `bool/int/float/string/key` 配置控件；配置、已安装插件和商店插件列表均使用按条目数量自适应的原生滚动条，并在行间保留小间距。下载/修复、`.dll/.disabled` 启停和注入开关保持功能兼容，但不复刻原界面。
- 主插件包没有随 Fufu 商店 API 提供固定 SHA-256；本项目会记录每次实际下载的 SHA-256，并在激活前执行受限 ZIP、amd64 PE、依赖和当前游戏兼容审计。其二进制授权不能由 FufuLauncher 主仓库的 MIT 许可证推定，本地标记为 `UNSPECIFIED-FUFU-BUNDLE`。
- FuFuPlugin 修复会迁移新旧 INI 中仍兼容的用户配置，新字段采用上游默认值；同一语义版本的不同包内容使用独立修订指纹参与事务恢复和回滚。商店依赖必须先使用依赖插件自己的验证令牌完成审计安装，程序不会把某个插件的令牌转发给其他依赖包。
- 人机验证使用系统默认浏览器打开 Fufu 官方验证页；项目仍不嵌入浏览器。用户可粘贴验证页返回的 `dl_token` 或完整 JSON，令牌只在内存中使用且不会保存。
- 安装器不执行 Fufu 的远程 Lua，只实现官方 ZIP 下载、哈希校验和受限目录/INI 转换。无法映射为单一根 DLL、含额外可执行格式或无法通过审计的插件会失败关闭。
- Fufu 商店中的插件由各插件作者提供，插件自身的许可证、支持与风险不等同于 FufuLauncher 的 MIT 许可证，也不由本项目背书。商店未提供许可证字段时，本地记录为 `UNSPECIFIED-FUFU-STORE`，这不代表授予再分发权限。
- 本项目不是 FufuLauncher 官方版本，与 FufuLauncher Dev Team 没有隶属或官方合作关系；名称与链接仅用于说明重构对象、兼容来源和致谢。

## 开工前文档

- [需求总表与唯一代码执行顺序](docs/implementation-order.md)
- [重构与实施路线](docs/refactor-roadmap.md)
- [功能范围矩阵](docs/upstream-scope-matrix.md)
- [Go + Win32 稳定性风险与验收清单](docs/go-win32-stability-checklist.md)
- [上游自动对照方案](docs/upstream-sync-plan.md)
- [2026-09-24 FuFuPlugin 1.7.0 聚焦采用记录](docs/upstream-adoption-2026-09-24.md)
- [2026-11-05 FufuLauncher 1.7.2.2 / 游戏 7.2 适配记录](docs/upstream-adoption-2026-11-05.md)
- [上游基线锁定文件](config/upstream.lock.json)
- [构建与验证](docs/build.md)
- [S01 验收记录](docs/s01-verification.md)
- [S02 验收记录](docs/s02-verification.md)
- [S03 输入增强验收记录](docs/s03-verification.md)
- [S04 游戏发现与只读状态验收记录](docs/s04-verification.md)
- [S05 纯净启动与启动设置验收记录](docs/s05-verification.md)
- [S06 资源管理验收记录](docs/s06-verification.md)
- [S07 区服与本地增强验收记录](docs/s07-verification.md)
- [S08 截图与性能覆盖层设计](docs/s08-design.md)
- [S08 截图与性能覆盖层验收记录](docs/s08-verification.md)
- [S09 注入适配层设计与上游二进制审计](docs/s09-design.md)
- [S09 注入适配层验收记录](docs/s09-verification.md)
- [S10 插件管理、配置与商店设计](docs/s10-design.md)
- [S10 插件管理、配置与商店验收记录](docs/s10-verification.md)
- [S11 程序设置、语言与 UI 收尾设计](docs/s11-design.md)
- [S11 程序设置、语言与 UI 收尾验收记录](docs/s11-verification.md)
- [S12 本程序更新与上游自动对照设计](docs/s12-design.md)
- [S13 发布回归验证记录](docs/s13-verification.md)
- [当前全量项目审计](docs/full-audit-s12.md)

## 当前结论

- 执行顺序：`S00`～`S13` 的代码、自动门禁和便携发布链路均已完成，项目级 MIT 许可证已确定。1.7.0 聚焦适配 FufuLauncher 1.7.2.2 / 游戏 7.2，完整仓库基线与新版专项采用记录分别维护；发布门禁包括全仓测试、PE/版本/清单校验、ZIP 重开及 SHA-256 校验；真实游戏/桌面矩阵由项目所有者执行。
- UI：纯 Windows 原生、简洁暗色、少动画；不复刻上游 WinUI 的复杂视觉层。
- 输入：内置功能仅保留鼠标左/右键连点及各自独立开关热键；鼠标继续使用逐事件 `SendInput`，每次输出前核对前台游戏窗口，并仅接受路径、PID 与创建时间均已核验的原神进程。键盘连发只由便携包 `AHK_F.exe` 提供，并可选择随游戏启动/关闭。
- 更新：自动发现和生成上游差异报告，但不自动把上游代码或新功能合入本项目。
- 稳定性：所有后台工作与 Win32 UI 线程隔离，按专项风险清单逐阶段过门禁。
- 基线：上游 `master` 固定到已审查的 `5f6af35fcb90807d5db390ed4af58ca09ddd381c`（2026-07-22 UTC）；逐项结论见 `docs/upstream-disposition-2026-07-22.md`。
- 注入：默认关闭；只接受 `data\injection\modules` 中来源、许可证、SHA-256、PE、文件版本和游戏版本全部匹配的模块，并由独立管理员 helper 重复核验。兼容工具停止使用单句柄身份校验，所有启动失败均保留结构化日志。FuFuPlugin 仅按需下载，不打包进本项目发布物。
- 插件生态：商店来源固定为 FufuLauncher 官方服务，不提供自定义目录 URL，也不建设或运营独立插件商店。


https://github.com/x-wink/flair-bloom
