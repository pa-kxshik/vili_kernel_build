# vili kernel build

Standalone build of the Xiaomi 11T Pro (vili) kernel,
[pa-kxshik/kernel_xiaomi_vili](https://github.com/pa-kxshik/kernel_xiaomi_vili),
packaged as an AnyKernel3 zip. No ROM tree needed: the script clones the kernel
(with its NoMount and BakaSU submodules), AOSP clang and AnyKernel3 itself.

```bash
git clone https://github.com/pa-kxshik/vili_kernel_build
cd vili_kernel_build
./build_vili_kernel.sh                 # pick a branch from the menu
./build_vili_kernel.sh -b calcite-su   # or name it
```

Options: `-b BRANCH`, `-w DIR` (work dir, default `./vili-kernel-work`),
`-c` (clean `out/`), `-n` (no fetch, build what is checked out), `-p`
(repackage the last build). `CLANG_DIR=` reuses an existing clang-r563880c,
for example an AOSPA tree's `prebuilts/clang/host/linux-x86/clang-r563880c`.

Host tools (Debian/Ubuntu):

```bash
sudo apt install git make bc bison flex python3 zip curl tar perl cpio rsync libssl-dev libelf-dev
```

Flash the zip from recovery only: it writes boot (Image), vendor_boot (dtb and,
unless the display driver is built in,
`msm_drm.ko`), dtbo, and replaces the kernel modules in `/vendor/lib/modules`.
Branches that pin BakaSU build as `-bksu`.
