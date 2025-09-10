Used in the `init python` section of your `script.rpy`.

# Editor Options

## [[guiscale]]

```rpy
    init python:
        adventure.guiscale  = 2
```

# Tooltip Options

## [[tooltip_xpos]]

```rpy
        adventure.tooltip_xpos = 0.5
```

## [[tooltip_ypos]]

```rpy
        adventure.tooltip_ypos = 20
```

## [[tooltip_size]]

```rpy
        adventure.tooltip_size = 18
```

## [[tooltip_bg_opacity]]

```rpy
        adventure.tooltip_bg_opacity = 0.5
```

## [[action_tip]]

```rpy
        adventure.action_tip = True
```

# Interactable Verb Icon Options

## [[images_base]]

```rpy
        adventure.images_base = "images"
```

## [[iconset]]

```rpy
        adventure.iconset = "free-icons"
```

## [[iconzoom]]

```rpy
        adventure.iconzoom = 0.1
```

## [[icon_padding]]

```rpy
        adventure.icon_padding = 5
```

# Toolbar Options

## [[toolbar_position]]

```rpy
        adventure.toolbar_position = "bottom"
```

## [[toolbar_icons_base]]

```rpy
        adventure.toolbar_icons_base = "images"
```

## [[toolbar_iconset]]

```rpy
        adventure.toolbar_iconset = "free-icons"
```

## [[toolbar_iconzoom]]

```rpy
        adventure.toolbar_iconzoom = 0.1
```

## [[toolbar_anchor]]

```rpy
        adventure.toolbar_anchor = 0.5
```

## [[toolbar_margin_edge]]

```rpy
        adventure.toolbar_margin_edge = 40
```

## [[toolbar_margin_start]]

```rpy
        adventure.toolbar_margin_start = 20
```

## [[toolbar_margin_end]]

```rpy
        adventure.toolbar_margin_end = 20
```

## [[toolbar_bg_opacity]]

```rpy
        adventure.toolbar_bg_opacity = 0.5
```

## [[toolbar_icons]]

```rpy
        adventure.toolbar_icons = ["auto", "ex", "inventory"]
```

## [[toolbar_menu]]

```rpy
        adventure.toolbar_menu = "touch_only"
```

## [[toolbar_inventory_expand]]

```rpy
        adventure.toolbar_inventory_expand = True
```

## [[toolbar_draw_order_reversed]]

```rpy
        adventure.toolbar_draw_order_reversed = False
```

# Choice Menu Options

## [[choice_position]]

```rpy
        adventure.choice_position = "right"
```

## [[choice_frame]]

```rpy
        adventure.choice_frame = "adventure/images/choice-frame.png"
```

## [[choice_frame_hover]]

```rpy
        adventure.choice_frame_hover = "adventure/images/choice-frame-hover.png"
```

## [[choice_frame_selected]]

```rpy
        adventure.choice_frame_selected = None
```

## [[choice_textcolor]]

```rpy
        adventure.choice_textcolor = "#000000"
```

## [[choice_textcolor_hover]]

```rpy
        adventure.choice_textcolor_hover = "#ffff00"
```

## [[choice_textcolor_selected]]

```rpy
        adventure.choice_textcolor_selected = "#003333"
```

# Configuration Dictionaries

## [[margins]]

Margins for images used by the `AdventureNineSlice` displayable class 

```rpy
        adventure.margins
```

## [[toolbar_hints]]

Tooltip Hints for Toolbar Buttons

```rpy
        adventure.toolbar_hints
```

## [[tool_icons]]

Icon Filenames for Toolbar Buttons

```rpy
        adventure.tool_icons
```

## [[verb_icons]]

Icon Filenames for Interactable Verb Icons

```rpy
        adventure.verb_icons
```

## [[verb_aliases]]

Turn short or ambiguous verbs into their uniform canonical form

```rpy
        adventure.verb_aliases
```

## [[tag_aliases]]

Global or per-room partial or full aliases for tags on either side of the match

```rpy
        adventure.tag_aliases
```

## [[tool_verbs]]

List of verbs assigned to each Toolbar tool

```rpy
        adventure.tool_verbs
```

## [[choice_positions]]

Geometry for each predefined Choice Menu position

```rpy
        adventure.choice_positions
```
