# BA 离线仿真与调轴

本分支包含 [调轴 Skill](.agents/skills/ba-axis/SKILL.md)、[CLI 使用说明](tools/axis-cli/README.md) 和相应的回放代码。

## 下载原生仿真包

Windows x64 原生仿真包位于本私有仓库的 **`offline-20261204` Release**，在 **Assets** 中选 `BA-Offline-Windows-x64-20261204.zip`（约 131 MB）。请用有仓库访问权限的 GitHub 账号打开下载链接。

[打开 Release](https://github.com/jackatls/ba-offline-simulator/releases/tag/offline-20261204) · [下载 ZIP](https://github.com/jackatls/ba-offline-simulator/releases/download/offline-20261204/BA-Offline-Windows-x64-20261204.zip) · [SHA-256 校验文件](https://github.com/jackatls/ba-offline-simulator/releases/download/offline-20261204/BA-Offline-Windows-x64-20261204.zip.sha256)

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
