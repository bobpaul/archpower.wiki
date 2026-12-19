# Why is package `x` not available for `myisa` but another for ArchPOWER?

Some packages aren't supported on some ISAs and thus can't be packaged. If you feel up for it, provide issues and patches to the respective projects and help them out!

Popular examples:

`firefox`

`nodejs`

`chromium` (and derived projects)

# Why does an architecture independent `any` package have broken dependencies?

For ArchPOWER `any` (architecture independent) packages are hosted separately so all 4 supported ISAs may utilize them, it's an efficiency thing.

As per `pacman.conf` it looks like this:
```
[base-any]
Server = https://repo.archlinuxpower.org/base/any

[base]
Server = https://repo.archlinuxpower.org/base/$arch
```

By design, this may cause issues should any of those packages depend on a architecture specific binary package which isn't available for your ISA and failures should be examined per case.

Example:

`vimb` -> `qt5-webengine`

`vimb` is theoretically installable but `qt5-webengine` is not avaiable on anything but `powerpc64le` due to the non-portable nature of its code. This is a natural downside of vendors not developing with portability in mind.

# devtools installed `extra-x86-64-build`, but that doesn't work. How do I build in a chroot?

We've done the minimum patching to make devtools functional, but haven't included all of the configuration and symlinks necessary. `/usr/bin/extra-x86-64-build` is a sym link to `/usr/bin/archbuild`. archbuild reads its process name and searches for configuration in `/usr/share/devtools/`. The platform name must match the output of `uname -m` (so ppc instead of powerpc, ppc64le instead of powerpc64le, etc). This is described in `man archbuild`.

Here's a quick way to get things working:
```
# arch=$(uname -m)
# echo makepkg
# mkdir /usr/share/devtools/makepkg.conf.d/${arch}.conf.d
# cp /etc/makepkg.conf.d/* /usr/share/devtools/makepkg.conf.d/${arch}.conf.d/
# cp /etc/makepkg.conf /usr/share/devtools/makepkg.conf.d/${arch}.conf
# echo pacman.conf
# ln -s archbuild /usr/bin/core-${arch}-build
# cp /etc/pacman.conf /usr/share/devtools/pacman.conf.d/core-${arch}.conf
# ln -s archbuild /usr/bin/core-testing-${arch}-build
# sed -E 's/#\[testing/\[testing/;s/#(Server =.*testing)/\1/' /etc/pacman.conf \
    > /usr/share/devtools/pacman.conf.d/core-testing-${arch}.conf
```

This gives you `core-testing-ppc64-build` and `core-ppc64-build` (or `ppc` or `ppc64le`). Use `-c` the first time you run it to create the chroot directories in `/var/lib/archbuild/

If you added a custom `[extras]` repo to your pacman.conf, you use the same method to make an `extras-ppc64-build`. You only need the makepkg portion once per architecture.

Ideally that's done while your configurations are still the default. To get the default configs for your platform, you can download the pacman package and extract it manually with bsdtar:

```
$ sudo pacman -Syw pacman --cachedir /tmp/pacman -dd
$ cd /tmp/pacman
$ bsdtar -xf pacman*.pkg.tar.zst --strip-components 1 etc/makepkg.conf etc/pacman.conf etc/makepkg.conf.d/
```

if it's not downloaded, you might have to check any `CacheDir` configured in your `/etc/pacman.conf` (ex: `/var/cache/pacman/pkg/`)
