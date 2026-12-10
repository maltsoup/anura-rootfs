# AnuraOS x86 image mirror

Alpine kernel, initrd and rootfs chunks used by the AnuraOS build hosted at
https://maltsoup.github.io/ .

Upstream AnuraOS: https://github.com/MercuryWorkshop/anuraOS (AGPL-3.0).
The images are byte-identical copies of the files served by https://anura.pro/
(`/x86images/alpine-boot/` and `/x86images/alpine-rootfs/`).

The 21 rootfs chunks concatenate, in filename order, to a 1 GiB ext4 image:

```
sha256  6a7e1d1f706c0f91cbb61cd77d5854eed98d29ef1a0766142cf3c0461b9422a7
```

Individual checksums are in `SHA256SUMS`.
