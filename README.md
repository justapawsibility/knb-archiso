# KNBnoob1's custom Archiso profile

An Archiso profile. I used the `baseline` profile as a base, and added my own stuff to it.

Please see [the archiso wiki page](https://wiki.archlinux.org/title/Archiso) for more information.

## Features:
- Minimalistn't Wayland `labwc` compositor, as well as `xfce4-panel` with some plugins
- `xfce4-terminal` as the terminal app
- NetworkManager and Pulseaudio support
- Bundled applications: `nano`, `htop`, `parole`, `mousepad`, `libreoffice-fresh`, `gparted`, `thunar`, `wikiman`, `arch-wiki-docs`, `librewolf`, `ristretto`. If you wish, you can remove `libreoffice-fresh`, `wikiman`, `arch-wiki-docs` and `librewolf` from `packages.x86_64` for a slimmer system.
- Packages from the AUR can be installed via `paru`, alternatively [chaotic-aur](https://aur.chaotic.cx/) is also included as a custom repository for some pre-built AUR packages.
- Flatpak pre-installed

Please refer to [`packages.x86_64`](https://github.com/knbn1/knb-archiso/blob/main/packages.x86_64) for the full package list.

## Installation:

Notes:
- You will need approx. 6GB of free storage space to compile it yourself.
- You will need the [chaotic-aur](https://aur.chaotic.cx/) repo installed on the host before compiling.

`git clone` this repo to download the profile. DO NOT `cd` into it yet!

Make sure you have `archiso` installed on your system and run `mkarchiso -v -r -w workdir -o output knb-archiso`

The resulting `.iso` image will be placed in `output/`

You can flash it to an external drive with your tool of choice, `dd` works fine enough.

## Notes:
- Compiled `.iso` image size is roughly 1.9GB. 
- Depending on your use case, 4GB of RAM is recommended. Around 2.2GB of that goes to initializing the root filesystem and `cowspace` in RAM.
- Tested both on QEMU and several laptops, but stability is not guaranteed for every device. You may need to do some manual configuration for things such as NVIDIA drivers.
- The default user (autologin) is `live` with no password.
- `greetd` (in conjunction with `greetd-tuigreet`) is used as the login manager.
- No installer application included, this is meant to be used purely as a live environment. You can however manually install by using `pacstrap` and copying over my configuration files from `/home/live/.config`.
- This software is provided as is, if you want to make your own profile then feel free to use mine as a template. Of course it's recommended you follow the [actual guide on the ArchWiki](https://wiki.archlinux.org/title/Archiso).

## Known bugs
- Virtualbox does not make it to the desktop. I don't know why, maybe the bundled Guest Additions are causing it? The `.iso` image works fine everywhere else.
- Polkit non-functional. Not too sure, currently trying out some different auth agents.
