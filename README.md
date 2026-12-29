# FairyClient 1.3.6

[官网下载](https://www.fairymc.cn/downloads) · [GitHub 发布页](https://github.com/FairyMCDev/FairyClient-Releases/releases/tag/v1.3.6)

使用 1.3.5 Fabric 的玩家请直接下载 1.3.6 完整包。已修复旧版可能在启动时提示“更新清单中的版本组合无效”的问题。

请选择一个 Windows x64 完整包，解压到新目录后运行 PCL-Fairylands.exe。Fabric 和 NeoForge 均预装 Minecraft 1.21.11、26.2、26.3。升级时请先备份存档和个人配置。旧版启动器的资源更新不会替换启动器和模组。

大厅和时装资源随游戏启动加载。登录服匹配到相同版本后，进服跳过同一份包的重复下载和加载。仙境材质包固定启用，删除或修改后将停止启动。请恢复原件，或把完整包解压到新目录。个人资源包仍可自行管理。

按 Esc 或从主菜单进入「客户端设置 → 按键设置」。七个仙境快捷键默认留空，可以自行绑定、清除或查看冲突。需要改原版键位时，点「全部按键」。旧设置首次迁移时会释放仙境与 Iris 的出厂快捷键，原配置会在修改前备份到当前实例下的 .fairylands-backups。

新装默认 120 FPS 并启用垂直同步。无限帧率保护默认开启，选择无限制时以 120 FPS 运行。想自行决定上限，可在「客户端设置 → 游戏体验」关闭保护。手动设置的有限帧率不变。

连接 fairymc.cn 后可输入 /hub 返回大厅。部分玩法、活动和自定义房屋仍会加载独立资源。进入 TheCadence 建议选择 1.21.11。启动器可以后台更新资源和公告，下次启动游戏生效。检查更新失败时可继续使用已安装的完整版本。

| 加载器 | 完整包 | 大小 | 许可及启动器修改源码 |
| --- | --- | --- | --- |
| Fabric | [下载 Windows x64](https://github.com/FairyMCDev/FairyClient-Releases/releases/download/v1.3.6/PCL-Fairylands-Fabric-1.21.11-1.3.6-Windows-x64.zip) | 1055.0 MiB | [查看说明](docs/third-party-notices-1.3.6-fabric.html) |
| NeoForge | [下载 Windows x64](https://github.com/FairyMCDev/FairyClient-Releases/releases/download/v1.3.6/PCL-Fairylands-NeoForge-1.21.11-1.3.6-Windows-x64.zip) | 1164.5 MiB | [查看说明](docs/third-party-notices-1.3.6-neoforge.html) |

玩家只需下载一个 PCL 完整包。Fairylands.zip 和两份带签名的更新清单由客户端使用。独立 Mod 文件仅适用于配套的启动器、资源包、游戏版本和加载器。

## 完整包 SHA-256

- Fabric 用 `0cc6ef64cbcc81ffb9ba56a3b5c6a7a0d1f7159a04a543f6d74697606a858971`

- NeoForge 用 `0d0b47715096fe6baf2efef44994834a4d82789adb430a49a6e86688ea2644ad`

PCL 原作者为龙腾猫跃。Fairylands 使用 PCL 第三方美化版。Fairylandsmod 自有部分适用[专有使用许可](LICENSE)，第三方组件保留各自许可。
