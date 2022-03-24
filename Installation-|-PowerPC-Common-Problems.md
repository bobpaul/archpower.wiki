## Grub does not start or otherwise disables my installer

If you are one the unfortunate souls that has a machine that cannot start Grub (likely a machine pre-G4 with low memory category) and the installer doesn't boot or some other issue happens that cannot be pinned on anything else othrwise you may want to **try using Yaboot**.

To do this boot into OpenFirmware via **Command + Option + O + F**.

Then simply manually load the yaboot binary:

`boot cd:,\boot\yaboot`

This works from installer version _**2022.03.24**_ and later.

While this may fix your immediate issues with booting, Yaboot is obsolete and barely maintained. Move to GRUB at your earliest convenience.