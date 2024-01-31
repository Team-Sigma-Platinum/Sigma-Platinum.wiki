# Placedatas

# Using Brilliant Diamond Script Editor
![image](https://github.com/Team-Sigma-Platinum/Sigma-Platinum/assets/88774135/519bc719-8dc7-4b5a-978f-f7f32ddddc2c)
***

- Open the **_BrilliantDiamondScriptEditor._**
- Hit **_Open_** (Folder Icon) in the top left, then select the Sigma Platinum **_romfs_** folder.
- Make any edits to scripts, which can be seen on the right.
     - You can click the **_[i]_** button at the top or simply hover over a script for information on the various script commands.
- When done, uncheck **_Safe_** and then click **_Save Script into Memory._**
- Click **_Export Changes_** to save everything.
     - Make sure BDSP isn’t open in Ryujinx, or else it won’t save.

# Script Commands
***

## Common Scripts
<details>
<summary>These are scripts found in the "Common Scripts" file, which are referenced at various points throughout the game.</summary>

To call these, use just type **_CALL** followed by the name of the script.

```unity
_CALL ev_another_out_sp ------- Removes any and all following Pokemon, and forces the player off the Bicycle.
_CALL ev_block_doc ------- Locks the player's inputs, and prevents autosaving.
```
</details>

## Everyday Scripts

<details>
<summary>_GET_MY_SEX -- Gets the value of the player's gender.</summary>

This example will call a script (known as **ev_the_boy** or **ev_the_girl**) depending on the player's gender:

**0** - _Male_<br>
**1** - _Female_<br>

```unity
_GET_MY_SEX SCWK_ANSWER
_IFVAL_CALL SCWK_ANSWER EQ 0 ev_the_boy
_IFVAL_CALL SCWK_ANSWER EQ 1 ev_the_girl
```
</details>

<details>
<summary>_IFVAL_JUMP -- Jumps to a script depending on the value of something.</summary>

For example, this checks the player's party if they have a Regirock, and then jumps to a script if it doesn't.

```unity
_TEMOTI_POKE_CHK SCWK_ANSWER 377
_IFVAL_JUMP SCWK_ANSWER EQ 0 ev_d20r0106_legend_unseal_ng
```
</details>

<details>
<summary>_PLAYER_POS_GET -- Jumps to a script depending on the player's position on the current map.</summary>

For example, this checks where the player is, then executes a command for the Rival to move to, depending on that value.

```unity
_PLAYER_POS_GET SCWK_TEMP0 SCWK_TEMP1
_IFVAL_JUMP SCWK_TEMP1 EQ 723 pos_c02_rival_z1
_IFVAL_JUMP SCWK_TEMP1 EQ 724 pos_c02_rival_z2
_IFVAL_JUMP SCWK_TEMP1 EQ 725 pos_c02_rival_z3
_IFVAL_JUMP SCWK_TEMP1 EQ 726 pos_c02_rival_z4
_IFVAL_JUMP SCWK_TEMP1 EQ 727 pos_c02_rival_z5
```
</details>



## Flag-related Scripts
<details>
<summary>_FLAG_SET -- Sets a flag as complete.</summary>

```unity
_FLAG_SET FE_C02R0401_START
```

</details>

<details>
<summary>_SYS_FLAG_SHOES_SET -- Permanently gives the player their Running Shoes.</summary>

```unity
_SYS_FLAG_SHOES_GET
```

</details>

<details>
<summary>_POKETCH_ADD  -- Permanently gives the player a Poketch app.</summary>

The number presented will determine the app the player is given.

**0** - _Digital Watch_<br>
**1** - _Calculator_<br>
**2** - _Memo Pad_<br>
**3** - _Pedometer_<br>
**4** - _Pokemon List_<br>
**5** - __<br>
**6** - __<br>
**7** - __<br>
**8** - __<br>
**9** - __<br>
**10** - __<br>
**11** - __<br>
**12** - __<br>
**13** - __<br>
**14** - __<br>
**15** - __<br>
**16** - __<br>
**17** - __<br>
**18** - __<br>
**19** - _Hidden Moves_<br>

```unity
_POKETCH_ADD 1
```

_POKETCH_ADD 
</details>

## Animations
<details>
<summary>AC_ANIME_DURATION -- Changes the length of an animation.</summary>

**No.** - _Length of the following animation in seconds_<br>

```unity
AC_ANIME_DURATION 0.11
AC_INDEX_ANIME 3 1
ACMD_END
```
</details>

<details>
<summary>AC_FACE_INDEX -- Changes the facial animation of a character.</summary>

**0** - _Default_<br>
**1** - _Happy_<br>
**2** - _Angry_<br>
**3** - _Sad_<br>
**4** - _Relieved_<br>
**5** - _Shocked_<br>

```unity
AC_FACE_INDEX 1
AC_WAIT 20
AC_FACE_INDEX 0
ACMD_END
```
</details>

<details>
<summary>AC_INDEX_ANIME -- Forces an object to animate.</summary>

**No. 1** - _Animation ID of choice_<br>
**No. 2** - _Unknown, always set at 1_<br>

```unity
AC_ANIME_DURATION 0.11
AC_INDEX_ANIME 3 1
ACMD_END
```
</details>

<details>
<summary>AC_WAIT -- Lingers on an animation for a certain amount of frames.</summary>

**No.** - _Frames_<br>

```unity
AC_FACE_INDEX 1
AC_WAIT 20
AC_FACE_INDEX 0
ACMD_END
```
</details>

<details>
<summary>ACMD_END -- Ends a series of animations.</summary>

```unity
AC_ANIME_DURATION 0.11
AC_INDEX_ANIME 3 1
ACMD_END
```
</details>

<details>
<summary>_SET_FORCE_BLINK -- Forces an object to close its eyes.</summary>

**0** - _Eyes Open_<br>
**1** - _Eyes Closed_<br>

```unity
_SET_FORCE_BLINK HERO 1
```
</details>

<details>
<summary>_BLACK_IN -- Makes the screen fade from black to normal.</summary>

```unity
_BLACK_OUT SCR_WIPE_DIV 3
```
</details>

<details>
<summary>_BLACK_OUT -- Makes the screen fade to black.</summary>

```unity
_BLACK_OUT SCR_WIPE_DIV 3
```
</details>

<details>
<summary>_FADE_WAIT -- Holds on a fade transition.</summary>

```unity
_BLACK_OUT SCR_WIPE_DIV 3
_FADE_WAIT
```
</details>

## Battles
<details>
<summary>_SP_WILD_BTL_SET -- Initiates a Wild Battle.</summary>

**No. 1** - _Dex Number_<br>
**No. 2** - _Level_<br>
**No. 3** - _Catch Flag (1 = Uncatchable)_<br>
**No. 4** - _FormID_<br>
**No. 5** - _Hidden Ability (1 = HA)_<br>

```unity
_SP_WILD_BTL_SET 492 56 0 1 0
```
</details>

<details>
<summary>_TRAINER_BTL_SET -- Initiates a Trainer Battle.</summary>

The **NameLabel** of a Trainer can be found in _masterdatas,_ in _TrainerTable.json_

```unity
_TRAINER_BTL_SET GINGALEADER1_01 0
```
</details>

## Dialogue
<details>
<summary>_EASY_OBJ_MSG -- Displays a specific line of text.</summary>

```unity
_EASY_OBJ_MSG dp_scenario1%24-msg_t01r0202_game_01
```
</details>

<details>
<summary>_TALK_OBJ_START -- Starts an event where the object turns to face the player.</summary>

```unity
_TALK_OBJ_START
```
</details>

## Movement

<details>
<summary>AC_DIR_U -- Turns an object upwards over an amount of frames.</summary>

**No.** - _Frames_<br>

```unity
AC_DIR_U 43
```
</details>

<details>
<summary>AC_DIR_D -- Turns an object downwards over an amount of frames.</summary>

**No.** - _Frames_<br>

```unity
AC_DIR_D 43
```
</details>

<details>
<summary>AC_DIR_L -- Turns an object leftwards over an amount of frames.</summary>

**No.** - _Frames_<br>

```unity
AC_DIR_L 43
```
</details>

<details>
<summary>AC_DIR_R -- Turns an object rightwards over an amount of frames.</summary>

**No.** - _Frames_<br>

```unity
AC_DIR_R 43
```
</details>

<details>
<summary>AC_UP -- Moves an object a certain amount of tiles upwards over an amount of frames.</summary>

**No. 1** - _Tiles to move_<br>
**No. 2** - _Frames_<br>

```unity
AC_UP 2 8
```
</details>

<details>
<summary>AC_DOWN -- Moves an object a certain amount of tiles downwards over an amount of frames.</summary>

**No. 1** - _Tiles to move_<br>
**No. 2** - _Frames_<br>

```unity
AC_DOWN 2 8
```
</details>

<details>
<summary>AC_LEFT -- Moves an object a certain amount of tiles leftwards over an amount of frames.</summary>

**No. 1** - _Tiles to move_<br>
**No. 2** - _Frames_<br>

```unity
AC_LEFT 2 8
```
</details>

<details>
<summary>AC_RIGHT -- Moves an object a certain amount of tiles rightwards over an amount of frames.</summary>

**No. 1** - _Tiles to move_<br>
**No. 2** - _Frames_<br>

```unity
AC_RIGHT 2 8
```
</details>

<details>
<summary>ACMD_END -- Ends a movement script.</summary>

```unity
AC_RIGHT 2 8
ACMD_END
```
</details>

## Pokemon & Items

<details>
<summary>_ADD_ITEM -- Gives the player an amount of a specific item(s).</summary>

**No. 1** - _Item ID_<br>
**No. 2** - _Amount_<br>

```unity
_ADD_ITEM 233 5
```
</details>

<details>
<summary>_PC_KAIFUKU -- Heals every Pokemon in the player's party.</summary>

```unity
_PC_KAIFUKU
```

</details>
<details>
<summary>_POKEMON_NAME_EXTRA -- Gives the player a Pokemon.</summary>

**No. 1** - _???_<br>
**No. 2** - _Dex. No_<br>
**No. 3** - _Level??_<br>
**No. 4** - _Item??_<br>

```unity
_PLAYER_NAME 0
_POKEMON_NAME_EXTRA 1 133 0 0
```
</details>

<details>
<summary>_ADD_MOVE_POKE -- Sets a Roaming Pokemon out into the wild.</summary>

The following values themselves are hardcoded, and must be edited with exefs modding.<br>

**0** - _Mesprit_<br>
**1** - _Cresselia_<br>

```unity
_ADD_MOVE_POKE 1
```
</details>

<details>
<summary>_ADD_TAMAGO -- Gives the player an Egg.</summary>

**No. 1** - _Dex Number_<br>
**No. 2** - _Egg TID_<br>

A variety of known Egg TIDs exist, which change the original met location ID of the Egg when hatched.

**60005** - _Riley_<br>
**60007** - _Travelling Man_<br>
**60010** - _Day Care Couple_<br>

```unity
_ADD_TAMAGO 440 60007
```
</details>

<details>
<summary>_ITEM_CHK -- Checks the player's inventory for specific item(s).</summary>

**No. 1** - _Item ID_<br>
**No. 2** - _Amount_<br>

```unity
_ITM_CHK 233 5
```
</details>

<details>
<summary>_TEMOTI_POKE_CHK -- Checks the player's party for specific Pokemon.</summary>

**No. 1** - _Dex No._<br>

```unity
_TEMOTI_POKE_CHK SCWK_ANSWER 442
```
</details>

## Sound
<details>
<summary>_BGM_PLAY -- Plays a song indefinitely until _BGM_NOW_MAP_PLAY is initiated.</summary>

```unity
_BGM_PLAY EV008
```
</details>

<details>
<summary>_BGM_NOW_MAP_PLAY -- Plays the background music associated with the current map.</summary>

```unity
_BGM_NOW_MAP_PLAY
```
</details>

<details>
<summary>_SE_PLAY -- Plays a sound effect.</summary>

```unity
_SE_PLAY M_FI013
```
</details>

<details>

<summary>_VOICE_PLAY -- Plays a Pokemon's cry.</summary>

**No. 1** - _Dex Number_<br>
**No. 2** - _NEEDS RESEARCH_<br>
**No. 3** - _NEEDS RESEARCH_<br>

```unity
_VOICE_PLAY 485 0 0
```
</details>

## Warps
<details>
<summary>_SET_FORCE_BLINK -- Warps to a map without fading to black.</summary>

**No. 1** - _Map ID_<br>
**No. 2** - _Warp ID_<br>
**No. 3** - _[OPTIONAL] X Coordinate_<br>
**No. 4** - _[OPTIONAL] Z Coordinate_<br>
**No. 5** - _[OPTIONAL] Y Coordinate_<br>

```unity
_MAP_CHANGE_NONE_FADE D30 2
```
</details>

## Other
<details>
<summary>_ADD_GOLD -- Gives the player money.</summary>

**No. 1** - _Money Given_<br>

```unity
_ADD_GOLD 8000
```
</details>
<details>
<summary>_TIME_WAIT -- Prevents any and all game progression for an amount of frames.</summary>

**No. 1** - _Frames waited_<br>

```unity
_TIME_WAIT 120
```
<details>
<summary>_SAVE_RENDOU_ENABLE -- Checks for specific save data from another game.</summary>

The following values themselves are hardcoded, and must be edited with exefs modding.<br>

**0** - _Let's Go Pikachu or Eevee_<br>
**1** - _Sword or Shield_<br>
**2** - _Legends Arceus, after having completed "The Deified Pokemon" quest_<br>

```unity
_SAVE_RENDOU_ENABLE SCWK_ANSWER 2
```
</details>
