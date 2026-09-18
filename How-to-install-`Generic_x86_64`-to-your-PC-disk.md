We have no installer available yet.

What you have to do is:

- Copy the entire `android-Generic_x86_64` directory to the root directory of any partition.

- If you want persistent userdata, and if the backing filesystem is EXT4/F2FS, create the directories `userdata` and `metadata` inside the `android-Generic_x86_64` directory, and specify boot parameter `androidboot.mount_userdata=bind_mount_dir`.

- If you want persistent userdata, and if the backing filesystem is NOT EXT4/F2FS, create images `userdata.img` and `metadata.img` formatted as EXT4 inside the `android-Generic_x86_64` directory, and specify boot parameter `androidboot.mount_userdata=imgs`.

- Create a boot entry, which boots up its kernel, with its `ramdisk-all-combined.img` specified as initrd, with all the basic boot parameters we have on our `/boot/grub/grub.cfg`.

List of available boot parameters: https://github.com/LineageOS/android_device_mainline_generic/blob/lineage-24.0/docs/boot-parameters.md