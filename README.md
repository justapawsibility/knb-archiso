# KNBnoob1's custom Archiso profile

## Features:
- Minimaln't Wayland `xfce4` environment with `labwc` as the compositor, as well as some plugins
- NetworkManager and Pulseaudio support
- Pre-configured Helium Browser
- Bundled applications: `nano`, `htop`, `parole`, `mousepad`, `libreoffice-fresh`, `gparted`, `thunar`
- Packages from the AUR can be installed via `paru`, alternatively [chaotic-aur](https://aur.chaotic.cx/) is also included as a custom repository
- Flatpak pre-installed

## Installation:

You will need approx. 5GB of available space to compile it yourself.

`git clone` this repo to download the profile. DO NOT `cd` into it!

Make sure you have `archiso` installed on your system and run `mkarchiso -v -r -w workdir -o output knb-archiso`

The resulting `.iso` image will be placed in `output/`

## Notes:
- Compiled `.iso` image size is roughly 1.9GB
- The default user (autologin'd) is `live` without a password
- `greetd` (in conjunction with `greetd-tuigreet` is used as the login manager
- No installer application, this is used purely as a live environment
- This software is provided as is, if you want to make your own profile then feel free to use mine as a template. Of course it's recommended you follow the [actual guide on the ArchWiki](https://wiki.archlinux.org/title/Archiso).
