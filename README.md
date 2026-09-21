# LazyForza Components

LazyForza 可选组件分发仓库。此处提供经过签名校验的房主组件，供客户端按需下载和独立更新；下载站不参与玩家之间的比赛通信。

- 客户端与房主适配源码：[Laz22y/LazyForza](https://github.com/Laz22y/LazyForza)
- 服务端核心与 Web 总控源码：[Laz22y/LazyForza.RaceServer](https://github.com/Laz22y/LazyForza.RaceServer)
- 使用与更新说明：[直连房间文档](https://github.com/Laz22y/LazyForza/blob/main/docs/ESTATE_PEER_ROOMS.md)
- 下载镜像：[GitHub](https://github.com/Laz22y/LazyForza.Components/releases) · [GitCode](https://gitcode.com/Laz22y/LazyForza.Components/releases)

组件编号跟随所封装的服务端版本，例如 `0.6.0-r1`；`r1` 是可独立递增的房主组件修订号。实际源代码提交、客户端兼容范围和校验信息保存在签名清单中。预览组件会标为预发布。

推荐在 LazyForza 的「地产赛事 → 直连房间 → 创建房间 → 房主组件」中安装和检查更新。离线升级时，下载同一版本的 ZIP 和 `estate-peer-component.signed.json`，放入同一文件夹后选择「导入离线包」。无需解压或单独启动组件。`.sha256` 供手工检查完整性；客户端还会验证清单签名及每个文件。

仅房主需要安装此组件。加入房间功能内置在客户端中。组件包含 .NET / ASP.NET 运行时，其许可和第三方声明随包提供；LazyForza 源码许可见各源码仓库。

---

Distribution of optional LazyForza components. Releases contain signed host packages, checksums and compatibility manifests. The version follows the bundled RaceServer version; the `r` suffix identifies an independently updatable host revision. Install and update through LazyForza, or import the ZIP with its signed manifest for offline upgrades. Download mirrors do not participate in races or peer discovery. Source and usage links are listed above.
