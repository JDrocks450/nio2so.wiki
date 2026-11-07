<p align="center"><i>This page was derived from the Niotso Wiki, which as of writing this is offline.</i></p>

# SimAntics

SimAntics is a [CISC](http://en.wikipedia.org/wiki/Complex_instruction_set_computing) bytecode language which powers the objects in The Sims, The Sims 2 and The Sims Online. 

Development of SimAntics was coordinated by Jamie Doornbos with the help of Patrick J. Barrett III and Don Hopkins.

### Related Reading Topics

Please see the following topics for more information on SimAntics, especially in games that aren't related to this project:

For The Sims 2, you visit: [The Sims Wiki](https://modthesims.info/wiki.php?title=SimAntics)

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