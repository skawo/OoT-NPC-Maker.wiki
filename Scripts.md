# Scripts

Scripts are used to define how the actor behaves outside of the basic movement and appearance settings found in the GUI. They are typically used to define dialogue trees, change animations and make the actor act differently based on game progression, however, the scripting language has been made versatile enough so that scripts can be used for adding functionality outside of the scope of a typical Zelda NPC.

To add a script to an actor, go into the Scripts submenu and select "Add new script". You can also right click one of the tabs.
You will be prompted to input a script name. This can be anything, but can help keep track of what's what.

You can delete a script in the same fashion; the currently selected script tab is the one that will be deleted.

An actor can have as many scripts as you'd like. They should be treated as de-facto threads. The actor always executes scripts in the order they appear in the GUI (i.e the first script is executed first, etc.). Scripts can be started and restarted from other scripts as necessary through the use of special commands.

## Definitions
It is possible to define certain constants similarly how you would in C:<br>
`#define example 1`

And then use them later in the code:<br>
`set var.1 = example` 

The constant defined cannot contain spaces.

## Labels
Labels can be defined by adding a unique name ending with a single colon. Other functions can then jump to this label:

![image](https://user-images.githubusercontent.com/43761362/172024329-c2bbc534-36ec-4d7b-8a35-ba2178f37456.png)

## Procedures
One can define blocks of code that can be reused later within the script by encasing the code in a `proc..endproc` block.

Each procedure requires a name and can require any number of arguments.
For example:<br>
![image](https://user-images.githubusercontent.com/43761362/172021671-39ad3378-00bc-4a34-acb0-6b122e5e55e1.png)<br>
Here we have a procedure named "_talk_with_anim_", which takes two arguments: "_textbox_" and "_talk_animation_". The "_textbox_" argument is passed to the _talk_ function, and the "_talk_animation_" argument is passed to the "_set animation_" function.

To use this procedure within a script, you simply suffix the name with `::` and then provide any of the required arguments. <br>For example:<br>
![image](https://user-images.githubusercontent.com/43761362/172025973-b7be4b9e-25a9-41ce-bc46-735b263391e3.png)<br>
Where "Message" is the name of the message defined in the _Messages_ tab, and "Wave" is the name of an animation defined for that actor in the _General Data_ tab.

* To use a procedure, you must provide the same amount of arguments as required by the procedure.
* Procedures can call other procedures, but they cannot call themselves recursively.
* A procedure is simply pasted wherever it is used, with appropriate arguments replaced with the values provided.

## Global headers
By going into the _Scripts_ submenu and clicking "Global Headers", one can access a window where global definitions and procedures can be defined.
Before compiling a script, all of the global headers are pasted on top of a given script, which lets you use them anywhere without having to redefine them for each actor.

By default, NPC Maker adds a few basic definitions and procedures to this field when creating a new file.

While you can put regular non-procedure non-definition code here, **it should generally be avoided, as then it will be included as part of every actor**!

## Operators
Supported operators: 
`
* `=`
* `==`
* `>`
* `<`
* `>=`
* `<=`
* `+=`
* `-=`
* `!=`
<br>
Note that unlike most languages, = and == operators are interchangeable.

## Arguments
There are several types arguments that can be passed to functions:

* **Value.** A simple number or string within a given function's specified range.

* **Script variable.** On the _Behavior_ tab it is possible to set how many of these are allocated in memory. These persist only for as long as the actor exists in memory (meaning, unless "Execute even out of camera" is set, walking away from the NPC far enough will reset them!). 

Script variables can take values from -2,147,483,648 to 2,147,483,647, but only with floating point precision.
Script variables are referred to with the keyword _var_, followed by a dot and then a number of the variable:

![image](https://user-images.githubusercontent.com/43761362/172022749-06561e19-bc58-402f-9b2b-ade337b73f12.png)

* **Floating point script variable.** Similarly to the above, but able to store floating point values.
To access these, use the keyword _varf_, followed by a dot and then a number of the variable.

* **RNG value.** Computed at the moment of execution pseudo-random value. A range for the possible values can be specified between -32768 and 32767.
To use this use the keyword _random_, followed by a dot, and then a range in the form of _min->max_:

![image](https://user-images.githubusercontent.com/43761362/172022730-c0ab2ca9-ff15-4096-b1ad-ebefb1e53f7a.png)

* **Global Context/Play State struct value.** Floating point, 8, 16 and 32 bit values can be read and written to. To do so, use the _globalf_, _global8_, _global16_ and _global32_ keywords, respectively, followed by a dot and then the offset:

![image](https://user-images.githubusercontent.com/43761362/172022876-98283cbb-1d52-46a9-9f08-a41b4cb0af17.png)

* **Save struct value.** Similarly to above, floating point, 8, 16 and 32 bit values in the savefile can be read and written to. To do so, use the _savef_, _save8_, _save16_ and _save32_ keywords, respectively, followed by a dot and then the offset.

* **Actor struct value.** Similarly to above, floating point, 8, 16 and 32 bit values in any given actor can be read and written to. To do so, use the _actorf_, _actor8_, _actor16_, _actor32_ keywords, respectively, followed by a dot and then the offset. The actor being read or written to needs to be set before this is used. To do so, use the **SET REF_ACTOR** function.

## Functions
Functions are divided into two types: ones that halt execution and ones that don't. The former stops executing the script until the condition it describes is met, or until it completes. For example:

![image](https://user-images.githubusercontent.com/43761362/172023267-1dd96944-0722-4b0d-995e-8188a8a9ac6c.png)

Here, the game switches the actor's animation, and then waits until the player stops talking to them. Once they do, and only then the player will be awarded the Megaton Hammer. 

Functions which halt execution will be marked with a **!**

**A list of functions, subfunctions and some of the keywords can be accessed by right-clicking a script.**

### (!) Await

* FLAG_INF
* FLAG_EVENT
* FLAG_SWITCH
* FLAG_SCENE
* FLAG_TREASURE
* FLAG_ROOM_CLEAR
* FLAG_SCENE_COLLECT
* FLAG_TEMPORARY
* FLAG_INTERNAL

Halts the script and waits until a savefile flag condition matches.
Refer to <a href="https://wiki.cloudmodding.com/oot/Save_Format#Event_Flags">this documentation</a> for more details on the game conventions of using these flags.

Exception to the above is the FLAG_INTERNAL subtype: This flag is stored within the actor struct, and is meant to be used for NPC logic where it would be wasteful to use an entire script variable. Note that the internal flags will be reset if the NPC despawns.

Syntax:
`await [Subtype] [Flag Number] [true/false]`<br>

Examples:

`await FLAG_INF 2 true`<br>
`await FLAG_INTERNAL 12 false`<br>

* MOVEMENT_PATH_END

Halts the script until the NPC finishes its path movement. Meant to be used whenever the NPC is meant to do something once it stops moving.

Syntax:
`await MOVEMENT_PATH_END`<br>

* RESPONSE

Halts the script until the player provides a response in a textbox. Meant to be used in conjuction with `set responses` function.

Syntax:
`await RESPONSE`<br>

* TALKING_END

Halts the script until the conversation with the NPC ends. Meant to be used at the end of a TALK ... ENDTALK block.
Not the same as `AWAIT TEXTBOX_ON_SCREEN false`: this actually checks if the NPC we're talking to is done talking, not just whether there's no textboxes on the screen.

Syntax:
`await TALKING_END`<br>

* TEXTBOX_ON_SCREEN

Halts the script until the condition of a textbox being or not being on-screen is met.

Syntax:
`await TEXTBOX_ON_SCREEN [true/false]`<br>

* FOREVER

Halts the script forever. Can be useful in niche applications.

Syntax:
`await FOREVER`<br>

* PATH_NODE

Halts the script until the NPC reaches the provided path node ID on its path movement. Useful if the NPC is meant to do something upon reaching a particular path node, such as changing animations and etc.

Syntax:
`await PATH_NODE [Node Id]`<br>

* FRAMES

Halts the script for a given amount of frames.

Syntax:
`await FRAMES [Num Frames]`<br>

* ANIMATION_FRAME

Halts the script until the NPC's animation reaches the specified animation frame. Useful if the NPC is meant to do something on a specific frame of animation; for example, can be used to play step sounds on the exact frames the NPC's animation makes their feet touch the ground.

Syntax:
`await ANIMATION_FRAME [Operator] [Animation Frame Number]`<br>

* CUTSCENE_FRAME

Halts the script until the cutscene reaches a certain frame. Useful if the NPC is meant to do something on a specific frame of a cutscene.

Syntax:
`await CUTSCENE_FRAME [Operator] [Cutscene Frame Number]`<br>

* TIME_OF_DAY

Halts the script until a certain time of day.

Syntax:
`await TIME_OF_DAY [Operator] [HH:mm]`<br>

* STICK_X

Halts the script until the control stick is moved horizontally to a specified position. Stick positions range from -127 to 127.

Syntax:
`await STICK_X [Operator] [Value]`<br>

* STICK_Y

Halts the script until the control stick is moved vertically to a specified position. Stick positions range from -127 to 127.

Syntax:
`await STICK_Y [Operator] [Value]`<br>

* BUTTON_PRESSED

Halts the script until a certain button is pressed. Right click the script menu and go into the keywords submenu to find the possible values for the button field.

Syntax:
`await BUTTON_PRESSED [Button]`<br>

Example:

`await BUTTON_PRESSED BTN_A`<br>

* BUTTON_HELD

Halts the script until a certain button is held (as in, pressed for longer than 1 frame). Right click the script menu and go into the keywords submenu to find the possible values for the button field.

Syntax:
`await BUTTON_HELD [Button]`<br>

Example:

`await BUTTON_HELD BTN_CDOWN`<br>

* TEXTBOX_NUM

Halts the script until, when showing a multi-box message, the specified box number is shown. Meant to be used so that NPCs can do something, such as changing their expression, on different textboxes, without having to define extra messages. 

Syntax:
`await TEXTBOX_NUM 2`<br>

* TEXTBOX_DISMISSED

Halts the script until the player closes a textbox.

Syntax:
`await TEXTBOX_DISMISSED`<br>

* TEXTBOX_DRAWING

Halts the script until the textbox is being drawn; as in, this condition will only be met while the letters of the message are being unveiled. Useful if you want to play a non-texture talking animation while the text is drawing.

Syntax:
`await TEXTBOX_DRAWING [true/false]`<br>

* ANIMATION_END

Halts the script until the current animation finishes. Useful only for animations started using `set current_animation ... once`.

Syntax:
`await ANIMATION_END`<br>

* PLAYER_ANIMATION_END

Halts the script until the current player animation finishes. 

Syntax:
`await PLAYER_ANIMATION_END`<br>

* EXT_VAR
* EXT_VARF

Halts the script until the specified NPC Maker NPC's script variable matches. Can be used for inter-NPC interactions.

Syntax:
`await [Subtype] [NPC Maker Id] [Variable Num] [Operator] [Value]`<br>

***

### (!) Face

Typically used if you want the NPC to face Link upon being talked to.

Syntax: <br>
`face SUBJECT towards TARGET` - Makes SUBJECT rotate until it is facing TARGET<br>
`face SUBJECT together_with TARGET` - Makes both SUBJECT and TARGET rotate until they face each other<br>
`face SUBJECT away_from TARGET` - Makes SUBJECT rotate until it's facing away from the TARGET<br>

SUBJECT and TARGET can be one of the following:

1. SELF - Refers to the actor executing the script
2. NPCMAKER [id] - Refers to an NPC Maker actor with a given ID
3. ACTOR_ID [id] - Refers to the closest actor with a given ID
4. PLAYER - Refers to the player actor
5. REF_ACTOR - Refers to the actor currently set by **SET REF_ACTOR**

SUBJECT and TARGET cannot be one and the same.

Examples:<br>
`face SELF towards PLAYER` - Makes the actor turn towards the player.<br>
`face NPCMAKER 2 towards NPCMAKER 3` - Makes an NPC Maker actor with the ID of 2 turn towards NPC Maker actor with the ID of 3.<br>
`face ACTOR_ID 333 away_from PLAYER` - Makes Actor 333 (EN_OWL - Kaepora Gaebora) turn away from the player.<br>

***

###  Goto
Used to jump to a label.

Syntax: <br>
`goto [label_name]`

***

###  If, While

* FLAG_INF 
* FLAG_EVENT 
* FLAG_SWITCH 
* FLAG_SCENE 
* FLAG_TREASURE 
* FLAG_ROOM_CLEAR 
* FLAG_SCENE_COLLECT 
* FLAG_TEMPORARY 
* FLAG_INTERNAL 
* LINK_IS_ADULT 
* IS_DAY 
* IS_TALKING 
* PLAYER_HAS_EMPTY_BOTTLE 
* IN_CUTSCENE 
* TEXTBOX_ON_SCREEN 
* TEXTBOX_DRAWING 
* PLAYER_HAS_MAGIC 
* ATTACKED 
* REF_ACTOR_EXISTS 
* PICKUP_IDLE 
* PICKUP_PICKED_UP 
* PICKUP_THROWN 
* PICKUP_LANDED 
* PLAYER_RUPEES 
* SCENE_ID 
* PLAYER_SKULLTULAS 
* PATH_NODE 
* ANIMATION_FRAME 
* CUTSCENE_FRAME 
* PLAYER_HEALTH 
* PLAYER_BOMBS 
* PLAYER_BOMBCHUS 
* PLAYER_ARROWS 
* PLAYER_DEKUNUTS 
* PLAYER_DEKUSTICKS 
* PLAYER_BEANS 
* PLAYER_SEEDS 
* EXT_VAR 
* STICK_X 
* STICK_Y 
* ITEM_BEING_TRADED 
* TRADE_STATUS 
* PLAYER_MASK 
* TIME_OF_DAY 
* ANIMATION 
* PLAYER_HAS_INVENTORY_ITEM 
* PLAYER_HAS_QUEST_ITEM 
* PLAYER_HAS_DUNGEON_ITEM 
* BUTTON_PRESSED 
* BUTTON_HELD 
* TARGETTED 
* DISTANCE_FROM_PLAYER 
* LENS_OF_TRUTH_ON 
* DAMAGED_BY 
* ROOM_ID 

***

###  Item

Used to change the player's inventory.

Syntax: <br>
`item give [INVENTORY_ITEM]` - Gives the player the specified item without any cutscene (i.e silently) <br>
`item award [AWARD_ITEM]` - Gives the player the specified item with a confirmation cutscene (i.e Link holds the item up in the air, textbox describing the item pops up). The award cutscene cannot happen under certain conditions, such as whiole the player is talking to an actor, so keep that in mind. <br>
`item take [INVENTORY_ITEM]` - Takes away the specified item from the player, if they have it. If the taken item is a bottle item, it gets replaced with a bottle. If this function is executed due to a trade, and the player has multiple of the same bottle item, the specific bottle item that was chosen to initiate the trade will be taken automatically.<br>

You can find the values for INVENTORY_ITEM and AWARD_ITEM by right-clicking the script and going into the appropriate submenu.

***

###  Kill

Used to destroy actors. If an NPC Maker actor is destroyed, the script execution immediately ends.

Syntax: <br>
`kill TARGET`

TARGET can be one of the following:

1. SELF - The actor executing the script. **This stops the script!**
2. NPCMAKER [id] - An NPC Maker actor with a given ID
3. ACTOR_ID [id] - Closest actor with a given ID
4. PLAYER - Player actor. **This is NOT the way to reduce the player's health to 0 - this will just delete the player actor!**
5. REF_ACTOR - Actor currently set by **SET REF_ACTOR**

***

###  Nop

Does nothing.

Syntax<br>
`nop`

***

###  Particle

Spawns a particle. 

Syntax:<br>
![image](https://user-images.githubusercontent.com/43761362/173459276-8269a8a7-9061-4c0a-beec-2d5358f7a6a7.png)

[PARTICLE] types can be found by right-clicking the script. 

**Note: Not all particle types support all of the below options.** The list of supported arguments can be found [here.](https://github.com/skawo/OoT-NPC-Maker/blob/master/NPC%20Maker/NPC%20Maker/Common/Dicts.cs#L32)

* POSITION - The position to spawn the particle at. Has three subtypes:
   1. RELATIVE - The given coords are added to the actor's, and the particle spawns there,
   2. ABSOLUTE - The given coords are used directly,
   3. DIRECTION - The given coords are relative to the actor's rotation and position. So, for example, using this subtype and setting [Z] to 100 will spawn the particle 100 units in front of the NPC.
   4. RELATIVE_REF_ACTOR - Same as "RELATIVE", but using REF_ACTOR's coordinates.
   5. DIRECTION_REF_ACTOR - Same as "DIRECTION", but using REF_ACTOR's coordinates.

* ACCELERATION - How fast the particle will increase its speed in each axis when moving.
* VELOCITY - Initial particle speed.
* COLOR1/COLOR2 - Particle color is most often decided by using these two colours in various ways.
* SCALE - Particle size. Unlike model scale, most particles require scales above 100 to be visible.
* SCALE_UPDATE - The amount the particle will resize itself each frame.
* SCALE_UPDATE_DOWN - The amount the particle will resize itself each frame when shrinking.
* OPACITY - How see-through the particle is. Takes values between 0 and 255.
* RANDOMIZE_XZ - In bubble particles, it makes them automatically move from side to size to simulate floating.
* SCORE_AMOUNT - For the SCORE particle, decides the shown number. 0 = 30, 1 = 60, 2 = 100.
* COUNT - How many particles to spawn.
* LIGHTPOINT_COLOR - For the LIGHT_POINT particle, which uses colors from a pre-made list.
* FADE_DELAY - For the DODONGO_FIRE particle, decides how long the particle will stay visible before fading out.
* DURATION - Amount of time the particle exists before vanishing.
* YAW - Decides rotation for the LIGHTNING particle.
* DLIST - For the DISPLAY_LIST particle, the external dlist entry to use for drawing.
* SPOTTED - Label name to jump to whenever the NPC spots Link for the SEARCH_EFFECT particle (used by Hylian Guards in the Castle Courtyard and the Deku Scrubs in the Woodfall Palace in Majora's Mask).

**Certain particles require objects to be loaded:**

   1. LIGHT_POINT requires _OBJECT_FHG_
   2. SCORE requires _OBJECT_YABUSAME_POINT_
   3. DODONGO_FIRE requires _OBJECT_DODONGO_
   4. FREEZARD_SMOKE requires _OBJECT_FZ_

For the sake of performance, these objects are NOT loaded automatically before an attempt to spawn a particle. **They must be loaded separately.**

Examples:<br>
![image](https://user-images.githubusercontent.com/43761362/173459551-5ac68fe0-9bc2-449a-a182-007596b280ed.png)

***

###  Pickup

This function works in a somewhat similar fashion to the TALK function. When used, it will create an area in which the player's actor icon will change to "Pick Up". The area's radius can be defined by setting the _Talk/trade radius_ on the behavior tab. <br>
Makes the actor pickuppable and able to be thrown. Further actions should be controlled by the _IF PICKUP_IDLE_, _IF PICKUP_THROWN_, _IF PICKUP_PICKED_UP_ and IF _PICKUP_LANDED_ functions. 

Syntax<br>
`pickup`

***

###  Play

Used to start cutscenes, sound effects and music.

Syntax: <br>
`play sfx [SFX_NAME]` - Plays the given sound effect at the actor's position (i.e the sound effect will be louder and quieter and play in a different speaker depending on the actor position relative to the camera). <br>
`play sfx_global [SFX_NAME]` - Plays the given sound effect without a position set (i.e the sound effect will be heard even if the actor is far away from the camera). <br>
`play sfx_global [BGM_NAME]` - Plays music. The currently playing music is stopped and replaced with the specified one.<br>
`play cutscene` - Starts the cutscene defined for the current scene's header.<br>
`play cutscene [HEADER_ID]` - Starts the cutscene defined for the specified header ID.<br>

You can find the values for SFX_NAME and BGM_NAME by right-clicking the script and going into the appropriate submenu.

***

###  Player_Talk

Used to force the player into a conversation.

Syntax: <br>
`player_talk [Message]`
`player_talk [Message_Adult] [Message_Child]` 

_Message_Adult_ and _Message_Child_ can either be a name of a message defined for the actor in the Messages tab, or an ID of a message from the game's _message_static_ file. If only one is supplied, then it gets displayed regardless of age. If two, the first message is shown when Link is an adult, and the second when he's a child.

***

### Talk

Creates an area in which the player's actor icon will change to "Talk". The area's radius can be defined by setting the _Talk/trade radius_ on the behavior tab. Upon the NPC being talked to, the script moves onto the block of code defined until the _endtalk_ tag.

Syntax: <br>
`talk [Message] ... endtalk`<br>
`talk [Message_Adult] [Message_Child] ... endtalk`

_Message_Adult_ and _Message_Child_ can either be a name of a message defined for the actor in the Messages tab, or an ID of a message from the game's _message_static_ file. If only one is supplied, then it gets displayed regardless of age. If two, the first message is shown when Link is an adult, and the second when he's a child.

Examples:<br>
![image](https://user-images.githubusercontent.com/43761362/172025127-777e7201-e2a0-41fe-bd7e-88b12f2660dd.png)

***

### Show Textbox

Displays a textbox. If a textbox is already being shown, it gets replaced with this one.

Syntax: <br>
`show_textbox [Message]`<br>
`show_textbox [Message_Adult] [Message_Child]` 

_Message_Adult_ and _Message_Child_ can either be a name of a message defined for the actor in the Messages tab, or an ID of a message from the game's _message_static_ file. If only one is supplied, then it gets displayed regardless of age. If two, the first message is shown when Link is an adult, and the second when he's a child.

***

### Show_Textbox_Sp

Same as show_textbox, but the textbox is not assigned to the actor showing it - which has some rare applications.

***

### Close Textbox

Closes the currently opened textbox if one is open.

Syntax<br>
`close_textbox`

***

### Ocarina

This function works in a somewhat similar fashion to the TALK function. When used, it will create an area in which a song can be played. The area's radius can be defined by setting the _Talk/trade radius_ on the behavior tab. If the specified song is played, the script jumps into the instruction block, where further logic can be defined. The list of possible songs can be found by right clicking the script. 

Syntax:<br>
![image](https://user-images.githubusercontent.com/43761362/173407322-577d6c79-63cd-4a36-9e4b-f9b38472f372.png)

Examples:<br>
![image](https://user-images.githubusercontent.com/43761362/173407525-d619baf2-630e-46d5-9285-097466c1f331.png)

***

###  (!) Position

Makes the actor move. The script is halted until the NPC reaches the destination.

Syntax:<br>
`position SET [SUBJECT] [X_COORD] [Y_COORD] [Z_COORD]`<br>
`position MOVE_BY [SUBJECT] [X_COORD] [Y_COORD] [Z_COORD] [SPEED] [Ignore Y: true/false]`<br>
`position MOVE_TO [SUBJECT] [X_COORD] [Y_COORD] [Z_COORD] [SPEED] [Ignore Y: true/false]`<br>
`position DIRECTION_MOVE_BY [SUBJECT] [X_COORD] [Y_COORD] [Z_COORD] [SPEED] [Ignore Y: true/false]`<br>
`position MOVE_BY_REF_ACTOR [SUBJECT] [X_COORD] [Y_COORD] [Z_COORD] [SPEED] [Ignore Y: true/false]`<br>
`position DIRECTION_MOVE_BY_REF_ACTOR [SUBJECT] [X_COORD] [Y_COORD] [Z_COORD] [SPEED] [Ignore Y: true/false]`<br>

* The `SET` subtype immediately moves the actor to the specified position. 
* The `MOVE_TO` subtype makes the actor move to the specified coordinate in the level, at the provided speed.
* The `MOVE_BY` subtype makes the actor move by the specified distance in each axis, at the provided speed. 
* The `DIRECTION_MOVE_BY` subtype is the same as the `MOVE_BY` subtype, except that the movement is done relative to the actor's rotation. So, for example, using this subtype and setting the Z_COORD to 100 will make the NPC move forward by 100 units.
* The `MOVE_BY_REF_ACTOR` subtype os the same as the `MOVE_BY` subtype, but the position is calculated relative to the REF_ACTOR. 
* The `DIRECTION_MOVE_BY_REF_ACTOR` subtype os the same as the `DIRECTION_MOVE_BY` subtype, but the position is calculated relative to the REF_ACTOR and using REF_ACTOR's rotation. 

SUBJECT can be one of the following:

1. SELF - The actor executing the script
2. NPCMAKER [id] - An NPC Maker actor with a given ID
3. ACTOR_ID [id] - Closest actor with a given ID
4. PLAYER - Player actor.
5. REF_ACTOR - Actor currently set by **SET REF_ACTOR**

If `Ignore Y` is set to true, the NPC will follow collision as it moves instead of strictly adhering to the given Y_COORD.
If the NPC gets stuck on its way, it will stop and the movement will be considered completed.

***

###  Return

Halts execution on this frame. On the next frame, the script resumes from the start position.

Syntax<br>
`return`

***

###  (!) Rotation

Makes the actor rotate. The script is halted until the NPC completes the rotation.

Syntax:<br>
`rotation SET [SUBJECT] [X_ROT] [Y_ROT] [Z_ROT]`<br>
`rotation ROTATE_BY [SUBJECT] [X_ROT] [Y_ROT] [Z_ROT] [SPEED]`<br>
`rotation ROTATE_TO [SUBJECT] [X_ROT] [Y_ROT] [Z_ROT] [SPEED]`<br>

* The `SET` subtype immediately sets the actor's rotation to the specified one.
* The `ROTATE_BY` subtype makes the actor rotate by the specified amount in each axis, at the provided speed.
* The `ROTATE_TO` subtype makes the actor rotate to the specified rotation, at the provided speed.

SUBJECT can be one of the following:

1. SELF - The actor executing the script
2. NPCMAKER [id] - An NPC Maker actor with a given ID
3. ACTOR_ID [id] - Closest actor with a given ID
4. PLAYER - Player actor.
5. REF_ACTOR - Actor currently set by **SET REF_ACTOR**

The `_ROT` values should be given in binary degrees. For easy conversion, you can use the `DEG_` prefix to convert regular degrees to binary degrees. For example:

`rotation SET SELF DEG_0 DEG_180 DEG_0`

***

###  (!) Scale

Makes the actor change size. The script is halted until the NPC completes the change.

Syntax:<br>
`scale SET [SUBJECT] [SCALE]`<br>
`scale SCALE_BY [SUBJECT] [SCALE] [SPEED]`<br>
`scale SCALE_TO [SUBJECT] [SCALE] [SPEED]`<br>

* The `SET` subtype immediately sets the actor's scale to the specified one.
* The `SCALE_BY` subtype makes the actor scale by the specified amount, at the provided speed.
* The `SCALE_TO` subtype makes the actor scale to the specified scale, at the provided speed.

SUBJECT can be one of the following:

1. SELF - The actor executing the script
2. NPCMAKER [id] - An NPC Maker actor with a given ID
3. ACTOR_ID [id] - Closest actor with a given ID
4. PLAYER - Player actor.
5. REF_ACTOR - Actor currently set by **SET REF_ACTOR**

The SCALE value applies to all axis.

***

###  Script

Stops and starts scripts. Used for making certain parts of the actor not run. For example, you can define different scripts for different game scenarios and only leave on the one applicable for the situation.

Syntax<br>
`script stop [SCRIPT ID]` - Stops script; the next time the given script is supposed to be executed, it will not be.<br>
`script start [SCRIPT ID]` - Starts script.

Script ID is zero indexed.

***

###  Set

* TARGET_LIMB
* TARGET_DISTANCE
* HEAD_LIMB
* WAIST_LIMB
* LOOKAT_TYPE
* HEAD_VERT_AXIS
* HEAD_HORIZ_AXIS
* WAIST_VERT_AXIS
* WAIST_HORIZ_AXIS
* CUTSCENE_SLOT
* BLINK_SEGMENT
* TALK_SEGMENT
* ALPHA
* MOVEMENT_DISTANCE
* MAXIMUM_ROAM
* MOVEMENT_LOOP_DELAY
* ATTACKED_SFX
* LIGHT_RADIUS
* CUTSCENE_FRAME
* COLLISION_RADIUS
* COLLISION_HEIGHT
* MOVEMENT_LOOP_START
* MOVEMENT_LOOP_END
* COLLISION_YOFFSET
* TARGET_OFFSET_X
* TARGET_OFFSET_Y
* TARGET_OFFSET_Z
* MODEL_OFFSET_X
* MODEL_OFFSET_Y
* MODEL_OFFSET_Z
* CAMERA_ID
* LOOKAT_OFFSET_X
* LOOKAT_OFFSET_Y
* LOOKAT_OFFSET_Z
* CURRENT_PATH_NODE
* CURRENT_ANIMATION_FRAME
* LIGHT_OFFSET_X
* LIGHT_OFFSET_Y
* LIGHT_OFFSET_Z
* TIMED_PATH_START_TIME
* TIMED_PATH_END_TIME
* MOVEMENT_SPEED
* TALK_RADIUS
* SMOOTHING_CONSTANT
* SHADOW_RADIUS
* LOOP_MOVEMENT
* HAS_COLLISION
* DO_BLINKING_ANIMATIONS
* DO_TALKING_ANIMATIONS
* JUST_SCRIPT
* OPEN_DOORS
* MOVEMENT_IGNORE_Y
* FADES_OUT
* LIGHT_GLOW
* PAUSE_CUTSCENE
* INVISIBLE
* TALK_PERSIST
* CASTS_SHADOW
* NO_AUTO_ANIM
* TALK_MODE
* PLAYER_BOMBS
* PLAYER_BOMBCHUS
* PLAYER_ARROWS
* PLAYER_DEKUNUTS
* PLAYER_DEKUSTICKS
* PLAYER_BEANS
* PLAYER_SEEDS
* PLAYER_RUPEES
* PLAYER_HEALTH
* ENV_COLOR
* LIGHT_COLOR
* RESPONSE_ACTIONS
* ANIMATION_OBJECT
* ANIMATION_OFFSET
* ANIMATION_STARTFRAME
* ANIMATION_ENDFRAME
* ANIMATION_SPEED
* FLAG_INF
* FLAG_EVENT
* FLAG_SWITCH
* FLAG_SCENE
* FLAG_TREASURE
* FLAG_ROOM_CLEAR
* FLAG_SCENE_COLLECT
* FLAG_TEMPORARY
* FLAG_INTERNAL
* MASS
* PRESS_SWITCHES
* IS_TARGETTABLE
* AFFECTED_BY_LENS
* IS_ALWAYS_ACTIVE
* IS_ALWAYS_DRAWN
* REACTS_IF_ATTACKED
* EXISTS_IN_ALL_ROOMS
* GRAVITY_FORCE
* MOVEMENT_PATH_ID
* PLAYER_CAN_MOVE
* ACTOR_CAN_MOVE
* ANIMATION
* ANIMATION_INSTANTLY
* SCRIPT_START
* BLINK_PATTERN
* TALK_PATTERN
* SEGMENT_ENTRY
* DLIST_VISIBILITY
* CAMERA_TRACKING_ON
* EXT_VAR
* TIME_OF_DAY
* ATTACKED_EFFECT
* MOVEMENT_TYPE
* GENERATES_LIGHT
* REF_ACTOR
* PLAYER_ANIMATION
* PLAYER_ANIMATE_MODE
* DLIST_COLOR
* DLIST_OFFSET
* DLIST_TRANS_X
* DLIST_TRANS_Y
* DLIST_TRANS_Z
* DLIST_SCALE
* DLIST_ROT_X
* DLIST_ROT_Y
* DLIST_ROT_Z
* DLIST_LIMB
* DLIST_OBJECT
* RAM

***

### Spawn

Spawns actors.

Syntax:<br>
![image](https://user-images.githubusercontent.com/43761362/172509552-dc498a39-8f93-4a41-8ddc-1fec52214b9f.png)

All of the parameters inside the `spawn..endspawn` block are optional and set to 0 if left unspecified.

* ACTOR ID - internal actor number or name - right click the script and select "Actors" to see a list of retail actor numbers.
* VARIABLE - 16-bit value containing the settings ("params") for the actor.
* POSITION - position to spawn the actor at. There are three modes:<br>
"ABSOLUTE" - at the exact coordinates in the level.<br>
"RELATIVE" - coordinates are added to the coordinates of the actor using the spawn function.<br>
"DIRECTION" - coordinates are added to the coordinates of the actor using the spawn function, but aligned to the actor's rotation. For example, spawning with `POSITION DIRECTION 0 0 100` will spawn the actor 100 units in front of the spawning actor.<br>
"RELATIVE_REFACTOR" - Same as "RELATIVE", but the coordinates are calculated using REF_ACTOR's position.<br> 
"DIRECTION_REFACTOR" - Same as "DIRECTION", but the coordinates are calculated using REF_ACTOR's position and rotation.<br>

* ROTATION - the rotation to spawn the actor with. Value should be given in binary degrees. For easy conversion, you can use the `DEG_` prefix to convert regular degrees to binary degrees. For example:<br>
`ROTATION DEG_0 DEG_180 DEG_0`<br>
* SET_AS_REF - if true, REF_ACTOR will be automatically set to the actor being spawned.

Example:<br>
![image](https://user-images.githubusercontent.com/43761362/172510481-70ea4bdc-a995-48cb-a4b3-d6208ea90272.png)

Will spawn Epona 100 units in front of the actor.

***

###  Trade

Sets up a trade.

Syntax:<br>
![image](https://user-images.githubusercontent.com/43761362/172512106-7ca282d1-0180-4d5d-bd8a-65f4ee48311c.png)

This function works in a somewhat similar fashion to the TALK function. When used, it will create an area in which the player's actor icon will change to "Talk". The area's radius can be defined by setting the _Talk/trade radius_ on the behavior tab. The player can talk to the NPC like normal while in that circle, or present them with a C button item.

[ITEM_TO_TRADE] is the name of a trade item. You can find out the retail game's trade items by right-clicking the script and selecting the "Trade items" submenu.

The `trade..endtrade` block must contain three sub-blocks:
* `success` - Specifies the message(s) shown if the player presents the correct trade item.
* `failure..endfailure` block lets one special-case any given item - the actor can say different things depending on which wrong thing he's presented with. [WRONG_TRADE_ITEM] is the name of the trade item and can be found in the same way as [ITEM_TO_TRADE]. The final entry on the list should be named DEFAULT, and specifies the message shown in case of any other wrong item being shown.
* `talked_to` - Specifies the message(s) shown if the player simply talks to the NPC.

MessageAdult and MessageChild can either be a name of a message defined for the actor in the Messages tab, or an ID of a message from the game's message_static file. If only one is supplied, then it gets displayed regardless of age. If two, the first message is shown when Link is an adult, and the second when he's a child.

After a `trade..endtrade` block, the trade status may be checked by evaluating `TRADE_STATUS` followed by the logic to execute based on the results of the trade. Note that this does NOT have to result in an actual trade - you can omit the `TRADE_STATUS` checks if you only wish for the NPC to say something based on the item being shown to them, for example.

Example:<br>
![image](https://user-images.githubusercontent.com/43761362/172513339-8b2490a4-95c7-40b4-8963-d351763a5f70.png)



***

###  Warp

Allows the actor to warp the player somewhere.

Syntax<br>
`warp [ROUTE ID]`<br>
`warp [ROUTE ID] [SCENE LOAD FLAG]`<br>
`warp [ROUTE ID] [SCENE LOAD FLAG] [NEXT CUTSCENE INDEX]`<br>

ROUTE ID is the entrance index in the game's route file.<br>
SCENE LOAD FLAG is used for special functions in the game. For example, setting it to 2 will load the File Select Menu.<br>
NEXT CUTSCENE INDEX is used to define the cutscene to play once the player arrives at the destination.<br>