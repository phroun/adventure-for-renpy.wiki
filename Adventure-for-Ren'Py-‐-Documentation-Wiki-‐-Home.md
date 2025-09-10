Welcome to the adventure-for-renpy wiki!

***

# [[Labels]]

## General Labels:

[[Labels/adventure_input]] - Called to initiate an Interactive Adventure Room

[[Labels/adventure_icon_prompt]] - Called to display a side-by-side Icon Prompt

***

# [[Configuration Options]]

Used in the `init python` section of your `script.rpy`.

## Editor Options

[[Configuration Options/guiscale]] = 2

## Tooltip Options

[[Configuration Options/tooltip_xpos]] = 0.5

[[Configuration Options/tooltip_ypos]] = 20

[[Configuration Options/tooltip_size]] = 18

[[Configuration Options/tooltip_bg_opacity]] = 0.5

[[Configuration Options/action_tip]] = True

## Interactable Verb Icon Options

[[Configuration Options/images_base]] = "images"

[[Configuration Options/iconset]] = "free-icons"

[[Configuration Options/iconzoom]] = 0.1

[[Configuration Options/icon_padding]] = 5

## Toolbar Options

[[Configuration Options/toolbar_position]] = "bottom"

[[Configuration Options/toolbar_icons_base]] = "images"

[[Configuration Options/toolbar_iconset]] = "free-icons"

[[Configuration Options/toolbar_iconzoom]] = 0.1

[[Configuration Options/toolbar_anchor]] = 0.5

[[Configuration Options/toolbar_margin_edge]] = 40

[[Configuration Options/toolbar_margin_start]] = 20

[[Configuration Options/toolbar_margin_end]] = 20

[[Configuration Options/toolbar_bg_opacity]] = 0.5

[[Configuration Options/toolbar_icons]] = ["auto", "ex", "inventory"]

[[Configuration Options/toolbar_menu]] = "touch_only"

[[Configuration Options/toolbar_inventory_expand]] = True

[[Configuration Options/toolbar_draw_order_reversed]] = False

## Choice Menu Options

[[Configuration Options/choice_position]] = "right"

[[Configuration Options/choice_frame]] = "adventure/images/choice-frame.png"

[[Configuration Options/choice_frame_hover]] = "adventure/images/choice-frame-hover.png"

[[Configuration Options/choice_frame_selected]] = None

[[Configuration Options/choice_textcolor]] = "#000000"

[[Configuration Options/choice_textcolor_hover]] = "#ffff00"

[[Configuration Options/choice_textcolor_selected]] = "#003333"

## Configuration Dictionaries

[[Configuration Options/margins]] — Margins for images used by the `AdventureNineSlice` displayable class 

[[Configuration Options/toolbar_hints]] - Tooltip Hints for Toolbar Buttons

[[Configuration Options/tool_icons]] - Icon Filenames for Toolbar Buttons

[[Configuration Options/verb_icons]] - Icon Filenames for Interactable Verb Icons

[[Configuration Options/verb_aliases]] - Turn short or ambiguous verbs into their uniform canonical form

[[Configuration Options/tag_aliases]] - Global or per-room partial or full aliases for tags on either side of the match

[[Configuration Options/tool_verbs]] - List of verbs assigned to each Toolbar tool

[[Configuration Options/choice_positions]] - Geometry for each predefined Choice Menu position

***

# [[Functions]]

## Player Functions:

[[Functions/player_chooses_to]] - Called to check if an action has occurred

[[Functions/player_examines]] - Shortcut for multiple sets of `elif payer_chooses_to("examine _x_"): say _y_`

## General Functions:

[[Functions/adventure_set_tool]] - Called to change the active Toolbar tool

[[Functions/adventure_escape_renpy]] - Called to escape character for printable Ren'Py text

## Flag Related Functions:

[[Functions/adventure_declare_flag]] - Called to declare a new flag

[[Functions/adventure_declare_flags]] - Called to declare multiple new flags

[[Functions/adventure_known_flag]] - Called to check if a flag is known

[[Functions/adventure_set]] - Called to set a persistent flag

[[Functions/adventure_unset]] - Called to unset a persistent flag

[[Functions/adventure_validate_condition]] - Called to validate syntax of a flag condition expression string

[[Functions/adventure_check_condition]] - Called to evaluate a flag condition expression string

## Internal Flag Related Functions:

[[Functions/adventure_set_scene]] - Called to set temporary this-scene-only flags

[[Functions/adventure_flags]] - Called to turn a flag string into a set of known flags

[[Functions/adventure_set_set]] - Called to add known flags to a set

[[Functions/adventure_unset_set]] - Called to remove flags from a set

[[Functions/adventure_boil_flgs]] - Called to manually cascade flags (useful prior to `check_condition`)

## Utility Functions:

[[Functions/adventure_cached_exists]] - Checks for existence of a file in the distribution; caches the result

[[Functions/adventure_icon]] - Searches for an icon in the iconset, falling back to the default iconset

[[Functions/adventure_toolbar_icon]] - Searches for a toolbar icon in the toolbar iconset, falling back to the default toolbar iconset

[[Functions/adventure_capitalize_first_letter]] - Capitalize the first letter of a given string, leaving the rest unchanged

[[Functions/adventure_extract_tag]] - Extracts the presence or value of a {braced_tag} from a string

## Internal Functions:

[[Functions/adventure_init]] - Used to initialize the system the first time `adventure_input` is invoked

[[Functions/adventure_tooltip]] - Used to get the current tooltip text, or None

***

# [[Screens]]

## Customizable Screens (By Overriding)

[[Screens/adventure_underlay]] - Shown above the scene, but underneath the Editor & Toolbar layer

[[Screens/adventure_overlay]] - Override this to replace the Toolbar layer with something custom

[[Screens/adventure_tooltip]] - Override this to customize the display of the Tooltip

[[Screens/adventure_toolbar]] - If you replace the overlay, you can use `adventure_toolbar` to add the toolbar back into it

## Internal Screens:

[[Screens/adventure_interaction]] - Used internally by the adventure_input label

[[Screens/adventure_editor]] - This is overridden by the editor GUI when present

[[Screens/adventure_icon_prompt]] - Used internally by the `adventure_icon_prompt` label

[[Screens/adventure_alert_box]] - A stylized modal alert with an OK button

***

# [[Classes]]

## Displayable Classes

[[Classes/AdventureStore]] - Constructor for the `adventure` store which holds all Configuration Options and state variables.

[[Classes/AdventureNineSliceFrame]] - Used for choice prompts, toolbar backdrop, and more.  A simple Nine Slice displayable for rectangular backgounds which retrieves its margin data from `adventure.margins`, and allows for child content.

## Internal Classes

[[Classes/AdventureGetMousePosition]] - Used internally by the `adventure_interaction` screen for tracking mouse interactions.

[[Classes/AdventureBaseConditionProcessor]]

[[Classes/AdventureConditionValidator]]

[[Classes/AdventureConditionEvaluator]]
