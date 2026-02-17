Each game that QMM supports (this document will use the placeholder short-code "`XYZ`") gets a `src/game_XYZ.cpp` file and a `include/game_XYZ.h` file. These are the only files in QMM that will include XYZ's SDK, and nothing else in QMM (only plugins) should include `game_XYZ.h`.

The `game_XYZ.h` file should define any engine (e.g. `G_PRINT`) and mod (e.g. `GAME_INIT`) constants (if they are not defined by the SDK, in particular those that QMM uses for GetGameAPI games), including any additional ones handled by QMM as polyfills.

The `game_XYZ.cpp` file should define the following:

* All games:
  * `GEN_EXTS(XYZ);`  
    This macro forward declares all the below functions/variables.
  * `GEN_QMM_MSGS(XYZ);`  
    This macro defines internal arrays used by QMM to find the correct values for engine/mod messages that it uses directly.
  * `void intptr_t XYZ_syscall(intptr_t cmd, ...)`  
    This is called by QMM and by plugins in order to pass calls to the engine. This is where polyfills are handled if needed. This should directly call into the engine.
  * `void intptr_t XYZ_vmMain(intptr_t cmd, ...)`  
    This is called by QMM and by plugins in order to pass calls to the mod. This is where polyfills are handled if needed. This should directly call into the mod.
  * `bool XYZ_mod_load(void* entry)`  
    This is called just after a mod DLL is loaded. `entry` is a pointer to either the mod's `vmMain` function or `GetGameAPI` function, depending on the type. This allows you to store the real `vmMain` pointer or real game export table returned from `GetGameAPI` to pass calls to the mod in `XYZ_vmMain`.
  * `void XYZ_mod_unload()`  
    This is called just before a mod DLL is unloaded. This allows you to clear the stored pointer from `XYZ_mod_load` to safely check before calling into an unloaded mod.
  * `const char* XYZ_eng_msg_names(intptr_t cmd)`  
    This is called with an engine message constant (e.g. `G_PRINT`) and you should return the string form of it. The GEN_CASE macro is useful in this function.
  * `const char* XYZ_mod_msg_names(intptr_t cmd)`  
    This is called with a mod message constsant (e.g. `GAME_INIT`) and you should return the string form of it. The GEN_CASE macro is useful in this function.

* vmMain games only:
  * `void XYZ_dllEntry(eng_syscall_t syscall)`  
        This is called by QMM's `dllEntry` once the game was determined. This allows you to store the real engine syscall pointer to pass calls to it in `XYZ_syscall`.
  * QVM-supporting games only: `int XYZ_vmsyscall(uint8_t* membase, int cmd, int* args)`  
        This is called by `qvm_exec` whenever the QVM calls an engine syscall/trap. All pointer arguments that get read by the engine (and QMM+plugins) need to be converted to real pointers, which is simply adding the `membase` argument. The `VMARG` and `VMPTR` macros are useful in this function.

* GetGameAPI games only:
  * `void* XYZ_GetGameAPI(void* import, void*)`  
        This is called by QMM's `GetGameAPI` once the game was determined. This allows you to store the real engine import table to pass calls to it in `XYZ_syscall`. Some games (e.g. `SOF2SP`) pass two parameters to this function, so you have access to both if needed.

You also need to add some lines in `game_api.cpp`:
* `GEN_EXTS(XYZ);`  
    This macro forward declares all the above functions/variables for use in the `g_supportedgames` table.
* `g_supportedgames` entry:
  * mod filename  
        The base name of the mod file to load - e.g. `"jk2mpgame"`
  * suffix  
        The suffix of the mod file to load - e.g. `"x86"` (this should nearly always be defined as `SUF_DLL`)
  * QVM mod filename  
        The filename of the the .qvm file to load - e.g. `"vm/jk2mpgame.qvm"` (leave null if this game has no QVM support)
  * default moddir  
        The mod directory for the default mod - e.g. `"base"` (use `"."` for the base game directory, for single-player games)
  * full gamename  
        The full name of the game, e.g. `"Jedi Knight 2: Jedi Outcast (MP)"`
  * msgs/short name  
        This is a series of entries that are all based on the `XYZ` short-code. Use the `GEN_INFO` macro for this, e.g. `GEN_INFO(JK2MP)`
  * entry procs  
        This is a series of function pointers for `XYZ_vmsyscall`, `XYZ_dllEntry`, `XYZ_GetGameAPI`, `XYZ_mod_load`, and `XYZ_mod_unload` (null where not applicable). Use the `GEN_DLL` (vmMain, no QVM support), `GEN_DLLQVM` (vmMain, QVM support), and `GEN_GGA` (GetGameAPI) macros for this, e.g. `GET_DLLQVM(JK2MP)`
  * \# syscall args  
        The largest amount of arguments that a syscall/import call uses. This is not used, but merely a reference to know when it may be necessary to increase the `QMM_MAX_SYSCALL_ARGS` constant.
  * \# vmMain args  
        The largest amount of arguments that a vmMain/export call uses. This is not used, but merely a reference to know when it may be necessary to increase the `QMM_MAX_VMMAIN_ARGS` constant.
  * exe hints  
        This is a list of unique strings that appear in the game or server binary/.exe filename that can be used to differentiate it from another game that uses the same mod filename, e.g. `{ "jk2" }`

These should all be put into a single line like so:

    { "jk2mpgame",	SUF_DLL,	"vm/jk2mpgame.qvm",	"base",			"Jedi Knight 2: Jedi Outcast (MP)",				GEN_INFO(JK2MP),	GEN_DLLQVM(JK2MP),	13,		3,		{ "jk2" } },

