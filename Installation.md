# PREAMBLE

This guide will assume that you have a bare system; it's likely that you already have the needed software already installed. Some commands and some steps are shown for a ArchLinux system, but all my dotfiles should work on other systems too.

**NOTE: you're highly encouraged in doing a backup of your current system / dotfiles before proceeding with the installation**

**NOTE: The WIKI is still in the making and not 100% accurate**

<br><br><br>

# INSTALLING THE DOTFILES

> `git` is required in order to install the dotfiles and some other software. Follow your system instruction on how to install it. Example for Arch users:
> ```bash
> sudo pacman -S git
> ```

1. Clone the dotfiles
	
	```bash
	git clone --bare https://github.com/simonvic/dotfiles.git ${XDG_DATA_HOME:-$HOME/.local/share}/.dotfiles
	```
<br>

2. Checkout the content

	```bash
	git --git-dir=${XDG_DATA_HOME:-$HOME/.local/share}/.dotfiles/ --work-tree=$HOME checkout
	```
	> Optionally you can checkout the `dev` branch to have the latest changes
	>	```bash
	>	git --git-dir=${XDG_DATA_HOME:-$HOME/.local/share}/.dotfiles/ --work-tree=$HOME checkout dev
	>	```
<br>

3. Hide the untracked files
	
	```bash
	git --git-dir=${XDG_DATA_HOME:-$HOME/.local/share}/.dotfiles/ --work-tree=$HOME config --local status.showUntrackedFiles no
	```

	> Optionally you can set to ignore the .dotfiles folder to avoid recursion
	>	```bash
	>	echo ".dotfiles" >> $HOME/.gitignore
	>	```
<br>

4. Append `.local/bin` to the `PATH` enviroment variable

	Follow your system instruction on how to edit the `PATH` and make the changes persistent. For Arch users:

	```bash
	echo '
	if [[ $UID -ge 1000 && -d $HOME/.local/bin && -z $(echo $PATH | grep -o $HOME/.local/bin) ]]; then
    	export PATH="${PATH}:$HOME/.local/bin"
	fi' >> /etc/profile
	```
<br>

