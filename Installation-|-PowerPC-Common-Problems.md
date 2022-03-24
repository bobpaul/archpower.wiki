## Grub does not start or otherwise disables my installer

If you are one of the unfortunate souls that has a machine that cannot start Grub (likely a machine in the pre-G4 with low memory category) and the installer doesn't boot or some other issue happens that cannot be pinned on anything else otherwise, you may want to **try using Yaboot**.

To do this boot into OpenFirmware via **Command + Option + O + F**.

Then simply manually load the yaboot binary:

<pre>boot cd:,\boot\yaboot</pre>

This works from installer version _**2022.03.24**_ and later.

While this may fix your immediate issues with booting, Yaboot is obsolete and barely maintained. Move to GRUB at your earliest convenience.

## Installer can't find CD by label

If you are seeing a message such as:

<pre>ERROR: '/dev/disk/by-label/ARCH_202203' device did now show up after 30 seconds...</pre>

and then are dropped to a shell the following may help until this bug has been squashed (CD/DVD only issue).

<pre>$ udevadm trigger
$ ^-D</pre>