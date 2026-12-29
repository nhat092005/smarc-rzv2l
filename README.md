# smarc-rzv2l

Notes for building and booting a Yocto Linux image on the Renesas RZ/V2L SMARC EVK (PMIC version).

- **SDK:** RZ/V2L AI SDK v8.00 (VLP 4.0.1, Yocto 5.0.11)
- **Machine / image:** `smarc-rzv2l` / `core-image-weston`
- **Build environment:** Ubuntu 22.04 in Docker, about 200 GB of free disk space

See [RUNBOOK.md](RUNBOOK.md) for the full procedure: download, build, write the SD card, boot, and troubleshoot.

## Prebuilt files

The [v8.00 release](https://github.com/nhat092005/smarc-rzv2l/releases/tag/v8.00) contains the SD card image, the cross-compilation toolchain, the Docker build environment, and the QSPI boot files. To use the image, download the `.wic.gz` and `.wic.bmap` files into one directory, then follow steps 6 and 7 of the runbook from that directory.

This build does **not** include the vendor CRU and DMA patches (runbook step 3.4).

The SDK source packages are not included. Download them from [Renesas](https://www.renesas.com/document/sws/rzv2l-ai-sdk-v800-source-code) (MyRenesas account required). Git ignores the local `ai_sdk_work/` and `sd_image/` directories.
