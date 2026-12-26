# FairyClient 1.3.5

[官网下载](https://www.fairymc.cn/downloads) · [GitHub 发布页](https://github.com/FairyMCDev/FairyClient-Releases/releases/tag/v1.3.5)

本次更新合入周年资源与 8 套免费元旦铭牌和气泡。登录服与大厅完成更新后，在主大厅、周年大厅或周年博物馆输入 /cosmeticshop decor，选择「元旦 · 跨年」或「元旦 · 迎新」即可穿戴。元旦素材由水豚像素工作室制作，授权声明随资源包保留。

已经在使用 1.3.4 的玩家可等待启动器后台下载完成后重启游戏。本次沿用 Fairylandsmod 1.3.4。更早版本的 NeoForge 1.21.11 玩家请升级完整包。

选择 Fabric 或 NeoForge 的 Windows x64 完整包，解压到新目录后运行 PCL-Fairylands.exe。两个包均预装 Minecraft 1.21.11、26.2 和 26.3，默认选择 1.21.11。已有账号和存档请提前备份。

游戏启动时加载内置的 Fairylands.zip。登录服启用匹配功能后，只要启用的资源与服务器版本一致，登录和切服时就能跳过通用包的重复加载。部分玩法、活动和自定义房屋仍会单独加载所需资源。进入 TheCadence 时建议选择 1.21.11。

- 如果已经启用了 Fairylands.zip，进服时仍显示“加载材质包”，请先选“暂不加载”，避免同时加载两份资源。普通模式下时装馆暂不可用。
- 如果提示“内置资源包未匹配”，可选“先进入大厅”。请让官方启动器完成后台更新，再重启游戏。
- 想立即使用服务器资源时，先在“选项 → 资源包”中停用 Fairylands.zip，等游戏加载完成后重新连接，再选“加载材质包”。

Esc 打开原版暂停菜单。按 R 打开客户端设置，输入 /hub 返回大厅。启动器在后台校验资源和公告更新，下载完成后下次启动游戏生效。

| 加载器 | 完整包 | 大小 | 许可及启动器修改源码 |
| --- | --- | --- | --- |
| Fabric | [下载 Windows x64](https://github.com/FairyMCDev/FairyClient-Releases/releases/download/v1.3.5/PCL-Fairylands-Fabric-1.21.11-1.3.5-Windows-x64.zip) | 1064.6 MiB | [查看说明](docs/third-party-notices-1.3.5-fabric.html) |
| NeoForge | [下载 Windows x64](https://github.com/FairyMCDev/FairyClient-Releases/releases/download/v1.3.5/PCL-Fairylands-NeoForge-1.21.11-1.3.5-Windows-x64.zip) | 1174.2 MiB | [查看说明](docs/third-party-notices-1.3.5-neoforge.html) |

单独的 Fairylands.zip 用于资源更新。两个 client-index 清单带有签名。独立 Mod 文件只适用于对应游戏版本和加载器。配置更新保留个人按键、画质和手动停用资源包的选择。

## 完整包 SHA-256

- Fabric 用 `11fcda8fa2a6b4458f444a53cc14a0cbc8d88812fd7d35fd0dd87f384fac019e`

- NeoForge 用 `91fef559ed94cb1a6807afdc86419938951691e6bd8ebd15b7549f8f34087164`

PCL 原作者为龙腾猫跃。Fairylands 使用 PCL 第三方美化版。Fairylandsmod 自有部分适用[专有使用许可](LICENSE)，第三方组件保留各自许可。
