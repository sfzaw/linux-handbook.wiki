[ LabWC Installation Script ]

wget base-devel git labwc pcmanfm-qt polkit polkit-gnome pipewire pipewire-pulse wireplumber networkmanager network-manager-applet fuzzel waybar foot fontconfig firefox mpv qt6ct swayidle wlopm gtklock wlr-randr wlsunset udisks gvfs ntfs-3g 7zip xarchiver grim slurp wl-clipboard cliphist xdg-user-dirs xdg-desktop-portal xdg-desktop-portal-wlr xdg-desktop-portal-gtk nwg-look  swaybg fastfetch blueman tesseract-data-eng  zathura zathura-cb zathura-djvu zathura-pdf-mupdf zathura-ps greetd greetd-gtkgreet 
 
yay -S labwc-menu-generator

wlopm+swayidle+gtklock+
mako/fnott
waybar/sfwbar
thunar/pcmanfm-qt
choco-fontviewer/font-manager
swayimg/pqiv/qview/photoqt

 
tesseract-data-ben


"memory": {

//	"format": " {}%", //
//	"format": " {usage}%", // Icon: microchip; cpu 󰍛
	"format-critical":  "<span color='#ff7f7f'><b> {usage}%</b></span>",
	"format-high":      "<span color='#7F7FFF'> {usage}%</span>",
	"format-normal":    "<span color='#7f3fbf'> {usage}%</span>",
	"interval": 2,
	"on-click": "foot -e 'htop'",
	"states": {
		"critical": 90,
		"high": 70,
		"normal": 0,
		},
},

/etc/default/locale  to set

LANG=en_US.UTF-8
LC_ADDRESS=en_US.UTF-8
LC_IDENTIFICATION=en_US.UTF-8
LC_MEASUREMENT=en_US.UTF-8
LC_MONETARY=en_US.UTF-8
LC_NAME=en_US.UTF-8
LC_NUMERIC=en_US.UTF-8
LC_PAPER=en_US.UTF-8
LC_TELEPHONE=en_US.UTF-8
LC_TIME=en_US.UTF-8


https://www.adamsdesk.com/posts/change-default-linux-file-manager/#:~:text=Change%20The%20Default%20File%20Manager,-In%20order%20to&text=local%2Fshare%2Fapplications%2F%E2%80%9D,by%20using%20the%20find%20command.

taskbar
icon: normal no glow, active>glow+top/bottom border
test: active> top/bottom border colored text




[colors]

# special
foreground      = #ffffff
foreground_bold = #ffffff
cursor          = #ffffff
background      = #0c0c19

# black
color0  = #000000
color8  = #0c0c19

# red
color1  = #ff7f7f
color9  = #ff7f7f

# green
color2  = #7f3fbf
color10 = #ffd8d8

# yellow
color3  = #cc3980
color11 = #ff7f7f

# blue
color4  = #7f7fff
color12 = #9898ff

# magenta
color5  = #7f3fbf
color13 = #7f3fbf

# cyan
color6  = #7f7fff
color14 = #7f7fff

# white
color7  = #e3e3ea
color15 = #ffffff


[waybar module]
https://github.com/CyrilSLi/linux-scripts/blob/main/waybar/wlsunset.sh
https://github.com/Speyll/dotfiles/blob/main/.config/waybar/scripts/sun-toggle

[fuzzel sripts]
https://github.com/thnikk/fuzzel-scripts
https://github.com/end-4/fuzzel-emoji/blob/main/fuzzel-emoji
https://codeberg.org/lukeflo/fuzzel-polkit-agent
https://codeberg.org/codingotaku/fuzzel-scripts
https://www.reddit.com/r/hyprland/comments/1hpm4lm/does_someone_have_a_fuzzel_alternative_for_this/
https://github.com/nebunebu/menu-scripts/blob/main/screen-capture



https://shinglyu.com/web/2024/09/17/my-wayland-adventure.html

[ Grim & Slurp Configuration] 

