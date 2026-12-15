# YZD-S18 FNOS

YZD-S18 (Amlogic S905X3) USB/SD firmware candidate with GPU, video codec, and USB-SATA bridge adaptations.

This is a community test build for the specific YZD-S18 board. It is based on FnOS 1.1.31 and the packaged 6.18.18-trim kernel. It is not a c1278 / FnOS 1.2.1202 image, not a full kernel rebuild, and not a web OTA package.

## Current release status

**UNTESTED on the physical device.** The integrated image has passed offline checks for module vermagic, kernel symbol dependencies, DTB references, partition UUID/root filesystem references, read-only FAT/Btrfs checks, and gzip integrity. Those checks do not replace booting and testing this exact image on the board.

The five GPU/video modules were rebuilt against the matching 6.18.18-trim packaged headers. The GPU/video behavior was previously validated on a different c1278 system, but that result does not count as validation of this image.

## Download

See the [Releases](https://github.com/kaoyuyiqiba/YZD-S18-FNOS/releases) page. The compressed image is split into two GitHub assets because GitHub limits each release asset to less than 2 GiB.

Download both parts into the same directory, verify the published SHA-256 values, concatenate in order, then decompress the resulting .img.gz before writing it to an empty USB drive or SD card. Read the Chinese usage guide attached to the release first. Exact commands are in the release notes.

The image is for USB/SD boot. It does not install itself to eMMC. Test with data drives disconnected first. Do not write it to a disk containing data.

## What is included

- Device DTB based on the previously working YZD-S18 board tree, retaining the 10-second USB power delay and adding the SM1 decoder mailbox interrupt.
- Panfrost, meson-vdec, v4l2-h264, amvenc_avc, and amvenc_hevc modules for the packaged kernel.
- Matching codec firmware and driver load ordering before mediasrv.
- Blacklist/masking for incompatible vendor Mali and codec autoload with this mainline-style DTB.
- A bridge-specific JMS567/JMS578 USB-SATA shutdown request rule. UAS remains enabled; this does not change or reformat the data disk.

The bridge rule sets the SCSI manage_shutdown request for non-empty disks on USB ID 152d:0562. Physical disk spin-down behavior depends on the actual bridge and disk and has not been measured in this image.

## Validation limits

This image has not been booted on the device. 4K, HDR, sustained transcode, long-term reliability, disk stress/spin-down, and eMMC installation have not been tested. The image name and release notes keep the UNTESTED status explicit.

See the release assets for the Chinese guide, build manifest, checksums, build logs, and source/configuration bundle.

