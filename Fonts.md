* XDG Base Directories for Fonts, without installing font system wide `~/.local/share/fonts/`

* To find the name of any font\
```fc-list | grep -i <query>```

* Setting up fonts and glyphs 2 ways
  1. Preffered fonts + Font Awesome
  2. Preffered fonts + Nerd Fonts Symbols\
`ttf-nerd-fonts-symbols ttf-nerd-fonts-symbols-common ttf-nerd-fonts-symbols-mono`\
_Do not install any Nerd Fonts except for Symbols\
Use Fontconfig to specify priorities and fallbacks_

* Important System Fonts with All 3 categories _Sans, Serif & Monospace_ present
```gnu-free-fonts noto-fonts ttf-bitstream-vera ttf-dejavu ttf-droid ttf-liberation```

* Additional Preferred Fonts\
```ttf-ibm-plex adobe-source-serif-fonts adobe-source-sans-fonts adobe-source-code-pro-fonts ttf-cascadia-code ttf-fira-sans ttf-fira-code ttf-ubuntu-font-family ttf-fantasque-sans-mono ttf-jetbrains-mono```

* Fonts With Serif Category\
```GNU Freefont, Noto, Bitstream Vera, DejaVu, Droid, Liberation, IBM Plex, Source```

* Nerd font Glyphs\
```ttf-nerd-fonts-symbols ttf-nerd-fonts-symbols-common ttf-nerd-fonts-symbols-mono```


* Available OTF packages (Since OTF>TTF)
```
otf-cascadia-code otf-fantasque-sans-mono otf-fira-sans otf-fira-mono otf-font-awesome otf-intel-one-mono otf-hermit otf-libertinus otf-montserrat otf-overpas otf-intel-one-mono otf-overpass
```

|Fonts|pkgname|Details|
|-----|-----|-----|
|Anonymous Pro      |aur:ttf-anonymous-pro      |Monospaced|
|Bitstream Charter  |aur:otf-bitstream-charter  |Bitstream Serif|
|Cabin              ||https://github.com/impallari/Cabin/tree/master/fonts|
|Courier Prime      |aur:ttf-courier-prime      |Better Courier. Font for screenwriters. Supplemented with Sans and Monospace.|
|Cantarell          |cantarell-fonts            |Default font, required by the GNOME and GTK 3 related packages|
|Inter              |inter-font                 |A geometric neo-grotesque Sans font designed for user interfaces. The next default font for GNOME|
|Commit Mono        |aur:ttf-commit-mono        |Monospace font focused on creating a better reading experience. Works well with Inter. commitmono.com|
|Croscore           |ttf-croscore               |Metric-compatible fonts for Helvetica, Times, Courier and Georgia — named Arimo, Tinos, Cousine & Gelasio|
|Junicode           |otf-junicode               |Font for medievalists, academics & linguists. Similiar- Cardo & Bembo|
|Intel              |aur:ttf-intel-one-mono     |Expressive monospaced font, built with clarity, legibility, and the needs of developers in mind|
|Inconsolata        |ttf-inconsolata            |Sans-serif Monospaced. Designed for source code listing, inspired by Consolas and Letter Gothic|
|GNU FreeFont       |gnu-free-fonts             |FreeSans, FreeSerif and FreeMono — clones of Helvetica, Times, and Courier|
|Hermit             |otf-hermit                 |A font for programmers, by a programmer|
|Hack               |ttf-hack                   |Fork of DejaVu Sans Mono, improved for programming, default monospace font of KDE/openSUSE from 2023.|
|Meslo              |aur:ttf-meslo              |Fork of DejaVu Sans Mono, Menlo used in Apple Mac OSX 10.6 or later.|
|Monaco             |aur:ttf-monaco             |Proprietary font designed by Apple for OS X. Sans & Monospace|
|Mononoki           |ttf-mononoki               |A font for programming and code review|
|Montserrat         |ttf-montserrat             |Shares similarities with Gotham and Proxima Nova|
|Merriweather(Serif)||https://github.com/SorkinType/Merriweather|
|Overpass           |otf-overpass               |Sans-serif and Monospaced. Sponsored by RedHat.|
|Liberation         |ttf-liberation             |Metric-compatible fonts for Helvetica, Times, and Courier, but are visually different|
|Libertinus         |otf-libertinus             |Alternatives to Times New Roman, with extended math support|
|Luxi fonts         |aur:ttf-luxi               |X.Org font family similar to Lucida includes Sans, Serif & Monospace categories|
|Roboto             |ttf-roboto                 |The Android default. Other categories- Flex, Slab, Serif, Condensed & Mono (ttf-roboto-mono)|  
|Selawik            |aur:ttf-selawik            |A fallback to Segoe UI. github.com/microsoft/Selawik/|
|Tahoma             |aur:ttf-tahoma             |Open source wine replacement. Created for Windows applications compatibility|

* Further Study
  1. https://wiki.archlinux.org/title/Fonts
  2. https://wiki.archlinux.org/title/Metric-compatible_fonts
  3. https://www.youtube.com/watch?v=1RtLyPzbttA
  4. https://github.com/ahmubashshir/dotfiles/tree/master/base/dot-config/fontconfig