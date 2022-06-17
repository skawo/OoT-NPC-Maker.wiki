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