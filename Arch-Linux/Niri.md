# Niri

## Install graphical drivers

```bash
sudo pacman -S mesa # install `nvidia` instead of `mesa` if you have an Nvidia GPU.
```

## Install base set of packages

Niri with a few additional packages for a base / minimal system according to my personal preferences.

```bash
sudo pacman -S niri noctalia alacritty polkit-gnome pipewire pipewire-audio pipewire-pulse luciole mousepad oculante gvfs librewolf xdg-user-dirs xdg-desktop-portal-gtk xdg-desktop-portal-wlr
```

### Auto start Niri when logging on TTY1

```bash
vim ~/.bash_profile # Append the following
```

```text
# Autostart Niri
if [ -z "${WAYLAND_DISPLAY}" ] && [ "${XDG_VTNR}" -eq 1 ]; then
        export XDG_CURRENT_DESKTOP=niri
        export XDG_SESSION_DESKTOP=niri
        export XDG_SESSION_TYPE=wayland
        export QT_QPA_PLATFORM=wayland
        export SDL_VIDEODRIVER=wayland
        exec niri-session -l
fi
```

### Download Niri and Noctalia config

```bash
mkdir -p ~/.config/niri
mkdir -p ~/.config/noctalia
curl https://raw.githubusercontent.com/Antiz96/Linux-Desktop/main/Dotfiles/Niri/niri-config.kdl -o ~/.config/niri/config.kdl
curl https://raw.githubusercontent.com/Antiz96/Linux-Desktop/main/Dotfiles/Niri/noctalia-config.toml -o ~/.config/noctalia/config.toml
```

## Reboot (should start Niri automatically after logging)

```bash
sudo reboot
```

## install Arch packaging tooling

```bash
sudo pacman -S devtools
sudo curl https://raw.githubusercontent.com/Antiz96/Linux-Desktop/main/Dotfiles/General/makepkg.conf -o /etc/makepkg.conf
```

## Install the paru AUR Helper

```bash
sudo pacman -S --asexplicit git
cd /tmp
git clone https://aur.archlinux.org/paru.git
cd paru
pkgctl build
sudo pacman -U paru-!(*debug*).pkg.tar.zst
mkdir -p ~/.config/paru/
curl https://raw.githubusercontent.com/Antiz96/Linux-Desktop/main/Dotfiles/General/paru.conf -o ~/.config/paru/paru.conf
```

## Enable multilib repo in pacman.conf (needed for Steam)

```bash
sudo vim /etc/pacman.conf
```

> [multilib]  
> Include = /etc/pacman.d/mirrorlist

```bash
sudo pacman -Syyu
```

## Install and setup Bluetooth support

```bash
sudo pacman -S --asexplicit bluez bluez-utils
sudo systemctl enable --now bluetooth
systemctl --user enable --now mpris-proxy.service
```

### Auto-switch sound source to connected Bluetooth device

```bash
mkdir -p ~/.config/pipewire/pipewire-pulse.conf.d/
vim ~/.config/pipewire/pipewire-pulse.conf.d/switch-on-connect.conf
```

```text
pulse.cmd = [
    { cmd = "load-module" args = "module-switch-on-connect" }
]
```

### Disable PipeWire HSP/HFP profile

Since wireplumber 0.5, some applications are triggering an audio profile switch for bluetooth headsets from A2DP profile to HSP/HFP profile, which results in a bad audio quality.  
Most of the time, the audio profile is switched back to A2DP automatically after a few seconds but that's not always the case.

As I don't intend to ever use the built-in microphone of my headset (since I have a separate one), I just disable the HSP/HFP profile altogether as a workaround (be aware that the HSP profile is required to make headsets' built-in microphones working):

```bash
mkdir -p ~/.config/wireplumber/wireplumber.conf.d/
vim ~/.config/wireplumber/wireplumber.conf.d/disable-hsp-hfp-profile.conf
```

