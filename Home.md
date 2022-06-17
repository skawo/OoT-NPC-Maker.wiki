This page documents the functionality of NPC Maker.

# Installation
## Compiling the Actor
There are multiple ways to compile the actor, the easiest and quickest of which is using the <a href="https://hylianmodding.com/?p=217">Custom Actor Toolkit</a>. Download the tool, extract it and run.

CAT can compile actors for ZZRTL and ZZRT projects, as well as ROMs. Below are instructions on how to insert the actor into a ROM: 

1. Select Help->Download z64hdr.
2. Select File->Load ROM and select the Master Quest Debug ROM.
3. Select Import overlay and select the `CustomActorToolkit.c` file from the actor folder.
4. Select the actor ID to use, for example 3 (which is blank in the original game).
5. Check Use z64hdr and then click Compile nOVL. There should be a message stating that the compilation was successful in the terminal.
6. Click Find Empty Space and then Inject to ROM

Note: You can make the actor smaller by going into Settings->Change C compile flags and changing -O1 into -Os

### Debugging switches
Some debugging features can be enabled by changing the definitions in the code. To edit them, go into the `CustomActorToolkit.c` file and change their defined value - 0 means that the functionality is disabled, and 1 means that it is enabled.

The switches consist of:
* DIRECT_ROM_LOAD - Makes it so that the actor definition file is not loaded in as an object, and instead read directly from the ROM, which saves
an object slot as well as some RAM. Off by default, because **the actor definition file needs to stay decompressed for this to work**.
* ZZROMTOOL - A legacy switch for ZZROMTOOL compatibililty. Needs to be enabled only if DIRECT_ROM_LOAD is also enabled.
* COLLISION_VIEWER - Enables the in-game collision viewer if the _Draw collision (DEBUG)_ checkbox is checked in the GUI. On by default.
* DEBUG_STRUCT - Required to be on for any of the below switches to work.
* LOGGING - Makes the actor report things to the IS64 debugout. Use <a href="https://github.com/Dragorn421/IS64-logging">this to see those logs.
* EXDLIST_EDITOR - If enabled, and the actor X rotation is set to 2, enables an <a href="https://www.youtube.com/watch?v=q5mJbfmSnFo">in-game exdlist editor</a> for easy positioning.
* LOG_VERSION - Writes the actor version to screen if the actor X rotation is set to 1.

## Creating an actor settings file
To create a new actor settings file, simply go into the _File_ menu and select _New_.
Each actor settings file can contain multiple actors, each doing completely separate things and loading entirely separate files.

Each actor has their own NPC ID assigned, which can be seen to the left of their name:

