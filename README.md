# XG-040G-MD 云编译

Nokia XG-040G-MD（Airoha AN7581）PON 路由器的 OpenWrt/PonWrt GitHub Actions 云编译仓库。

- 源码：[ztb666ai/ponwrt](https://github.com/ztb666ai/ponwrt)（fork 自 [pbs05/ponwrt](https://github.com/pbs05/ponwrt)，分支 `master`，内核 6.18，apk 包管理）
- 骨架：[ztb666ai/Actions-OpenWrt-AN758X](https://github.com/ztb666ai/Actions-OpenWrt-AN758X)
- 默认机型：`nokia_xg-040g-md-ubi`，默认变体：`openclash`
- 产出：**仅 XG-040G-MD 的 UBI 固件（.itb / FIT 镜像）**，发布到 Release

## 使用方法

进入 **Actions → Build PonWrt XG-040G-MD (AN7581) → Run workflow**：

| 参数 | 默认值 | 说明 |
|------|--------|------|
| source | fork | 源码仓库（ztb666ai/ponwrt） |
| branch | master | 源码分支 |
| soc | an7581 | SoC 平台 |
| profile | nokia_xg-040g-md-ubi | 机型 |
| proxy | openclash | 代理变体（openclash / daeuniverse-dae / -honk / -both / 留空） |

首次构建需编译工具链（约 2-3 小时），之后命中缓存约 1 小时。
固件发布在 Release 页，tag 形如 `ponwrt-an7581-nokia_xg-040g-md-ubi-master-openclash`。

## 相对上游的定制

| 类别 | 内容 |
|------|------|
| 代理插件 | [nikki-concord](https://github.com/user-7392/nikki-concord)（Rust Concord 内核 + Zashboard，预编译 ipk 封装进固件，见 `packages/luci-app-nikki-concord`） |
| 文件管理 | [luci-app-harbor-file](https://github.com/destan19/luci-app-harbor-file) |
| USB 无线网卡 | rtw88 家族：8811CU(`kmod-rtw88-8821cu`) / rtl8812au(`kmod-rtw88-8812au`) / 8814au(`kmod-rtw88-8814au`)；mt76 家族：MT7921AU(`kmod-mt7921u`) / MT7612U(`kmod-mt76x2u`)；含 wpad-openssl / wireless-regdb |
| NTP 服务器 | `ntp.ntsc.ac.cn` `ntp1.aliyun.com` `cn.pool.ntp.org` `time.cloudflare.com`（`files/etc/uci-defaults/97-hostname-ntp-cn`） |
| Web 终端 | luci-app-ttyd（中文） |
| 主机名 | `XG-040G-MD`（开机后 LuCI 概览页即显示） |
| 定时重启 | luci-app-autoreboot + 中文包 |
| 中文 | `CONFIG_LUCI_LANG_zh_Hans=y`，所有已安装 LuCI 应用自动带 zh-cn 中文包（不裁剪） |
| 上游保留 | luci-app-airoha-npu、PON 全家桶（pond/ponctl/luci-app-pon）、温度显示（tempinfo）、USB 自动挂载 /opt、中国时区 |

## 目录说明

```
.github/workflows/build-ponwrt.yml   # 编译流水线
configs/nokia_xg-040g-md-ubi.config  # XG-040G-MD 机型配置（含新增驱动/插件）
diy-part1.sh                         # 拉取插件（airoha-npu / harbor-file / nikki-concord 封装等）
diy-part2.sh                         # 主机名/时区/固件版本后缀/自定义包
files/                               # 注入 rootfs：温度、NTP、主机名等
packages/luci-app-nikki-concord/     # nikki-concord 预编译 ipk 封装包
```

## 刷机提示

- 仅适用于 XG-040G-MD 的 UBI 分区布局（`nokia_xg-040g-md-ubi`）。
- 刷机前请用 AN758x-Stock2UBI 备份原厂 flash；刷机后需恢复 PON/校准数据（bosa、ri）。
- sysupgrade 使用 `.itb`（FIT 镜像），系统已内置 `fitblk`。

## 致谢

- [pbs05/ponwrt](https://github.com/pbs05/ponwrt) / [ztb666ai/Actions-OpenWrt-AN758X](https://github.com/ztb666ai/Actions-OpenWrt-AN758X)
- [user-7392/nikki-concord](https://github.com/user-7392/nikki-concord) / [destan19/luci-app-harbor-file](https://github.com/destan19/luci-app-harbor-file)
- [OpenClash](https://github.com/vernesong/OpenClash) / [ImmortalWrt](https://github.com/immortalwrt/immortalwrt)