```text
wireplumber.settings = {
  bluetooth.autoswitch-to-headset-profile = false
}

monitor.bluez.properties = {
  bluez5.roles = [ a2dp_sink a2dp_source ]
}
```

See <https://gitlab.freedesktop.org/pipewire/wireplumber/-/issues/634> & <https://wiki.archlinux.org/title/Bluetooth_headset#Disable_PipeWire_HSP/HFP_profile> for more details.

### Disable motherboard integrated bluetooth adapter (if needed)

My current motherboard as a built-in bluetooth adapter which doesn't work well and produces audio stuttering when connecting a headset to it.  
As such, I disable it in favor of my Asus BT 500 (which is apparently much more reliable):

```bash
echo 0 | sudo tee /sys/bus/usb/devices/6-8/authorized # Disable built-in bt adapter right now
sudo vim /etc/udev/rules.d/99-disable-onboard-bluetooth.rules # Udev rule to make it persistent across reboot
```

```text
SUBSYSTEM=="usb", ENV{DEVTYPE}=="usb_device", ATTR{idVendor}=="0bda", ATTR{idProduct}=="b850", ATTR{authorized}="0"
```

```bash
sudo udevadm control --reload-rules
```

## Mount secondary / data disk in fstab (if needed)

```bash
sudo blkid # Check the UUID of my secondary disk
sudo vim /etc/fstab
```

> #Data  
> UUID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx       /data         ext4          defaults,x-gvfs-show 0 2

```bash
sudo mkdir /data
sudo chown antiz: /data
sudo chmod 750 /data
sudo mount -a
sudo systemctl daemon-reload
```

## Install additional packages

- Main packages:

```bash
sudo pacman -S --asexplicit abuild ansible atools-go capitaine-cursors ccid chipass discord distrobox fastfetch firefoxpwa firejail gnome-calculator htop lungo manora mpv noto-fonts-emoji oniri openssh orchis-theme plocate podman powerline-fonts rsync rust steam systray-x tela-circle-icon-theme-blue thunderbird tmux vim-devicons vim-nerdtree virt-viewer wireguard-tools xdg-terminal-exec xwayland-satellite yubico-piv-tool wl-clipboard
paru -S arch-update nerdtree-git-plugin-git
sudo pacman -S --asdeps gnu-free-fonts nvchecker python-jq python-packaging systemd-resolvconf ttf-dejavu ttf-nerd-fonts-symbols xdg-utils # Optional dependencies I need for the above packages
sudo pacman -S --asdeps nwg-look # Install nwg-look as a dependency so that it's considered an orphan right away, there's no need to keep it installed once my themes are set.
arch-update --check --enable
xdg-mime default librewolf.desktop application/pdf
systemctl --user enable --now ssh-agent.service
sudo systemctl enable --now pcscd
```

- Laptop only packages:

```bash
sudo pacman -S --asexplicit ddcutil upower power-profiles-daemon nwg-displays
sudo systemctl enable --now upower.service power-profiles-daemon.service
```

## Setup keyd (if needed)

`keyd` is a key remapping daemon I use on devices where the keyboard lacks keys I need or if they are not placed like I'm used to (which is usually the case on laptops and custom keyboards). Here's how I remap keys for my custom keyboard for instance (keyboard input names can be obtained by running `sudo keyd monitor` and available keys for remapping can be obtained by running `keyd list-keys`):

```bash
sudo pacman -S keyd
sudo systemctl enable --now keyd
sudo vim /etc/keyd/default.conf
```

```text
[ids]

*

[main]

scrolllock = home
pause = end
compose = 102nd
```

```bash
keyd check
sudo keyd reload
```

## Bash Theme

<https://github.com/speedenator/agnoster-bash>

```bash
cd $HOME
mkdir -p .bash/themes/agnoster-bash
git clone https://github.com/speedenator/agnoster-bash.git .bash/themes/agnoster-bash
```

## Dotfiles

- Shell Pictures

