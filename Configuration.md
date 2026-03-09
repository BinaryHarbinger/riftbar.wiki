# config.toml

Riftbar is configured using toml format. You can find config file in `/home/YOUR_USER_NAME/.config/riftbar/` folder.

Riftbar allows you to specify configuration file directory. Here is an example:
```bash
riftbar -c ~/Dotfiles/resources/styles/riftbar/windoesConfig.toml 
```

## General
Configuration for general options.

| option           | typeof  | default      | description |
| ---------------- | ------- | -------------| ----------- |
|enable_ipc|bool|`false`|Enables ipc commands for riftbar.|
|use_gpu|bool|`false`|Uses GPU acceleration for renderinig.|

Example:
```toml
[general]
enable_ipc = true
use_gpu = false
```
## Bar

Bar configuration is pretty simple.

| option           | typeof  | default      | description |
| ---------------- | ------- | -------------| ----------- |
|modules_{left, center, right} | String |`"top"`|Determines what to place in bar sections.|
|position | String |`"top"`|Determines where to place bar available values are: `"top", "bottom", "left", "right"`|
|layer | String |`"top"`|Determines which layer to place bar available values are: `"top", "bottom", "overlay", "background"`|
|namespace | String |`"top"`|Name to use for layer shell protocol|
|open_on_launch| bool|`true`|Opens window on launch|
|margin_{direction}|int|`0`| Sets marigin for directon|

Available css classes are: `.riftbar`

Example:
```toml
[bars.foo] # You can create multiple bars in same configuration file. 
modules_left = ["box/left"]
modules_center = ["hyprland/workspaces"]
modules_right = ["box/right", "custom/mako"]
position = "top"
layer = "top"
namespace = "best_bar_that_is_ever_lived"
```

## Network
Configuration for Network Module
| option           | typeof  | default      | description |
| ---------------- | ------- | -------------| ----------- |
|format|  String|`"{icon} {essid}"`|Set custom format for all workspaces. Available placeholders are: 'icons, essid, signalstrength, ifname, ifaddr'.|
|active_icons | Array of Strings |`["󰤯","󰤟","󰤢","󰤥","󰤨"]`|Array of strings. Module determines which to display displayed based on signal strength.|
|ethernet_icon| String |`""`| Ethernet icon.|
|disconnected_icon| String |`"󰌙"`| Diconnected icon.|
|interval| int |`5`| This modules uses polling. Considered type is seconds.|
|tooltip| bool |`true`| Whatever to display tooltip on hover or not.|
|on_click|String|`""`|Command to run when module clicked with LMB.|
|on_click_right |String|`""`|Command to run when module clicked with RMB.|
|on_click_middle|String|`""`|Command to run when module clicked with MMB.|
|interface|String|`""`|Choose a specific network interface.|

Available css classes are: `.module, network`
Available css childs are: `label`

