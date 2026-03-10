Each game that QMM supports (this document will use the placeholder short-code "`XYZ`") gets a `src/game_XYZ.cpp` file and a `include/game_XYZ.h` file. These are the only files in QMM that will include XYZ's SDK, and nothing else in QMM (only plugins) should include `game_XYZ.h`.

The `game_XYZ.h` file should define any engine (e.g. `G_PRINT`) and mod (e.g. `GAME_INIT`) constants (if they are not defined by the SDK, in particular those that QMM uses for GetGameAPI games), including any additional ones handled by QMM as polyfills.

#### `game_XYZ.cpp`
The `game_XYZ.cpp` file should define the following:

##### All games:
* `GEN_GAME_EXTS(XYZ);`  
    This macro forward declares all the below functions/variables.
* `GEN_GAME_QMM_MSGS(XYZ);`  
    This macro defines internal arrays used by QMM to find the correct values for engine/mod messages that it uses directly.
* `GEN_GAME_FUNCS(XYZ);` or `GEN_GAME_FUNCS_QVM(XYZ);`  
    These macros define the export struct containing pointers to all the game's arrays and functions.
	
	Use the `GEN_GAME_FUNCS_QVM` macro for games with QVM support, and `GEN_GAME_FUNCS` for all other games.
* `static bool XYZ_AutoDetect(supportedgame* game, APIType engine)`  
    This is called by QMM for each game when trying to auto-detect which engine QMM is loaded in. The `engine` argument is a value that says what engine type QMM was loaded as (currently `QMM_ENGINEAPI_DLLENTRY` or `QMM_ENGINEAPI_GETGAMEAPI`), and `game` is the pointer to the XYZ entry in the supportedgames table.
	
	Return true if the game engine has been determined to be XYZ, false otherwise.

    This function is also called after the `XYZ` game is loaded from being manually set in the "game" config option.
* `static void intptr_t XYZ_syscall(intptr_t cmd, ...)`  
    This is called by QMM and by plugins in order to pass calls to the engine. This is where polyfills are handled if needed. This should directly call into the engine.
* `static void intptr_t XYZ_vmMain(intptr_t cmd, ...)`  
    This is called by QMM and by plugins in order to pass calls to the mod. This is where polyfills are handled if needed. This should directly call into the mod.
* `static bool XYZ_ModLoad(void* entry, APIType mod)`  
    This is called just after a mod DLL is loaded.
	
	`entry` is a pointer to either the mod's `vmMain` function or `GetGameAPI` function, depending on the type, which is given by the `mod` parameter.
	
	`mod` is an enum which corresponds to the API used to load the mod. This can be `QMM_API_QVM`, `QMM_API_DLLENTRY`, `QMM_API_GETGAMEAPI`, or `QMM_API_GETMODULEAPI`.
	
	This function allows you to store the real `vmMain` pointer or real game export table returned from `GetGameAPI` to pass calls to the mod in `XYZ_vmMain`.
	
	Return true to consider the mod load successful, otherwise return false to continue with the next step of the mod loading sequence.
* `static void XYZ_ModUnload()`  
    This is called just before a mod DLL is unloaded.
	
	This function allows you to clear the stored mod entry pointer from `XYZ_ModLoad` to safely check before calling into an unloaded mod, and to clean up any resources if applicable.
* `static const char* XYZ_EngMsgNames(intptr_t cmd)`  
    This is called with an engine message constant (e.g. `G_PRINT`) and you should return the string form of it. The GEN_CASE macro is useful in this function.
* `static const char* XYZ_ModMsgNames(intptr_t cmd)`  
    This is called with a mod message constsant (e.g. `GAME_INIT`) and you should return the string form of it. The GEN_CASE macro is useful in this function.
* `static void XYZ_Entry(void* arg0, void* arg1, APIType engine)`  
    This is called by QMM's `dllEntry`, `GetGameAPI`, and `GetModuleAPI` entry points once the game engine is determined.
		
	This function allows you to store the real engine syscall pointer or import table to pass calls to it in `XYZ_syscall`.
		
	This function should also set `g_gameinfo.pfnvmMain` and `g_gameinfo.pfnsyscall` to the game-specific handlers `XYZ_vmMain` and `XYZ_syscall`.
	
	`engine` is an enum which corresponds to the API that the engine used to load QMM. This can be `QMM_API_DLLENTRY`, `QMM_API_GETGAMEAPI` or `QMM_API_GETMODULEAPI`.
		
	If `engine` is `QMM_API_DLLENTRY`, then `arg0` is the syscall pointer passed from the engine to QMM's `dllEntry` function, while `arg1` is null.
		
	If `engine` is `QMM_API_GETGAMEAPI`, then `arg0` and `arg1` are the values passed to QMM's `GetGameAPI` (or `GetModuleAPI`) function. Typically, that means `arg0` is the engine's import struct pointer, while `arg1` is undefined. In `SOF2SP`, `arg0` will be an apiversion int while `arg1` is the import pointer.

	If `engine` is `QMM_API_GETMODULEAPI`, then `arg0` is an apiversion int and `arg1` is the engine's import struct pointer.
#####	 QVM-supporting games only:
* `static int XYZ_qvmsyscall(uint8_t* membase, int cmd, int* args)`  
    This is called by `qvm_exec` whenever the QVM calls an engine syscall/trap.
	
	All pointer arguments that get read by the engine (and QMM+plugins) need to be converted to real pointers, which is simply adding the `membase` argument if the pointer is not null.
	
	The `VMARG` and `VMPTR` macros are useful in this function. This function should adjust pointers based on the syscall and then pass to `qmm_syscall` to be handled like any other call out of the mod.

#### `game_api.cpp`
You also need to add some lines in `game_api.cpp`:
* `GEN_GAME_EXTS(XYZ);`  
    This macro forward declares the game's export struct for use in the `api_supportedgames` table.
* `api_supportedgames` entry:
    * mod filename  
    The base name of the mod file to load - e.g. `"jk2mpgamex86.dll"` (you can use the `MOD_DLL` or `X64_DLL` macros to automatically generate the proper suffix - e.g. `"x86.dll"`/`"x86_64.dll"`/`"i386.so"`/`"x86_64.so"` or `"x86.dll"`/`"x64.dll"`/`"i386.so"`/`"x86_64.so"`)
    * QVM mod filename  
        The filename of the the .qvm file to load - e.g. `"vm/jk2mpgame.qvm"` (leave null if this game has no QVM support)
    * default moddir  
        The mod directory for the default mod - e.g. `"base"` (use `"."` for the base game directory, for single-player games)
    * full gamename  
        The full name of the game, e.g. `"Jedi Knight 2: Jedi Outcast (MP)"`
    * short name/procs  
        This is the game's `XYZ` short-code and a pointer to the game's struct of function pointers. Use the `GEN_GAME_INFO` macro for this, e.g. `GEN_GAME_INFO(JK2MP)`
    * \# syscall args  
        The largest amount of arguments that a syscall/import call uses. This is not used, but merely a reference to know when it may be necessary to increase the `QMM_MAX_SYSCALL_ARGS` constant.
    * \# vmMain args  
        The largest amount of arguments that a vmMain/export call uses. This is not used, but merely a reference to know when it may be necessary to increase the `QMM_MAX_VMMAIN_ARGS` constant.

These should all be put into a single line like so:

        { "jk2mpgame" MOD_DLL,	"vm/jk2mpgame.qvm",	"base",		"Jedi Knight 2: Jedi Outcast (MP)",		GEN_GAME_INFO(JK2MP),	13,	3 },


