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

## hyprland/Workspaces (Just `workspaces` for now)
| option           | typeof  | default      | description |
| ---------------- | ------- | -------------| ----------- |
|format|  String|"{}"    |Set custom format for all workspaces              |
|min_workspace_count   |  int    |4     |Determines minimum number of workspace buttons to displayed            |
|workspace_formatting|  int, string|None    |Uses custom formatting for given workspaces            |


Example:
```toml
[workspaces]
min_workspace_count = 4
workspace_formating = { 1 = "一", 2 = "二", 3 = "三", 4 = "四", 5 = "五", 6 = "六", 7 = "七", 8 = "八", 9 = "九", 10 = "十"}
```

## Active Window

Displays active windows title or class

```toml
[active_window]
length_lim = 0                  # Maximum size of text to be displayed
tooltip = false                 # Shows tooltip when hovered
on_click = ""                   # Command to run when clicked
use_class = false               # Use window class instead of title
no_window_format = "No Window"  # Text to display when there is no active window
```

