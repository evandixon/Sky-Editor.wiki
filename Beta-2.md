Sky Editor Beta 2 is a beta build of Sky Editor, designed to demonstrate its ROM Hacking abilities. Since the Alpha releases, the core of ROM Projects has been rewritten to improve stability and maintainability.

This is (as the name implies) the first of the betas.  Many features not described on this page may be unstable or incomplete.  That being said, if you find an unstable or incomplete feature, reporting it shows people want it, and therefore it will likely be fixed sooner than later.

Release Page: https://github.com/evandixon/Sky-Editor/releases/tag/v4.0.1.0b2

[http://images.uniquegeeks.net/SkyEditor/2016-02-16.png Screenshot]

== Requirements ==
* The .Net Framework 4.6
* Java, if you want to use the Script and Language mod for PSMD and PMD: GTI (see below).
* Visual C++ Redistributable for Visual Studio 2013 for ctrtool.

== Usage Tutorial ==
To run Sky Editor in the first place:

# Download Beta 2
# Unblock the zip file (Right-click -> Properties -> General -> Security -> Unblock)
# Run SkyEditor.exe

To create a ROM Hack Project:

# File -> New Solution
# Call it something directory safe (no question marks, exclamation points, etc.  Spaces are fine)
# Choose "DS Mod Solution" as the Type.
# Choose a directory to store the solution.  A directory with the same name as the solution will be made inside this.
# Once the solution has been created, you'll see two projects in Solution Explorer: BaseRom and ModPack.  Right-click BaseRom and choose "Add Existing File".  Supported formats are *.nds, *.3ds, and *.cxi.
# Wait for the file to finish copying, and for ndstool or ctrtool to finish extracting the contents.
# Just to be safe, use File -> Save Solution.  This will prevent you from having to repeat everything up until this point if there's a problem.
# Right click the Solution node in Solution Explorer, and select Create Project.
# Choose a mod type (detailed below), and wait for things to finish loading.
# Make appropriate changes.
# Right-click the ModPack project, and choose properties.  Here you can set details for your ModPack.  If you chose a 3DS ROM, you can also choose which outputs you want to build to: 3DS and HANS.  If you used Braindump to get your base rom, you should not check 3DS, and instead check HANS.
# The Short Name property in the previous step controls what the romfs and code files in Hans will be called.  I haven't found any ''rules'' described anywhere for naming, so I recommend having this somewhat short (9 characters works, I don't know about more).
# (Optional) Put a file called Modpack.smdh into the /{SolutionName}/ModPack/ directory, located wherever you chose in step 4.  This will be shown in the Homebrew Launcher if you chose "Build Hans".  If you do not have a smdh file you want to use, you can copy /{SolutionName}/BaseRom/Raw Files/exefs/icon.bin.  If you do not do this step, the homebrew launcher shortcut will just show that it launches Hans.
# Use the Solution -> Build menu item, and wait for loading to complete.
# When everything's finished, use Windows Explorer to browse to the directory you chose in step 4.  Look in /{SolutionName}/ModPack/Output for the files that were just built.  The .zip file is a redistributable ROM patcher (see below for permissions).  If you chose "Build 3DS", you'll see a Gateway compatible .3DS file, which can also be converted to .CIA with external tools.  If you chose "Build HANS", you'll see a folder called Hans SD.  The contents of Hans SD can be copied to the root of your SD card.
# If you used a NDS ROM, click the ModPack project in Solution Explorer, and you can use the Project -> Run menu item to run the output in DeSmuMe.
# To open an existing solution, use File -> Open -> Open (Auto-Detect File Type), and browse to the *.skysln file.

== Supported Mod Types ==
There are a few mod types that come with this version of Sky Editor:
* Generic Mod
** This is the core of all mods.  Use this mod if you want to change an unsupported file type, or use an external program to edit things.  Take care not to change any files in the BaseRom project, or the build output will be invalid, and will almost certainly not run.
** Works for all NDS and 3DS games.
* Script and Language Mod (For PSMD and PMD: GTI)
** Decompiles the lua scripts, and recompiles them on build.  Also provides a UI to edit the corresponding language files.
** The script files can be opened in Sky Editor to have color highlighting.  In the future, there may be auto complete.
** Add control characters (like \C200, which centers text in-game).  Details [https://projectpokemon.org/wiki/Pmdgti_TextDb here].
** Adding an item to a language file will create a new item in each language with a unique ID that's unique across all IDs in the same project.  The first time you click "Add", Sky Editor will load all the used IDs into memory, which may take a minute.  After the first ID has been added, all further additions made during the life of the application should occur in less than a second.
** Only the lua scripts that have been changed will be recompiled.  There is currently a bug where if you change a script, compile, then change it back to what it was originally, it will not recompile, and the script will stay edited.  To avoid this, try inserting white space, or a comment.
** Works in Pokemon Super Mystery Dungeon and Pokemon Mystery Dungeon: Gates to Infinity.
* Portrait Mod
** Extracts the portraits in Kaomado.kao for easy editing with external programs.  It also fills in missing portraits with the default one (so if you play as a non-supported starter Pokemon, the default portait will appear all the time, instead of only sometimes.
** Works in Pokemon Mystery Dungeon: Explorers of Sky.
* Background Mod
** Converts the images in the TOP folder into bitmaps, which can be edited with external programs.  Will be converted back on build.
** Rules for the images:
*** No more than 16 colors in each 8x8 tile.
*** Having many different colors in adjacent 8x8 tiles may cause the palette to run out of room faster.
*** If the image is built ''just'' right, there is a maximum of 256 colors.
** Works in Pokemon Mystery Dungeon: Explorers of Sky.
* Starter Mod
** Allows changing the starter Pokemon for both you and your partner.  Also updates the language files for the personality test, specifically the "So a ___ type like you... will be a ___" lines.
** Works in Pokemon Mystery Dungeon: Explorers of Sky.

There may be others, but the ones above are currently the only ''supported'' ones.

== Redistributable ROM Patcher Permissions==
The whole point of the Mod solution is to generate this patcher, since most of the files used to create it are ''not'' redistributable.  It (theoretically) contains everything one would need to apply your ROM hack to their ROM.  You have full permission to redistribute this zip file in its unaltered form (that is, if Sky Editor is the only thing that touches the contents).  If you alter it, you only have permission to distribute it if it is clearly labeled as modified.

The project files are ''probably'' finalized, but may change if there's a flaw in their design.  This means that if/when the patcher is updated, all you will ''probably'' need to do to create a new patcher zip is just use Solution -> Build again.  If the project format is changed intentionally, there will be instructions on how to convert the project, or move around the files.

== Known Issues ==
In addition to the bugs listed above:
* Many changes are not merge safe, meaning you can't apply multiple mods to the same ROM yet if they alter the same files.  The only exception are the text_*.str files in PMD: Explorers of Sky.
* Existing projects currently cannot be added to solutions.

== Planned Features ==
* Displaying credits in the program.
* Menu item to deploy the output of a ModPack project to copy a .3DS file to a Gateway MicroSD, or Hans files to a 3DS SD.
* Smdh designer.
* Script and Language mod for PMD: Explorers of Sky
* Official plugin support.  It ''has'' some now, but because things could change in the near future, documentation will not be provided until it has been finalized.
* Extension gallery

== Credits ==
* psy_commando for writing several utilities used in Explorers of Sky editing.
* Kaphotics for writing pk3DS, which is included, but its integration is not fully supported for the time being.
* SciresM for writing 3DS Builder, which I modified to add command-line argument support.
* Neimod, for writing ctrtool.
* DarkFader, for writing ndstool.
* Joshua MacDonald, for writing xdelta.
* The DeSmuMe team, for writing, well, DeSmuMe.
* PUC-Rio for lua
* Christopher Snowhill for vgmstream, which is included, but its integration is not fully supported for the time being.
* Several others, including those who wrote some of the WPF components I'm using