Super + s fuzzel menu
PrintSysScreen grim notify-send "Screenshot Saved" "~/Pictures/Screenshots"
	https://github.com/emersion/grim/issues/29
	# https://www.mankier.com/1/grim#-g


#!/bin/bash

SELECTION="$(printf "1 - Fullscreen\n2 - Fullscreen to Clipboard\n3 - Area\n4 - Area to Clipboard" | fuzzel --dmenu -l 4 -p "Capture: ")"

case $SELECTION in
	*"Fullscreen")
		grim;;
	*"Fullscreen to Clipboard")
		grim - | wl-copy;;
	*"Area")
		grim -g "$(slurp)";;
	*"Area to Clipboard")
		grim -g "$(slurp)" - | wl-copy;;
	
esac




#!/bin/bash

SELECTION="$(printf "1 - Fullscreen\n2 - Fullscreen|Clipboard\n3 - Area\n4 - Area|Clipboard" | fuzzel --dmenu -l 4 -p "Capture: ")"

case $SELECTION in
	*"Fullscreen")
		grim
		thunar ~/Pictures
		;;
	*"Fullscreen|Clipboard")
		grim - | wl-copy
		notify-send Fullscreen;;
	*"Area")
		grim -g "$(slurp)" && notify-send Captured Fullscreen;;
	*"Area|Clipboard")
		grim -g "$(slurp)" - | wl-copy && notify-send Captured Fullscreen;;
	
esac




#!/bin/bash

options="Screenshot\nScreenshot to Clipboard\nScreenshot All Windows"

choice=$(echo -e "$options" | fuzzel --dmenu --prompt="Select Screenshot Option: ")

case "$choice" in
    "Screenshot")
        grim -g "$(slurp)"
        nautilus ~/Pictures
        ;;
    "Screenshot to Clipboard")
        grim -g "$(slurp)" - | wl-copy
        ;;
    "Screenshot All Windows")
        grim
        nautilus ~/Pictures
        ;;
    *)
        echo "No valid option selected."
        ;;
esac



for delay you can use

	sleep n; grim
	grim -g "$(slurp; sleep 10)"


https://www.sony.co.in/electronics/support/televisions-projectors/kv-hg21m80/specifications
https://www.sony.co.uk/electronics/support/res/manuals/3271/32719211M.pdf

[Application Keybinds]
Terminal	: Super+Enter
rootmenu	: Super+Space
Launcher	: Super+r
WebBrowser	: Super+w
FlieManager	: Super+f
Editor		: Super+e
Gtklock		: Super+l

VolCtrl		: Super+p/v
VolCtrl=mute: Super+m
VolCtrl+	: Super+.
VolCtrl-	: Super+,

Close		: Alt+F4
			: Super+Shift+c
PowerMenu	: Super+Shift+q

[Screenshot]
<command>sh -c 'grim &amp;&amp; notify-send -i info "Screenshot done"'<command>
<command>sh -c 'grim; notify-send foo'</command>

SS			: Print
			: Super+s

SS-Menu		: Super+Shift+Print
			: Super+Shift+s

[WM:Workspace]
Super+1
Super+Shift+1
Super+2
Super+Shift+2
Super+3
Super+Shift+3
Super+4
Super+Shift+4

[WM:Window Positons]
ToggleDecorations 

Alt+tab



[ Useful plugins for Geany]
	Addons


[ Color Temperature	Light Source ]
Candlelight								1000-2000 K	
Tungsten Bulb (household variety)		2500-3500 K		
Sunrise/Sunset (clear sky)				3000-4000 K	
Fluorescent Lamps						4000-5000 K
Electronic Flash						5000-5500 K	
Daylight with Clear Sky (sun overhead)	5000-6500 K	
Moderately Overcast Sky					6500-8000 K		(6500 default)	
Shade or Heavily Overcast Sky			9000-10000K  

 

List of fuzzel based accessories
Calculator
Clipboard
emoji
fuzzel screenshot

