Welcome to the Meet-Your-Match-Casual-Menu wiki!

# VANILLA KILLFEED
To revert to the vanilla killfeed, navigate to '/Meet Your Match Casual Menu/scripts/', & delete 'mod_textures.txt', then open 'hudlayout.res' and replace 'HudDeathNotice' with this:

<details>
<summary>Expand</summary>

```
	HudDeathNotice
	{
		"fieldName"		"HudDeathNotice"
		"visible"		"1"
		"enabled"		"1"
		"xpos"			"r640"
		"ypos"			"18"
		"wide"			"628"
		"tall"			"468"

		"MaxDeathNotices"	"4"
		"IconScale"		"0.35"
		"LineHeight"	"16"
		"LineSpacing"	"4"
		"CornerRadius"	"3"
		"RightJustify"	"1"

		"TextFont"		"Default"

		"TeamBlue"		"HUDBlueTeamSolid"
		"TeamRed"		"HUDRedTeamSolid"
		"IconColor"		"HudWhite"
		"LocalPlayerColor"	"HUDBlack"

		"BaseBackgroundColor"	"46 43 42 220"
		"LocalBackgroundColor"	"245 229 196 200"
	}
```

</details>

Now reload the HUD within the Utilities Drawer

# VANILLA SCOREBOARD
Navigate to '/Meet Your Match Casual Menu/resource/ui/', & delete 'scoreboard.res'

# MATCHMAKING SETTINGS
To access the Matchmaking Settings when 'main_menu_no_party' is enabled, click the 'PLAY' text above the 'FIND A GAME' button

# UTILITIES DRAWER
- **Vote Map 1 - 2 - 3;** vote map from left to right
- **MINMODE;** toggles Minimal HUD
- **TEAM STATUS;** toggles Team Status Display
- **DEMOUI;** toggles Demo Playback
- **CLEAR DECALS;** clears blood, bullet holes & sprays
- **RELOAD SOUNDS;** fixes audio glitches
- **RELOAD HUD;** fixes HUD glitches
- ***(asterisk);** advanced fixes HUD glitches
- **FIX INVIS PLAYERS;** fixes invisible players
- **CONSOLE;** toggles the Developer Console

# CUSTOMISATION
> [!NOTE]
> Move a .res file into the 'enabled' folder, only include 1 .res file with the same function
- **main_menu_party;** MyM main menu with 'Friends' & 'Messages' buttons
- **main_menu_no_party;** MyM main menu without 'Friends' & 'Messages' buttons
- **main_menu_style_mym;** MyM backgrounds & logo
- **main_menu_style_vanilla;** vanilla backgrounds & logo
- **advanced_options_tf2c;** Team Fortress 2 Classic Advanced Options style
- **advanced_options_vanilla;** vanilla Advanced Options with some bugfixes
- **shop_image_new;** 'NEW' image next to the 'SHOP' button