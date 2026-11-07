<p align="center"><i>This page was derived from the Niotso Wiki, which as of writing this is offline.</i></p>

# SimAntics

SimAntics is a [CISC](http://en.wikipedia.org/wiki/Complex_instruction_set_computing) bytecode language which powers the objects in The Sims, The Sims 2 and The Sims Online. 

Development of SimAntics was coordinated by Jamie Doornbos with the help of Patrick J. Barrett III and Don Hopkins.

### Related Reading Topics

Please see the following topics for more information on SimAntics, especially in games that aren't related to this project:

For The Sims 2, you can visit: [The Sims Wiki](https://modthesims.info/wiki.php?title=SimAntics)

SimAntics Wikidot: [SimAntics Wiki](https://simantics.wikidot.com/wiki:primitives)

# Edith

<img align="right" width="300" alt="image" src="https://github.com/user-attachments/assets/d19f2108-de5a-412c-9090-289358c0e853" />

Objects for the game were programmed in an assembly intermediary of SimAntics using a developer tool called Edith, which is named after the first character produced for the game, Edith Bunker, and also stands for Edit Hierarchies or Edit House. The tool employs a box-and-arrow tree layout, in which each box describes an instruction and then points to one or more other boxes to direct control flow. This layout was designed and executed by Jamie Doornbos. The workspace was saved as metadata with the objects and was normally stripped before release; the NPCs, however, did not have their workspaces stripped, and they can be read along with their comments by the 3rd-party clone of Edith called [Codex](http://niotso.org/Codex.zip).

Along with providing a tool editing interface, Edith allowed the programmer to load the Edith window alongside the game to immediately test newly created objects; thus, the E key was the "Edit House" command.

Edith was not officially released outside of Maxis but was demonstrated in short videos by Don Hopkins, which can be found on [the Movies section](http://www.donhopkins.com/home/movies/) of [his website](http://www.donhopkins.com/), specifically, in this order:

1. [The Sims Pie Menus (Edith demonstration)](http://www.donhopkins.com/home/movies/TheSimsPieMenus.mov) (47.1MB / 49,471,706 bytes)
2. [Free The Sims Demo](http://www.donhopkins.com/home/movies/FreeTheSimsDemo.mov) (7.94MB / 8,329,392 bytes)
3. [Transmogrifier Demo](http://www.donhopkins.com/home/movies/TransmogrifierDemo.mov) (5.23MB / 5,493,860 bytes)
4. [Object Exporter Demo](www.donhopkins.com/home/movies/ObjectExporterDemo.mov) (0.97MB / 1,026,770 bytes)
5. [Person Exporter Demo](http://www.donhopkins.com/home/movies/PersonExporterDemo.mov) (1.50MB / 1,578,455 bytes)

These videos were batch-uploaded by Don Hopkins on Sun, 01 Feb 2004 09:04:21 GMT according to the Last-Modified header of the files, although it seems they were recorded in 2000.

EA also allowed a computer science class taught by Kenneth D. Forbus at Northwestern University in May 2001 and May 2002 to use Edith as part of their curriculum, but no students ever saved the software. Some documents were provided to the public describing the virtual machine:

1. [Under the hood of The Sims](http://www.cs.northwestern.edu/~forbus/c95-gd/lectures/)
2. [Programming Objects in The Sims](http://www.qrg.northwestern.edu/papers/Files/Programming_Objects_in_The_Sims.pdf) (1.31MB / 1,383,488 bytes)

The text strings used in the GUI for Edith are shipped with the game in both The Sims 1 and The Sims Online in a file named behavior.iff. Numerical constants as well can be found in the [OTF](http://wiki.niotso.org/OTF) files in the globals folder as well as the C++ headers located in the UIGraphics folder of both games.

## Leak

Edith has been known since early 2012 to have been leaked in the final version of EA-Land. On December 22, 2012, a patch was released by Fatbag which launches Edith instead of the game. The patch can be downloaded here (please keep a copy of the entire original, unmodified game in a separate folder):

1. [Edith.bps](https://web.archive.org/web/20250226101248/http://niotso.org/files/Edith.bps)
2. [Patch tool](https://web.archive.org/web/20250226101248/http://byuu.org/programming/beat/)

Note that certain features, such as spawning new instances of objects on a lot and debugging them, are inactive without a working game lot.

### The Sims Online: Pre-Alpha

In the **Pre-Alpha version of The Sims Online** (which was leaked on February 18, 2014), Edith can be launched through the use of the "edith" cheat. The cheat prompt can opened through Ctrl+Shift+C (like in The Sims 1) once you are logged in. Unlike The Sims 1, you must first authorize yourself to use cheats by entering the password `FullOpt` (case-insensitive) as a cheat into the cheat prompt. The protocol changes necessary to log in and enter Select-A-Sim in Pre-Alpha were determined on March 20th, 2014 and published in the [Maxis Protocol](https://github.com/JDrocks450/nio2so/wiki/The-Sims-Online-%E2%80%90-Maxis-Protocol) article. The game can be forced into lot mode by starting with the command line option "-NoNetwork", however the simulation will be frozen. The complete list of arguments (as determined by the argument comparisons performed at TSOClient_base+0x9f6b in Pre-Alpha) is:

`nosound UseDBHostLayer lUKEnglish lFrench lGerman lItalian lSpanish lDutch lDanish lSwedish lNorwegian lFinnish lHebrew lRussian lPortuguese lJapanese lPolish lSimplifiedChinese lTraditionalChinese lThai lKorean lUSEnglish f r1024x768 3dhardware skip_memcheck skip_verify testmusic tuning_obj_depreciation skip_intro software_intro no_thread_init record replay nonetwork debug_objects rebuild_catalog non_us_locale show_init_progress soundguys no_autosave TestWindow factory`

_NoNetwork works in every version of the game in our possession until the New & Improved US boxed version (Version: 1.1097.1.0)._

# Primitives

In SimAntics, the opcode of an instruction can either refer to a built-in command, known as a primitive, or to a subroutine. The subroutines can be privates (belong to the object) semiglobals or globals. A private will have an opcode >= 4096 and a private will have an opcode >= 256.

Instructions are executed synchronously within the thread until something yields the thread, an error is fired or the stack becomes empty. An example of this is the Animate Sim primitive. In the behaviours found in the game, this primitive often has a loopback on the false branch which points back to itself. The primitive returns true if the animation is complete and false if it is not. The false then loops back to the Animate Sim primitive to run the next frame. If this code was executed synchronously no animations would ever be observed. Therefore some primitives yield the thread.

You can think of primitives as having the following return values. GOTO_TRUE, GOTO_FALSE, ERROR, GOTO_TRUE_YIELD, GOTO_FALSE_YIELD.

**The documentation below for primitives and their operands is correct for The Sims Online. The Sims 1 operands may be slightly different.**

| Did you know? |
| --- |
| The descriptions of each Primitive are taken from Pre-Alpha Edith's Edit Primitive Dialog. For specific implementation information, like OpCodes, you can refer to the Wiki linked above. |

## 0 - Sleep

Changes the current virtual thread's state to sleeping. Operand 4 and 5 (5 and 6 if counting from 1) contains the number of ticks to sleep for.

## 1 - Generic Sims Online Call

**Documentation for Pre-Alpha only. Descriptions taken from Edith except in Italics.**

Call the simulation function _(Calls a function implemented in the executable)_

### House Tutorial Complete

Clears the tutorial flag and saves so that the house may now be continued by the user.

### Swap My and Stack Object's Slots

Place Me into Stack Object's slot and Stack Object into my slot. Stack Object and Me must both be sims.

### Set Action Icon to Stack Object

Set the icon of my current action to the Stack Object's thumbnail.

### DO NOT USE!

_This maps to the restore centered camera function. It appears in the Pre-Alpha version, this should not be used._

If the center function was used recently, centers the main game view to where it was before that call.

### Add to Family

Adds the neighbor with id in stack object to the current family.

### Combine Assets of Family in Temp 0

Adds the net worth of the family in Temp 0 to the current family.

### Remove from Family

Removes the neighbor specified in the stack object from the current family.

### Depracated - Make New Neighbor

_Spelling mistakes present in Edith._

No longer implemented. Tree error. Make a copy of the neighbor id in the stack object. New neighbor id is also returned in the stack object.

### Family Tutorial Complete

Marks the family tutorial as being finishes.

_Spelling mistake present in Edith._

### Architecture Tutorial Complete

Marks the architecture tutorial as completed.

### Disable Build Buy

Temporarily disables the build and buy buttons in the user interface. Only to be used in special situations. 

### Enable Build Buy

After the disable call has been made, re-enables the build and buy buttons in the user interface. Only to be used in special situations.

### Get Distance to Camera in Temp 0

For the stack object, computes the integer that in temp 0 that varies increasingly the further the object is from the camera.

### Abort Interactions

Aborts all interactions associated with the stack object.

### House Radio Station := Temp 0

Sets the global house radio station to the number provided in temp 0.

### My Routing Footprint := Temp 0

Sets the footprint extension of me to the value in temp 0

### Change Normal Outfit

Changes the normal suit of the person to the next available suit.

### Get Interaction Result

Returns True for good, False for Bad.

### Set Interaction Result

Not implemented yet.

### Do I Own This Object?

Checks to see if ME is the Stack Object's Owner.

|**Notes:**|
|---|
|This is used in various objects, even the Garden Gnome! It will check if you're the owner of the object for the `Kick` interaction to be available.|

### Does the Local Machine Sim Own Me?

_Blank._

|**Notes:**|
|---|
|Only script its referenced by: `teleporter:update my color` has it be unreachable.|

### Make Me Stack Object's Owner

_Blank._

### Get Permissions

Returns in Temp 0 the per-instance permissions bitmask for stack object interaction (index in Temp 0)

|**Notes:**|
|---|
|Permissions are used by **fridges**, **signs** to control Visitors, Roommates and Employees individual permissions around use of this object.|

### Set Permissions

Set or Create per-instance permissions bitmask for stack object interaction (index in Temp 0, permissions in Temp 1) 

### Ask Stack Object to be Roommate

Sends request for the Stack Object Person (SOP) to move in. This will clear Temp 0 of SOP. The Edith tree must poll Temp 0 for a positive or negative response. Positive indicates move in. Negative indicates no move in. 

|**Notes:**|
|---|
|This appears to be fully implemented in Pre-Alpha.|

### Leave Lot

Invokes the 'Leave Lot' protocols.

### Am I Host?

This is a temporary, we found it in the list.

_This is never referenced anywhere... also no idea why this description is here._

### Kickout Roommate

Attempt to kick out a roommate. 

### Kickout Visitor

Kickout Visitor

### Stack Object Owner ID

Returns the stack object's owner id in temp 0

### Create Cheat Neighbor

_Blank._

|**Notes:**|
|---|
| This is referenced by `devcheats:interaction - duplicate avatar:0` which appears to be the `AddPerson` cheat. It clones your avatar, but cannot copy a cheat neighbor. You can only copy an original Avatar. You can then use `AS` to advance to the next cheat neighbor.|

## 2 - Expression

Performs a logical or mathematical expression. The operator value describes what type of expression to perform and the other values determine the left and right hand side of the expression.

Operand:

<table>
  <thead>
    <tr>
      <th align="left">Offset:</th>
      <th align="center">0</th>
      <th align="center">1</th>
      <th align="center">2</th>
      <th align="center">3</th>
      <th align="center">4</th>
      <th align="center">5</th>
      <th align="center">6</th>
      <th align="center">7</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td ><b>Meaning:</b></td>
      <td colspan="2" align="center">LhsData</td>
      <td colspan="2" align="center">RhsData</td>
      <td align="center">IsSigned</td>
      <td align="center">Operator</td>
      <td align="center">LhsOwner</td>
      <td align="center">RhsOwner</td>
    </tr>
  </tbody>
</table>


The lhsdata, lhsowner, rhsdata and rhsowner are scopes as described here. Possible values for operator:

<table >
    <tbody>
        <tr>
            <th> id
            </th>
            <th> name
            </th>
            <th> notes
            </th>
        </tr>
        <tr>
            <td> 0
            </td>
            <td> &gt;
            </td>
            <td></td>
        </tr>
        <tr>
            <td> 1
            </td>
            <td> &lt;
            </td>
            <td></td>
        </tr>
        <tr>
            <td> 2
            </td>
            <td> ==
            </td>
            <td></td>
        </tr>
        <tr>
            <td> 3
            </td>
            <td> +=
            </td>
            <td></td>
        </tr>
        <tr>
            <td> 4
            </td>
            <td> -=
            </td>
            <td></td>
        </tr>
        <tr>
            <td> 5
            </td>
            <td> =
            </td>
            <td></td>
        </tr>
        <tr>
            <td> 6
            </td>
            <td> *=
            </td>
            <td></td>
        </tr>
        <tr>
            <td> 7
            </td>
            <td> /=
            </td>
            <td></td>
        </tr>
        <tr>
            <td> 8
            </td>
            <td> IsFlagSet
            </td>
            <td></td>
        </tr>
        <tr>
            <td> 9
            </td>
            <td> SetFlag
            </td>
            <td></td>
        </tr>
        <tr>
            <td> 10
            </td>
            <td> ClearFlag
            </td>
            <td></td>
        </tr>
        <tr>
            <td> 11
            </td>
            <td> ++ then &lt;
            </td>
            <td></td>
        </tr>
        <tr>
            <td> 12
            </td>
            <td>&nbsp;%=
            </td>
            <td></td>
        </tr>
        <tr>
            <td> 13
            </td>
            <td> &amp;=
            </td>
            <td></td>
        </tr>
        <tr>
            <td> 14
            </td>
            <td> &gt;=
            </td>
            <td></td>
        </tr>
        <tr>
            <td> 15
            </td>
            <td> &lt;=
            </td>
            <td></td>
        </tr>
        <tr>
            <td> 16
            </td>
            <td>&nbsp;!=
            </td>
            <td></td>
        </tr>
        <tr>
            <td> 17
            </td>
            <td> -- then &gt;
            </td>
            <td></td>
        </tr>
        <tr>
            <td> 18
            </td>
            <td> Push
            </td>
            <td></td>
        </tr>
        <tr>
            <td> 19
            </td>
            <td> Pop
            </td>
            <td></td>
        </tr>
    </tbody>
</table>

## 3 - Report Metric
## 4 - grab

Grab attempts to 'pick-up' the stack object, putting it in the target object field. Someday we will need two target slots so people can use both hands.

## 5 - drop

`Drop attempts to place the target object on an adjacent tile, starting in front.`

## 6 - Change Suit/Accessory
## 7 - Refresh

Mark an object to be redrawn or have the lighting map of its room updated.

Update: (`my` or `stack object's`) `graphic`, `lighting contribution` or `room score contribution`

## 8 - Random Number

Generates a random number from 0 (inclusive) to less than a given value from various sources including a literal value.

You can put this value into various places including temp 0.

## 9 - burn
## 10 - Sims1.0 tutorial

This primitive isn't used in any of the behaviors found in The Sims Online.

## 11 - Get Distance To
## 12 - Get Direction To
## 13 - Push Interaction
## 14 - Find Best Object for Function
## 15 - Break Point
## 16 - Find Location For
## 17 - idle for input

Changes the current virtual thread's state to idle. Operand 4 and 5 (5 and 6 if counting from 1) contains the number of ticks to idle for, and if operand 6 and 7 (7 and 8 if counting from 1) are non-zero, this state is interruptable (meaning that a new function can be invoked on the stack at any time).

## 18 - Remove Object Instance
## 19 - make new character
## 20 - Run Functional Tree
## 21 - show string
## 22 - look towards
## 23 - Play Sound Event
## 24 - old relationship
## 25 - Transfer Funds
## 26 - Relationship
## 27 - Go To Relative Position

Goto the stack object and stand `[Position]` it.

Face `[Direction]`

### With these flags:

`Call Failure Tree`

`Require Same Altitude`

### `[Position]` Options

* On top of (Route directly onto the object tile)
* Anywhere near (Route to any open adjacent tile)
* In front of
* Front and to the right of
* To the right of
* Behind and to the right of
* Behind
* Behind and to the left of
* To the left of
* In front and to the left of

### `[Direction]` Options

* Facing
* Any direction
* Same direction
* 45° right of same direction
* 90° right of the same direction
* 45° left of opposing direction
* Opposing direction
* 45° right of opposing direction
* 90° right of opposing direction
* 45° left of same direction

## 28 - Run Tree by Name
## 29 - Set Motive Change
## 30 - Syslog
## 31 - Set to Next
## 32 - Test Object Type
## 33 - find 5 worst motives
## 34 - ui effect
## 35 - Special Effect
## 36 - Dialog - Private Strings
## 37 - Test Sim Interacting With
## 38 - Dialog - Global Strings
## 39 - Dialog - Semi-Global Strings
## 40 - OnlineJobsCall
## 41 - Set Balloon/Headline
## 42 - Create New Object Instance
## 43 - drop onto
## 44 - Animate Sim
## 45 - Go To Routing Slot
## 46 - Snap
## 47 - reach
## 48 - Stop ALL Sounds
## 49 - Notify the Stack Object out of Idle
## 50 - Add/Change the Action String
## 51 - prim 51 - (used in Sims 2.0)

This primitive isn't used in any of the behaviors found in The Sims Online.

## 52 - prim 52 - (used in Sims 2.0)

This primitive isn't used in any of the behaviors found in The Sims Online.

## 53 - prim 53 - (used in Sims 2.0)

This primitive isn't used in any of the behaviors found in The Sims Online.

## 54 - prim 54 - (used in Sims 2.0)

This primitive isn't used in any of the behaviors found in The Sims Online.

## 55 - Sync Field
## 56 - Ownership
## 57 - Start Persistant Dialog
## 58 - End Persistant Dialog
## 59 - Update Persistant Dialog
## 60 - Poll Persistant Dialog
## 61 - Send Maxis Letter
## 62 - Invoke Plugin
## 63 - Get Terrain Info
## 64 - Leave Lot and Goto
## 65 - Find Best Action
## 66 - Set Dynamic Object Name
## 67 - Inventory Operations