# Requirements
In order to have the full experience you will have to install all of the below softwares.
Using your favorite package manager (i.e. ArchLinux pacman) do the following:
1. Make sure to update your system
```shell_session
$ pacman -Syu
```
2. Install the following:
  - `i3-gaps` (window manager)
  - `i3lock-color` (lockscreen)
  - `dunst` (notificatio daemon)
  - `rofi` (application launcher)
  - `xss-lock` (automatic lockscreen, screensaver and suspend)
  - `feh` (used to change background)
  - `numlockx` (to toggle the numlock on startup)
  - `xdotool` (used to manage polybar)
  - `redshift` (it saves your eyes)
  - `xorg-xbacklight` (brightness )
  - `scrot` (takes screenshot for the lockscreen)
  - `imagemagick` (used to edit the screenshot for the lockscreen)
  - `playerctl` (interfaces with spotify nad other players)
```shell_session
$ pacman -S i3-gaps i3lock-color dunst rofi xss-lock feh numlockx xdotool redshift xorg-xbacklight playerctl
```
3. Some packages are not in the official repository, so in order to install do the following. Install `git` to be able to download the packages
```shell_session
$ pacman -S git
```
4. Now you can proceed to clone a repository and then install the packages `polybar` and `picom` (tryone git version)
```shell_session
$ git clone https://aur.archlinux.org/polybar.git
$ cd polybar
$ makepkg -si

$ git clone https://aur.archlinux.org/picom-tryone-git.git
$ cd picom-tryone-git
$ makepkg -si
```

## GTK Theme, Icons theme and Fonts
1. Assuming you've followed the [Requirements](#requirements) guide above, you should already have `git` installed; you can now install the GTK theme , the icons theme and the fonts
```shell_session
$ git clone https://aur.archlinux.org/vimix-gtk-themes-git.git
$ cd vimix-gtk-themes-git
$ makepkg -si

$ git clone https://aur.archlinux.org/vimix-icon-theme.git
$ cd vimix-icon-theme
$ makepkg -si

$ git clone https://aur.archlinux.org/packages/otf-work-sans/
$ cd otf-work-sans
$ makepkg -si

$ git clone https://aur.archlinux.org/nerd-fonts-iosevka.git
$ cd nerd-fonts-iosevka
$ makepkg -si

$ pacman -S ttf-lato
```

## i3
#### Installation
1. Be sure to have the package `i3-gaps` which is a fork of the original `i3wm` that allows to have gaps between windows and all the requirements listed above in [Requirements](#requirements)

2. Copy all scripts of this repository to the folder `~/.config/i3/scripts`
It's very likely you don't have that folder, in that case:
```shell-session
$ mkdir ~/.config/i3/scripts
```
3. Make sure to give permission to all scripts otherwise you wouldn't be able to execute them
```shell-session
$ chmod +x ~/.config/i3/scripts/*
```
4. Now replace the config file found in this repository with the one located in `~/.config/i3` and procede with configuration below
#### Configuration
Most of the things you need to know are very well explained on the [official i3 wiki](https://i3wm.org/).

## i3lock-color
#### Installation
1. Be sure to have the package `i3lock-color` which is a fork of the original `i3lock` that allows more personalization and all the requirements listed above in [Requirements](#requirements)
2. Be sure to have the `brightness.sh` , `playerctl.sh` and `lockscreen.sh` scripts in your `~/.config/i3/scripts` folder. For more info check out [Requirements](#requirements)

#### Configuration
Check out [lockscreen.sh](https://github.com/simonvic/dotfiles/wiki/Scripts#configuration-2)

## Dunst
#### Installation
1. Be sure to follow [Requirements](#requirements) for how to install Dunst
#### Configuration
Refer to the [Arch Wiki](https://wiki.archlinux.org/index.php/Dunst) and the official [Dunst website](https://dunst-project.org/)

## Polybar
#### Installation
todo
#### Configuration
todo

#### Default modules in polybar
* Modules in main polybar: 
  * i3
  * l.date / extended date
  * net information (WiFI/Eth with down/up speed)
  * Redshift switch and temperature regolation
  * Brigthness
  * Volume
  * Battery
* Module in secondary polybar: 
  * window title
  * Net information (WiFi/eth with SSID/localIP and down/up speed)
  * Redshift switch and temperature regolation with temperature in K
  * Brightness bar
  * Volume bar 
  * Brightness bar
  * Battery 
  * Powermenu
     * Reboot
     * Shutdown
     * Sleep
* Module in tertiary polybar: 
  * Keyboard (layout, caps lock, num locks etc)
  * AUR packages update
  * Disk space
  * RAM
  * CPU
  * Fan speed
  * Temperature
  * Sliding todo list


## Rofi
#### Installation
todo
#### Configuration
todo

## Picom
#### Installation
todo
#### Configuration
todo

# Troubleshoot
todo