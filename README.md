# BA 离线仿真与调轴

本分支包含 [调轴 Skill](.agents/skills/ba-axis/SKILL.md)、[CLI 使用说明](tools/axis-cli/README.md) 和相应的回放代码。

## 下载原生仿真包

Windows x64 原生仿真包位于本私有仓库的 **`offline-20261204` Release**，在 **Assets** 中选 `BA-Offline-Windows-x64-20261204.zip`（约 131 MB）。请用有仓库访问权限的 GitHub 账号打开下载链接。

[打开 Release](https://github.com/jackatls/ba-offline-simulator/releases/tag/offline-20261204) · [下载 ZIP](https://github.com/jackatls/ba-offline-simulator/releases/download/offline-20261204/BA-Offline-Windows-x64-20261204.zip) · [SHA-256 校验文件](https://github.com/jackatls/ba-offline-simulator/releases/download/offline-20261204/BA-Offline-Windows-x64-20261204.zip.sha256)

## 下载血量识别模型

同一个 Release 的 **Assets** 里提供 `BA-Handoff-HUD-v3-Models.zip`（约 6.3 MB），包含左侧精确 HP 和右侧剩余血条数识别用的四个权重，以及逐文件校验清单。解压后，把 `models/hud_v1/` 合并到 Handoff 运行目录的同名路径，保留原有计时模型及其他文件。 [下载 HUD 模型包](https://github.com/jackatls/ba-offline-simulator/releases/download/offline-20261204/BA-Handoff-HUD-v3-Models.zip)

同一个 Release 也提供启用 HP、包含 `AxisHudReader` 的 `desktop-all.jar`（约 28 MB）。把它放到 `tools\handoff-desktop\desktop-all.jar`，将实战凹分配置的 `readerCommand` classpath 指向它。实战仍需匹配实际窗口布局的模板。 [下载实战 HUD JAR](https://github.com/jackatls/ba-offline-simulator/releases/download/offline-20261204/desktop-all.jar) · [客户端凹分说明](portable-kit/tools/ba-control/GRIND.md)

若现有视频转轴使用较早的 Handoff 模型包，请继续用原本的 `app.jar` 启动视频识别。本次 JAR 的 `WindowsCli` 需要固定版本对应的角色图库。

## 在 Windows 运行

- **跑预设**。解压 ZIP 后双击包内的 `start.cmd`。包内有 85 个预设、自带 Python、原生 DLL 和战斗数据，可独立运行。
- **用 Skill 和 CLI 调轴**。下载或克隆本分支，在本分支根目录执行下方命令。把 `$pack` 指向 ZIP 解压后包含 `catalog.json` 的目录。

```powershell
$pack = 'C:\BA-Offline-Windows-x64-20261204'
$py = Join-Path $pack 'python\python.exe'
& $py -B -X utf8 .\tools\axis-cli\ba_axis.py --pack $pack doctor
& $py -B -X utf8 .\tools\axis-cli\ba_axis.py --pack $pack list
```

导入录像、补轴、回放和留出验证见 [CLI 使用说明](tools/axis-cli/README.md)。若要跑预设之外的自定义编队，需准备相应的原生开局快照和战斗依赖。