wlsunset -l 23.8 -L 90.4
Dhaka l 23.8041°N  L 90.4152°E


[ Uniform look for Qt and GTK applications ] #https://github.com/lassekongo83/adw-gtk3
	# https://wiki.archlinux.org/title/Uniform_look_for_Qt_and_GTK_applications

With SSD, TitleBar in Browsers
Firefox, Right-click TitleBar -> Customize Toolbar -> CHECK "Title Bar" at the bottom left Corner
Brave, Settings> Appearance> CHECK Use system title bar and borders

Title Bar for non-decorations apps (swayimg/imv)
https://www.reddit.com/r/labwc/comments/18kjrpt/some_questions_about_labwc/


Enable CSD Buttons> gsettings set org.gnome.desktop.wm.preferences button-layout ":minimize,maximize,close"

Activate GTK theme design buttons
Firefox, Type in the address bar about:config, and press enter to see the options there. Then, type widget.gtk.non-native-titlebar-buttons.enabled and switch it to false.
https://www.reddit.com/r/gnome/comments/1e4i5ol/firefox_native_gtk_control_buttons_with_custom/
For Brave, Use Settings> Appearance> GTK Theme

Extreme: How to change window titlebar's buttons (minimise, maximise , close) appearance?
https://github.com/nana-4/materia-theme/issues/370



TODO for EOS LabWC
------------------
Labwc Themes
    eos arc-dark classic
    eos arc-dark blox
    eos arc-dark circle

    arc-dark dglava
    arc-dark classic
	arc-dark blox
    arc-dark circle

personal
        nord classic
        nord blox
        nord circle

https://online.reaconverter.com/convert/xbm-to-png

/home/sfan/.config/BraveSoftware/Brave-Browser/brave-flags.conf
[ OpenBangla Keyboard with fcitx5 ]
	# https://forums.opensuse.org/t/ibus-and-wayland-whats-the-correct-way-to-make-this-work/170846

ওপেনবাংলা_কিবোর্ড_ওয়েল্যান্ডঃ যারা Gnome বাদে অন্যান্য ওয়েল্যান্ড সেশান ব্যবহার করছেন তাদের জন্যে ওপেনবাংলা কিবোর্ড ব্যবহারের ক্ষেত্রে আইবাসের চেয়ে fcitx5 ভালো অপশান। fcitx5 এর সাথে কাজ করার জন্যে ওপেনবাংলা কিবোর্ড ডেভেলপ ব্রাঞ্চ থেকে বিল্ড করতে হয়, যেটার ইনস্ট্রাকশান গিটহাব পেজে নাই। সেজন্যে একটি সহজ ইনস্টল স্ক্রিপ্ট তৈরি করেছি! এই স্ক্রিপ্ট যা করবেঃ

	১। প্যাকেজ ম্যানেজার ডিটেক্ট করে প্রয়োজনীয় সব ডিপেন্ডেন্সি ইনস্টল করবে।
	২। অফিশিয়াল ওপেনবাংলা কিবোর্ড এর গিটহাব পেইজ থেকে গিট ক্লোন করে ডেভেলপ ব্রাঞ্চ থেকে ম্যানুয়ালি বিল্ড করবে। গিট ক্লোন করবে .cache/openbangla-keyboard - এই ডিরেক্টরিতে আর ইনস্টল লগ থাকবে .openbangla-keyboard - এই ডিরেক্টরিতে। ~

বি.দ্র. -
	১। এভাবে বিল্ড করলে ওপেনবাংলা কিবোর্ড+fcitx5 এক্স১১ সেশানেও কাজ করবে!
	২। এনভাইরনমেন্ট ভ্যারিয়েবল সেট করতে ভুলবেন না! এই লাইনগুলো /etc/environment এ এড করে দিনঃ

QT_IM_MODULE=fcitx
XMODIFIERS=@im=fcitx

