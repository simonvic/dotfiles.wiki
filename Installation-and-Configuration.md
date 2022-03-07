# 🚧 THE WIKI WILL SOON BE UPDATED FOR UPDATE 2.6.0 🚧

### In the meanwhile you can [read the changelog](https://github.com/simonvic/dotfiles/releases/tag/v2.6.0)

### 🚧 IT CURRENTLY IS VERY OUTDATED!!! 🚧

# Requirements
In order to have the full experience you will have to install all of the packages below.
Using your favorite package manager (i.e. ArchLinux pacman) do the following:
1. Make sure to update your system

    ```shell_session
    $ pacman -Syu
    ```
2. Install the following:

      - `i3-gaps` - window manager ( [In-depth installation](https://github.com/simonvic/dotfiles/wiki/Installation-and-Configuration#i3) ) 
      - `dunst` - notificatio daemon
      - `rofi` - application launcher ( [In-depth installation](https://github.com/simonvic/dotfiles/wiki/Installation-and-Configuration#rofi) ) 
      - `xss-lock` - automatic lockscreen, screensaver and suspend
      - `feh` - used to change background
      - `numlockx` - to toggle the numlock on startup
      - `xorg-xwininfo` - used to manage polybars
      - `redshift` - it saves your eyes
      - `xorg-xbacklight` - brightness
      - `scrot` - takes screenshot for the lockscreen
      - `imagemagick` - used to edit the screenshot for the lockscreen
      - `playerctl` - interfaces with spotify, firefox and other players
      - `picom` - windows compositor, for the fancy transparent windows ( [In-depth installation](https://github.com/simonvic/dotfiles/wiki/Installation-and-Configuration#picom) ) 
    ```shell_session
    $ pacman -S i3-gaps dunst rofi xss-lock feh numlockx xorg-xwininfo redshift xorg-xbacklight playerctl picom
    ```

3. Some packages are not in the official repository, so in order to install do the following. Install `git` to be able to download them

    ```shell_session
    $ pacman -S git
    ```

  
4. Now you can proceed to install the following packages
      - `polybar` - status bar ( [In-depth installation](https://github.com/simonvic/dotfiles/wiki/Installation-and-Configuration#polybar) )
      - `oh-my-zsh` - a fancy version of zsh :D ( [In-depth installation](https://github.com/simonvic/dotfiles/wiki/Installation-and-Configuration#oh-my-zsh) ) 
      - `i3lock-color` - lockscreen ( [In-depth installation](https://github.com/simonvic/dotfiles/wiki/Installation-and-Configuration#i3lock-color) ) 
      - `auracle` - AUR helper, only used to retrieve AUR updates at the moment

    ```shell_session
    $ git clone https://aur.archlinux.org/polybar.git
    $ cd polybar
    $ makepkg -si

    $ git clone https://aur.archlinux.org/oh-my-zsh-git.git
    $ cd oh-my-zsh-git
    $ makepkg -si

    $ git clone https://aur.archlinux.org/i3lock-color.git
    $ cd i3lock-color
    $ makepkg -si

    $ git clone https://aur.archlinux.org/auracle-git.git
    $ cd auracle-git
    $ makepkg -si
    ```

## dotfiles
1. Clone this repository

    ```shell-session
    $ git clone --bare https://github.com/simonvic/dotfiles.git $HOME/.dotfiles
    ```

2. Checkout the content of the repository

    ```shell-session
    $ git --git-dir=$HOME/.dotfiles/ --work-tree=$HOME checkout
    ```

3. Hide untracked files

    ```shell-session
    $ git --git-dir=$HOME/.dotfiles/ --work-tree=$HOME config --local status.showUntrackedFiles no
    ```

4. You now have installed my dotfiles. With the power of git you can also check for updates:

    ```shell-session 
    $ dotfiles fetch --tags
    ```
    or even see what changed in development branch with

    ```shell-session
    $ dotfiles fetch --tags https://github.com/simonvic/dotfiles.git dev:dev && dotfiles log dev --oneline --graph
    ```


## Custom scripts
Lot of the things are based on some of my custom scripts, let's install them

_If you followed the [guide](https://github.com/simonvic/dotfiles/wiki/Installation-and-Configuration#dotfiles) above you can skip to the 3rd step, otherwise you need to do the following_

1. It's likely you don't have some folders, in that case:

    ```shell-session
    $ mkdir ~/.local/bin
    $ mkdir ~/.config/i3/scripts
    $ mkdir ~/.config/polybar/scripts
    ```

2. Now we can copy the scripts

    ```shell-session
    $ cp ~/Downloads/dotfiles/.local/bin/* ~/.local/bin
    $ cp ~/Downloads/dotfiles/.config/i3/scripts/* ~/.config/i3/scripts
    $ cp ~/Downloads/dotfiles/.config/polybar/scripts/* ~/.config/polybar/scripts
    ```
3. Finally, make them executable

    ```shell-session
    $ chmod +x ~/.local/bin/*
    $ chmod +x ~/.config/i3/scripts/*
    $ chmod +x ~/.config/polybar/scripts/*
    ```

4. The most important scripts need to be in the `PATH` in order to be executed properly.

    Add `~/.local/bin` to the `PATH` ( [Arch tutorial](https://wiki.archlinux.org/index.php/environment_variables) on enviroment variables). For my case, open `/etc/profile` with your favorite text editor and append this at the end

    ```shell-session
    # Add custom scripts to PATH
    # If user ID is greater than or equal to 1000 & if ~/.local/bin exists and is a directory & if ~/.local/bin is not already in your $PATH
    # then export ~/.local/bin to your $PATH.
    if [[ $UID -ge 1000 && -d $HOME/.local/bin && -z $(echo $PATH | grep -o $HOME/.local/bin) ]]
    then
        export PATH="${PATH}:$HOME/.local/bin"
    fi
    ```



## GTK Theme, Icons theme and Fonts
1. Assuming you've followed the [Requirements](#requirements) guide above, you should already have `git` installed; you can now install the GTK theme , the icons theme and the fonts
    ```shell_session
    $ pacman -S ttf-lato ttf-font-awesome

    $ git clone https://aur.archlinux.org/vimix-gtk-themes-git.git
    $ cd vimix-gtk-themes-git
    $ makepkg -si

    $ git clone https://aur.archlinux.org/vimix-icon-theme.git
    $ cd vimix-icon-theme
    $ makepkg -si

    $ git clone https://aur.archlinux.org/ttf-work-sans.git
    $ cd ttf-work-sans
    $ makepkg -si

    $ git clone https://aur.archlinux.org/nerd-fonts-iosevka.git
    $ cd nerd-fonts-iosevka
    $ makepkg -si

    $ git clone https://aur.archlinux.org/ttf-material-wifi-icons-git.git
    $ cd ttf-material-wifi-icons-git
    $ makepkg -si
    ```

## i3
#### Installation
1. Be sure to have the package `i3-gaps` which is a fork of the original `i3wm` that allows to have gaps between windows, and all the requirements listed above in [Requirements](#requirements)

2. Now replace the config file found in this repository with the one located in `~/.config/i3` and procede with configuration below

#### Configuration
Most of the things you need to know are very well explained on the [official i3 wiki](https://i3wm.org/).

## i3lock-color
#### Installation
1. Be sure to have the package `i3lock-color` which is a fork of the original `i3lock` that allows more personalization and all the requirements listed above in [Requirements](#requirements)
2. Be sure to have the `sBrightnessctl`, `sPlayerctl` and `sLockscreen` scripts in your `~/.local/bin` folder and that are in the `PATH`. For more info check out [Custom scripts](#custom-scripts)

#### Configuration
Check out [sLockscreenctl](https://github.com/simonvic/dotfiles/wiki/Scripts#configuration-2)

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

## Oh-my-zsh
#### Installation
todo
#### Configuration
todo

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