# Requirements
In order to have the full experience you will have to install all of the below softwares.
Using your favorite package manager (i.e. ArchLinux pacman) do the following:
1. Make sure to update your system
```shell_session
$ pacman -Syu
```
2. Install `i3-gaps` (window manager), `i3lock-color` (lockscreen), `dunst` (notificatio daemon), `rofi` (application launcher)
```shell_session
$ pacman -S i3-gaps i3lock-color dunst rofi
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

## GTK Theme and Fonts
todo

## i3
todo

## Dunst
todo

## Polybar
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
todo

## Picom
todo

# Troubleshoot
todo