How to use Grub for booting:

    * create a bootstrap partition with at least 4MiB size (better 12MiB to be safe, default 800KiB is too small, even ATA diskspace is cheap)
      ![image](https://user-images.githubusercontent.com/1784992/96678365-d7577f80-1371-11eb-8e5f-39cc03722fce.png)

    * install as normal (assumed to /mnt)


```
$ pacstrap /mnt/ base linux grub hfsutils
```

    * format bootstrap partition (/dev/sda2) from target (no hfsutils on iso yet)


```
$ arch-chroot /mnt
$$ hformat /dev/sda2
$ ^D
```

    * mount bootstrap partition (assumed /dev/sda2) to /boot/grub on the target rootfs and configure/install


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

This method will execute on KVM but will fail at setting the OF variable boot-device properly. No fix known at this time.

_Originally posted by @kth5 in [#5 (comment)](https://github.com/kth5/archpower/issues/5#issuecomment-713321912)_

Additional steps needed to fix the issue where OF doesn't recognize grub:

```
$ hmount /dev/sda2
$ hattrib -t tbxi -c UNIX :System:Library:CoreServices:BootX
$ hattrib -b :System:Library:CoreServices
$ humount
```

With this I think we have a complete method of installing Arch on both ppc Macs and OpenPOWER systems. I think we need a small wiki to make these steps more friendly, I'll open another issue and I'll work on that.