ইনস্টল কমান্ডঃ bash -c "$(wget -q https://raw.githubusercontent.com/asifakonjee/openbangla-script/master/installer.sh -O -)"
রিপো লিংকঃ https://github.com/asifakonjee/openbangla-script.git

https://wiki.archlinux.org/title/Chromium#Native_Wayland_support
Brave Wayland> brave://flags/ > Preferred Ozone platform > Auto/Wayland
								Wayland text-input-v3 > Enabled

Current Chromium-based situation of wayland input through fcitx5
firefox works
ugc 	works with 	v3
brave	works with	v1

Chromium Wayland Input Flags
text input-v1			--enable-wayland-ime
text input-v3			--wayland-text-input-version=3

to remove unused dependencies
sudo pacman -Rns $(pacman -Qtdq)

[ Language & Fonts ]

# Drop any custom fonts (.ttf/.otf) here, without installing font system wide
	~/.local/share/fonts/

# Search proper name of a font
	fc-list | grep -i <query>

# Setting up fonts and glyphs 2 ways
		1. Preffered fonts + Font Awesome
		2. Preffered fonts + nerd fonts Symbols (ttf-nerd-fonts-symbols, ttf-nerd-fonts-symbols-common, ttf-nerd-fonts-symbols-mono)
Do not install any Nerd Fonts except for Symbols
Use Fontconfig to specify priorities and fallbacks

# Important System Fonts with All 3 categories (sans, setif & monospace) present
	gnu-free-fonts noto-fonts ttf-bitstream-vera ttf-dejavu ttf-droid ttf-liberation

# Additional Preferred Fonts
	ttf-ibm-plex adobe-source-serif-fonts adobe-source-sans-fonts adobe-source-code-pro-fonts ttf-cascadia-code ttf-fira-sans ttf-fira-code ttf-ubuntu-font-family ttf-fantasque-sans-mono ttf-jetbrains-mono 
	
# Fonts With Serif Category
	GNU Freefont, Noto, Bitstream Vera, DejaVu, Droid, Liberation, IBM Plex, Source

# Nerd font Glyphs
	ttf-nerd-fonts-symbols ttf-nerd-fonts-symbols-common ttf-nerd-fonts-symbols-mono

# Further Study
	# https://wiki.archlinux.org/title/Fonts
	# https://wiki.archlinux.org/title/Metric-compatible_fonts
	# https://www.youtube.com/watch?v=1RtLyPzbttA

# Available OTF packages (Since OTF>TTF)
	otf-cascadia-code otf-fantasque-sans-mono otf-fira-sans otf-fira-mono otf-font-awesome otf-intel-one-mono otf-hermit otf-libertinus otf-montserrat otf-overpas otf-intel-one-mono otf-overpass

	
