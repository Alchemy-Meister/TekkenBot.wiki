The first time TekkenBotPrime (TBP) is executed, it generates the settings.ini configuration file under *.\data* directory (see Figure 1). This file is used on every startup/reset to load TBP's default configuration and can be modified to player's appeal.

<div align="center">
  <p><img src=https://user-images.githubusercontent.com/5882817/66256555-3fe7b480-e78f-11e9-9fcb-23d82dbfb153.png></p>
  <p>Figure 1: Example of settings.ini file.</p>
</div>

The following section describes the purpose of each variable and the possible values they can be assigned.

### [DEFAULT]
Do **NOT** touch this line.

### alarm_enable
Description: Activates/deactivates the overlay independent punish alarm.

Possible values: True | False
### alarm_sound_folder
Description: Specifies from which folder should the punish alarm load the sound resources.

Possible values: any folder name available in *.\data\audios\sound\*, e.g.: quiz

### alarm_voice_folder
Description: Specifies from which folder should the punish alarm load the voice resources.

Possible values: any folder name available in *.\data\audios\voice\*, e.g.: tracy

### overlay_automatic_hide
Description: TODO

Possible values: True | False

### overlay_enable
Description: TODO

Possible values: True | False

### overlay_layout
Description: TODO

Possible values: SINGLE | DOUBLE

### overlay_1_mode
Description: TODO

Possible values: FRAMEDATA | COMMAND_INPUT

### overlay_1_position
Description: TODO

Possible values: TOP | BOTTOM | DRAGGABLE

### overlay_1_theme
Description: TODO

Possible values: TODO

### overlay_2_mode
Description: TODO

Possible values: FRAMEDATA | COMMAND_INPUT

### overlay_2_position
Description: TODO

Possible values: TOP | BOTTOM | DRAGGABLE

### overlay_2_theme
Description: TODO

Possible values: TODO

### framedata_overlay_columns
Description: Sets the order and visibility of the columns of Frame data overlay.

Possible values: Any combination in order or number of elements from the following list:
```
[
    INPUT_COMMAND,
    MOVE_ID,
    MOVE_NAME,
    ATTACK_TYPE,
    STARTUP_FRAMES,
    ON_BLOCK_FRAMES,
    ON_HIT_FRAMES,
    ACTIVE_FRAMES,
    TRACKING,
    TOTAL_FRAMES,
    RECOVERY_FRAMES,
    OPPONENT_FRAMES,
    NOTES
    ]
```

Additional notes: Format is important, the list assignation can be written on a single line or multi-line (as in the previous list). If multi-line version is used, the last bracket must be aligned to members of the list, else a parsing error will occur.

### display_log_level
Description: Makes TBP's graphical console to display or filter debugging messages.

Possible values: DEBUG | INFO

Additional Notes: Setting display_log_level to DEBUG may have an impact on TBP's performance.