![image](https://user-images.githubusercontent.com/43761362/172626607-7022da63-9b49-4e6a-9c04-0d9f0325fbad.png)

To save the file for further editing use the _File->Save_/_File->Save as..._ commands.
To save the file into the game-ready format, use the _File->Save binary..._ command. This is the file that should be imported into the game, into a free object slot.

There are many ways to import the file into the game. Detailed below is how it's done in CAT:

* Select the Objects tab.
* Click Import ZOBJ and select the file you got from NPC Maker.
* Select the object number, for example 3A (which is blank in the original game).
* Click Find empty space
* Click Inject to ROM

## Adding the actor to the game

Using your scene editing tool, add the actor to the scene (ID depends into which slot the actor was compiled into - for example, the above instructions on how to compile the actor chose slot 3). Fill out its data as follows:

* "Variable" should be set to the object slot the NPC Maker zobj was imported as.
* "Z Rotation" should be the NPC ID from NPC Maker.
* Optional: "X Rotation" can be set to 1 to log the actor version to screen and 2 to enable the external dlist editor. These features must be first enabled, however. See the _Debugging switches_ section for more details.

# The GUI

This section describes the fields found in the NPC Maker GUI.

## General Data Tab

This tab is used to define the general actor appearance.

![image](https://user-images.githubusercontent.com/43761362/172628432-62f9ccd9-f00d-4c10-8131-d840f81933a0.png)

* NPC Name - A reference name for the actor. This can be set to whatever, but it's good to keep things tidy.
* Object ID - The main object ID to load for the actor. This object is loaded into memory automatically when the actor is spawned - it doesn't need to be added to the scene object list. Click the `List` button to view a list of retail objects.
* Hierarchy/Skeleton - Offset into the object ID where the model skeleton is found. You can find this out by using <a href="https://github.com/skawo/Z64Utils">Z64Utils</a> or the OoT decompilation.
* Draw type - Selects the function to use for drawing the skeleton. Generally, most models use the "Matrix, full opacity" mode. Some older models use Non-Matrix, and horses in particular use the Skin hierarchy type. If your model is setup to change their opacity, and you wish for this to be the case, you should select the "transparency-enabled" modes. If unsure what to select, just try each option and see what works best.
* Animation type - Should only be changed for Link hierarchy models.
* Model draw offset - Each of the spin boxes corresponds to an axis: X, Y, Z, in that order. Changes where the model is drawn relative to the actor placement. 
* Scale - The model's size. Applies to all three axis.
* Opacity - Model transparency. Lower = more transculent. Note that the model needs to be specially prepared for this to work.
* Global environment color - The environment color set before the model is drawn. Environment colours are used for things like colouring Link's tunic.
If disabled, the environment color is set to white. Double click this window to open a color picker.

### Animation definitions table
This is used to define the animations for the NPC. By default, three animations are added: _Idle_, _Walking_ and _Attacked_. These animations cannot be removed, because their slots are used by the actor's internal logic. This doesn't mean that each NPC must fill them out - if your NPC doesn't move, then the walking animation may just stay blank.

* Purpose - The name for the animation. This name is then used to reference the animation in the scripts.
* Offset - The offset into the object file where the animation header is found. You can find this out by using <a href="https://github.com/skawo/Z64Utils">Z64Utils</a> or the OoT decompilation.
* Start frame - The frame the animation is supposed to start at.
* End frame - The frame the animation is supposed to end at. If set to 255, then the actor will automatically find the last frame of the animation.
* Speed - The speed the animation is supposed to play at.
* Object - The object to load the animation from. If set to -1, then the main actor object is used. Link animations do not support this - they are always loaded from the `link_animetion` file.

### Limb colors table
This is used to set the environment color separately for each limb. For example, you can make it so that the NPC's shirt and pants are coloured differently.

* Start limb - The limb ID to set the environment color on. The color then persists for all further limbs, unless another entry on this list sets it to something else.
* Color - Double click this cell to open a color picker.

## Extra Data Tab

This tab is used to define additional models and textures.

![image](https://user-images.githubusercontent.com/43761362/173415176-afb1ccfe-c01b-4cf1-8377-2bb43928704f.png)

### Extra display lists table
Used to define additional display lists. Can be used to make the NPC hold props, switch parts of their model, disable parts of the model, and draw display lists in general. To make it easier to set the translation and rotation values, an in-game editor can be enabled by recompiling the actor with the EXDLIST_EDITOR flag set to 1 and setting the actor's X Rotation to 2.

  1. Purpose - The name of the entry. Used later in scripts to refer to an entry.
  2. Color - The environment color to set while drawing this display lists. After being drawn, the color is reset to what it was before. Double click this cell to open a color picker.
  3. Offset - Offset into the specified object to where the display list is defined.
  4. X,Y,Z Transl. - Position offset for the display list. 
  5. X,Y,Z Rot. - Rotation offset for the display list.
  6. Scale - Scale for the display list. Display lists inherit the scale of the limb they're attached to - if your main actor has scale of 0.01, setting this scale to 0.01 as well will result in the display list being drawn at 0.0001 scale.
  7. Limb - The limb of the main actor's object to attach this display list to. If set to -1, the display list is drawn relative to the actor position. If set to -2, the display list is drawn at absolute level coordinates. If set to -3, the display list is drawn directly in front of the camera.
  8. Object ID - Object to use for this display list. This object is loaded into memory automatically when the actor is spawned - it doesn't need to be added to the scene object list. You can double click this field for a list of available objects. <br>
If set to -1, the main actor object is used. If set to -2, no object is used, and the offset is instead used as a direct offset into RAM.
  9. Show type - How the display list should be drawn. "Not visible" - display list is not drawn. "_Replaces limb_" - The display list attached to the main object's model's specified limb is not drawn, and this one is drawn instead. "_With limb_" - Both the original display list and the one specified in this list are drawn. "_In skeleton_" - Like "_replaces limb_", but the display list is drawn as part of the original skeleton. This can be used as a way to create a "handle" to control specific limbs from the scripts.

### Segments data table
Typically used to define extra textures for facial expressions, blinking, etc. N64 models can specify that a certain texture is found inside virtual memory (a segment). Setting the segment to point to the texture's location in physical memory causes that texture to be drawn.<br><br>
Initially, the segment is always set to the first entry in this list. Blinking and talking animations are supported automatically. The selected segment data entry can also be changed with the use of scripts.

  1. Name - Name for this entry. Used later in scripts to refer to an entry.
  2. Offset - Offset into the specified object to the place where the display list is defined.
  3. Object ID - Object to use for this entry. This object is loaded into memory automatically when the actor is spawned - it doesn't need to be added to the scene object list. You can double click this field for a list of available objects. <br>
If set to -1, the main actor object is used. If set to -2, no object is used, and the offset is instead used as a direct offset into RAM. If set to -4, the offset is ignored, and the segment is set to a display list that enables transparency in models setup for it (see, for instance, the [Re-Dead Actor](https://github.com/zeldaret/oot/blob/b0bfa9eb692636663d3871a5d0731750ab6dab55/src/overlays/actors/ovl_En_Rd/z_en_rd.c#L968)). If set to -5, the offset is ignored, and the segment is set to an "end display list" command.

* Blinking / Talking segment - Used to select which segment's textures should be used for blinking and talking. 
* Blinking / Talking frames between - Used to select how often the blinking/talking textures should update.
* Blinking / Talking pattern - Used to specify the order of textures to use for blinking and talking. Should take the form of a comma-separated list of segment data entry names, e.g `Eyes_1,Eyes_2,Eyes_3`

## Behavior Tab

This tab is used to define the general actor behavior.

![image](https://user-images.githubusercontent.com/43761362/173415206-7f936cef-c963-4edb-b005-84340413db36.png)

* Look at Link type - Decides how the NPC will respond to Link moving around them.
  1. Body - Makes the entire NPC turn their whole model to look at Link,
  2. Head - Makes the NPC move the limb chosen in the "Head" section below to look at Link,
  3. Waist - Makes the NPC move the limb chosen in the "Waist" section below to look at Link,
  4. Head and Waist - Makes the NPC move both the limbs chosen in the sections below. Waist is moved less than the head to make the action look natural.
* Head/Waist section - Decides which limb and at which axes the limbs are moved for the "Look at Link type" setting above.
* Degrees Horizontally/Degrees vertically - Decided how much each limb will move for the "Look at Link type" setting above.
* Offset - Normally, the NPC tracks Link's head position. This can be used to adjust this position. Each numeric box corresponds to an axis: X, Y, Z, in that order.
<br><br>
* Draws shadow - Causes the NPC to draw a shadow underneath it.
* Radius - The radius of the drawn shadow.
<br><br>
* Has collision - Causes the NPC to have collision. NPC Maker NPCs all have cyllindrical collisions.
* Radius - The radius of the collision cyllinder.
* Height - The height of the collision cyllinder.
* Y Offset - The vertical position offset of the collision cyllinder (negative values push the cyllinder down, positive ones upward).
* Mass - Decides whether the NPC can be displaced by the player and other NPCs by being pushed. Mass of 254 is the default, and makes the NPC only be pushed by objects with mass of 255. NPC with mass of 255 cannot be pushed by anything. Sometimes, having a lower mass is beneficial in case NPC collisions can occur.
<br><br>
* Movement type - Decides which movement style the NPC should use.
  1. Roam - Makes the NPC walk around randomly. "Movement distance" defines the maximum distance the NPC can move by at once. "Roam Max dist" defines the radius of the circle the NPC can move in. If the NPC gets to the edge of this radius, their next move will angle them towards the middle of the circle. "Movement delay" is the time between each movement. If movement delay is set to 0, then the time between each move will be random.
  2. Follow - Makes the NPC walk towards Link. "Movement distance" defines the distance the NPC will stop at away from Link.
  3. Run away - Makes the NPC walk away from Link. The NPC will start walking away once Link gets within 3x their collision radius. "Movement distance" defines how far they will move away.
  4. Path - Makes the NPC follow a path. "Path ID" decides which path the NPC will take. "Loop start" and "Loop end node" fields define loop nodes - if you want the NPC to move infinitely, upon setting these and checking "Loop", once the NPC reaches the "loop end node", it will move towards the "loop start" one and keep moving from there. If "Loop" is not checked, these define the start and end nodes on the path. "Movement delay" field defines the delay taken between each loop - if set, the NPC will pause on the "loop end" node. 
  5. Timed path - Makes the NPC follow a path, but when the movement starts and the movement speed is directly defined by the "Path start" and "Path end time" fields. The NPC will follow this path every single day.
* Smoothing constant - attempts to make the NPC curve its path smoothly between nodes to appear more natural. If set to negative values, the NPC will follow the path exactly. The higher the value, the more smoothing is applied. **Too- high smoothing may make the NPC move in a circle.**
* Gravity force - the downward movement applied to the NPC, i.e how fast the NPC will fall if placed in mid air. Gravity doesn't apply if the NPC has no collision, to prevent falling through the floor.
* Ignore Y node axis - checking this makes the NPC follow the level's collision instead of adhering strictly to the path node placement, allowing for easier placement of the nodes.
<br><br>
* Targettable - Makes the NPC possible to be targetted.
* Target limb - Which NPC's limb should be targetted.
* Talk/trade radius - radius of the circle away from the NPC in which Link's A button command changes to "Speak" or "Pick up" if appropriate script functions (``TALK, TRADE, PICKUP``) are used.
* Target distance - Defines how far the NPC may be targetted from. 
* Offset - Normally, the targetting reticle falls directly onto the selected NPC's limb's base position. These fields can be used to offset that position - each number box corresponds to axis X, Y, Z, in that order.
<br><br>
* Cutscene slot - If a cutscene is started, the NPC will follow the actions defined for this slot. Below is a screenshot from SharpOcarina with a cutscene action defined for slot 4, during which the NPC will use its fifth defined animation.
![image](https://user-images.githubusercontent.com/43761362/173250374-28aeaf22-c366-41ad-85d1-1181cff55071.png)
* NPC To Ride - If set, the NPC's movement will be sychronized with another NPC Maker NPC. If either NPC is attacked, both will react. If either NPC is talked to, both will stop. Can be used to create NPCs riding horses.
* Scripts variables - The amount of script variables to allocate. See the scripts section for more details.
* Scripts float variables - The amount of script floating point variables to allocate. See the scripts section for more details.
<br><br>
* Update even out of camera - the NPC will not despawn when it goes out of camera, preserving its position and state no matter where in the level you are.
* Draw even out of camera - the NPC will continue to draw when it goes out of camera. This can be used for NPCs you're meant to see from very far apart, but is taxing on the hardware.
* Presses switches - the NPC will depress floor switches if it walks over them.
* Affected by Lens of Truth - the NPC will become visible only if the Lens of Truth is used or vice-versa if the appropriate setting is set for the scene.
* Draw collision (DEBUG) - If the COLLISION_VIEWER debug switch was set to 1 when the NPC was compiled (as it is by default), this will make the game draw the collision cyllinder defined for the NPC. This can be used to adjust your collision to it matches the NPC closely.
* Opens doors if they're on path - If the NPC gets near a door when moving, it will swing open.
* Fade out if player far away - Reproduces the fading effect used by the Kokiri NPCs. The NPC will fade once the player gets 500 units away from it. Note that for this to work, the NPC must be using a model properly set up for variable transparency and use the "Transparency-enabled" draw mode. 
* Just run script - The NPC doesn't perform any of its functions apart from the ones defined by the scripts.
* Invisible - The NPC is not drawn.
* Exist in all rooms - The NPC will persist on room changes.
<br><br>
* React if attacked - If an attack is directed at the NPC, it will play its "Attacked" animation. Note that, by default, all attacks trigger this. If you need a specific attack to trigger a reaction, scripts must be used. See ``IF ATTACKED_BY``.
* Sound effect - The sound to play upon being attacked.
* Hit effect - The particle effect to show once the NPC is attacked.
<br><br>
* Generate light - Makes a circle of light appear. Can be used if the NPC is meant to hold lamps, etc. The light will illuminate nearby actors.
* Color - Color of the generated light. Double click this button to open a color picker.
* Glow - Makes the circle of light shimmer instead of staying constant.
* Radius - Size of the generated light.
* Limb - The limb to draw the circle of light at.
* Offset - Normally, the circle of light is drawn exactly at the chosen limb's base position. This can be used to adjust that position. Each of the number boxes corresponds to an axis - X, Y, Z, in that order.

## Messages Tab

Used to define the textboxes the NPC can display. The controls for adding and removing messages should be self-explanatory - used the "Add" and "Delete" buttons below the message list. A preview of the messages is displayed below the editing field. You can change the font used for the message by putting `font.font_static` and `font.width_table` files extracted from the game into the same folder as the NPC Maker executable.

![image](https://user-images.githubusercontent.com/43761362/173414201-ae399dc1-271f-4812-9db2-d8c4845b8bb7.png)

* Box type - Changes the message background.
* Position - Changes the message positioning on the screen.

Special tags are used for extra message functions, such as playing sounds, setting message color, etc. You can find all the tags by right clicking the editable message field. Click the desired tag to insert it into the message.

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





