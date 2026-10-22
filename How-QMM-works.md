# Background
idTech2 and idTech3 games work by having a closed-source game engine (yes, most of these have since been released), generally with an open-source game logic DLL. This is how the modding community generally existed/exists for many of these games.

You can change the client and server game logic, compile the DLLs, put them inside a new folder like "mycoolmod", zip it up and release it. Other people can play it by putting the folder into their game directory (e.g. "C:\Program Files (x86)\Quake 3 Arena\mycoolmod\") and load "mycoolmod" as the mod to play.

# QMM
QMM works by sitting on the server (so no client downloads/changes needed), and it is designed to be loaded as the mod DLL, and then it loads the actual mod DLL provided by the mod author.

So every time the engine calls into the mod, it actually calls QMM. This call is then routed to all the plugins, so they can do stuff, then after every plugin is called, the original mod is called. Then, plugins are called again, with a "Post" version of the function. Finally, the execution path is returned to the engine.

Similarly, when the mod calls into the engine, it actually calls QMM. This is also routed to plugins first, then the engine, then back to plugins again before returning to the mod DLL.

There are 2 primary systems for mod/engine interaction:
1. dllEntry / vmMain / syscall
2. GetGameAPI / import+export

QMM was originally written when 1 (vmMain) was the only system I knew of for Quake 3 engine-based games. 2 (GetGameAPI) was originally designed for Quake 2 and games based on that engine (including Half-life), but is used by a significant number of Quake 3 engine-based games as well (primarily ones that weren't designed to be modded in the gamedll style, such as most single players campaigns or those with scripting-based modding).

## dllEntry / vmMain / syscall

The `vmMain` system generally works as follows:
- The engine call functionality is handled by a function pointer (`syscall`) which is given to the mod. The arguments to this `syscall` function pointer are an int `cmd` which determines what particular engine function the mod wants to call, followed by `cmd`-specific arguments.
- The `syscall` pointer is passed to DLL mods as the sole argument to a `dllEntry` function, which generally just stores this pointer in a global before returning.
- For QVM (**Q**uake **V**irtual **M**achine) mods, see [the QVM page](https://github.com/thecybermind/qmm2/wiki/QVM).
- After the engine calls `dllEntry`, it then looks for a function in the DLL called `vmMain` which is how the engine can tell the mod about certain events. Calls to this function act similarly to `syscall`, with a `cmd` argument followed by `cmd`-specific arguments.
- The first `cmd` sent to vmMain is `GAME_INIT`, which tells the mod to begin initialization.
- The last `cmd` sent to vmMain is `GAME_SHUTDOWN`, which tells the mod that the server is shutting down, or the map is ending, and it should unload resources.

QMM simply receives these function calls by either side and routes them to plugins before passing them on to the other side.

## GetGameAPI / import+export
The `GetGameAPI` system generally works as follows:
- The engine call functionality is handled by a struct of function pointers (`import`) which is given to the mod. Each function pointer in this struct is a separate engine function.
- The `import` struct pointer is passed to mods as an argument to a `GetGameAPI` function, which generally just stores a copy of this struct (not just a copy of the pointer, as the import struct is usually a temporary in the engine). It then generates its own struct of function pointers (`export`) and variables to return back to the engine. If this `GetGameAPI` function returns NULL, the engine will close with an error.
- After the engine calls `GetGameAPI`, it then begins calling functions inside `export` directly.
- The first `export` function called is `Init` or `InitGame`, which tells the mod to begin initialization.
- The last `export` function called is `Shutdown` or `ShutdownGame`, which tells the mod that the server is shutting down, or the map is ending, and it should unload resources.

In order for the general QMM hooking flow (plugin, original, plugin post) to continue working without much changes, the game-specific handling for GetGameAPI engines has to do a bit more work.

Both a `qmm_import` and `qmm_export` struct are generated where each function pointer is a lambda which calls the main `syscall` or `vmMain` handler function with a custom enum for each engine that corresponds to the function call, similar to the existing `G_x` and `GAME_x` macros used by `vmMain` games. This way, plugins don't have to have two very different methods for handling calls, and most of the existing QMM code is used without much change.

# Plugins
Plugins are DLLs that are specially designed to be loaded by QMM as plugins.

## Overview
Each plugin exposes functions called `QMM_Query`, `QMM_Attach`, `QMM_Detach`, `QMM_vmMain`, `QMM_vmMain_Post`, `QMM_syscall`, and `QMM_syscall_Post`.
- The first function called is `QMM_Query`, where a plugin returns a struct of information (name, description, version, plugin interface version, etc) back to QMM, which decides to continue loading the plugin or not based on the interface version. The plugin also passes QMM structs to be later filled with helpful function pointers and variables.
- Then, `QMM_Attach` is called as an initialization function. This function has a bool return value: it should return 0 to indicate failure, and that QMM should cancel loading the plugin, or any other value to indicate success, and QMM will continue loading the plugin. Starting from this function (and into all the future hook calls), the plugin has access to helper functions provided by QMM for getting engine information, writing to a central log, etc. as well as function pointers to call directly into the engine or mod.
- The final function called is `QMM_Detach`. This will only be called if `QMM_Attach` was called, and simply allows a plugin a chance to perform some cleanup if necessary.
- The remaining hook functions are called whenever there is communication between the engine and mod:
    - `QMM_vmMain` - called in each plugin BEFORE the mod's `vmMain` is called by the engine
    - `QMM_vmMain_Post` - called in each plugin AFTER the mod's `vmMain` is called by the engine
    - `QMM_syscall` - called in each plugin BEFORE the engine's `syscall` is called by the mod
    - `QMM_syscall_Post` - called in each plugin AFTER the engine's `syscall` is called by the engine

## QMM Result
In each of the hook functions, a plugin can choose to set the "QMM result" before returning. There are also some macros to facilitate this:
- `QMM_RET_ERROR(x)` - sets the QMM result to QMM_ERROR and returns `x`
- `QMM_RET_IGNORED(x)` - sets the QMM result to QMM_IGNORED and returns `x`
- `QMM_RET_OVERRIDE(x)` - sets the QMM result to QMM_OVERRIDE and returns `x`
- `QMM_RET_SUPERCEDE(x)` - sets the QMM result to QMM_SUPERCEDE and returns `x`

The result values control how QMM handles the return value, and controls the function call flow:
- QMM_ERROR - This indicates that something bad happened. QMM will output an ERROR diagnostic, but will continue.
- QMM_IGNORED - This indicates that QMM should ignore the return value and provide no special handling. This is the usual return value for most calls.
- QMM_OVERRIDE - This indicates that QMM should store the return value and use it as the actual value to return to the original caller (engine or mod). Plugins loaded later have priority as to which return value is used if multiple plugins set QMM_OVERRIDE or QMM_SUPERCEDE.
- QMM_SUPERCEDE - This indicates that QMM should store the return value and use it as the actual value to return to the original caller (engine or mod). Also, the original function will NOT be called. Plugins loaded later have priority as to which return value is used if multiple plugins set QMM_OVERRIDE or QMM_SUPERCEDE, but if *any* plugin sets QMM_SUPERCEDE, the original function will not be called.

In _Post function hooks, the result value allows a plugin to still alter the value to be returned:
- QMM_OVERRIDE/QMM_SUPERCEDE - This indicates that QMM should store the return value and use it as the actual value to return to the original caller (engine or mod). Plugins loaded later have priority as to which return value is used if multiple plugins set QMM_OVERRIDE or QMM_SUPERCEDE.

Also, in each hook function, a plugin can get information about the current "highest result" and the current return value, as well as the real return value (available in _Post hooks).

There is no default result, and a plugin *must* set a result in a hook function before returning (usually QMM_IGNORED).

To handle supporting multiple games, most plugins would typically be compiled with separate binaries for each supported game (unlike QMM's universal binary) but based on largely the same code, so it is relatively simple to work with new games. See [Stripper's main.cpp](https://github.com/thecybermind/stripper_qmm/blob/master/src/main.cpp) as an example.

Also, depending on how simple the plugin is, it can be possible to use a single plugin binary for all games, choosing some API values based on the engine code given by QMM. See [NoCrash's main.c](https://github.com/thecybermind/nocrash_qmm/blob/master/src/main.c) as an example.

Finally, another style of plugin is with generic hook functions that call game-specific functions in separate conditionally-compiled source files. See [RocketMod's main.cpp](https://github.com/thecybermind/rocketmod_qmm/tree/master/src/main.cpp) and [game_q3a.cpp](https://github.com/thecybermind/rocketmod_qmm/blob/master/src/game_q3a.cpp) for an example.

For more information on writing a plugin, see [Writing a QMM plugin](https://github.com/thecybermind/qmm2/wiki/Writing-a-QMM-plugin).

# Engine Auto-detection
QMM is designed with a universal engine system. It can be loaded as-is into many different game engines, and it will generally be able to determine which game has loaded it, so that it can utilize the right messages and functions.

When QMM first loads, it is either through the `dllEntry` function or the `GetGameAPI` function. This already allows it to narrow down the list of possible engines that it has been loaded in. Then, it asks the OS to tell it the filename of itself, so it knows the DLL/SO filename that it loaded as. Then, it asks the OS to tell it the name of the original binary process that loaded it, which would be the game's dedicated server or the client exe.

Then, QMM loads the config file. This config file has a `game` option where the user can specify which game engine it is being used with, by utilizing a short code from the table below. The default value for this option is "auto", which will attempt to use auto-detection.

`dllEntry`-based games:
| Game | Short code | Windows DLL | Linux SO | QVM file | Exe hints |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- |
| Call of Duty (Multiplayer) | CODMP | game_mp_x86.dll | game.mp.i386.so | | "codmp", "cod_lnxded" |
| Call of Duty: United Offensive (Multiplayer) | CODUOMP | uo_game_mp_x86.dll | game.mp.uo.i386.so | | "coduomp", "coduo_lnxded" |
| Call of Duty v1.1 (Multiplayer) | COD11MP | game_mp_x86.dll | game.mp.i386.so | | \<none\> |
| Jedi Knight 2: Jedi Outcast (Multiplayer) | JK2MP | jk2mpgamex86.dll | jk2mpgamei386.so | vm/jk2mpgame.qvm | "jk2mp", "jk2ded" |
| Jedi Knight: Jedi Academy (Multiplayer) | JAMP | jampgamex86.dll, "ojkXXXXX.tmp" | jampgamei386.so | | "jamp", "openjk", !"openjk_sp", "openjkded" |
| Quake 3 Arena | Q3A | qagamex86.dll / qagamex86_64.dll | qagamei386.so /  qagamex86_64.so | vm/qagame.qvm | "quake3", "q3ded" |
| Return to Castle Wolfenstein (Multiplayer) | RTCWMP | qagame_mp_x86.dll | qagame.mp.i386.so | vm/qagame.mp.qvm | "wolfmp", "wolfded" |
| Return to Castle Wolfenstein (Singleplayer) | RTCWSP | qagamex86.dll / qagame_sp_x86.dll | qagamei386.so / qagame_sp_i386.so | | "wolfsp" |
| Soldier of Fortune 2 (Multiplayer) | SOF2MP | sof2mp_gamex86.dll | sof2mp_gamei386.so | vm/sof2mp_game.qvm | "sof2mp", "sof2ded" |
| Star Trek Voyager: Elite Force (Holomatch) | STVOYHM | qagamex86.dll | qagamei386.so | vm/qagame.qvm | "stvoyhm" |
| Wolfenstein: Enemy Territory | WET | qagame_mp_x86.dll | qagame.mp.i386.so | | "et" |

`GetGameAPI`-based games:
| Game | Short code | Windows DLL | Linux SO | Exe hints |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| Jedi Knight 2: Jedi Outcast (Singleplayer) | JK2SP | jk2gamex86.dll | jk2gamei386.so | "jk2sp", "openjo_sp" |
| Jedi Knight: Jedi Academy (Singleplayer) | JASP | jagamex86.dll | jagamei386.so | "jasp", "openjk_sp" |
| Kingpin: Life of Crime | KINGPIN | gamex86.dll | | "kingpin" |
| Medal of Honor: Allied Assault | MOHAA | gamex86.dll | gamei386.so | "mohaa" |
| Medal of Honor: Spearhead | MOHSH | gamex86.dll | gamei386.so | "spear" |
| Medal of Honor: Breakthrough | MOHBT | gamex86.dll | gamei386.so | "break" |
| Quake 2 | QUAKE2 | gamex86.dll | gamei386.so | "quake2", "q2ded", "q2rtx" |
| Quake 2: Remastered | Q2R | game_x64.dll | | "quake2ex" |
| SiN | SIN | gamex86.dll | gamei386.so | "sin" |
| Soldier of Fortune | SOF | gamex86.dll | | "sof", !"sof2" |
| Soldier of Fortune 2 (Singleplayer) | SOF2SP | gamex86.dll | | "sof2" |
| Star Trek: Elite Force II | STEF2 | gamex86.dll | gamei386.so | "ef2" |
| Star Trek Voyager: Elite Force (Singleplayer) | STVOYSP | efgamex86.dll | efgamei386.so | "stvoy" |

If the user specifies an engine in the config file, QMM will go through the appropriate table (based on which function it initially loaded from), and compare the short codes until it finds a match. If a match is found, the engine detection is over. Keep in mind: if the user selects the wrong engine, the game will likely crash shortly, as QMM trusts that the config file was made correctly.

If the user does not specify an engine in the config file, QMM will begin the auto-detection by going through the appropriate table (based on which function it initially loaded from), and call an "auto-detect" function in each game's support file which compares the initial method QMM was loaded with, the QMM DLL/SO name and the server binary filename and return true if it thinks that it is the current game.

If no auto-detect function returns true, then auto-detection fails, and QMM will signal the engine with Error/G_ERROR to shut down the server.

# Plugin loading
Once the game engine is known, QMM will attempt to load plugins. At this point, the mod is not yet loaded, but sometimes the initial mod entry point can call immediately into the engine, and plugins should be able to hook these calls if/when that time comes.

# Mod Auto-detection
Once plugins are loaded, QMM will attempt load the mod file. The config file has a `mod` option where the user can specify the name of the mod DLL/SO/QVM file. The default value for this option is "auto", which will attempt to use auto-detection.

If the user specifies a mod filename with an absolute path, QMM will attempt to load that filename exactly, and fail if unable to. If the user specifies a mod filename with a relative path, QMM will attempt to load that filename at the following locations:
- [qmm_dir]/[filename]
- [exe_dir]/[mod_dir]/[filename]

If any of these are successful, the mod is loaded. Otherwise, QMM fails.

If the "auto" option is used, QMM will get the default mod DLL/SO and QVM names for the current game from the game engine tables (see previous section). It will then attempt to load the mod with the following list:
- [qvm filename]
- [qmm_dir]/qmm_[dll filename]
- [exe_dir]/[mod_dir]/qmm_[dll filename]

If any of these succeeds, the mod is loaded and QMM ends initialization and begins executing the mod's Init (after being routed to plugins as usual).


