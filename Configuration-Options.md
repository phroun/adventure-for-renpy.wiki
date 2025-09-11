Used in the `init python` section of your `script.rpy`.

# Game Options

## [[generate_icons]]

```rpy
    adventure.generate_icons = True
```

When set to `True` (the default value), the Adventure Editor GUI will prompt you to install the Window and Application icon specified by `adventure.game_icon` into your project, automatically converting it to a macOS .icns, a Windows .ico file, and an appropriately sized Window icon.

This prompt will only appear if you are in Development mode and Adventure detects that the specified icon isn't already installed.

If set to `False`, you will be responsible to create and install your own Window and Application icons.

## [[game_icon]]

```rpy
    adventure.game_icon = "images/my-game-icon.png"
```

The filename to use for your game’s Window and Application icon.  The recommended format is a 512x512 PNG with alpha transparency.  This option will only be applicable if the `adventure.generate_icons` option is set to `True`.

# Editor Options

## [[guiscale]]

```rpy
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

If `action_tip` is set to `True`, Adventure takes one pass through each room loop to see what `potential player_chooses_to()` commands will match, and uses these as the Tooltip while hovering over icons and polygons capable of generating these command matches.

If `action_tip` is set to `False`, there will be no Tooltips available on icons or polygons.

# Interactable Verb Icon Options

## [[images_base]]

```rpy
    adventure.images_base = "images"
```

You probably don't need to change this, unless you want to install your iconsets somewhere other than your images folder.

## [[iconset]]

```rpy
    adventure.iconset = "free-icons"
```

Change this to the folder name containing your custom iconset, which exists within your `images_base` folder.  In addition to `.png` files, this folder will also need to contain an .rpy file with iconset metrics, named the same as the iconset folder itself, but with an `.rpy` extension at the end.

If the specified iconset isn't found in your `images_base` folder, the default iconset(s) that ship with Adventure for Ren'Py will also be scanned.  (Currently this is only `free-icons`)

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

Valid toolbar positions are `"bottom"`, `"right"`, `"left"`, `"top"`, or `"none"`

## [[toolbar_icons_base]]

```rpy
    adventure.toolbar_icons_base = "images"
```

You probably don't need to change this, unless you want to install your toolbar iconsets somewhere other than your images folder.

## [[toolbar_iconset]]

```rpy
    adventure.toolbar_iconset = "free-icons"
```

Change this to the folder name containing your custom toolbar iconset, which exists within your `images_base` folder.  In addition to `.png` files, this folder will also need to contain an .rpy file with iconset metrics, named the same as the iconset folder itself, but with an `.rpy` extension at the end.

If the specified toolbar iconset isn't found in your `images_base` folder, the default toolbar iconset(s) that ship with Adventure for Ren'Py will also be scanned.  (Currently this is only `free-icons`)

## [[toolbar_iconzoom]]

```rpy
    adventure.toolbar_iconzoom = 0.1
```

## [[toolbar_anchor]]

```rpy
    adventure.toolbar_anchor = 0.5
```

How far along the specified edge you'd like to fit the toolbar.  If you've chosen top or bottom, 0 = left, 0.5 is middle, 1 = right, and anything in between works as well.  If you've chosen left or right, 0 = top, 0.5 is middle, 1 = bottom, or anything in between.

## [[toolbar_margin_edge]]

```rpy
    adventure.toolbar_margin_edge = 40
```

This is the distance between the edge of the screen and the toolbar.

## [[toolbar_margin_start]]

```rpy
    adventure.toolbar_margin_start = 20
```

This is some extra space reserved at the top (for vertical toolbars) or left (for horizontal toolbars) of the screen, which won't be used for calculating the toolbar position.

## [[toolbar_margin_end]]

```rpy
    adventure.toolbar_margin_end = 20
```

This is some extra space reserved at the bottom (for vertical toolbars) or right (for horizontal toolbars) of the screen, which won't be used for calculating the toolbar position.

## [[toolbar_bg_opacity]]

```rpy
    adventure.toolbar_bg_opacity = 0.5
```

Between 0 (invisible) and 1 (fuly opasque), this is the opacity of the overall toolbar background graphic (but not the buttons themselves.)

## [[toolbar_icons]]

```rpy
    adventure.toolbar_icons = ["auto", "ex", "inventory"]
