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

# Story Setting Related Functions:

## [[adventure_story_base_date]]

This sets the origin point for your story's date calculation.  It accepts a string with plain english dates, including optional day of week and year.

If the day of week is specified, and it differs from the day of week in reality for the given date, this will force the game into a world where the specified date actually did fall on the given day of the week.  This is not a bug.  For instance:  In reality, "January 1, 1995" fell on a Sunday, but if you specify "Thursday, January 1, 1995" the day cycle in your story's universe will be coerced to align with what has been specified, and all other dates will also fall four days later in the week cycle than they would in reality.

The date given will also become "Day 1" in the story clock.

## [[adventure_story_base_locale]]

This sets the origin place for your story's date and time calculations.  Accepts a string with the locale name or search term.  We have predefined locales for most major cities and worldwide tourist destinations, so you can specify something like "Houston" or "Berlin" or "Kolkota" or "Hong Kong" and Adventure should follow with no problem.

If you need to define a custom locale, for any reason, you may do the following to add it to the system with its own short identifier, full name, latitude, longitude, and the appropriate IANA timezone specifier:

```rpy
    adventure_time_locales["Maycombe"] = ("Maycombe, Alabama", 31.5279, -87.3247, "America/Chicago")
```

The supported IANA timezones are listed in `tzdata.py`.  If you need to add another, you can assign an entry to adventure_tzdata in a similar fashion.  The America/Chicago timezone is already present, but if we were going to add it manually, it would be done like this:

```rpy
    adventure_tzdata["America/Chicago"] = {
        "utc_offset_std": -6,
        "utc_offset_dst": -5,
        "dst_start": "Second Sunday in March",
        "dst_end": "First Sunday in November",
        "dst_rule": "Central Daylight Time (CDT)"
    }
```

## [[adventure_locale]]

This sets the current locale for the present scene in the story, and follows all the same particulars as `adventure_story_base_locale`.
If left unspecified, the locale will be assumed to be the base locale.

## [[adventure_get_setting]]

Returns the base locale, the current locale, the current date, sunrise and sunset times for each.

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
