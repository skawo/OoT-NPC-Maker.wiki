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