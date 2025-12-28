You have to configure module positions before any sections (In the root). Like this:

```toml
modules_left = ["box/left"]
modules_center = ["hyprland/workspaces"]
modules_right = ["box/right", "custom/mako"]
```

## Bar

Bar configuration is pretty simple.

```toml
[bar]
height = 30         # Initial height of bar in pixels
position = "top"    # Location of bar: top, bottom
layer = "top"       # Layer of bar: background, bottom, top, overlay
spacing = 10        # This probably doesn't work
```