Example:
```toml
[network]
on_click = "bash ~/Dotfiles/scripts/quickcenter.sh &  ewwii close calendar"
format = "{icon}"
ethernet_icon = "" # New syntax (0.1.4)
disconnected_icon = "󰌙" # New syntax (0.1.4)
# format_disconnected = "󰌙" Old syntax (0.1.3)
# format_ethernet = " " Old syntax (0.1.3)
interval = 5
tooltip = true
```
## Audio
Configuration for Audio Module
| option           | typeof  | default      | description |
| ---------------- | ------- | -------------| ----------- |
|format|String|`"{icon} {volume}%"`|Set custom format for audio module. Available placeholders are: 'id, icon'.|
|icons |Array of Strings|`[", "", ""]`| Array of strings. Module determines which to display displayed based on volume.|
|muted_icon|String|`""`|Muted icon.|
|interval|int|`250`|This modules uses polling. Considered type is milliseconds.|
|tooltip|bool|`true`|Whatever to display tooltip on hover or not.|
|on_click|String|Toggles mute|Command to run when module clicked with LMB.|
|on_click_right |String|`""`|Command to run when module clicked with RMB.|
|on_click_middle|String|`""`|Command to run when module clicked with MMB.|
|scroll_up|String|Increases volume by scroll_step|Command to run when module scrolled up.|
|scroll_down|String|Reduces volume by scroll_step|Command to run when module scrolled down.|
|scroll_step|int|`5`|How many steps to apply when scrolling. (Won't work with commands.)|

Available css classes are: `.module, .audio`
Available css childs are: `label`

Example:
```toml
[audio]
format = "{icon}"
icons = ["", "", ""]
muted_icon = ""
interval = 200  # milliseconds
tooltip = true
on_click_right = "nohup foot --override=colors.alpha=1 --app-id=binarydotsTUI -e wiremix >/dev/null 2>&1 &"
on_scroll_up = ""  # Default: increase volume by scroll_step
on_scroll_down = ""  # Default: decrease volume by scroll_step
scroll_step = 5  # Volume change step (percentage)
```

## Battery
Configuration for Battery Module
| option           | typeof  | default      | description |
| ---------------- | ------- | -------------| ----------- |
|format|String|`"{icon} {capacity}%"`|Set custom format for audio module. Available placeholders are: 'id, icon'.|
|icons |Array of Strings|`["󰂎", "󰁺", "󰁻", "󰁼", "󰁽", "󰁾", "󰁿", "󰂁", "󰂂", "󰁹"]`| Array of strings. Module determines which to display displayed based on current capacity.|
|charging_icon|String|`"󰂄"`|Charing icon.|
|not_charging_icon|String|`"󱟤"`|Not charing icon.|
|interval|int|`30`|This modules uses polling. Considered type is seconds.|
|tooltip|bool|`true`|Whatever to display tooltip on hover or not.|
|on_click|String|`""`|Command to run when module clicked with LMB.|
|on_click_right |String|`""`|Command to run when module clicked with RMB.|
|on_click_middle|String|`""`|Command to run when module clicked with MMB.|

Available css classes are: `.module, .battery`
Available css childs are: `label`

Example:
```toml
[battery]
format = "{icon}"
icons = ["󰂎", "󰁺", "󰁻", "󰁼", "󰁽", "󰁾", "󰁿", "󰂁", "󰂂", "󰁹"]
charging_icon = "󰂄"
not_charging_icon = "󱟤"
on_click = "bash ~/Dotfiles/scripts/quickcenter.sh &  ewwii close calendar"
interval = 30
tooltip = true
```
## Workspaces (Only supports Hyprland at the moment)

Workspaces for Hyprland.
| option           | typeof  | default      | description |
| ---------------- | ------- | -------------| ----------- |
|format|String|`"{id}"`|Set custom format for all workspaces. Available placeholders are: 'id, icon'.|
|icons |String, String|`None`|Sets a icon for active and other workspaces.|
|min_workspace_count|int|`5`|Determines minimum number of workspace buttons to displayed.|
|workspace_formatting|int, string|`None`|Uses custom formatting for given workspaces.|


Example:
```toml
[workspaces]
format = "{id} {icon}"
# icons = { "active" = "A", "normal" = "N"}
min_workspace_count = 4
workspace_formating = { 1 = "一", 2 = "二", 3 = "三", 4 = "四", 5 = "五", 6 = "六", 7 = "七", 8 = "八", 9 = "九", 10 = "十"}
```
Available css classes are: `.workspaces`
Available css childs are: `button`
## Active Window

Displays active windows propeties.
| option           | typeof  | default      | description |
| ---------------- | ------- | -------------| ----------- |
|format|String|`"{title}"`|Set format to be displayed on module. Possible values are {title} and {class}.|
|length_lim |int |`0`|Set maximum length to be displayed on label. Set 0 to disable|
|tooltip|bool |`false`| Whatever to display tooltip or not|
|on_click|String|`""`|Command to run when module clicked with LMB.|
|on_click_right |String|`""`|Command to run when module clicked with RMB.|
|on_click_middle|String|`""`|Command to run when module clicked with MMB.|


Available css classes are: `.module, .active-window`
Available css childs are: `label`

Example: 
```toml
[active_window]
length_lim = 0                  # Maximum size of text to be displayed
tooltip = false                 # Shows tooltip when hovered
on_click = ""                   # Command to run when clicked
no_window_format = "No Window"  # Text to display when there is no active window
```
## Tray 
Configuration for Tray Module
| option           | typeof  | default      | description |
| ---------------- | ------- | -------------| ----------- |
|spacing|int|`5`|Sets spacing between tray items.|
|icon_size|int|`32`|Sets size of tray icons.|

Available css classes are: `.tray, .tray-menu`

Exapmle:
```toml
[tray]
icon_size = 20
spacing = 2
```
## Custom Module
Configuration for Custom Module(s)
| option           | typeof  | default      | description |
| ---------------- | ------- | -------------| ----------- |
|format|String|`"{}"`|Set custom format for custom module. Available placeholders are: '{}'.|
|on_click|String|`""`|Command to run when module clicked with LMB.|
|on_click_right |String|`""`|Command to run when module clicked with RMB.|
|on_click_middle|String|`""`|Command to run when module clicked with MMB.|
|scroll_up|String|`""`|Command to run when module scrolled up.|
|scroll_down|String|`""`|Command to run when module scrolled down.|
|exec|String|`""`|Output of this command replaces format place holder `{}`.|
|interval|int|`1`|This modules uses polling. Considered type is seconds.|
|listen|bool|`false`|Executed scripts output will be listened instead of polling.|

Available css classes are: `.custom-module, custom-{module_name}`
Available css childs are: `label`

Example:
```toml
modules_right = ["custom/arch", "custom/mako"]

[custom_modules.arch]
on_click = "~/Dotfiles/bin/launchrofi --menu"
format = " "

[custom_modules.mako]
on_click = "bash ~/Dotfiles/config/mako/scripts/walker.sh"
on_click_right = "bash ~/Dotfiles/config/mako/scripts/riftbar.sh -d"
exec = "~/Dotfiles/config/mako/scripts/riftbar.sh"
interval = 1
format = "{}"
```

## Slider
| option           | typeof  | default      | description |
| ---------------- | ------- | -------------| ----------- |
|scroll_cmd|String|`""`|Command to run when sliders value changed. `{}` will be replaced by value of slider|
|scroll_step|int|`5`|How many steps to apply when scrolling. (Won't work with commands.)|
|exec|String|`""`|Output of this command replaces format place holder `{}`.|
|interval|int|`1`|This modules uses polling. Considered type is seconds.|
|listen|bool|`false`|Executed scripts output will be listened instead of polling.|

Available css classes are: `.slider-module, slider-{module_name}`
Look here for css structure: [GTK4-Docs](https://docs.gtk.org/gtk4/class.Scale.html) 

Example:
```toml
[sliders.osd]
listen = true
exec = "bash ~/Dotfiles/scripts/vol_osd.sh"
scroll_cmd = "pamixer --set-volume {}"
```


## Box
Configuration for Box Module(s)
| option           | typeof  | default      | description |
| ---------------- | ------- | -------------| ----------- |
|modules|Array of Strings| `[""]`|Add names of modules you want in box|
|orientation|String|`"horizontal"`|Orientation of GTK box|
|spacing|int|`10`|Spacing between child widgets of GTK box|
|on_click|String|`""`|Command to run when module clicked with LMB.|
|on_click_right |String|`""`|Command to run when module clicked with RMB.|
|on_click_middle|String|`""`|Command to run when module clicked with MMB.|
|scroll_up|String|`""`|Command to run when module scrolled up.|
|scroll_down|String|`""`|Command to run when module scrolled down.|

Name will change according to definition.

Available css classes are: `.box-name, .box-widget`

> [!WARNING]
> Usage of this module differs from others please see examples bellow!

Examples:
```toml
# CSS class for this modules will be .box-left, .box-right and .box-quicksettings
[boxes.left]
modules = ["custom/search", "custom/settings", "custom/arch", "custom/seperator", "active_window"]
spacing = 2

[boxes.right]
modules = ["revealer/tray","box/quicksettings", "clock"]

[boxes.quicksettings]
modules = ["network", "audio", "battery"]
on_click = "bash ~/Dotfiles/scripts/quickcenter.sh &  ewwii close calendar"
spacing = 5
orientation = "horizontal"
```

## Revealer
Configuration for Box Module(s)
| option           | typeof  | default      | description |
| ---------------- | ------- | -------------| ----------- |
|modules|Array of Strings| `[""]`|Add names of modules you want in revealer|
|orientation|String|`"horizontal"`|Orientation of GTK revealer|
|spacing|int|`10`|Spacing between child widgets of GTK box|
|trigger|String|`""`|Text to show on revealer|
|transition|String|`""`|Type of transition. Available transitions are: `slide_left, slide_right, slide_up, slide_down, crossfade`|
|transition_duration|int|20|Duration of transition from milliseconds|
|reveal_on_hover|bool|`false`|Reveals childrens on hover instead of clicking.|

Name will change according to definition.

Available css classes are: `.revealer-name, .revealer-widget`

> [!WARNING]
> Usage of this module differs from others please see examples bellow!

Examples:
```toml
[revealers.tray]
modules = ["tray"]
spacing = 10
trigger = " "  # Text/icon for the trigger button
transition = "slide_left"  # slide_left, slide_right, slide_up, slide_down, crossfade
transition_duration = 600  # milliseconds
reveal_on_hover = false  # Reveal on hover instead of click
```
