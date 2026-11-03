#!/bin/bash

read -p "Are you using 'Ventoy 1.18+'? (yes/no) " -r "CONFIRM" </dev/tty

[ "$CONFIRM" = "yes" ] || exit 1

set -e -x

sgdisk \
        --change-name=1:efi --change-name=2:android \
        --clear \
        --new=1:0:+64M --new=2:0:0 \
        --typecode=1:ef00 --typecode=2:8300 \
        --zap-all \
        /dev/nvme0n1

mkfs.fat -F 32 -i 00000000 -n ESP /dev/nvme0n1p1

mkfs.f2fs -f -l android -U 00000000-0000-4000-8000-000000000000 /dev/nvme0n1p2

mkdir /esp
mount /dev/nvme0n1p1 /esp

mkdir /android
mount /dev/nvme0n1p2 /android

cd /android || exit 2
nkdir android
cd android || exit 3

truncate --size=64M metadata.img
mkfs.f2fs -f -g android -l metadata metadata.img

truncate --size=225G userdata.img
mkfs.f2fs -f -g android -l userdata userdata.img

truncate --size=16M system_overlay.img
mkfs.f2fs -f -g android -l system_overlay system_overlay.img

truncate --size=16M vendor_overlay.img
mkfs.f2fs -f -g android -l vendor_overlay vendor_overlay.img