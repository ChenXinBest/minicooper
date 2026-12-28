# minicooper - Personal Scoop Bucket

个人 [Scoop](https://scoop.sh) bucket，用于在 Windows 上快速安装下列软件。

## 收录列表

| App                | 用途                                          |
| ------------------ | --------------------------------------------- |
| `lazygit`          | Git 命令的简易终端 UI                        |
| `netcatty`         | AI 驱动的终端 + SSH 客户端                    |
| `opencode`         | AI 编程代理（CLI）                            |
| `opencode-desktop` | AI 编程代理（桌面应用）                       |
| `open-code-review` | 阿里巴巴 AI 代码审查 CLI                      |
| `filezilla`        | 快速可靠的跨平台 FTP、FTPS 和 SFTP 客户端    |
| `innounpacker`     | Inno Setup 解包器 GUI                        |
| `vcredist2022`     | Microsoft Visual C++ 2015-2022 可再发行组件   |
| `arke`             | 高性能 Windows 文件资源管理器                |
| `argus`            | 现代风格的 Windows 任务管理器                |
| `sniplite`         | 轻量级截图与贴图工具                         |

## 安装

```powershell
scoop bucket add minicooper https://github.com/ChenXinBest/minicooper
scoop install minicooper/lazygit
scoop install minicooper/netcatty
scoop install minicooper/opencode
scoop install minicooper/opencode-desktop
scoop install minicooper/open-code-review
scoop install minicooper/filezilla
scoop install minicooper/innounpacker
scoop install minicooper/vcredist2022
scoop install minicooper/arke
scoop install minicooper/argus
scoop install minicooper/sniplite
```

## 架构支持

manifest 通常同时支持 `x64` 和 `arm64` 架构，Scoop 会自动选择匹配版本。
例外：`sniplite` 上游仅提供 Windows x64 构建，`mysql-shell` 同样只有 x64。

## 自动更新

通过 GitHub Actions + [Excavator](https://github.com/ScoopInstaller/Excavator) 每 4 小时检查上游版本，有新版本会自动开 PR。详见 `.github/workflows/excavator.yml`。

## 贡献

本仓库收录个人维护的 12 个 manifest。如需添加其他软件，请 fork 后自行管理。