gm_yourmother wiki
=====
Welcome to the gm_yourmother wiki. Here you will find documentation for this module. For installation instructions and the like, see README.md in the repository. For example usage of this module (mounting Fistful of Frags!), scroll down.

## yourmother library
<a name="yourmother.Mount" href="#yourmother.Mount">`yourmother.Mount(searchPath, pathID, appid (optional), PATH_ADD enum (optional))`</a>

This function is the main function in the module. It mounts a given searchPath to the game's virtual filesystem. The searchPath is relative to the steamapps/common/GarrysMod folder. You can think of the pathID as the second parameter to [file.Find](wiki.garrysmod.com/page/file/Find). The appid is the steam game's appid if what you are mounting is a steam game. The PATH_ADD enum will determine the priority of your path over others.
For more information, read the [Search Paths section](https://developer.valvesoftware.com/wiki/IFileSystem#Search_Paths) of the Valve developer wiki's IFileSystem article.

**NOTE (MAJOR GOTCHA)** To fully mount a steam game, you must also mount its VPKs. See the example usage below. With the VPK mounting, file.Find DOES NOT list files/folders found in the root directory of the VPK, but they are still mounted. file.Find will however list files/folders inside any subdirectory of the VPK.

---
<a name="yourmother.Unmount" href="#yourmother.Unmount">`yourmother.Unmount(searchPath, pathID)`</a>

Unmounts the given searchPath in pathID.

---
<a name="yourmother.PrintSearchPaths" href="#yourmother.PrintSearchPaths">`yourmother.PrintSearchPaths()`</a>

Prints a list of all active search paths to the console.

---
## Example: Mounting Fistful of Frags!
This can be done in any state, I just did it from the menu state for convenience.
```
] lua_run_mn require("yourmother")
] lua_run_mn print(yourmother.Mount("../Fistful of Frags/fof", "fof", 265630, PATH_ADD_TO_TAIL))
0
] lua_run_mn print(yourmother.Mount("../Fistful of Frags/fof/fof_dir.vpk", "fof", 265630, PATH_ADD_TO_TAIL))
0
```
And here's what I'm talking about with the GOTCHA:
```
] lua_run_mn PrintTable(select(2, file.Find("*", "fof")))
blah blah...
6	=	mapsrc
7	=	materials
8	=	media
9	=	resource
etc...
] lua_run_mn PrintTable(select(2, file.Find("models/*", "fof")))
1	=	bar
2	=	elpaso
3	=	hats
etc...
```
Note that there is no models subdirectory listed when I print the directories of the fof root, but it does exist and I can find files inside it.