```bash
mkdir -p ~/Pictures/Shell
curl https://raw.githubusercontent.com/Antiz96/Linux-Desktop/main/Dotfiles/Pictures/Shell/lock.png -o ~/Pictures/Shell/lock.png
curl https://raw.githubusercontent.com/Antiz96/Linux-Desktop/main/Dotfiles/Pictures/Shell/Arch_Panel.svg -o ~/Pictures/Shell/Arch_Panel.svg
```

- Wallpapers

```bash
mkdir -p ~/Pictures/Wallpapers
curl https://raw.githubusercontent.com/Antiz96/Linux-Desktop/main/Dotfiles/Pictures/Wallpapers/island-morning.jpg -o ~/Pictures/Wallpapers/island-morning.jpg
curl https://raw.githubusercontent.com/Antiz96/Linux-Desktop/main/Dotfiles/Pictures/Wallpapers/island-day.jpg -o ~/Pictures/Wallpapers/island-day.jpg
curl https://raw.githubusercontent.com/Antiz96/Linux-Desktop/main/Dotfiles/Pictures/Wallpapers/island-evening.jpg -o ~/Pictures/Wallpapers/island-evening.jpg
curl https://raw.githubusercontent.com/Antiz96/Linux-Desktop/main/Dotfiles/Pictures/Wallpapers/island-night.jpg -o ~/Pictures/Wallpapers/island-night.jpg

mkdir -p ~/Documents/Scripts
curl https://raw.githubusercontent.com/Antiz96/Linux-Desktop/main/Dotfiles/Pictures/Wallpapers/dynamic-wallpaper.sh -o ~/Documents/Scripts/dynamic-wallpaper.sh
chmod +x ~/Documents/Scripts/dynamic-wallpaper.sh

mkdir -p ~/.config/systemd/user
curl https://raw.githubusercontent.com/Antiz96/Linux-Desktop/main/Dotfiles/Pictures/Wallpapers/dynamic-wallpaper.service -o ~/.config/systemd/user/dynamic-wallpaper.service
curl https://raw.githubusercontent.com/Antiz96/Linux-Desktop/main/Dotfiles/Pictures/Wallpapers/dynamic-wallpaper.timer -o ~/.config/systemd/user/dynamic-wallpaper.timer
systemctl --user enable --now dynamic-wallpaper.timer
```

- Tmux config

```bash
mkdir -p ~/.config/tmux/
curl https://raw.githubusercontent.com/Antiz96/Linux-Desktop/main/Dotfiles/General/tmux.conf -o ~/.config/tmux/tmux.conf
```

- Fastfetch config

```bash
mkdir -p ~/.config/fastfetch/
curl https://raw.githubusercontent.com/Antiz96/Linux-Desktop/main/Dotfiles/General/fastfetch-config -o ~/.config/fastfetch/config.jsonc
```

- MPV config

```bash
mkdir -p ~/.config/mpv/
curl https://raw.githubusercontent.com/Antiz96/Linux-Desktop/main/Dotfiles/General/mpv.conf -o ~/.config/mpv/mpv.conf
```

- GNUPG config

```bash
mkdir -p ~/.gnupg/
chmod 700 ~/.gnupg
curl https://raw.githubusercontent.com/Antiz96/Linux-Desktop/main/Dotfiles/General/scdaemon.conf -o ~/.gnupg/scdaemon.conf
```

- Abuild config

```bash
sudo curl https://raw.githubusercontent.com/Antiz96/Linux-Desktop/main/Dotfiles/General/abuild.conf -o /etc/abuild.conf
```

- Vimrc

```bash
curl https://raw.githubusercontent.com/Antiz96/Linux-Desktop/main/Dotfiles/General/vimrc -o ~/.vimrc
mkdir -p ~/.vim/colors
curl https://raw.githubusercontent.com/vv9k/vim-github-dark/master/colors/ghdark.vim -o ~/.vim/colors/ghdark.vim
```

- Git config

