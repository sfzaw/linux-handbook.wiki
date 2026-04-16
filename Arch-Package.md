### Packages
```
wget base-devel git labwc pcmanfm-qt greetd polkit polkit-gnome pipewire pipewire-pulse wireplumber networkmanager network-manager-applet fuzzel waybar foot fontconfig firefox mpv qt6ct swayidle wlopm gtklock wlr-randr udisks gvfs ntfs-3g 7zip xarchiver grim slurp wl-clipboard cliphist xdg-user-dirs xdg-desktop-portal xdg-desktop-portal-wlr xdg-desktop-portal-gtk nwg-look swaybg fastfetch blueman tesseract-data-eng zathura zathura-cb zathura-djvu zathura-pdf-mupdf zathura-ps
```

### Additional LabWC Tools 
```
yay -S labwc-tweaks-git labwc-menu-generator-git
```
### Usefull Labwc config
* greetd-gtkgreet add command at /etc/greetd/config.toml  `labwc -S gtkgreet`
* add gnome-polkit setting to labwc autostart  `/usr/lib/polkit-gnome/polkit-gnome-authentication-agent-1 &`
* wlopm+swayidle+gtklock/+swayidle+swaylock
```
input configuration
```


### VLC | [vlsub-opensubtitles](https://github.com/opensubtitles/vlsub-opensubtitles-com)
```
pacman -S vlc vlc-plugins-all
yay -S vlsub-opensubtitles-com-git 
```

### GStreamer pkgs
```
gstreamer gstreamer-vaapi gst-libav gst-plugin-pipewire gst-plugin-va gst-plugins-bad gst-plugins-bad-libs gst-plugins-base gst-plugins-base-libs gst-plugins-good gst-plugins-ugly
```

### Font Viewer
[choco-fontviewer](https://aur.archlinux.org/packages/choco-fontviewer) | [font-manager](https://archlinux.org/packages/extra/x86_64/font-manager/)

### Zathura 
```tesseract-data-eng tesseract-data-ben```









### [Example Installation Script](https://github.com/unwiredfromreality/dots-and-stuff/blob/v1-dark/install.sh)

```
#!/usr/bin/env bash
sudo pacman -S --noconfirm --needed wget base-devel git ttf-dejavu pipewire-jack rofi-wayland dunst swayidle swaybg waybar ly kitty caja atril eom engrampa mate-polkit firefox pavucontrol blueman fastfetch networkmanager fish kanshi ttc-iosevka-aile ttf-iosevkatermslab-nerd adobe-source-han-sans-otc-fonts kvantum qt6ct grim slurp swappy xdg-user-dirs pipewire pipewire-pulse pipewire-alsa wireplumber alsa-utils brightnessctl wlsunset wl-clipboard
git clone https://github.com/unwiredfromreality/dots-and-stuff.git
cd dots-and-stuff/
git clone https://aur.archlinux.org/yay-bin.git
cd yay-bin/
makepkg -si
cd ..
yay -S --noconfirm labwc-git nwg-drawer-bin waypaper-git gtklock pokemon-colorscripts-git resources
cp -r .config ~/
cp -r .local ~/
cp -r .icons ~/
cp -r .themes ~/
sudo ln -s /usr/bin/rofi /usr/bin/dmenu
sudo systemctl enable ly.service
sudo systemctl enable NetworkManager.service
sudo systemctl enable bluetooth.service
systemctl enable --user wireplumber.service
gsettings set org.gnome.desktop.interface cursor-theme Bibata-Modern-GM
gsettings set org.gnome.desktop.interface cursor-size 32
gsettings set org.gnome.desktop.interface font-name 'Iosevka Aile'
gsettings set org.gnome.desktop.interface monospace-font-name 'IosevkaTermSlab Nerd Font'
gsettings set org.gnome.desktop.interface gtk-theme Gruvbox-Material-Dark
gsettings set org.gnome.desktop.interface icon-theme Gruvbox-Plus-Dark
gsettings set org.gnome.desktop.interface color-scheme prefer-dark
xdg-user-dirs-update
xdg-mime default caja.desktop inode/directory
pacman -Qqd | sudo pacman --noconfirm -Rsu -
wget https://i.ibb.co/8B1tkBH/wallhaven-l87rxp.jpg -O ~/Pictures/wallpaper.jpg
echo "Rebooting system in 5 seconds..."
echo "After rebooting, you may now login to labwc session."
sleep 5
sudo reboot
```
