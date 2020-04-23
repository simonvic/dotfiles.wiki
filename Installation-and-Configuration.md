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
```shell_session
$ pacman -S i3-gaps i3lock-color dunst rofi xss-lock feh numlockx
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
1. Be sure to have the package `i3-gaps` which is a fork of the original `i3wm` that allows to have gaps between windows and all the requirements listed above
```shell-session
$ pacman -S i3-gaps
```
2. Now replace the config file found in this repository with the one located in ~/.config/i3 and procede with configuration
#### Configuration
todo

## i3lock-color
#### Installation
todo
#### Configuration
todo

## Dunst
#### Installation
todo
#### Configuration
todo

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