```bash
curl https://raw.githubusercontent.com/Antiz96/Linux-Desktop/main/Dotfiles/General/gitconfig -o ~/.gitconfig
curl https://raw.githubusercontent.com/Antiz96/Linux-Desktop/main/Dotfiles/General/gitconfig-arch -o ~/.gitconfig-arch
```

- Alacritty config

```bash
mkdir -p ~/.config/alacritty
curl https://raw.githubusercontent.com/Antiz96/Linux-Desktop/main/Dotfiles/General/alacritty.toml -o ~/.config/alacritty/alacritty.toml
curl https://raw.githubusercontent.com/Antiz96/Linux-Desktop/main/Dotfiles/General/xdg-terminals.list -o ~/.config/xdg-terminals.list
```

- Thunderbird Exec override (for systray-x minimize to tray support on Wayland):

```bash
mkdir -p ~/.local/share/applications
cp /usr/share/applications/org.mozilla.Thunderbird.desktop ~/.local/share/applications/org.mozilla.Thunderbird.desktop
sed -i 's|Exec=thunderbird %u|Exec=env MOZ_ENABLE_WAYLAND=0 thunderbird %u|' ~/.local/share/applications/org.mozilla.Thunderbird.desktop
```

- Firejail config and resources

```bash
sudo mkdir -p /etc/pacman.d/hooks
sudo curl https://raw.githubusercontent.com/Antiz96/Linux-Desktop/main/Dotfiles/Firejail/firejail.hook -o /etc/pacman.d/hooks/firejail.hook

mkdir -p ~/.config/firejail
curl https://raw.githubusercontent.com/Antiz96/Linux-Desktop/main/Dotfiles/Firejail/ssh.local -o ~/.config/firejail/ssh.local
curl https://raw.githubusercontent.com/Antiz96/Linux-Desktop/main/Dotfiles/Firejail/steam.local -o ~/.config/firejail/steam.local
curl https://raw.githubusercontent.com/Antiz96/Linux-Desktop/main/Dotfiles/Firejail/librewolf.local -o ~/.config/firejail/librewolf.local

sudo sed -i "s/#\ browser-allow-drm\ no/browser-allow-drm\ yes/g" /etc/firejail/firejail.config
sudo sed -i "s/#\ arg-max-count\ 128/arg-max-count\ 512/g" /etc/firejail/firejail.config
sudo sed -i "s/#\ force-nonewprivs\ no/force-nonewprivs\ yes/g" /etc/firejail/firejail.config
whoami | sudo tee /etc/firejail/firejail.users
sudo apparmor_parser -r /etc/apparmor.d/firejail-default

sudo firecfg
```

- AppArmor config

```bash
sudo curl https://raw.githubusercontent.com/Antiz96/Linux-Desktop/main/Dotfiles/AppArmor/wg-quick -o /tmp/wg-quick # AppArmor doesn't allow curl to write files in /etc/apparmor.d directly
sudo mv /tmp/wg-quick /etc/apparmor.d/local/wg-quick
sudo apparmor_parser -r /etc/apparmor.d/wg-quick
```

- System-backup script and systemd units

```bash
sudo mkdir -p /usr/local/bin
sudo curl https://raw.githubusercontent.com/Antiz96/Linux-Desktop/main/Dotfiles/Backup/system-backup.sh -o /usr/local/bin/system-backup
sudo chmod +x /usr/local/bin/system-backup

sudo curl https://raw.githubusercontent.com/Antiz96/Linux-Desktop/main/Dotfiles/Backup/system-backup.service -o /etc/systemd/system/system-backup.service
sudo curl https://raw.githubusercontent.com/Antiz96/Linux-Desktop/main/Dotfiles/Backup/system-backup.timer -o /etc/systemd/system/system-backup.timer
sudo systemctl enable --now system-backup.timer
```

- Bashrc

```bash
curl https://raw.githubusercontent.com/Antiz96/Linux-Desktop/main/Dotfiles/Bashrc/Arch -o ~/.bashrc
source ~/.bashrc
```
