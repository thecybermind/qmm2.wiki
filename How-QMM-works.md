id Tech 3 games work by having a closed-source game engine, generally with an open-source game logic DLL. This is how the modding community generally exists for many of these games.

You can change the client and server game logic, compile the DLLs, put them inside a new folder like "mycoolmod", zip it up and release it. Other people can play it by putting the folder into their game directory (e.g. "C:\Program Files (x86)\Quake 3 Arena\") and load "mycoolmod" as the mod to play.

QMM works by sitting on the server (so no client downloads/changes needed), and it is designed to be loaded as the mod DLL, and then it loads the actual mod DLL provided by the mod author.

So every time the engine calls into the mod, it actually calls QMM. This call is then routed to all the plugins, so they can do stuff, then after every plugin is called, the original mod is called. Then, plugins are called again, with a "Post" version of the function. Finally, the execution path is returned to the engine.

Similarly, when the mod calls into the engine, it actually calls QMM. This is also routed to plugins first, then the engine, then back to plugins again before returning to the mod DLL.

There are 2 primary systems for mod/engine interaction:
1. vmMain / syscall
2. GetGameAPI / import+export

QMM was originally written when 1 (vmMain) was the primary system for multiplayer games. 2 (GetGameAPI) was primarily used for single player in games I didn't own, and has lately been found to be used in increasingly more games for multiplayer as well.

## vmMain / syscall

The `vmMain` system generally works as follows:
- The engine call functionality is handled by a function pointer (`syscall`) which is given to the mod. The arguments to this `syscall` are an int `cmd` which determines what particular engine function the mod wants to call, followed by `cmd`-specific arguments.
- The `syscall` pointer is passed to DLL mods as the sole argument to a `dllEntry` function, which generally just stores this pointer in a global
- For QVM (**Q**uake **V**irtual **M**achine) mods, see [the QVM page (coming soon)](#coming-soon).
- After the engine calls `dllEntry`, it then looks for a function in the DLL called `vmMain`. This acts similarly to `syscall`, with a `cmd` argument followed by `cmd`-specific arguments.
- The first `cmd` sent to vmMain is `GAME_INIT`, which tells the mod to begin initialization.
- The last `cmd` sent to vmMain is `GAME_SHUTDOWN`, which tells the mod that the server is shutting down, or the map is ending, and it should unload resources.

QMM simply receives these function calls by either side and routes them to plugins before passing them on to the other side.

## GetGameAPI / import+export
The `GetGameAPI` system generally works as follows:
- The engine call functionality is handled by a struct of function pointers (`import`) which is given to the mod. Each function pointer in this struct is a separate engine function.
- The `import` struct pointer is passed to mods as the sole argument to a `GetGameAPI` function, which generally just stores this pointer, and then generates its own struct of function pointers (`export`) to return back to the engine. If this `GetGameAPI` function returns NULL, the engine will close with an error.
- After the engine calls `GetGameAPI`, it then begins calling functions inside `export` directly.
- The first `export` called is `Init`, which tells the mod to begin initialization.
- The last `export` called is `Shutdown`, which tells the mod that the server is shutting down, or the map is ending, and it should unload resources.

In order for the general QMM hooking flow (plugin, original, plugin post) to continue working without much changes, the game-specific handling for GetGameAPI engines has to do a bit more work.

Both an `import` and `export` struct are generated where each function pointer is a lambda which calls the main `syscall` or `vmMain` function with a custom enum for each game that corresponds to the function call, similar to the existing `G_x` and `GAME_x` macros used by `vmMain` games. This way, plugins don't have to have two very different methods for handling calls, and most of the existing QMM code is used without much change. Since most plugins would be compiled separately for each engine so that each game's 

Also, when plugins are loaded, they are given function pointers to the real `syscall` and `vmMain` functions, so that they can get information from the engine or mod. For GetGameAPI games, stub `syscall` and `vmMain` functions are used which simply take the same enum and route it to the corresponding function from the original `import` and `export` structs.


