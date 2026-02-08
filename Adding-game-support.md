Each game that QMM supports (this document will use the placeholder short-code "`XYZ`") gets a `src/game_XYZ.cpp` file and a `include/game_XYZ.h` file.

The `game_XYZ.h` file should define any engine (e.g. `G_PRINT`) and mod (e.g. `GAME_INIT`) constants (if they are not defined by the SDK, in particular those that QMM uses for GetGameAPI games).

The `game_XYZ.cpp` file should define the following functions:

* All games:
  * `void intptr_t XYZ_syscall(intptr_t cmd, ...)` - This is called by QMM and by plugins in order to pass calls to the engine. This is where polyfills are handled if needed. This should directly call into the engine.
  * `void intptr_t XYZ_vmMain(intptr_t cmd, ...)` - This is called by QMM and by plugins in order to pass calls to the mod. This is where polyfills are handled if needed. This should directly call into the mod.
  * `bool XYZ_mod_load(void* entry)` - This is called just after a mod DLL is loaded. `entry` is a pointer to either the mod's `vmMain` function or `GetGameAPI` function, depending on the type. This allows you to store the real `vmMain` pointer or real game export table returned from `GetGameAPI` to pass calls to the mod in `XYZ_vmMain`.
  * `void XYZ_mod_unload()` - This is called just before a mod DLL is unloaded. This allows you to clear the stored pointer from `XYZ_mod_load` to safely check before calling into an unloaded mod.
  * `const char* XYZ_eng_msg_names(intptr_t cmd)` - This is called with an engine message constant (e.g. `G_PRINT`) and you should return the string form of it. The GEN_CASE macro is useful in this function.
  * `const char* XYZ_mod_msg_names(intptr_t cmd)` - This is called with a mod message constsant (e.g. `GAME_INIT`) and you should return the string form of it. The GEN_CASE macro is useful in this function.

* vmMain games only:
  * `void XYZ_dllEntry(eng_syscall_t syscall)` - This is called by QMM's `dllEntry` once the game was determined. This allows you to store the real engine syscall pointer to pass calls to it in `XYZ_syscall`.
  * QVM-supporting games only: `int XYZ_vmsyscall(uint8_t* membase, int cmd, int* args)` - This is called by `qvm_exec` whenever the QVM calls an engine syscall/trap. All pointer arguments that get read by the engine (and QMM+plugins) need to be converted to real pointers, which is simply adding the `membase` argument. The `VMARG` and `VMPTR` macros are useful in this function.

* GetGameAPI games only:
  * `void* XYZ_GetGameAPI(void* import, void*)` - This is called by QMM's `GetGameAPI` once the game was determined. This allows you to store the real engine import table to pass calls to it in `XYZ_syscall`. Some games (e.g. `SOF2SP`) pass two parameters to this function, so you have access to both if needed.