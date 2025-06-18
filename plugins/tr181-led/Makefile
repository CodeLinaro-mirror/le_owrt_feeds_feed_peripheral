# WARNING: Automatically generated file using BAF (Build system Agnostic File) tooling
# WARNING: You should contribute changes to https://gitlab.com/prpl-foundation/components/core/plugins/tr181-led/-/blob/main/baf.yml instead
include $(TOPDIR)/rules.mk

PKG_NAME:=tr181-led
PKG_VERSION:=sah-next_v1.1.4
SHORT_DESCRIPTION:=TR-181 compatible plugin for device LEDs management

PKG_SOURCE:=tr181-led-sah-next_v1.1.4.tar.gz
PKG_SOURCE_URL:=https://gitlab.com/prpl-foundation/components/core/plugins/tr181-led/-/archive/sah-next_v1.1.4
PKG_HASH:=ec618d05ad337146528e7b4df7f4d82c5cc5a69b54d22cf471f0fd83262bf7a5
PKG_BUILD_DIR:=$(BUILD_DIR)/tr181-led-sah-next_v1.1.4
PKG_MAINTAINER:=Soft At Home <support.opensource@softathome.com>
PKG_LICENSE:=BSD-2-Clause-Patent
PKG_LICENSE_FILES:=LICENSE

COMPONENT:=tr181-led

PKG_RELEASE:=1

define SAHInit/Install
	install -d ${PKG_INSTALL_DIR}/etc/rc.d/
	ln -sfr ${PKG_INSTALL_DIR}/etc/init.d/$(COMPONENT) ${PKG_INSTALL_DIR}/etc/rc.d/S$(CONFIG_SAH_AMX_TR181_LED_START_ORDER)$(COMPONENT)
	ln -sfr ${PKG_INSTALL_DIR}/etc/init.d/$(COMPONENT) ${PKG_INSTALL_DIR}/etc/rc.d/K$(CONFIG_SAH_AMX_TR181_LED_STOP_ORDER)$(COMPONENT)
endef

include $(INCLUDE_DIR)/package.mk

define Package/$(PKG_NAME)
  CATEGORY:=prpl Foundation
  SUBMENU:=Ambiorix
  TITLE:=$(SHORT_DESCRIPTION)
  URL:=https://gitlab.com/prpl-foundation/components/core/plugins/tr181-led
  DEPENDS += +libamxc
  DEPENDS += +libamxp
  DEPENDS += +libamxd
  DEPENDS += +libamxo
  DEPENDS += +libamxm
  DEPENDS += +libsahtrace
  DEPENDS += +amxrt
  DEPENDS += +mod-dmext
  MENU:=1
endef

define Package/$(PKG_NAME)/description
	TR-181 compatible plugin for device LEDs management
endef

define Build/Compile
	$(call Build/Compile/Default, STAGINGDIR=$(STAGING_DIR) CONFIGDIR=$(STAGING_DIR) PKG_CONFIG_PATH=$(STAGING_DIR)/usr/lib/pkgconfig LIBDIR=/usr/lib INSTALL_LIB_DIR=/lib INSTALL_BIN_DIR=/bin RAW_VERSION=$(PKG_VERSION) HARDCO_HAL_DIR=$(STAGING_DIR)/usr/include CONFIG_SAH_AMX_TR181_LED_START_ORDER=$(CONFIG_SAH_AMX_TR181_LED_START_ORDER) CONFIG_SAH_AMX_TR181_LED_STOP_ORDER=$(CONFIG_SAH_AMX_TR181_LED_STOP_ORDER) CONFIG_SAH_AMX_TR181_LED_RUN_AS_USER=$(CONFIG_SAH_AMX_TR181_LED_RUN_AS_USER) CONFIG_SAH_AMX_TR181_LED_RUN_AS_GROUP=$(CONFIG_SAH_AMX_TR181_LED_RUN_AS_GROUP))
endef

define Build/Install
	$(call Build/Install/Default, install INSTALL=install D=$(PKG_INSTALL_DIR) DEST=$(PKG_INSTALL_DIR) STAGINGDIR=$(STAGING_DIR) CONFIGDIR=$(STAGING_DIR) PV=$(PKG_VERSION) PKG_CONFIG_LIBDIR=$(STAGING_DIR)/usr/lib/pkgconfig LIBDIR=/usr/lib INSTALL_LIB_DIR=/lib INSTALL_BIN_DIR=/bin RAW_VERSION=$(PKG_VERSION) HARDCO_HAL_DIR=$(STAGING_DIR)/usr/include CONFIG_GATEWAY=$(CONFIG_GATEWAY) CONFIG_ACCESSPOINT=$(CONFIG_ACCESSPOINT) CONFIG_SAH_AMX_TR181_LED_START_ORDER=$(CONFIG_SAH_AMX_TR181_LED_START_ORDER) CONFIG_SAH_AMX_TR181_LED_STOP_ORDER=$(CONFIG_SAH_AMX_TR181_LED_STOP_ORDER) CONFIG_SAH_AMX_TR181_LED_RUN_AS_USER=$(CONFIG_SAH_AMX_TR181_LED_RUN_AS_USER) CONFIG_SAH_AMX_TR181_LED_RUN_AS_GROUP=$(CONFIG_SAH_AMX_TR181_LED_RUN_AS_GROUP))

	$(call SAHInit/Install)
endef

define Build/InstallDev
	$(call Build/Install/Default, install INSTALL=install D=$(STAGING_DIR) DEST=$(STAGING_DIR) STAGINGDIR=$(STAGING_DIR) CONFIGDIR=$(STAGING_DIR) PV=$(PKG_VERSION) PKG_CONFIG_LIBDIR=$(STAGING_DIR)/usr/lib/pkgconfig LIBDIR=/usr/lib INSTALL_LIB_DIR=/lib INSTALL_BIN_DIR=/bin RAW_VERSION=$(PKG_VERSION) HARDCO_HAL_DIR=$(STAGING_DIR)/usr/include CONFIG_GATEWAY=$(CONFIG_GATEWAY) CONFIG_ACCESSPOINT=$(CONFIG_ACCESSPOINT) CONFIG_SAH_AMX_TR181_LED_START_ORDER=$(CONFIG_SAH_AMX_TR181_LED_START_ORDER) CONFIG_SAH_AMX_TR181_LED_STOP_ORDER=$(CONFIG_SAH_AMX_TR181_LED_STOP_ORDER) CONFIG_SAH_AMX_TR181_LED_RUN_AS_USER=$(CONFIG_SAH_AMX_TR181_LED_RUN_AS_USER) CONFIG_SAH_AMX_TR181_LED_RUN_AS_GROUP=$(CONFIG_SAH_AMX_TR181_LED_RUN_AS_GROUP))
endef

define Package/$(PKG_NAME)/install
	$(CP) $(PKG_INSTALL_DIR)/* $(1)/
	if [ -d ./files ]; then \
		$(CP) ./files/* $(1)/; \
	fi
	find $(1) -name *.a -exec rm {} +;
	find $(1) -name *.h -exec rm {} +;
	find $(1) -name *.pc -exec rm {} +;
endef

define Package/$(PKG_NAME)/config
	source "$(SOURCE)/Config.in"
endef

$(eval $(call BuildPackage,$(PKG_NAME)))