5. Make the scripts executable
	
	> It's advised to manually make executable each script you can find in:
	> - [~/.local/bin](https://github.com/simonvic/dotfiles/tree/master/.local/bin)
	> - [~/.config/i3/scripts](https://github.com/simonvic/dotfiles/tree/master/.config/i3/scripts)
	> - [~/.config/polybar/scripts](https://github.com/simonvic/dotfiles/tree/master/.config/polybar/scripts)
	> ```bash
	> chmod +x <path of script>
	> ```	
	
	If you don't have any other file in these folders, it's safe to do this:
	```bash
	chmod +x ~/.local/bin/*
	chmod +x ~/.config/i3/scripts/*
	chmod +x ~/.config/polybar/scripts/*
	```
<br><br>

6. **Relog or reboot your system to make sure the changes have taken effect**

	Assuming you already have `zsh` as your shell (if not check how to [change your default shell](https://wiki.archlinux.org/title/Command-line_shell#Changing_your_default_shell)), you should now see the custom prompt.

	You can use the `dotfiles` alias to manage the dotfiles. With the power of git you can easily fetch updates for the dotfiles or see what has changed.

- List changes
	```bash
	dotfiles log --oneline
	```
	or for more details
	```bash
	dotfiles log
	```
<br>

- Check for new updates
	```bash
	dotfiles fetch --tags
	```
<br>

- Change to developement branch to get latest changes
	```bash
	dotfiles checkout dev
	```
<br>

- Update the dotfiles
	```bash
	dotfiles pull
	```

<br><br><br>

# INSTALLING THE ENVIROMENT

The desktop enviroment is based on 5 fundamental software:
- [i3-gaps](https://wiki.archlinux.org/title/I3): tiling window manager
- [polybar](https://wiki.archlinux.org/title/Polybar): status bars to show important info
- [picom](https://wiki.archlinux.org/title/Picom): windows compositor
- [rofi](https://wiki.archlinux.org/title/Rofi): application launcher, window switcher and much more (calculator too!)
- [dunst](https://wiki.archlinux.org/title/Dunst): notification daemon

All these software are "linked" togheter with my scripts, so that they can all work togheter as one.

> **NOTE: Before proceeding installing the enviroment, make sure to update your system.**
>
> For Arch users:
> ```bash
> sudo pacman -Syu
>```

<br><br>

## Setting up needed packages

> **NOTE for Arch users**
>
> Some needed packages are not in official repositories and can be found in the [Arch User Repositories](https://wiki.archlinux.org/title/Arch_User_Repository)
>
> Make sure you're familiar with how to [build ahd installing packages from the AUR](https://wiki.archlinux.org/title/Arch_User_Repository#Installing_and_upgrading_packages). The base-devel package is necessary.
> ```bash
> sudo pacman -S base-devel
>```
>
> For other users, refer to your system guides on how to install the following packages.

<br>

### Fonts

The enviroment uses the following fonts:
- sans-serif: [WorkSans](http://weiweihuanghuang.github.io/Work-Sans/) and [Lato](https://www.latofonts.com/lato-free-fonts/)
- monospace: [Source Code Pro](https://adobe-fonts.github.io/source-code-pro/) (and its [NerdFont patched version](https://github.com/ryanoasis/nerd-fonts))
- serif: [Liberation](https://github.com/liberationfonts/liberation-fonts)
- others: [NotoSans](https://www.google.com/get/noto/) (for emoji) and a [patched Dejavu](https://github.com/isaif/polybar-wifi-ramp-icons) font for custom WiFi icons

It's advised to install all of them in order to correctly display text and icons, and later change them as you like

<br>
For Arch users:

1. Install `Source Code Pro`, `Lato`, `Liberation` and `Noto`
	```bash
	sudo pacman -S adobe-source-code-pro-fonts ttf-lato ttf-liberation noto-fonts noto-fonts-emoji
	```
<br>

2. Install `Source Code Pro Nerd Font` patched version
	```bash
	git clone https://aur.archlinux.org/nerd-fonts-source-code-pro.git
	cd nerd-fonts-source-code-pro
	makepkg -si
	```
<br>

3. Install `Work Sans`
	```bash
	git clone https://aur.archlinux.org/ttf-work-sans.git
	cd ttf-work-sans
	makepkg -si
	```
<br>

3. Install patched font for `Wifi Icon`
	
	You can download it from [here](https://github.com/isaif/polybar-wifi-ramp-icons) or quicker with curl:
	```bash
	sudo sh -c 'curl -fLo /usr/share/fonts/TTF/DejaVuSansMono-wifi-ramp.ttf https://raw.githubusercontent.com/isaif/polybar-wifi-ramp-icons/main/DejaVuSansMono-wifi-ramp.ttf'
	```
<br>

4. **Relog or reboot your system to make sure the changes have taken effect**

<br>

The dotfiles also come with a [fontconfig rule](https://github.com/simonvic/dotfiles/blob/master/.config/fontconfig/conf.d/60-simonvic-prefs.conf) to specify preferred fonts.


To make sure the rule has been correctly loaded
```bash
fc-conflist | grep 60-simonvic-prefs.conf
```

If the output starts with + (plus) sign, it means it has been loaded.

If the output starts with - (dash) sign, it means it has not been loaded. Doing the following should fix it:
```bash
ln -s ~/.config/fontconfig/conf.d/60-simonvic-prefs.conf /etc/fonts/conf.d/
```

If the rule has been loaded, check that it's actually working
```bash
fc-match sans-serif
fc-match serif
fc-match monospace
```
The output should be something similar to this
> WorkSans-Regular.ttf: "Work Sans" "Regular" <br>
> LiberationSerif-Regular.ttf: "Liberation Serif" "Regular" <br>
> SourceCodePro-Regular.otf: "Source Code Pro" "Regular" 

If the output is different, check if there are any other rules taking precedence over `60-simonvic-prefs.conf` [FontConfig wiki](https://wiki.archlinux.org/title/Font_configuration)

<br><br><br>

### GTK and Icon theme

1. Install [vimix-icon-theme](https://github.com/vinceliuice/vimix-icon-theme)
	```bash
	git clone https://aur.archlinux.org/vimix-icon-theme.git
	cd vimix-icon-theme
	makepkg -si
	```
<br>

2. Install [vimix-gtk-theme](https://vinceliuice.github.io/theme-vimix.html)
	```bash
	git clone https://aur.archlinux.org/vimix-gtk-themes.git
	cd vimix-gtk-themes
	makepkg -si
	```
<br>

3. Set the theme
	
	Add the following to `~/.config/gtk-3.0/settings.ini`
	> [Settings] <br>
	> gtk-theme-name=vimix-dark-ruby <br>
	> gtk-icon-theme-name=Vimix-Ruby-dark <br>
	> gtk-font-name=Sans 11

<br><br><br>

### Dependencies

To be able to launch the `i3-gaps` window manager you need [xorg](https://wiki.archlinux.org/title/Xorg) and, unless you don't want to manually start xorg with [xinit](https://wiki.archlinux.org/title/Xinit), you should install a [display manager](https://wiki.archlinux.org/title/Display_manager).<br>
Personally I love [ly](https://github.com/fairyglade/ly); other alternatives can be found [here](https://wiki.archlinux.org/title/Display_manager#List_of_display_managers)<br>

1. Install xorg

	It's suggested to install the entire group
	```bash
	sudo pacman -S xorg
	```
<br>

2. Assuming you worked so far from the tty shell, you should install a [terminal emulator](https://wiki.archlinux.org/title/Category:Terminal_emulators) if you haven't already
<br>

3. I suggest using [pipewire](https://wiki.archlinux.org/title/PipeWire) as your sound/video server
<br>

4. Install some other dependencies
	```bash
	sudo pacman -S feh numlockx wget rofi-calc libnotify redshift  xclip scrot imagemagick playerctl xss-lock xdg-utils
	``` 
<br>

5. Install `i3lock-color` (lockscreen)
	```bash
	git clone https://aur.archlinux.org/i3lock-color.git
	cd i3lock-color
	makepkg -si
	```
<br>

6. If you need bluetooth, [install bluez](https://wiki.archlinux.org/title/Bluetooth)
	```bash
	sudo pacman -S bluez bluez-utils
	```
	and enable/start the bluetooth.service
	```bash
	sudo systemctl enable --now bluetooth.service
	```

<br><br><br>

### Main packages

1. We can now install the main packages
	```bash
	sudo pacman -S i3-gaps picom rofi dunst
	```

	`polybar` can be installed from the AUR
	```bash
	git clone https://aur.archlinux.org/polybar.git
	cd polybar
	makepkg -si
	```
<br>

2. **Reboot your system to make sure the changes have taken effect**

3. Give a star to the repo https://github.com/simonvic/dotfiles :)

3. Enjoy!

<br><br><br><br>

# SUGGESTIONS

## Change terminal color palette with Gogh
	
```bash
bash -c "$(wget -qO- https://git.io/vQgMr)"
```
Personally I like `Dark Pastel` (38)


<br><br>

## Neovim text editor


1. Install neovim

	```bash
	sudo pacman -S neovim ripgrep fd gcc wget
	```
<br>

2. Install vim-plug

	```bash
	sh -c 'curl -fLo "${XDG_DATA_HOME:-$HOME/.local/share}"/nvim/site/autoload/plug.vim --create-dirs https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim'
	```

<br>

3. Launch neovim

	Ignore the errors, the'll go away once the plugins have been installed
	```bash
	nvim
	```

<br>

4. Install the plugins
	> :PlugInstall

<br>

5. Restart neovim

<br><br>


## Ranger file manager
1. Install ranger and ueberzug (for images preview)
	```bash
	sudo pacman -S ranger ueberzug
	```
<br>

2. Generate config files
	```bash
	ranger --copy-config=all
	```
<br>

3. Install devicons
	```bash
	git clone https://github.com/alexanderjeurissen/ranger_devicons ~/.config/ranger/plugins/ranger_devicons
	echo "" >> $HOME/.config/ranger/rc.conf
	```
	Edit `~/.config/ranger/rc.conf` and change settings to
	> set vcs_aware true <br>
	> set preview_images true <br>
	> set preview_images_method ueberzug <br>
	> set draw_borders both <br>
	> default_linemode devicons

<br><br>

## htop resource monitor

```bash
sudo pacman -S htop
```

You can customize columns by pressing `[SHIFT]` + `[S]`