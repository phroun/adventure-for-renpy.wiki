# Player Functions:

## [[player_chooses_to]]

Called to check if an action has occurred

## [[player_examines]]

Shortcut for multiple sets of `elif payer_chooses_to("examine _x_"): say _y_`

# General Functions:

## [[adventure_init]]

Used to initialize the Adventure system.  It is called automatically the first time `adventure_input` is invoked, but you may call it sooner if needed.

## [[adventure_set_tool]]

Called to change the active Toolbar tool

## [[adventure_escape_renpy]]

Called to escape character for printable Ren'Py text

# Flag Related Functions:

## [[adventure_declare_flag]]

Called to declare a new flag

## [[adventure_declare_flags]]

Called to declare multiple new flags

## [[adventure_known_flag]]

Called to check if a flag is known

## [[adventure_set]]

Called to set a persistent flag

## [[adventure_unset]]

Called to unset a persistent flag

## [[adventure_validate_condition]]

Called to validate syntax of a flag condition expression string

## [[adventure_check_condition]]

Called to evaluate a flag condition expression string

# Utility Functions:

## [[adventure_cached_exists]]

Checks for existence of a file in the distribution; caches the result

## [[adventure_icon]]

Searches for an icon in the iconset, falling back to the default iconset

## [[adventure_toolbar_icon]]

Searches for a toolbar icon in the toolbar iconset, falling back to the default toolbar iconset

## [[adventure_capitalize_first_letter]]

Capitalize the first letter of a given string, leaving the rest unchanged

# Internal Flag Related Functions:

## [[adventure_set_scene]]

Called to set temporary this-scene-only flags

## [[adventure_flags]]

Called to turn a flag string into a set of known flags

## [[adventure_set_set]]

Called to add known flags to a set

## [[adventure_unset_set]]

Called to remove flags from a set

## [[adventure_boil_flgs]]

Called to manually cascade flags (useful prior to `check_condition`)

## [[adventure_extract_tag]]

Extracts the presence or value of a {braced_tag} from a string

# Other Internal Functions:

## [[adventure_tooltip]]

Used to get the current tooltip text, or None
