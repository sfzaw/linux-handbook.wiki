# Grim & Slurp Configuration

Super + s fuzzel menu\
PrintSysScreen grim notify-send "Screenshot Saved" "~/Pictures/Screenshots"\
https://github.com/emersion/grim/issues/29\
https://www.mankier.com/1/grim#-g
```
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
```


```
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
```



```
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
```


for delay you can use

```
sleep n; grim
grim -g "$(slurp; sleep 10)"
```