```

This specifies which buttons to include in your game’s toolbar, and what their sequence should be.  Only recognized names will be included on the bar.

## [[toolbar_menu]]

```rpy
    adventure.toolbar_menu = "touch_only"
```

This controls in what environments the hamburger menu button apears (not yet implemented.)

## [[toolbar_inventory_expand]]

```rpy
    adventure.toolbar_inventory_expand = True
```

If `True`, your inventory will be expanded onto the bar as individual items.  If `False`, you will get a single bag item with which to summon the inventory screen. (Not yet implemented.)

## [[toolbar_draw_order_reversed]]

```rpy
    adventure.toolbar_draw_order_reversed = False
```

# Choice Menu Options

## [[choice_position]]

```rpy
    adventure.choice_position = "right"
```

Adventure comes configured with the following predefined choice menu positions: `"center"`, `"bottom"`, `"right"`, `"left"`, or `"top"`.  You may further customize or define additional layouts by modifying the `choice_positions` dictionary, or by setting the following related configuration values:  `choice_frame`, `choice_frame_hover`, `choice_frame_selected`, `choice_textcolor`, `choice_textcolor_hover`, and `choice_textcolor_selected`.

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

## [[slice_metrics]]

Metrics for images used by the `AdventureNineSlice` displayable class 

```rpy
    adventure.slice_metrics["images/myimage.png"] = {
        "left": 400,
        "top": 36,
        "right": 36,
        "bottom": 36,
        "source_render_width": 1000,
        "source_render_height": None,
    }
```

The `source_render_width` or `source_render_height` value is only used for scaling, and one or both may be omitted (or set to None).  They represent the intended on-screen width and height of the original source image (unsliced) if it were to be displayed on the screen normally.  If one is omitted, the other will be used and aspect ratio will be maintained.  If both are omitted, the file's original size in pixels will be taken as its intended native size.  This option lets you draw your art at a higher resolution, but then use it at the appropriate screen resolution.

The other four values are how far from the left, top, right, and bottom edge of the original file (unscaled) the virtual slices should be made.  When the AdventureNineSlice class renders a rectangle of a particular size, the area between the left and right slice will be stretched or shrunk as needed.  Likewise, the area between the top and bottom slice will be stretched or shrunk as needed.

## [[toolbar_hints]]

Tooltip Hints for Toolbar Buttons

```rpy
    adventure.toolbar_hints["auto"] = "Interact with Scene"
```

## [[tool_icons]]

Icon Filenames for Toolbar Buttons

```rpy
    adventure.tool_icons["auto"] = "mode-operate.png"  # Use the hand icon instead of the arrow for the "auto" tool.
```

## [[verb_icons]]

Icon Filenames for Interactable Verb Icons

```rpy
    adventure.verb_icons["ex"]["smell"] = ("verb-smell.png", "smell;sniff;inhale")
```

Defines a new possible verb icon within one of the four layers ("ex", "say", "op", or "go"), and one or more verbs associated with this icon.  The icon file must exist within the folder for your selected iconset.

## [[verb_aliases]]

```rpy
    adventure.verb_aliases["x"] = "examine"
```

This translation table is used to turn short forms of verbs into their proper canonical form before comparison, and in history logging.  The table comes pre-populated with the following values:

```
        op → operate
        ex → examine
```

## [[tag_aliases]]

Global or per-room partial or full aliases for tags on either side of the match

```rpy
    adventure.tag_aliases["lift"] = ["elevator"]
```

Thie defines an equivalency between `lift` and `elevator`, if either one occurs as a tag, it will match either one in the noun portion of a `player_chooses_to()` command string.

## [[tool_verbs]]

```rpy
    adventure.tool_verbs["ex"].append("study")
```

This adds a new verb to one of the existing tools, which may afterwards be used in `player_chooses_to()` command strings.

## [[choice_positions]]

Geometry for Choice Menu position templates:

```rpy
    adventure.choice_positions["left_quarter"] = {
        "xpos": 0,
        "ypos": 0,
        "xanchor": 0,
        "yanchor": 0,
        "yalign": 0,
        "width": 0.25,
        "height": 1
    }
```
