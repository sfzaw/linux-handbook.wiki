Remove unused dependencies
```
sudo pacman -Rns $(pacman -Qtdq)
```

greetd-gtkgreet : add command at /etc/greetd/config.toml
```
labwc -S gtkgreet
```

Add gnome-polkit setting to labwc autostart
```
/usr/lib/polkit-gnome/polkit-gnome-authentication-agent-1 &
```

NTFS Drivers Default  (install chkufsd-bin)
```
sudo chkufsd -f /dev/sdb1
```

NTFS Drivers ntfs-3g
```
sudo ntfsfix -d /dev/sdb1
```