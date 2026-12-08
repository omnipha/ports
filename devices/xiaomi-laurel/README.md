# xiaomi-laurel (Xiaomi Mi A3)

SM6125 device. A self-built test on one unit booted with key-only SSH, WiFi
(WCN3990 via MPSS remoteproc — our kernel patch), display and GPU. This is
**field-tested hardware, not an Omnipha release**: no published Omnipha image
or verified installation/rollback guide exists. Do not flash based on this
README or a generic `fastboot` field in device.yaml. The camera stack is not
verified; see [the open camera bring-up issue](https://github.com/omnipha/device-xiaomi-laurel/issues/1).

- `device.yaml` — machine-readable status. Update it in the same PR as any change.
- `APKBUILD`, `deviceinfo` — historical Alpine/postmarketOS packaging as reference. Since 2026-12-08 the target userspace is Debian; these files are the old path and are not a finished Debian package. Preserve each measurement's actual userspace; a previous test is not a Debian result.
- `deviceinfo.drm` — our variant adding `deviceinfo_drm="true"` so the panel is selectable as UI.
- `APKBUILD.linux-nura-qcom-sm61x5` — kernel package pinned to omnipha/linux-sm61x5 (branch omnipha).
- `firmware-sha256.txt` — checksums of firmware files extracted from the device. Firmware files themselves are never committed.

WiFi patch provenance: partly adapted from criollojoel10/pmos-laurel-sprout (6.1 kernel, license NOASSERTION — clarify before upstreaming).

The `ui: partial` result is upstream Weston and Phosh as installed on the test image. It is not a result for [deck](https://github.com/omnipha/deck) (shell), [keel](https://github.com/omnipha/keel) (compositor) or [rudder](https://github.com/omnipha/rudder) (keyboard), which are the Omnipha UI sources and are not packaged or tested on this device yet.
