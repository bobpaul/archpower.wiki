**Download the powerpc ISO**

https://archlinuxpower.org/iso/

Although there are ways to install via USB, we assume you burnt it to a CD/DVD and boot of your optical drive.

When on a G5, your must boot using the `linux-ppc64` option in Grub.

**Create a bootstrap partition**

It should be **at least 4MiB**, read **not the default 800KiB size!!** Depending on which Grub modules you'd like to generate into the Grub boot image, it may need to be bigger. 32MiB is plenty and you'll likely won't ever need more. (That's similar to what they said about the Apollo Guidance Computer's amount of "RAM" too though).

![image](https://user-images.githubusercontent.com/1784992/96678365-d7577f80-1371-11eb-8e5f-39cc03722fce.png)

**Install base using pacstrap**

Modify the target folder to your needs, we assume `/mnt` here and add kernels, grub and hfsutils for good measure.

```
$ pacstrap /mnt/ base linux{,-g4} grub hfsutils
```
**Format bootstrap partition**

It should be `/dev/sda2` and you need to do it from the target, if you installer ISO does not have `hfsutils` yet.

```
$ arch-chroot /mnt
$$ hformat /dev/sda2
$ ^D
```

**Mount bootstrap partition**

Still we assume it's `/dev/sda2` an you need to mount it to `/boot/grub` on the target rootfs, add it to fstab along with the rest of your partitions and install Grub.

```
$ mkdir /mnt/boot/grub
$ mount /dev/sda2 /mnt/boot/grub
# bootstrap partition should always get mounted to /boot/grub so grub hooks may work properly
$ genfstab -U /mnt /mnt/etc/fstab
$ arch-chroot /mnt
$$ grub-mkconfig -o /boot/grub/grub.cfg
# this one will fail if bootstrap is too small (depends on Grub mods included with core.elf)
$$ grub-install 
```

**Troubleshooting**

Additional steps needed to fix and issue where OpenFirmware may not recognize grub, blessing binaries on our bootstrap partition.

```
$ hmount /dev/sda2
$ hattrib -t tbxi -c UNIX :System:Library:CoreServices:BootX
$ hattrib -b :System:Library:CoreServices
$ humount
```


After you're done with the above, your system should detect the installation and boot Grub. So just configure as normal using the regular [Archlinux Installation Guide](https://wiki.archlinux.org/title/Installation_guide) skipping bootloader specifics.