Anonymous Pro		aur:ttf-anonymous-pro		Monospaced
Bitstream Charter	aur:otf-bitstream-charter	Bitstream Serif
Cabin											https://github.com/impallari/Cabin/tree/master/fonts
Courier Prime		aur:ttf-courier-prime		Better Courier. Font for screenwriters. Supplemented with Sans and Monospace.
Cantarell			cantarell-fonts				Default font, required by the GNOME and GTK 3 related packages
Inter				inter-font					A geometric neo-grotesque Sans font designed for user interfaces. The next default font for GNOME
Commit Mono			aur:ttf-commit-mono			Monospace font focused on creating a better reading experience. Works well with Inter. commitmono.com
Croscore			ttf-croscore				Metric-compatible fonts for Helvetica, Times, Courier and Georgia — named Arimo, Tinos, Cousine & Gelasio
Junicode			otf-junicode				Font for medievalists, academics & linguists. Similiar- Cardo & Bembo
Intel				aur:ttf-intel-one-mono		Expressive monospaced font, built with clarity, legibility, and the needs of developers in mind
Inconsolata			ttf-inconsolata				Sans-serif Monospaced. Designed for source code listing, inspired by Consolas and Letter Gothic
GNU FreeFont		gnu-free-fonts				FreeSans, FreeSerif and FreeMono — clones of Helvetica, Times, and Courier
Hermit				otf-hermit					A font for programmers, by a programmer
Hack				ttf-hack					Fork of DejaVu Sans Mono, improved for programming, default monospace font of KDE/openSUSE from 2023.
Meslo				aur:ttf-meslo				Fork of DejaVu Sans Mono, Menlo used in Apple Mac OSX 10.6 or later.
Monaco				aur:ttf-monaco				Proprietary font designed by Apple for OS X. Sans & Monospace
Mononoki			ttf-mononoki				A font for programming and code review
Montserrat			ttf-montserrat				Shares similarities with Gotham and Proxima Nova
Merriweather									Serif https://github.com/SorkinType/Merriweather
Overpass			otf-overpass				Sans-serif and Monospaced. Sponsored by RedHat.
Liberation			ttf-liberation 				Metric-compatible fonts for Helvetica, Times, and Courier, but are visually different
Libertinus			otf-libertinus				Alternatives to Times New Roman, with extended math support
Luxi fonts			aur:ttf-luxi				X.Org font family similar to Lucida includes Sans, Serif & Monospace categories
Roboto				ttf-roboto					The Android default. Other categories- Flex, Slab, Serif, Condensed & Mono (ttf-roboto-mono)  
Selawik				aur:ttf-selawik				A fallback to Segoe UI. github.com/microsoft/Selawik/
Tahoma				aur:ttf-tahoma				Open source wine replacement. Created for Windows applications compatibility


# greetd-gtkgreet
add command at /etc/greetd/config.toml
	labwc -S gtkgreet

# NTFS ntfs-3g
add gnome-polkit setting to labwc autostart
	/usr/lib/polkit-gnome/polkit-gnome-authentication-agent-1 &

use lsblk to find the drive adress
	sudo ntfsfix -d /dev/sdb1
chkufsd-bin
	sudo chkufsd -f /dev/sdb1

# Ungoogled Chromium
ungoogled-chromium-bin
chrome://ungoogled-first-run/

# Portals
	https://wiki.archlinux.org/title/XDG_Desktop_Portal
	
# Flatpak
		Bazar Flatseal Warehouse

# Wine
	GUI
		WineGUI
		q4Wine
		Bottles (Flatpak)

PROTON_USE_WINED3D=1
SystemRescue (SystemRescueCd)
https://www.system-rescue.org/

https://www.hirensbootcd.org/

My old arch openbox for Referernce (no need to read)
------------------------------------------------------------------------------------------------------------------------
# tty Ctrl+Alt+ F3
# archinstal

openbox lxappearance lxappearance-obconf obconf polkit-gnome bash-completion

lightdm lightdm-gtk-greeter lightdm-gtk-greeter-settings
# systemctl enable lightdm.service

## Install aur helper yay
pacman -S --needed git base-devel
git clone https://aur.archlinux.org/yay.git
cd yay
makepkg -si

## AUR Packages
obmenu-generator termite

gst-plugins-openh264
thunar thunar-volman thunar-archive-plugin tumbler
xdg-utils xdg-user-dirs xdg-desktop-portal xdg-desktop-portal-gtk
gvfs gvfs-mtp gvfs-gphoto2 gvfs-google ntfs-3g udisks2
unzip unrar p7zip xarchiver
## arj binutils(deb) bzip2 cpio(rpm) gzip lha lrzip lz4 lzip lzop tar unarj unrar unzip xz zip zstd


firefox feh polybar rofi dunst picom network-manager-applet geany geany-plugins htop neofetch network-manager-applet
vlc mpv pavucontrol
gstreamer gst-plugins-base gst-plugins-good gst-plugins-bad gst-plugins-ugly gst-plugins-base-libs gst-plugins-bad-libs 
libreoffice-still onlyoffice-bin zathura atril

wget curl meson ninja
imagemagick qalculate-gtk quodlibet qmplay2
xorg-xrandr inxi pciutils usbutils binutils mesa-utils
gparted gnome-disk-utility


