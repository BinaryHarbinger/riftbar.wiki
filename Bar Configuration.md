# config.toml

Riftbar is configured using toml format. You can find config file in `/home/YOUR_USER_NAME/.config/riftbar/` folder.

Riftbar allows you to specify configuration file directory. Here is an example:
```bash
riftbar -c ~/Dotfiles/resources/styles/riftbar/windoesConfig.toml 
```

You have to configure module positions before any sections (In the root). Like this:

```toml
modules_left = ["box/left"]
modules_center = ["hyprland/workspaces"]
modules_right = ["box/right", "custom/mako"]
```

## Bar

Bar configuration is pretty simple.

| option           | typeof  | default      | description |
| ---------------- | ------- | -------------| ----------- |
|position | String | "top" | Determines where to place bar avaiable values are: `"top", "bottom"`|
|layer | String | "top" | Determines which layer to place bar avaiable values are: `"top", "bottom", "overlay", "background"`|


Example:
```toml
[bar]
position = "top"    # Location of bar: top, bottom
layer = "top"       # Layer of bar: background, bottom, top, overlay
```
## Network
Configuration for Network display
| option           | typeof  | default      | description |
| ---------------- | ------- | -------------| ----------- |
|format|  String|"{id}"    |Set custom format for all workspaces              |
|active_icons | Array of String | None | Array of strings. Module determines which to display displayed based on signal strength|
|ethernet_icon| String | "" | Icon to display when ethernet is active|
|disconnected_icon| String | "󰌙" | Icon to display when there is no connection|
|interval| int | 5| This modules uses polling.|
|tooltip| bool | true| Whatever to display tooltip on hover or not|
|on_click          |String   | ""             |Command to run when module clicked.|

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
## Workspaces (Only supports Hyprland at the moment)

Workspaces for Hyprland.
| option           | typeof  | default      | description |
| ---------------- | ------- | -------------| ----------- |
|format|  String|"{id}"    |Set custom format for all workspaces              |
|icons | String, String| None |Sets a icon for active and other workspaces. |
|min_workspace_count   |  int    |4     |Determines minimum number of workspace buttons to displayed            |
|workspace_formatting|  int, string|None    |Uses custom formatting for given workspaces            |
|on_click          |String   | ""             |Command to run when module clicked.|


Example:
```toml
[workspaces]
format = "{id} {icon}"
# icons = { "active" = "A", "normal" = "N"}
min_workspace_count = 4
workspace_formating = { 1 = "一", 2 = "二", 3 = "三", 4 = "四", 5 = "五", 6 = "六", 7 = "七", 8 = "八", 9 = "九", 10 = "十"}
```

## Active Window

Displays active windows title and class.
| option           | typeof  | default      | description |
| ---------------- | ------- | -------------| ----------- |
|format|  String|"{title}"    |Set format to be displayed on module. Possible values are {title} and {class}.|
|length_lim | int |0          |Set maximum length to be displayed on label. Set 0 to disable|
|tooltip | bool | false | Whatever to display tooltip or not|
|on_click          |String   | ""             |Command to run when module clicked.|

Example: 
```toml
[active_window]
length_lim = 0                  # Maximum size of text to be displayed
tooltip = false                 # Shows tooltip when hovered
on_click = ""                   # Command to run when clicked
no_window_format = "No Window"  # Text to display when there is no active window
```

