Welcome to the adventure-for-renpy wiki!

***

# [[Labels]]

## General Labels:

[[Labels/adventure_input]] - Called to initiate an Interactive Adventure Room

[[Labels/adventure_icon_prompt]] - Called to display a side-by-side Icon Prompt

***

# [[Functions]]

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

[[Functions/adventure_boil_flgs]] - Called to manually cascade flags (useful prior to check_condition)

## Utility Functions:

[[Functions/adventure_cached_exists]] - Checks for existence of a file in the distribution; caches the result

[[Functions/adventure_icon]] - Searches for an icon in the iconset, falling back to the default iconset

[[Functions/adventure_toolbar_icon]] - Searches for a toolbar icon in the toolbar iconset, falling back to the default toolbar iconset

[[Functions/adventure_capitalize_first_letter]] - Capitalize the first letter of a given string, leaving the rest unchanged

[[Functions/adventure_extract_tag]] - Extracts the presence or value of a {braced_tag} from a string

## Internal Functions:

[[Functions/adventure_init]] - Used to initialize the system the first tim adventure_input is invoked

[[Functions/adventure_tooltip]] - Used to get the current tooltip text, or None

***

# [[Screens]]

## Customizable Screens (By Overriding)

[[Screens/adventure_underlay]] - Shown above the scene, but underneath the Editor & Toolbar layer

[[Screens/adventure_overlay]] - Override this to replace the Toolbar layer with something custom

[[Screens/adventure_tooltip]] - Override this to customize the display of the Tooltip

[[Screens/adventure_toolbar]] - If you replace the overlay, you can use adventure_toolbar to add the toolbar back into it

## Internal Screens:

[[Screens/adventure_interaction]] - Used internally by the adventure_input label

[[Screens/adventure_editor]] - This is overridden by the editor GUI when present

[[Screens/adventure_icon_prompt]] - Used internally by the adventure_icon_prompt label

[[Screens/adventure_alert_box]] - A stylized modal alert with an OK button