include $(TOPDIR)/rules.mk

PKG_NAME:=luci-app-poe-controller
PKG_VERSION:=20261224
PKG_RELEASE:=3
PKG_PO_VERSION:=$(PKG_VERSION)-r$(PKG_RELEASE)
PKG_LICENSE:=GPL-2.0-only
PKG_MAINTAINER:=ViKing <viking.yfy@qq.com>

LUCI_TITLE:=LuCI PoE controller
LUCI_DEPENDS:=+poe-controller +luci-base +rpcd-mod-file
LUCI_DESCRIPTION:=LuCI interface for the PoE controller service.

include ../../luci.mk

# call BuildPackage - OpenWrt buildroot signature
