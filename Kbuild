KBUILD_EXTRA_SYMBOLS += $(wildcard $(obj)/../platform-drivers/drivers/foundation/*Module.symvers) $(wildcard $(obj)/../platform-drivers/drivers/mm_prereqs/*Module.symvers) $(wildcard $(obj)/../platform-drivers/*Module.symvers)
ccflags-y += -I$(abspath $(src)/../platform-drivers/drivers/mm_prereqs/pub_inc) -I$(abspath $(src)/../platform-drivers/drivers/mm_prereqs/pub_inc/uapi)
# SPDX-License-Identifier: GPL-2.0-only
ccflags-y += -I$(src)/../platform-drivers/include/shared_compat/include \
	-I$(src)/driver/vidc/inc \
	-I$(src)/driver/vidc/src \
	-I$(src)/driver/platform/common/inc \
	-I$(src)/driver/platform/kalama/inc \
	-I$(src)/driver/variant/iris3/inc \
	-I$(src)/include/uapi/vidc \
	-include $(src)/config/kalama_video.h \
	-DCONFIG_MSM_MMRM=1

obj-m += msm_video.o
msm_video-y := driver/platform/kalama/src/msm_vidc_kalama.o \
	driver/variant/iris3/src/msm_vidc_buffer_iris3.o \
	driver/variant/iris3/src/msm_vidc_power_iris3.o \
	driver/variant/iris3/src/msm_vidc_iris3.o \
	driver/vidc/src/msm_vidc_v4l2.o \
	driver/vidc/src/msm_vidc_vb2.o \
	driver/vidc/src/msm_vidc.o \
	driver/vidc/src/msm_vdec.o \
	driver/vidc/src/msm_venc.o \
	driver/vidc/src/msm_vidc_driver.o \
	driver/vidc/src/msm_vidc_control.o \
	driver/vidc/src/msm_vidc_buffer.o \
	driver/vidc/src/msm_vidc_power.o \
	driver/vidc/src/msm_vidc_probe.o \
	driver/vidc/src/msm_vidc_dt.o \
	driver/vidc/src/msm_vidc_debug.o \
	driver/vidc/src/msm_vidc_memory.o \
	driver/vidc/src/msm_vidc_fence.o \
	driver/vidc/src/venus_hfi.o \
	driver/vidc/src/hfi_packet.o \
	driver/vidc/src/venus_hfi_response.o \
	driver/platform/common/src/msm_vidc_platform.o
