## [XDG Base Directories for Themes](https://wiki.archlinux.org/title/XDG_Base_Directory)

| XDG_CONFIG_HOME |XDG_CACHE_HOME     |XDG_DATA_HOME        | XDG_Fonts              |
|-----            |-----              |-----                |-----                   |
|`$HOME/.config`  |`$HOME/.cache`     |`$HOME/.local/share` |`~/.local/share/fonts/` |

## Directories for Linux Theme Elements 
| Theme Elements        | User Based                              | Systemwide                |
|-----                  |-----                                    |-----                      |
|GTK Themes             |`~/.local/share/themes`                  |`/usr/share/themes`        |
|KDE Color Scheme       |`~/.local/share/color-schemes`           |                           |
|LXQt Themes            |`~/.local/share/lxqt/themes`             |`/usr/share/lxqt/themes`   |
|Kvantum (1)            |                                         |                           |
|Openbox                |`~/.themes/`                             |                           |
|Icons                  |`~/.local/share/icons`                   |`~/.icons`                 |
|Mouse Cursor           |`~/.local/share/icons`                   |`~/.icons`                 |
|Fonts                  |`~/.local/share/fonts`                   |                           |
|qterminal Color Scheme  |`~/.config/qterminal.org/color-schemes/` |                           |

* Kvantum Manager> Install/Update Theme


## [Uniform look for Qt and GTK applications](https://wiki.archlinux.org/title/Uniform_look_for_Qt_and_GTK_applications)

* Enable CSD Buttons> gsettings set org.gnome.desktop.wm.preferences button-layout ":minimize,maximize,close"

* [Title Bar for non-decorations apps e.g. swayimg/imv](https://www.reddit.com/r/labwc/comments/18kjrpt/some_questions_about_labwc/)

* Activating SSD (TitleBar) in Browsers
1. Firefox: Right-click _menu/tab-bar_>_Customize Toolbar_>Check _Title Bar_ located at the bottom left Corner
2. Brave: _hamburger-menu_>_Settings_>_Appearance_>_Use system title bar and borders_

* Activating GTK theme design buttons
1. Firefox: Type in the address bar `about:config`, and press enter to see the options there. Then, type `widget.gtk.non-native-titlebar-buttons.enabled` and switch it to `false`.[??](https://www.reddit.com/r/gnome/comments/1e4i5ol/firefox_native_gtk_control_buttons_with_custom/)
2. Brave: Use Settings> Appearance> GTK Theme

*  How to [change window titlebar's buttons](https://github.com/nana-4/materia-theme/issues/370) (minimise, maximise , close) appearance within gtk3 theme? On GNOME Shell, window titlebar's buttons are themed by GTK CSSs. For example, you can change the size and colors of the window control buttons by pasting the following code into `gtk-3.0/gtk.css` and `gtk-3.0/gtk-dark.css`:

```
button.titlebutton {
  min-height: 24px;
  min-width: 24px;
  padding: 0;
}

button.titlebutton.close {
  background-color: @error_color;
  color: white;
}

button.titlebutton.maximize {
  background-color: @warning_color;
  color: white;
}

button.titlebutton.minimize {
  background-color: green;
  color: white;
}

button.titlebutton.minimize:hover {
  background-color: lime;
  color: white;
}
```
Alternatively, you can paste the code into ~/.config/gtk-3.0/gtk.css to override the style of all the themes.

* https://github.com/lassekongo83/adw-gtk3