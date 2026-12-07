PKG_NAME=xipfs
PKG_URL=https://github.com/2xs/xipfs.git
PKG_VERSION=d10869de745bca3def939ed2633a3a1bce54c9f9
PKG_LICENSE=CeCILL-2.1

include $(RIOTBASE)/pkg/pkg.mk

CFLAGS += -DXIPFS_ENABLE_SAFE_EXEC_SUPPORT

ifeq (llvm,$(TOOLCHAIN))
  # vendor code: clang additionally warns about unused static functions and
  # about format specifiers for uint32_t, which is unsigned int with clang
  CFLAGS += -Wno-unused-function -Wno-format
endif

export RIOT_INCLUDES=$(INCLUDES)
export RIOT_CFLAGS=$(CFLAGS)

all: $(BINDIR)/xipfs.a

$(BINDIR)/xipfs.a:
	$(QQ)"$(MAKE)" -C $(PKG_SOURCE_DIR) CC="$(CC)" AR="$(AR)"
	cp $(PKG_SOURCE_DIR)/$(BOARD)/xipfs.a $@

.PHONY: $(BINDIR)/xipfs.a