blueman bluez bluez-utils 
# systemctl start bluetooth.service
# blueman-applet

qutebrowser pdfjs
qbittorrent deluge-gtk transmission
starship kvantum

font-manager ttf-ubuntu-font-family ttf-ubuntu-mono-nerd ttf-ubuntu-nerd noto-fonts ttf-nerd-fonts-symbols ttf-nerd-fonts-symbols-common ttf-nerd-fonts-symbols-mono adobe-source-sans-fonts adobe-source-serif-fonts adobe-source-code-pro-fonts ttf-dejavu ttf-liberation ttf-bitstream-vera ttf-roboto ttf-opensans ttf-jetbrains-mono-nerd ttf-font-awesome ttf-mononoki-nerd ttf-ibm-plex ttf-hack ttf-inconsolata ttf-fira-code ttf-fira-mono ttf-fira-sans ttf-firacode-nerd ttf-droid

intel-ucode libva-utils

aur intel-driver

# xf86-video-intel


# https://aur.archlinux.org/packages/rtl8821cu-morrownr-dkms-git



## Notes
	Development and debugging utilities for the bluetooth protocol stack
	Qalculate is a QT app Qalculate-gtk is the gtk app
	tumbler enables thuner image preview
	playerctl adds voliume applet
	luakit and qutebrowser almost same; vim-based. qutebrowser have adblock and pdf support 
	gvfs: Virtual filesystem implementation for GIO
	gvfs-google: Virtual filesystem implementation for GIO (Google Drive backend)
	gvfs-gphoto2: Virtual filesystem implementation for GIO (gphoto2 backend; PTP camera, MTP media player)
	gvfs-mtp: Virtual filesystem implementation for GIO (MTP backend; Android, media player)
	gvfs-smb: Virtual filesystem implementation for GIO (SMB/CIFS backend; Windows client)

sudo pacman -Ss gst plugin | rg installed
extra/gst-libav 1.24.1-2 [installed]
extra/gst-plugin-pipewire 1:1.0.4-4 [installed]
extra/gst-plugin-va 1.24.1-2 [installed]
extra/gst-plugins-bad 1.24.1-2 [installed]
extra/gst-plugins-bad-libs 1.24.1-2 [installed]
extra/gst-plugins-base 1.24.1-2 [installed]
extra/gst-plugins-base-libs 1.24.1-2 [installed]
extra/gst-plugins-good 1.24.1-2 [installed]
extra/gst-plugins-ugly 1.24.1-2 [installed]
extra/gstreamer-vaapi 1.24.1-2 [installed]

Hard Disk Sentinel Linux Edition (FREE)
Xnview

https://wiki.archlinux.org/title/Mkinitcpio#Possibly_missing_firmware_for_module_XXXX
xhci_pci aic94xx qla2xxx bfa qed wd719x qla1280


## lxappearance-gtk3 lxappearance-obconf-gtk3 obconf-qt 
## mate-polkit lxsession-gtk3
## thunar-media-tags-plugin tumbler
## pipewire pipewire-pulse playerctl
## volumeicon
## light-locker qtile qtile-extras


# Bangla
yay -S openbangla-keyboard

Ibus preference> Input Method> Add OpenBangla Keyboard
# Open /etc/locale.gen with your favorite text editor. And then uncomment bn_BD.UTF-8 UTF-8
# https://wiki.archlinux.org/title/IBus

IBus Integration
   Set at least the following environment variables at /etc/environment :
      GTK_IM_MODULE=ibus
      QT_IM_MODULE=ibus
      XMODIFIERS=@im=ibus

Nordic Zafiro


# Openbox layout

Quarter & Center Screen
M7		M9
	M5
M1		M3

Split Screen 50%
	M8
M4		M6
	M2
  
ATI Radeon 7 pin SVID/OUT connector pins and signals
https://pinoutguide.com/Video/svideo_7pin_pinout.shtml
https://www.techpowerup.com/articles/other/97

