# FairyClient 1.3.4

[官网下载](https://www.fairymc.cn/downloads) · [GitHub 发布页](https://github.com/FairyMCDev/FairyClient-Releases/releases/tag/v1.3.4)

本版修复了 NeoForge 1.21.11 进服时偶发的断开。使用旧版 NeoForge 1.21.11 的玩家请升级完整包，自动资源更新不会替换模组。

选择 Fabric 或 NeoForge 的 Windows x64 完整包，解压到新目录后运行 PCL-Fairylands.exe。两个包均预装 Minecraft 1.21.11、26.2 和 26.3，默认选择 1.21.11。已有账号和存档请提前备份。

游戏启动时加载内置仙境资源。登录服启用匹配功能后，使用同版资源即可跳过进服时的再次加载。可在选项中停用 Fairylands.zip。手动停用、加载失败或本地版本不同，仍可在登录时选择服务器资源。

Esc 打开原版暂停菜单。按 R 打开客户端设置，输入 /hub 返回大厅。启动器在后台校验资源和公告更新，下载完成后下次启动游戏生效。

| 加载器 | 完整包 | 大小 | 许可及启动器修改源码 |
| --- | --- | --- | --- |
| Fabric | [下载 Windows x64](https://github.com/FairyMCDev/FairyClient-Releases/releases/download/v1.3.4/PCL-Fairylands-Fabric-1.21.11-1.3.4-Windows-x64.zip) | 1001.5 MiB | [查看说明](docs/third-party-notices-1.3.4-fabric.html) |
| NeoForge | [下载 Windows x64](https://github.com/FairyMCDev/FairyClient-Releases/releases/download/v1.3.4/PCL-Fairylands-NeoForge-1.21.11-1.3.4-Windows-x64.zip) | 1111.1 MiB | [查看说明](docs/third-party-notices-1.3.4-neoforge.html) |

单独的 Fairylands.zip 用于资源更新。两个 client-index 清单带有签名。独立 Mod 文件只适用于对应游戏版本和加载器。配置更新保留个人按键、画质和手动停用资源包的选择。

## 完整包 SHA-256

- Fabric 用 `c14f2b898aa34b5d4c3ea0dbd294bb8f465099d068490cbdc5ae29652e791278`

- NeoForge 用 `4117d896a1d704db7be84987425a568047f2fe9739ef390710232d28f984d600`

PCL 原作者为龙腾猫跃。Fairylands 使用 PCL 第三方美化版。Fairylandsmod 自有部分适用[专有使用许可](LICENSE)，第三方组件保留各自许可。
