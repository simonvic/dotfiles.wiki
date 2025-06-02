# PREAMBLE

This guide will assume that you have a bare system; it's likely that you already have the needed software already installed. Some commands and some steps are shown for a ArchLinux system, but all my dotfiles should work on other systems too.

**NOTE: you're highly encouraged in doing a backup of your current system / dotfiles before proceeding with the installation**

**NOTE: The WIKI is still in the making and not 100% accurate**

<br><br><br>

# INSTALLATION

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