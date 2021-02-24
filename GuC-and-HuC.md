Optional firmware for Intel GPU.

## About

GuC - Graphics Microcontroller

HuC - HEVC/H.265 Microcontroller 


HuC is required for bitrate control in [low power VAAPI encoding](https://github.com/bmegli/hardware-video-encoder/wiki/Low-power-encoding) (also for H.264).

[More info](https://01.org/linuxgraphics/downloads/firmware)

## Loading

GuC and HuC are not loaded by default.
Typically both are bundled with the OS (e.g. Ubuntu).

```bash
# check current status
cat /sys/kernel/debug/dri/0/i915_guc_load_status
# check boot messages
dmesg | egrep "drm|i915"
```

Loading HuC requires loading GuC.

Create a file `/etc/modprobe.d/i915.conf`
```bash
# enable GuC/HuC (for VAAPI low_power bitrate control)
options i915 enable_guc_loading=1 enable_guc_submission=1
```

Reboot and check status again.
