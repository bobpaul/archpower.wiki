**Generate a grub.cfg**

You really don't have to use Grub itself but installing it to generate a configuration Petitboot (like on Blackbird or Talos II) is convenient.

On the installer we assume `/mnt` has your target filesystem for `/` mounted.

Also ensure your petitboot understands your filesystem. Safe choices are `ext4` or `btrfs`.

```
$ arch-chroot /mnt
$ mkdir /boot/grub
$ grub-mkconfig -o /boot/grub/grub.cfg
```

After you have the the file in place, petitboot will pick it up an display the bootoptiosn within.