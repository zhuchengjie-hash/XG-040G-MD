# ============================================================
# luci-app-nikki-concord —— 预编译包封装
#
# 上游 https://github.com/user-7392/nikki-concord 不提供
# buildroot 包结构，Release 直接发布 ipk/apk：
#   - Nikki LuCI 界面 + 服务脚本（独立命名空间，服务 -> Nikki Concord）
#   - Rust Concord 内核（usr/libexec/nikkic/concord.gz，首启解压）
#   - Zashboard 面板 + 自带 zh-cn 翻译
#
# 本封装把预编译 ipk（aarch64_cortex-a53，与 AN7581 目标一致）
# 作为源码下载，Build 阶段解出 data.tar.gz，install 阶段直接
# 释放进 rootfs，绕开 apk 仓库 ABI/索引问题。
# ============================================================
include $(TOPDIR)/rules.mk

PKG_NAME:=luci-app-nikki-concord
PKG_VERSION:=0.1.0
PKG_RELEASE:=r37
PKG_MAINTAINER:=user-7392 <user-7392@users.noreply.github.com>
PKG_LICENSE:=GPL-3.0-or-later
PKG_CONFIG_DEPENDS:=

# 预编译 ipk（sha256 与上游 Release 一致）
PKG_SOURCE:=luci-app-nikki-concord-0.1.0-r37_aarch64_cortex-a53.ipk
PKG_SOURCE_URL:=https://github.com/user-7392/nikki-concord/releases/download/v0.1.0-r37
PKG_HASH:=6ddc18840d6d4777318c056008ab695138fb32c903fee85b7e8e03ffb9447057

include $(INCLUDE_DIR)/package.mk

define Package/luci-app-nikki-concord
  SECTION:=luci
  CATEGORY:=LuCI
  SUBMENU:=3. Applications
  TITLE:=Nikki Concord (Rust Concord core, standalone namespace)
  URL:=https://github.com/user-7392/nikki-concord
  # 与预编译包 control 的 Depends 保持一致
  DEPENDS:=+luci-base +rpcd-mod-ucode +ucode-mod-uci +ca-bundle +curl +yq \
	+busybox +ip-full +jsonfilter +firewall4 +nftables-json \
	+kmod-inet-diag +kmod-nft-socket +kmod-nft-tproxy +kmod-tun +kmod-dummy
  PKGARCH:=aarch64_cortex-a53
endef

define Package/luci-app-nikki-concord/description
  OpenWrt Nikki 服务脚本与 LuCI 界面的独立命名空间移植，
  集成 Rust 编写的 Concord 内核与 Zashboard 面板。
  本包封装上游 Release 预编译 ipk，不改写其内容。
endef

# 默认 Build/Prepare 会把 ipk（本质是 tar.gz）解到 PKG_BUILD_DIR，
# 得到 control.tar.gz / data.tar.gz / debian-binary，无需自定义。

define Build/Configure
endef

define Build/Compile
endef

define Package/luci-app-nikki-concord/install
	$(TAR) -C $(1) -xzf $(PKG_BUILD_DIR)/data.tar.gz
endef

$(eval $(call BuildPackage,luci-app-nikki-concord))
