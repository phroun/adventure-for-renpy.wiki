# General Labels:

## [[adventure_input]]

Called to initiate an Interactive Adventure Room

```rpy

label my_room:

    scene bg my_room

    label .loop:
    call adventure_input("Name of Room")

    # Your actual room logic would go here, in place of this exit command:
    if player_chooses_to("exit"):
        jump game_end

    jump .loop

```

## [[adventure_icon_prompt]]

Called to display a side-by-side Icon Prompt
