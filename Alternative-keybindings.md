# DWM-ish

Source: [#196](https://github.com/paperwm/PaperWM/issues/196#issuecomment-548444812)

File: [dwm-ish-bindings.txt](https://github.com/paperwm/PaperWM/files/3794708/dwm-ish-bindings.txt)

| Keybindings | Description |
| ----------- | ----------- |
| <kbd>Super</kbd><kbd>Ctrl</kbd><kbd>,</kbd> or <kbd>Super</kbd><kbd>Shift</kbd><kbd>,</kbd> or <kbd>Super</kbd><kbd>Ctrl</kbd><kbd>Left</kbd> or <kbd>Shift</kbd><kbd>Super</kbd><kbd>h</kbd> or <kbd>Shift</kbd><kbd>Super</kbd><kbd>Left</kbd> | Move the active window to the left |
| <kbd>Super</kbd><kbd>Ctrl</kbd><kbd>Up</kbd> or <kbd>Shift</kbd><kbd>Super</kbd><kbd>k</kbd> or <kbd>Shift</kbd><kbd>Super</kbd><kbd>Up</kbd> | Move the active window up |
| <kbd>Super</kbd><kbd>End</kbd> or <kbd>Super</kbd><kbd>4</kbd> | Switch to the last window |
| <kbd>Super</kbd><kbd>Ctrl</kbd><kbd>Down</kbd> or <kbd>Shift</kbd><kbd>Super</kbd><kbd>j</kbd> or <kbd>Shift</kbd><kbd>Super</kbd><kbd>Down</kbd> | Move the active window down |
| <kbd>Super</kbd><kbd>Ctrl</kbd><kbd>.</kbd> or <kbd>Super</kbd><kbd>Shift</kbd><kbd>.</kbd> or <kbd>Super</kbd><kbd>Ctrl</kbd><kbd>Right</kbd> or <kbd>Shift</kbd><kbd>Super</kbd><kbd>l</kbd> or <kbd>Shift</kbd><kbd>Super</kbd><kbd>Right</kbd> | Move the active window to the right |
| <kbd>Super</kbd><kbd>Home</kbd> or <kbd>Super</kbd><kbd>0</kbd> | Switch to the first window |
| <kbd>Super</kbd><kbd>Left</kbd> or <kbd>Super</kbd><kbd>h</kbd> | Switch to the left window |
| <kbd>Super</kbd><kbd>.</kbd> or <kbd>Super</kbd><kbd>j</kbd> | Switch to the next window |
| <kbd>Super</kbd><kbd>Right</kbd> or <kbd>Super</kbd><kbd>l</kbd> | Switch to the right window |
| <kbd>Super</kbd><kbd>,</kbd> or <kbd>Super</kbd><kbd>k</kbd> | Switch to the previous window |

Try out these bindings:


```bash
PREV_BINDINGS=paperwm-bindings-$(date +%F_%T).txt
dconf dump /org/gnome/shell/extensions/paperwm/keybindings/ > $PREV_BINDINGS

wget https://github.com/paperwm/PaperWM/files/3794708/dwm-ish-bindings.txt
dconf reset -f /org/gnome/shell/extensions/paperwm/keybindings/
cat dwm-ish-bindings.txt | dconf load /org/gnome/shell/extensions/paperwm/keybindings/
```

Revert to previous bindings:

```bash
dconf reset -f /org/gnome/shell/extensions/paperwm/keybindings/
cat $PREV_BINDINGS | dconf load /org/gnome/shell/extensions/paperwm/keybindings/
```

# Other

- [Vim-ish](https://github.com/trst/PaperWM-Vim-ish-Keybindings)

# Add your own favorite bindings

- Modify the keybindings to your liking
- Download [renderKeybindings.js](https://raw.githubusercontent.com/wiki/paperwm/PaperWM/files/renderKeybindings.js "renderKeybindings.js")
- Upload the result of `dconf dump /org/gnome/shell/extensions/paperwm/keybindings/` somewhere (eg. a [gist](https://gist.github.com/mine))
- Run `gjs renderKeybindings.js` to render a markdown table of the modified binding
- Edit this page