https://allpinouts.org/pinouts/connectors/computer_video/s-video-7-pin/

https://en.wikipedia.org/wiki/S-Video#/media/File:S-video-composite-adapter.svg

https://www.cablesonline.com/mi7vcamatosd.html





									 q234rty[envs] ║ check echo $QT_STYLE_OVERRIDE        │ @tho1efx:matrix.org
                         │14:31:48         cry0xen ║ kvantum                              │ @zdrgbjo:matrix.org
                         │15:17:04   q234rty[envs] ║ ▊In reply to cry0xen                 │ [Jonathan]         
                         │                         ║ ▊kvantum                             │ [object Object]    
                         │                         ║ do not set QT_STYLE_OVERRIDE, instead│ [pioneer] 🇺🇦       
                         │                         ║ use qt5ct/qt6ct for the kvantum style│ [uhoreg]           
                         │16:02:10             --> ║ jaan look joined the room.           │ __z__              
                         │16:20:45         cry0xen ║ okay i get the idea then what people │ _Ity               
                         │                         ║ do on lxqt...                        │ A. Mor             
                         │16:23:07   q234rty[envs] ║ ▊In reply to cry0xen                 │ abbe               
                         │                         ║ ▊okay i get the idea then what people│ abbyck             
                         │                         ║ ▊do on lxqt...                       │ abc                
                         │                         ║ you should just remove QT_STYLE_     │ abdou              
                         │                         ║ OVERRIDE if you have QT_QPA_         │ abhicherath        
                         │                         ║ PLATFORMTHEME=lxqt and chose kvantum │ Abo Tamem          
                         │                         ╨ in lxqt config  
                         
                         



