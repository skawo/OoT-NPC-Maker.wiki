This page documents the functionality of what the NPC Maker actor can be made to do.

***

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

* **Actor struct value.** Similarly to above, floating point, 8, 16 and 32 bit values in any given actor can be read and written to. To do so, use the _actorf_, _actor8_, _actor16_, _actor32_ keywords, respectively, followed by a dot and then the offset.

The actor being read or written to needs to be set before this is used. To do so, use the **SET REF_ACTOR** function.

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
* MOVEMENT_PATH_END
* RESPONSE
* TALKING_END
* TEXTBOX_ON_SCREEN
* FOREVER
* PATH_NODE
* FRAMES
* ANIMATION_FRAME
* CUTSCENE_FRAME
* TIME_OF_DAY
* STICK_X
* STICK_Y
* BUTTON_PRESSED
* BUTTON_HELD
* TEXTBOX_NUM
* TEXTBOX_DISMISSED
* TEXTBOX_DRAWING
* ANIMATION_END
* PLAYER_ANIMATION_END
* EXT_VAR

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

Used to destroy actors.

Syntax: <br>
`kill TARGET`

TARGET can be one of the following:

1. SELF - The actor executing the script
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

***

###  Pickup

Makes the actor pickuppable. Further actions should be controlled by the _IF PICKUP_IDLE_, _IF PICKUP_THROWN_, _IF PICKUP_PICKED_UP_ and IF _PICKUP_LANDED_ functions. 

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

Makes the actor possible to be talked to. The range within which this is possible is defined in the Behavior tab.
Upon being talked to, the script moves onto the block of code defined until the _endtalk_ tag.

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

###  (!) Position

***

###  Return

Halts execution on this frame. On the next frame, the script resumes from the start position.

Syntax<br>
`return`

***

###  (!) Rotation

***

###  (!) Scale

***

###  Script

Allows stopping and starting of scripts. Used for making certain parts of the actor not run. For example, you can define different scripts for different game scenarios and only leave on the one applicable for the situation.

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

***

###  Trade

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





