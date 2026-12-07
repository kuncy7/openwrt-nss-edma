# SPDX-License-Identifier: GPL-2.0-only

include $(TOPDIR)/rules.mk
include $(INCLUDE_DIR)/image.mk

DEVICE_VARS += BOOT_KERNEL_NAME

FAT32_BLOCK_SIZE=1024
FAT32_BLOCKS=$(shell echo $$(($(CONFIG_TARGET_KERNEL_PARTSIZE)*1024*1024/$(FAT32_BLOCK_SIZE))))

# Vendorski U-Boot (w SPI NOR) szuka na pierwszej partycji FAT karty pliku
# kernel.img i ładuje go pod 0x82000000: uImage z doklejonym DTB.
# Nazwa pliku zależy od urządzenia (BOOT_KERNEL_NAME), np. U-Boot MyGica
# ATV520E szuka kernel-atv.img.
define Build/meson-sdcard
	rm -f $@.boot
	mkfs.fat $@.boot -C $(FAT32_BLOCKS)
	mcopy -i $@.boot $(IMAGE_KERNEL) ::$(BOOT_KERNEL_NAME)
	./gen_meson_sdcard_img.sh $@ \
		$@.boot \
		$(IMAGE_ROOTFS) \
		$(CONFIG_TARGET_KERNEL_PARTSIZE) \
		$(CONFIG_TARGET_ROOTFS_PARTSIZE)
	rm -f $@.boot
endef

define Device/Default
	PROFILES := Default
	DTS_DIR := $(DTS_DIR)/amlogic
	KERNEL_DEPENDS = $$(wildcard $(DTS_DIR)/$$(DEVICE_DTS).dts)
	KERNEL_LOADADDR := 0x80008000
	KERNEL_NAME := zImage
	BOOT_KERNEL_NAME := kernel.img
	KERNEL := kernel-bin | append-dtb | uImage none
	IMAGES := sdcard.img.gz sysupgrade.img.gz
	IMAGE/sdcard.img.gz := meson-sdcard | gzip
	IMAGE/sysupgrade.img.gz := meson-sdcard | gzip | append-metadata
endef

define Device/wetek_play
	DEVICE_VENDOR := WeTek
	DEVICE_MODEL := Play
	DEVICE_DTS := meson6-wetek-play
	DEVICE_PACKAGES := kmod-brcmfmac cypress-firmware-43362-sdio \
		wpad-basic-mbedtls iw
endef
TARGET_DEVICES += wetek_play

define Device/mygica_atv520e
	DEVICE_VENDOR := MyGica
	DEVICE_MODEL := ATV520E
	DEVICE_DTS := meson6-atv520e
	BOOT_KERNEL_NAME := kernel-atv.img
	DEVICE_PACKAGES := kmod-brcmfmac cypress-firmware-43362-sdio \
		wpad-basic-mbedtls iw
endef
TARGET_DEVICES += mygica_atv520e

$(eval $(call BuildImage))