x1337x 
1. Fable (2005: The Lost chapter, 2014: remastered Anniversary)
2. Fable 3
3. Prince of Persia Warrior Within
4. Prince of Persia The Two Thrones
5. Need for Speed The Run
6. SORR 5.2 (https://sorr.forumotion.net/t837-streets-of-rage-remake-v5-2-is-here)
7. Prototype
8. Torchlight



for runnig linux have incomplete vulkan support.kntsukuroi Sorry to bother you again on the topic, how do i play jc141 rips with wined3d instead of vulkan. anything related to the topic is going to be helpful

i know the flag that enables wined3d but i still want go by the book with you and document it
oh you don't have vulkan support? incomplete. Haswell GT2.

whats the difference between n-w and e-w
native to wine vulkan implementation
dxvk is not native to wine. it's an external modification of the wine prefix
so e-w = external wine

n-w script remove 
export WINE_D3D_CONFIG="renderer=vulkan" 


e-w script i think that it would run on opengl if you delete our vulkan tarball from files before the prefix is created


and can i take another route like creating a new .sh and copying the content from n-w.sh making change in that newly created .sh file?

it will preserve the hash and let me keep seeding



cry0xen
okay i was able to play sorr n-w by renaming and removing the flag  mentioned before. 

what can i do about e-w files. removing tar is good however it will change seeding status...

make a copy of actions.sh and make the function wine-setup_external_vulkan do nothing
for example make the function body just a single true
and copy the start script and change the line where it sources the actions file to use the name you give the copy

lets say i ran the already and it built a prefix before... in the first run. how do i clean that?

delete it 

i am bit noob on running wine. can you please explain it a bit... i understood i have to clean that however i dont know the process
like whats the path where prefix is stored? ~/Games/jc141 then?

only need to delete the e-w prefixes which are relative to the game in the files dir

oh yes... i found them... e-w has prefix within the game dir. but what about flagging them running wine3d

okay i forgot action.sh change will do the trick which you mentioned before... thnx
btw if i rename action.sh that means i have to make change in start.e-w.sh source?
yes.that means i have rename both files i guess. and recreate both of them additionally. yeah if you want to keep seeding


https://archive.org/details/native-linux-games-collection?tab=collection

Torchlight II + Bonus (v1.25.9.7) [Linux, GOG, v2.0.0.2]
https://archive.org/details/torchlight-ii-v-1.25.9.7-gog-linux-v-2.0.0.2-gui

Gamescope
https://wiki.archlinux.org/title/Gamescope
https://www.youtube.com/watch?v=wcs7JsMLHFY
gamescope -w 1024 -h 768 -b --force-grab-cursor --mangoapp -- wine Fable\ Anniversary.exe
gamescope -w 1024 -h 768 -b --force-grab-cursor --mangoapp -- wine Fable.exe 
washroom 1250+150
cash 8000
tank wash 2500+1000(parts)
misc 500


GGn
	Braid			gog_braid_2.0.0.3.sh	
	Chasm			chasm_1_093_78208.sh
	trine 2			gog_trine_2_complete_story_2.0.0.5.sh
	Cuphead			Cuphead.v1.3.4.Incl.DLC.Fixed.Controller.Linux.S-gasfa2.sh
	Celeste			
	SteamW Quest	steamworld_quest_hand_of_gilgamech_2_1_31741.sh
	
	
	
comandos
limbo
hollow knight
pop
diablo 2
nfs run
DMC 3 dantes awk
celeste
gears of war
half life 2
maxpaine
hitman blood money
RE/resident evil 4
warcraft3 reign of chaos
league of legends
dragon age origins
bastion
transistor?
braid
ori and the blind forest? metroidvania?
starcraft 2 wings of liberty
castlevania symphony of the night
calw.. mdk ... demonstar ... raptor... duck tales(nes)
cave story+
trine?
spelunky?
Assasins creed 1 & 2
civilization 4
dont starve
prototype
race driver grid

Colin McRae Rally 2005 (2004)
DiRT (2007)
DiRT 2 (2009)

darkest_dungeon_26186c_83747.sh

Dead_Cells_+5_DLC-Bonus_(v1.26.0)_[Linux,_GOG,_v75679].7z
machinarium-bonus-v-linux-gog-v-2.0.0.2


 bastion_1_50436_29_08_2018_23317.sh
'Braid - GOG Linux'
 celeste-linux-1.4.0.0.zip
 chasm_1_079b_48185.sh
'Cuphead_+_DLC-Bonus_(v1.34)_[Unofficial_Linux_port_by_SpartanChief-v2017.4.9f1].7z'
'For The King - Deluxe Edition (1.1.00.11378) + 4 DLC'
'game-Fallout_2_(fallout2-ce,_v1.3)_[Linux,_x64,_GOG-Assets].7z'
 Streets.of.Rage.Remake-jc141
'Trine 2 Complete Story (June 6, 2013)'


https://www.youtube.com/watch?v=gQH0ZrEYriE
01953559800

Ys - https://www.youtube.com/watch?v=ZaWa-aos0dc
	Ys I and II Chronicles+ (2013)
		Windows – https://gazellegames.net/torrents.php?id=7714
		Windows – https://gazellegames.net/torrents.php?id=58742
	Ys V: Lost Kefin, Kingdom of Sand (1995) (SNES/PS2)
	Ys: The Ark of Napishtim
	Ys: The Oath in Felghana (2005)
	Ys Origin (2006)
	Ys Seven (2017)
	
5600X			 	12500
B450M/B550M			12000
RAM 16GB			6000
RX580				12000

ga-h97-d3h
Asus B85-PRO GAMER



https://archive.org/details/pillars-of-eternity-definitive-edition-v-3.07.0.1318-linux-gog.
https://archive.org/download/dont-starve-together-v-600904-linux-linux-rule-z-goldberg-steam-emulator
https://archive.org/details/valheim-dedicated-server-v-0.217.46-linux-steam-rip-linux-rule-z-goldberg-steam-emulator
https://archive.org/details/treasure-of-nadia-v-1.0117-linux-linuxrulez
https://archive.org/details/blasphemous-digital-deluxe-kickstarter-dlc-v-4.0.67-yad-simple-installer-linux
