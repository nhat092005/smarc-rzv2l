# Runbook: Build a Yocto Image for the Renesas RZ/V2L SMARC EVK

| Item | Value |
|---|---|
| Vendor package | RZ/V2L AI SDK **v8.00** Source Code (VLP 4.0.1, Yocto 5.0.11) |
| `MACHINE` / image | `smarc-rzv2l` / `core-image-weston` |
| Board | RZ/V2L EVK, **PMIC** version (the only version the vendor lists boot files for) |
| Checked against vendor docs | 2026-12-10, AI SDK site Rev. 8.10 |

**Sources**

- **[A]** [How to build the AI SDK](https://renesas-rz.github.io/rzv_ai_sdk/latest/howto_build_aisdk.html) (primary reference)
- **[B]** [Getting Started](https://renesas-rz.github.io/rzv_ai_sdk/latest/getting_started.html)
- **[C]** [Developer's Guide](https://renesas-rz.github.io/rzv_ai_sdk/latest/dev_guide.html)
- **[D]** [docker_setup](https://github.com/renesas-rz/docker_setup)
- **[E]** [Linux Start-up Guide, R01US0617EJ0105](https://www.renesas.com/en/document/gde/smarc-evk-rzv2l-linux-start-guide-rev104)

> **[E] targets VLP 3.0.x. Use it for hardware reference only, not for build or flashing commands.** For example, [E] gives the FIP address in QSPI as `1D200`, but the AI SDK has used `20000` since v7.00 [C].

**Conventions**

- `[HOST]` and `[CONTAINER]` show where to run each step.
- **(non-vendor)** marks an adaptation that is not in the Renesas documentation.

## 0. Prerequisites

| Item | Requirement |
|---|---|
| OS | Ubuntu 22.04 64-bit [A]. On any other release, build in the Ubuntu 22.04 container from step 2. |
| Free disk space | About 200 GB [A], on a Linux file system such as ext4 (not NTFS) |
| microSD card | More than 16 GB of free space [B]; 32 GB recommended |
| Accessories | USB-C PD power supply, **micro** HDMI cable, SD card reader [B] |
| Account | MyRenesas, to download the package |
| Board | PMIC version |

**Check the board version (non-vendor).** Run `free -h` on the running board. About 2 GB means PMIC; about 4 GB means non-PMIC. This is inferred from the Flash Writer file names. The default SD card image contains only the PMIC bootloader, so it **does not boot on a non-PMIC board**.

## 1. Download the packages `[HOST]`

```sh
export WORK=$HOME/workspace/prjs/rzv2l/ai_sdk_work
mkdir -p $WORK/dl $WORK/docker
df -h $WORK
```

Run the `export` line again in every new host terminal. To build on another disk, point `WORK` to it.

Download these files to `$WORK/dl`:

1. [AI SDK v8.00 Source Code](https://www.renesas.com/document/sws/rzv2l-ai-sdk-v800-source-code): `RTK0EF0160F*_linux-src.zip`
2. [CRU patch](https://github.com/renesas-rz/rzv_ai_sdk/releases/download/v8.10/0001-add-support-bpp_div-for-RZV2L-AI_SDK-v8.00.patch)
3. [DMA patch](https://github.com/renesas-rz/rzv_ai_sdk/releases/download/v8.10/0002-fix-dma-issue-for-RZV2L-AI_SDK-v8.00.patch)

The vendor expects the board to run the [prebuilt image](https://www.renesas.com/document/sws/rzv2l-ai-sdk-v800) before you build your own [A]. Extract that package, extract `board_setup/eSD.zip` from it, then follow step 6 (from the `eSD` directory) and step 7.

## 2. Create the Ubuntu 22.04 container `[HOST]` [D]

```sh
cd $WORK/docker
wget https://raw.githubusercontent.com/renesas-rz/docker_setup/master/Dockerfile.rzg_ubuntu-22.04

docker build --no-cache \
  --build-arg "host_uid=$(id -u)" \
  --build-arg "host_gid=$(id -g)" \
  --build-arg "USERNAME=$USER" \
  --build-arg "TZ_VALUE=$(timedatectl show -p Timezone --value)" \
  --tag rz_ubuntu-22.04 \
  --file Dockerfile.rzg_ubuntu-22.04 .

docker run -it --name=rzv2l_yocto \
  --volume="$WORK:$WORK" --workdir="$WORK" \
  -e WORK=$WORK -e YOCTO_WORK=$WORK/src_setup/yocto \
  rz_ubuntu-22.04
```

**Shortcut (non-vendor):** instead of `wget` and `docker build`, download `rz_ubuntu-22.04.docker.tar.gz` from the [v8.00 release](https://github.com/nhat092005/smarc-rzv2l/releases/tag/v8.00), load it, then run the `docker run` command above. The image has a fixed user with UID and GID 1000, so use it only if `id -u` and `id -g` both print `1000` on the host.

```sh
docker load -i rz_ubuntu-22.04.docker.tar.gz
```

(non-vendor) `TZ_VALUE` is read from `timedatectl` because some hosts have no `/etc/timezone`. The `-e` options keep the variables set inside the container.

## 3. Prepare the source `[CONTAINER]` [A]

### 3.1 Install packages and configure Git

```sh
sudo apt-get update
sudo apt install build-essential chrpath cpio debianutils diffstat file gawk \
gcc git iputils-ping libacl1 liblz4-tool locales python3 python3-git \
python3-jinja2 python3-pexpect python3-pip python3-subunit socat texinfo unzip \
wget xz-utils zstd
git config --global user.email "you@example.com"
git config --global user.name "Your Name"
```

### 3.2 Extract the recipes

```sh
mkdir -p $YOCTO_WORK
unzip $WORK/dl/RTK0EF0160F*_linux-src.zip -d $WORK/src_setup
cd $YOCTO_WORK
tar zxvf $WORK/src_setup/rzv2l_ai-sdk_yocto_recipe_v*.tar.gz
ls -1
```

**Expected:** `extra meta-arm meta-openembedded meta-renesas meta-rz-features meta-virtualization patch poky`

### 3.3 Create the build directory, add layers, and extract the OSS packages

Do not skip the OSS packages: step 3.4 disables network access during the build.

```sh
cd $YOCTO_WORK
TEMPLATECONF=$PWD/meta-renesas/meta-rz-distro/conf/templates/rz-conf/ source poky/oe-init-build-env build
bitbake-layers add-layer ../meta-rz-features/meta-rz-graphics
bitbake-layers add-layer ../meta-rz-features/meta-rz-codecs
bitbake-layers add-layer ../meta-rz-features/meta-rz-drpai
7z x $WORK/src_setup/oss_pkg_rzv_*.7z -o$YOCTO_WORK/build
ls -1 $YOCTO_WORK/build
```

**Expected:** the output includes `conf` and `downloads`.

### 3.4 Apply the patches

Apply each patch once, in this order.

```sh
cd $YOCTO_WORK/build
patch -p1 < ../patch/0000-AI_SDK-settings.patch
patch -p1 < ../patch/0001-tesseract.patch
patch -p1 < ../patch/0002-openmp.patch

cd $YOCTO_WORK
patch -p1 < $WORK/dl/0001-add-support-bpp_div-for-RZV2L-AI_SDK-v8.00.patch
patch -p1 < $WORK/dl/0002-fix-dma-issue-for-RZV2L-AI_SDK-v8.00.patch
```

**Expected:** no `FAILED` lines. `fuzz` and `offset` messages are normal.

### 3.5 Reduce disk usage (non-vendor, optional)

With less than 200 GB free, delete each recipe's work files after it builds. This may still not be enough, so monitor `df -h`.

```sh
echo 'INHERIT += "rm_work"' >> $YOCTO_WORK/build/conf/local.conf
```

## 4. Build `[CONTAINER]` [A]

```sh
cd $YOCTO_WORK/build
MACHINE=smarc-rzv2l bitbake core-image-weston                   # image; takes several hours
MACHINE=smarc-rzv2l bitbake core-image-weston -c populate_sdk   # cross-compilation toolchain
```

## 5. Build output [A]

Files are in `$WORK/src_setup/yocto/build/tmp/deploy/`:

| File | Purpose |
|---|---|
| `images/smarc-rzv2l/core-image-weston-smarc-rzv2l.rootfs.wic.gz` and `.wic.bmap` | SD card |
| `images/smarc-rzv2l/Flash_Writer_SCIF_RZV2L_SMARC_PMIC_DDR4_2GB_1PCS.mot` | QSPI boot only |
| `images/smarc-rzv2l/bl2_bp_spi-smarc-rzv2l_pmic.srec`, `fip-smarc-rzv2l_pmic.srec` | QSPI boot only |
| `sdk/rz-vlp-glibc-x86_64-core-image-weston-cortexa55-smarc-rzv2l-toolchain-*.sh` | Application development |

## 6. Write the SD card `[HOST]` [B]

> **WARNING:** `bmaptool` erases the target device. Run `lsblk` before and after inserting the card; the device that appears is the card. Never select a system disk (for example `nvme*`). The card may appear as `mmcblk0` instead of `sdX`.

```sh
sudo apt install bmap-tools
lsblk
sudo umount /dev/sdX?*          # replace sdX; unmounts all card partitions (ignore "not mounted" errors)
cd $WORK/src_setup/yocto/build/tmp/deploy/images/smarc-rzv2l
sudo bmaptool copy --bmap core-image-weston-smarc-rzv2l.rootfs.wic.bmap core-image-weston-smarc-rzv2l.rootfs.wic.gz /dev/sdX
sudo eject /dev/sdX
```

**Expected:** after you reinsert the card, it has two partitions, `bootloader` and `root`.

## 7. Boot the board

Change the switches only while the board is **powered off**. SW1 is on the module; SW11 is on the carrier board.

| Mode | SW1-1 | SW1-2 | SW11-1 | SW11-2 | SW11-3 | SW11-4 | SD slot | Source |
|---|---|---|---|---|---|---|---|---|
| **eSD (default)** | ON | ON | ON | ON | OFF | ON | CN3 (module) | [B] 7-3, [E] 8.4.2 |
| QSPI | ON | OFF | OFF | OFF | OFF | ON | CN10 (carrier) | [B] 7-3 |
| Bootloader flashing (SCIF) | ON | OFF | OFF | ON | OFF | ON | | [C] D2, [E] 4.2.3 |

1. Insert the card into **CN3** and set the switches as shown in the eSD row.
2. Connect the micro HDMI cable. For the serial console, connect USB micro-B to CN14 and use 115200 8N1 [E].
3. Connect USB-C power to CN6, then hold SW9 for 1 second.

**Expected:** the Weston desktop appears on HDMI, or the serial console shows `smarc-rzv2l login:` (user `root`, no password).

Verify on the board (non-vendor):

```sh
cat /proc/device-tree/model   # Renesas SMARC EVK based on r9a07g054l2
uname -r                      # 6.1.x
```

- **Power off:** run `sudo -i shutdown -h now`, wait for the display to turn off, then hold SW9 for 2 seconds [B].
- **eSD limitations:** the `reboot` command does not work, and the vendor supports eSD boot for evaluation only [B].
- **QSPI boot:** flash the bootloader as described in [C], section D2.

## 8. Resume a build session

On the host:

```sh
docker start rzv2l_yocto
docker exec -it rzv2l_yocto /bin/bash
```

In the container:

```sh
cd $YOCTO_WORK && source poky/oe-init-build-env build
```

Do not repeat steps 2 and 3.

## 9. Troubleshooting

| Symptom | Solution |
|---|---|
| `linux-libc-headers ... do_package: Error executing a python function` | Run `sudo apt install tar=1.34+dfsg-1build3` and answer `y` to the downgrade prompt. Run `MACHINE=smarc-rzv2l bitbake core-image-weston -c cleanall`, then rebuild [A]. |
| Fetch error after adding a package | Patch `0000` makes the build offline. Set `BB_NO_NETWORK = "0"` in `build/conf/local.conf`. |
| SD image size needs to change | Edit `IMAGE_ROOTFS_EXTRA_SPACE` as described in [C], section D1. |
| Out of memory (for example, 14 GB RAM with 12 threads) | (non-vendor) Add `BB_NUMBER_THREADS = "4"` and `PARALLEL_MAKE = "-j 4"` to `local.conf`. |
| Disk full during the build | Free some space, apply step 3.5 if you have not, then run the same `bitbake` command again. It resumes where it stopped. |
| No boot and no serial output | Check the switches, that the card is in CN3, and that the board is the PMIC version (section 0). |
