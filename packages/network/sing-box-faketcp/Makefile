include $(TOPDIR)/rules.mk

PKG_NAME:=sing-box-faketcp
PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=https://github.com/ericcug/sing-box-faketcp.git
PKG_SOURCE_VERSION?=$(shell git ls-remote --tags --sort=-v:refname $(PKG_SOURCE_URL) '*-faketcp' 2>/dev/null | grep -v '\^{}' | head -n1 | sed 's|.*refs/tags/||')
ifeq ($(PKG_SOURCE_VERSION),)
  PKG_SOURCE_VERSION:=master
endif
PKG_VERSION:=$(shell echo "$(PKG_SOURCE_VERSION)" | sed 's/^v//; s/-faketcp.*//; s/-\([a-z]*\)\.\([0-9]*\)/_\1\2/g')
ifeq ($(PKG_VERSION),master)
  PKG_VERSION:=0.0.0_git
endif
PKG_RELEASE:=1
PKG_MIRROR_HASH:=skip

PKG_LICENSE:=GPL-3.0-or-later
PKG_LICENSE_FILES:=LICENSE
PKG_MAINTAINER:=ericcug

PKG_BUILD_DEPENDS:=golang/host
PKG_BUILD_PARALLEL:=1
PKG_USE_MIPS16:=0

GO_PKG:=github.com/sagernet/sing-box
GO_PKG_BUILD_PKG:=$(GO_PKG)/cmd/sing-box
GO_PKG_TAGS:=with_gvisor with_quic with_dhcp with_wireguard with_utls with_acme with_tailscale with_naive_outbound with_openconnect badlinkname tfogo_checklinkname0
ifeq ($(CONFIG_USE_GLIBC),)
  GO_PKG_TAGS+=with_musl
endif
GO_PKG_LDFLAGS:=-checklinkname=0
GO_PKG_LDFLAGS_X:= \
	$(GO_PKG)/constant.Version=$(patsubst v%,%,$(PKG_SOURCE_VERSION))

include $(INCLUDE_DIR)/package.mk
include $(TOPDIR)/feeds/packages/lang/golang/golang-package.mk

ifeq ($(CONFIG_USE_GLIBC),y)
  TARGET_LDFLAGS:=$(filter-out -fuse-ld=bfd,$(TARGET_LDFLAGS)) -fuse-ld=lld
endif

define Package/sing-box-faketcp
  SECTION:=net
  CATEGORY:=Network
  TITLE:=The universal proxy platform (with faketcp)
  URL:=https://github.com/ericcug/sing-box-faketcp
  DEPENDS:=$(GO_ARCH_DEPENDS)
  USERID:=sing-box=5566:sing-box=5566
endef

define Package/sing-box-faketcp/description
  sing-box is the universal proxy platform.
  This version includes faketcp support.
endef

define Package/sing-box-faketcp/install
	$(call GoPackage/Package/Install/Bin,$(PKG_INSTALL_DIR))
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/usr/bin/sing-box $(1)/usr/bin/
	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/sing-box.init $(1)/etc/init.d/sing-box
endef

$(eval $(call GoBinPackage,sing-box-faketcp))
$(eval $(call BuildPackage,sing-box-faketcp))
