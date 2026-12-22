ARCHS = arm64
TARGET := iphone:clang:latest:14.0
DEBUG = 0
FINALPACKAGE = 1
FOR_RELEASE = 1
THEOS_PACKAGE_SCHEME = rootless

include $(THEOS)/makefiles/common.mk

TWEAK_NAME = qphungios

COMMON_INC = -I. -I./JRMemory -I./IMGUI -I./Helper -I./Other -I./oxorany
SECURITY_FLAGS = -fvisibility=hidden -fno-rtti -O3
WARN_FLAGS = -Wno-unknown-warning-option -Wno-unused-variable -Wno-unused-function -Wno-unused-value \
             -Wno-deprecated-declarations -Wno-format -Wno-reorder \
             -Wno-c++11-narrowing -Wno-writable-strings \
             -Wno-missing-template-arg-list-after-template-kw -Wno-module-import-in-extern-c

$(TWEAK_NAME)_CCFLAGS = -std=c++17 -include stddef.h $(COMMON_INC) $(SECURITY_FLAGS) $(WARN_FLAGS)
$(TWEAK_NAME)_CFLAGS  = -fobjc-arc $(COMMON_INC) $(SECURITY_FLAGS) $(WARN_FLAGS)
$(TWEAK_NAME)_OBJCCFLAGS = -fobjc-arc

$(TWEAK_NAME)_FRAMEWORKS = UIKit Foundation Security QuartzCore CoreGraphics CoreText AVFoundation Accelerate GLKit SystemConfiguration GameController Metal MetalKit

$(TWEAK_NAME)_LDFLAGS += ./Other/libdobby_fixed.a -F./JRMemory -framework JRMemory

$(TWEAK_NAME)_FILES = ImGuiDrawView.mm \
                      oxorany/oxorany.cpp \
                      $(wildcard Esp/*.mm) \
                      $(wildcard Esp/*.m) \
                      $(wildcard IMGUI/*.cpp) \
                      $(wildcard IMGUI/*.mm)

include $(THEOS_MAKE_PATH)/tweak.mk

after-all::
	@mkdir -p packages/dylib
	@cp -f $(THEOS_OBJ_DIR)/$(TWEAK_NAME).dylib packages/dylib/ 2>/dev/null || true
