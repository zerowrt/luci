#
# Copyright (C) 2008-2019 Jerrykuku
#
# This is free software, licensed under the Apache License, Version 2.0 .
#

include $(TOPDIR)/rules.mk

LUCI_TITLE:=Argon Theme
LUCI_DEPENDS:=+luci-base +USE_APK:uclient-fetch +wget-ssl +ca-bundle +jsonfilter +ucode-mod-math +flock +coreutils +coreutils-timeout
PKG_VERSION:=3.2.3
PKG_RELEASE:=20261222
PKG_LICENSE:=Apache-2.0 MIT

CONFIG_LUCI_CSSTIDY:=
CONFIG_LUCI_UTMIN:=
LUCI_MINIFY_UT:=0

define Package/luci-theme-argon/conffiles
/etc/config/argon
endef

include ../../luci.mk

# call BuildPackage - OpenWrt buildroot signature
