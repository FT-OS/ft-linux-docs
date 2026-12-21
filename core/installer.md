# FT Installer

Binary: `ft-installer` (Rust). Line-oriented TUI-first menu; equivalent
non-interactive flags for automation/tests.

```
ft-installer list-devices
ft-installer install --target /dev/sdX --confirm sdX --fs btrfs|ext4 \
  --payload DIR --root-password-hash HASH|@FILE \
  [--username NAME] [--hostname NAME] [--dry-run]
ft-installer install-image --target disk.img --confirm disk.img ...   # tests: loop device
```

Safety: no default target; `--confirm` must equal target basename;
refuses the device containing the running `/` unless
`--i-know-this-is-the-host-disk` is explicitly passed; all tools are
argv-executed (parted/mkfs/mount/grub-install/chroot useradd).

Layout (GPT): ESP 512 MiB FAT32 (`set esp on`), swap to 8 GiB, root
remainder. Btrfs mount options `noatime,compress=zstd:1`, subvolumes
`@` (root), `@home`, `@var_log`, `@snapshots` (mounted at /.snapshots).
ext4: single root volume, `noatime`. GRUB EFI installed with
`--bootloader-id=FTLinux --no-nvram`; grub.cfg has normal + recovery
(`single`) entries and searches by filesystem UUID.

Filesystem support claims are limited to what kernel config + tools in
the image provide: Btrfs, ext4 (install targets); FAT/VFAT ESP; ext2/3
via kernel; XFS/F2FS/exFAT/NTFS/JFS read/write depend on future BLFS
packages (not claimed). SquashFS/ISO read-only for live media.
