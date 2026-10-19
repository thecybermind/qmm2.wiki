A QMM plugin is a Windows .dll file or Linux .so file that receives callbacks whenever QMM routes a syscall or vmMain call between the engine and game mod. _Please note that all known supported engines run the game loop in a single thread, and QMM expects this as well. If you do use multiple threads in a plugin, make sure *only* the original thread calls into QMM, the engine, or the game._

All the details in this file can be seen in the example [stub plugin](https://github.com/thecybermind/stub_qmm/) source.

# Getting Started - qmmapi.h
Each plugin should include `qmmapi.h` from the QMM source. Since the standard plugin Makefile and MSVC build files add "../qmm2/include" to the external include directories, you should be able to use `#include <qmmapi.h>`, as long as you have the QMM source repo checked out into the same directory that your plugin directory lives in.

This file provides all the various types, macros, and function signatures that will be useful to making a QMM plugin.

# Types
## plugin_info
To start with, a plugin needs to create an instance of the `plugin_info` struct, which contains information about the plugin. It is defined as such:

```C++
// Plugin info to pass back to QMM
typedef struct {
    intptr_t pifv_major;    // Major plugin interface version
    intptr_t pifv_minor;    // Minor plugin interface version
    const char* name;       // Name of plugin (shows in "qmm list")
    const char* version;    // Version of plugin (shows in "qmm list")
    const char* desc;       // Description of plugin (shows in "qmm plugininfo #")
    const char* author;     // Author of plugin (shows in "qmm plugininfo #")
    const char* url;        // Website of plugin (shows in "qmm plugininfo #")
    const char* logtag;     // Log tag (shows in qmm2.log)
    intptr_t reserved1;     // Reserved
    intptr_t reserved2;     // Reserved
} plugin_info;
```

The `pifv_major` and `pifv_minor` fields should be set to the corresponding macros `QMM_PIFV_MAJOR` and `QMM_PIFV_MINOR`. The other string fields can be whatever you wish. The `name` and `version` fields are output in the plugin list seen by in-game server command `qmm list`. The `logtag` field is seen in the QMM log file when the plugin uses the [QMM-provided logging function](#pfnWriteQMMLog).

The [`QMM_GIVE_PINFO()`](#qmm_give_pinfo) macro assumes this `plugin_info` instance is called `g_plugininfo`, and the [stub plugin](https://github.com/thecybermind/stub_qmm/) defines it as such:

```C++
plugin_info g_plugininfo = {
    QMM_PIFV_MAJOR,                             // Major plugin interface version
    QMM_PIFV_MINOR,                             // Minor plugin interface version
    "Stub_QMM",                                 // Name of plugin
    STUB_QMM_VERSION,                           // Version of plugin
    "Stub/test plugin",                         // Description of plugin
    STUB_QMM_BUILDER,                           // Author of plugin
    "https://github.com/thecybermind/stub_qmm", // Website of plugin
    "STUB",                                     // Log tag
};
```

## plugin_res
Each plugin has the ability to set a "result" flag in each of the main callbacks which allow it to tell QMM how to handle the call.

The `plugin_res` enum consists of:

```C
QMM_UNUSED = -2,        // Do not explicitly set. This is the default value and using it will output a warning message in logs.
QMM_ERROR = -1,         // Output an error message in logs, but otherwise functions like QMM_IGNORED.
QMM_IGNORED = 0,        // This plugin callback doesn't need special handling.
QMM_OVERRIDE,           // This plugin callback has overridden the return value.
QMM_SUPERCEDE,          // This plugin callback has overridden the return value AND wants the real function to not be called.
```

* `QMM_UNUSED`  
The default value when each plugin callback is called and should not be used.
* `QMM_ERROR`  
If the plugin experiences some non-fatal error that it wishes to make known in the logfile, it can set the result to this. Other than this logged error, it functions identical to `QMM_IGNORED`.
* `QMM_IGNORED`  
The plugin does not require special handling from QMM for this call.
* `QMM_OVERRIDE`  
The plugin would like its function return value to be used when the actual call is returned to the caller at the end of the call chain.
* `QMM_SUPERCEDE`  
Does what `QMM_OVERRIDE` does, plus it *blocks* the actual call from happening to the real destination.

There are macros to facilitate setting this result flag alongside a return statement, using a `result_vars` pointer passed to each callback named `results`:

```C
// Set result flag to "res"
#define QMM_SET_RESULT(res)         results->result = (plugin_res)(res)
// Set result flag to "res" and return "ret"
#define QMM_RETURN(res, ret)        return (QMM_SET_RESULT(res), (ret))
// Set result flag to QMM_ERROR (output an error message in logs, but otherwise functions like QMM_IGNORED), and return "ret"
#define QMM_RET_ERROR(ret)          QMM_RETURN(QMM_ERROR, (ret))
// Set result flag to QMM_IGNORED, and return "ret"
#define QMM_RET_IGNORED(ret)        QMM_RETURN(QMM_IGNORED, (ret))
// Set result flag to QMM_OVERRIDE (replace the return value of the real call), and return "ret"
#define QMM_RET_OVERRIDE(ret)       QMM_RETURN(QMM_OVERRIDE, (ret))
// Set result flag to QMM_SUPERCEDE (block the real call and replace the return value of the real call), and return "ret"
#define QMM_RET_SUPERCEDE(ret)      QMM_RETURN(QMM_SUPERCEDE, (ret))
```

So in order to return a value of `1` while setting the result flag to `QMM_OVERRIDE`, you could use any of the following lines:

```C
QMM_SET_RESULT(QMM_OVERRIDE); return 1;
QMM_RETURN(QMM_OVERRIDE, 1);
QMM_RET_OVERRIDE(1);
```

It's usually easiest to use the `QMM_RET_*` macros. The default return from unhandled callbacks should be:

```C
QMM_RET_IGNORED(0);
```

## result_vars
Each primary plugin callback (`QMM_syscall`, `QMM_syscall_Post`, `QMM_vmMain`, and `QMM_vmMain_Post`) has a `result_vars` pointer argument passed to it named results.

```C
/* Struct of vars for QMM plugin results */
typedef struct {
    // Result variable that this callback sets.
    plugin_res result;
    // Highest result so far (only tracks results from Pre hooks).
    plugin_res high_result;
    // Integer that holds the current value to be returned from a function call (updated by QMM_OVERRIDE/QMM_SUPERCEDE in all hooks).
    intptr_t final_return;
    // Integer that holds the real mod/engine return value (if called, only available in _Post hooks).
    intptr_t real_return;
} result_vars;
```

In addition to the `QMM_RET` macros above to assist with setting `results->result`, there are helper macros to set or retrieve and cast the other values:

* <a name="high_result"></a>`high_result` / `QMM_VAR_HIGH_RES()`  
    ```C
	// Get the current highest QMM result value while inside a QMM_x (pre) call
	#define QMM_VAR_HIGH_RES()          (results->high_result)
    ```
    This variable stores the highest result so far in the call chain (it is only updated in pre-hooks).

    In pre hooks, this value is simply the highest value encountered so far. As a result, this is more useful in a `_Post` callback (e.g. `QMM_syscall_Post`) to see if the original engine/mod function was called or not. From there, you can use the next 2 variables/macros to get a possible return value.

* <a name="final_return"></a>`final_return` / `QMM_VAR_FINAL_RETURN(cast)`  
    ```C
	// Get the value to be passed to the caller (from override/supercede or original call), with given cast
	#define QMM_VAR_FINAL_RETURN(cast)  ((cast)(results->final_return))
    ```
    This variable stores the currently-to-be-returned value from the call chain. Every subsequent plugin that uses `QMM_OVERRIDE` or `QMM_SUPERCEDE` results (also the original call if not superceded) will set a new value for this variable.

    ```C
    C_DLLEXPORT intptr_t QMM_vmMain_Post(result_vars* results, intptr_t cmd, intptr_t* args) {
        // return value from GAME_CLIENT_CONNECT in some games is a string to show the kicked player. NULL allows connection.
        if (cmd == GAME_CLIENT_CONNECT) {
            const char* kickmsg = QMM_VAR_FINAL_RETURN(const char*);
            if (!kickmsg)
                QMM_WRITEQMMLOG(QMMLOG_INFO, "Player %d was allowed to connect\n", args[0]);
            else
                QMM_WRITEQMMLOG(QMMLOG_INFO, "Player %d was kicked with message: \"%s\"\n", args[0], kickmsg);
        }
    }
    ```
* <a name="real_return"></a>`real_return` / `QMM_VAR_REAL_RETURN(cast)`  
    ```C
	// Get the actual return value of a real call while inside a QMM_x_Post call, with given cast
	#define QMM_VAR_REAL_RETURN(cast)   ((cast)(results->real_return))
    ```
    This variable stores the actual return value from the real engine/mod call, assuming it was not blocked by a `QMM_SUPERCEDE` result beforehand. This defaults to `0` in pre-hooks as well as in _Post hooks if the real call was superceded (which can be determined using `QMM_VAR_HIGH_RES()`).

## plugin_funcs
A plugin also needs to create an instance of the `plugin_funcs` struct, which will receive a list of helper function pointers from QMM. The [`QMM_GIVE_PINFO()`](#qmm_give_pinfo) macro assumes this `plugin_funcs` instance is called `g_pluginfuncs`.

This type is defined as:

```C
/* Prototype struct for QMM plugin utility functions */
typedef struct {
    void (*pfnWriteQMMLog)(plugin_id plid, int severity, const char* fmt, ...);                               // Write to the QMM log
    const char* (*pfnVarArgs)(plugin_id plid, const char* fmt, ...);                                          // Simple vsprintf helper with rotating buffer
    int (*pfnIsQVM)(plugin_id plid);                                                                          // Returns 1 if the mod is QVM
    const char* (*pfnEngMsgName)(plugin_id plid, intptr_t msg);                                               // Get the string name of a syscall code
    const char* (*pfnModMsgName)(plugin_id plid, intptr_t msg);                                               // Get the string name of a vmMain code
    intptr_t (*pfnGetIntCvar)(plugin_id plid, const char* cvar);                                              // Get the int value of a cvar
    const char* (*pfnGetStrCvar)(plugin_id plid, const char* cvar);                                           // Get the str value of a cvar
    const char* (*pfnGetGameEngine)(plugin_id plid);                                                          // Return the QMM short code for the game engine
    void (*pfnArgv)(plugin_id plid, intptr_t argn, char* buf, intptr_t buflen);                               // Call G_ARGV, but can handle both engine styles
    const char* (*pfnInfoValueForKey)(plugin_id plid, const char* userinfo, const char* key);                 // Same as SDK's Info_ValueForKey
    const char* (*pfnConfigGetStr)(plugin_id plid, const char* key);                                          // Get a string config entry
    int (*pfnConfigGetInt)(plugin_id plid, const char* key);                                                  // Get an int config entry
    int (*pfnConfigGetBool)(plugin_id plid, const char* key);                                                 // Get a bool config entry
    const char** (*pfnConfigGetArrayStr)(plugin_id plid, const char* key);                                    // Get an array-of-strings config entry (array terminated with a null pointer)
    int* (*pfnConfigGetArrayInt)(plugin_id plid, const char* key);                                            // Get an array-of-ints config entry (array starts with remaining length)
    void (*pfnGetConfigString)(plugin_id plid, intptr_t index, char* buf, intptr_t buflen);                   // Call G_GET_CONFIGSTRING, but can handle both engine styles
    int (*pfnPluginBroadcast)(plugin_id plid, const char* message, void* buf, intptr_t buflen);               // Broadcast a message to plugins' QMM_PluginMessage functions
    int (*pfnPluginSend)(plugin_id plid, plugin_id to_plid, const char* message, void* buf, intptr_t buflen); // Send a message to a specific plugin's QMM_PluginMessage function
    int (*pfnQVMRegisterFunc)(plugin_id plid);                                                                // Register a new QVM function ID to the calling plugin (0 if unsuccessful)
    int (*pfnQVMExecFunc)(plugin_id plid, int funcid, int argc, int* argv);                                   // Exec a given QVM function function ID
    const char* (*pfnArgv2)(plugin_id plid, intptr_t argn);                                                   // Same as pfnArgv except returns value
    const char* (*pfnGetConfigString2)(plugin_id plid, intptr_t index);                                       // Same as pfnGetConfigString except returns value
    const char* (*pfnModDir)(plugin_id plid);                                                                 // Return loaded mod directory
} plugin_funcs;
```

Each of these takes a `plugin_id`, which at this time is simply an opaque type name for `plugin_info*`. This is to represent a plugin's unique ID. At the time of writing, it is simply the address of the plugin's plugin_info struct. There is a macro `PLID` which is simply defined as `((plugin_id)&g_plugininfo)`.

Each of these has an associated macro, assuming the struct pointer is stored in a `plugin_funcs*` named `g_pluginfuncs`. If you use the macro, the `PLID` argument is included automatically, and you only need to provide the rest.

Here is what each of them does:

* <a name="pfnWriteQMMLog"></a>`pfnWriteQMMLog` / `QMM_WRITEQMMLOG`  
    ```C
    void QMM_WRITEQMMLOG(int severity, const char* fmt, ...);
    ```
    Write to the QMM logfile with the given log level and format string. The log level can be a value of these, in order of increasing importance: `QMMLOG_TRACE`, `QMMLOG_DEBUG`, `QMMLOG_INFO`, `QMMLOG_NOTICE`, `QMMLOG_WARNING`, `QMMLOG_ERROR`, or `QMMLOG_FATAL`.

* `pfnVarArgs` / `QMM_VARARGS`  
    ```C
    const char* QMM_VARARGS(const char* fmt, ...);
    ```
    Takes arguments in sprintf style using an internal rotating buffer that it returns.

    The rotating buffer means you likely won't need to store the return value in your own buffer if you need to make several strings, or even nest them.

    Note at the time of writing, this uses 16 buffers, and that is across all plugins, so still be mindful.

* `pfnIsQVM` / `QMM_ISQVM`  
    ```C
    int QMM_ISQVM();
    ```
    Returns `1` if the mod is a QVM file, or `0` otherwise.

* `pfnEngMsgName` / `QMM_ENGMSGNAME`  
    ```C
    const char* QMM_ENGMSGNAME(intptr_t msg);
    ```
    Returns a string of the name of the given syscall `cmd` value.

* `pfnModMsgName` / `QMM_MODMSGNAME`  
    ```C
    const char* QMM_MODMSGNAME(intptr_t msg);
    ```
    Returns a string of the name of the given vmMain `cmd` value.

* `pfnGetIntCvar` / `QMM_GETINTCVAR`  
    ```C
    intptr_t QMM_GETINTCVAR(const char* cvar);
    ```
    Returns the integer value of the given cvar.

* `pfnGetStrCvar` / `QMM_GETSTRCVAR`  
    ```C
    const char* QMM_GETSTRCVAR(const char* cvar);
    ```
    Returns the string value of the given cvar. Similar to `QMM_VARARGS`, this uses an internal rotating buffer for the return value.

* `pfnGetGameEngine` / `QMM_GETGAMEENGINE`  
    ```C
    const char* QMM_GETGAMEENGINE();
    ```
    Returns the QMM short-code for the game engine that QMM and the plugin are loaded in.

* <a name="pfnArgv"></a>`pfnArgv` / `QMM_ARGV`  
    ```C
    void QMM_ARGV(intptr_t argn, char* buf, intptr_t buflen);
    ```
    Gets an argument to a server or client command from the engine.

    Similar to calling `QMM_SYSCALL(G_ARGV, argn, buf, buflen)` in some engines, except it also handles engine types that return the value directly by copying that return value into the given buffer, similar to:
    ```C
    char arg0[MAX_STRING_CHARS];
    strncpy(arg0, (const char*)QMM_SYSCALL(G_ARGV, 0), sizeof(arg0));
    arg0[sizeof(arg0) - 1] = '\0';
    ```

* `pfnInfoValueForKey` / `QMM_INFOVALUEFORKEY`  
    ```C
    const char* QMM_INFOVALUEFORKEY(const char* userinfo, const char* key);
    ```
    Functions the same as the `Info_ValueForKey` function in most games' SDKs.

    Userinfo and serverinfo strings are in the form "\key\value\key2\value2\" and this will parse one to find the value for the given key.

    Similar to `QMM_VARARGS`, this uses an internal rotating buffer for the return value.

* `pfnConfigGetStr` / `QMM_CFG_GETSTR`  
    ```C
    const char* QMM_CFG_GETSTR(const char* key);
    ```
    Gets a given string value from the QMM config file.

    Similar to `QMM_VARARGS`, this uses an internal rotating buffer for the return value.

    You can get nested values using `/` as a separator; assuming the following qmm2.json file, you would get `"value1"` from the key `"myplugin/key1"`:
    ```json
    {
        "myplugin": {
            "key1": "value1"
        }
    }
    ```

* `pfnConfigGetInt` / `QMM_CFG_GETINT`  
    ```C
    int QMM_CFG_GETINT(const char* key);
    ```
    Gets a given int value from the QMM config file.

    You can get nested values using `/` as a separator.

* `pfnConfigGetBool` / `QMM_CFG_GETBOOL`  
    ```C
    int QMM_CFG_GETBOOL(const char* key);
    ```
    Gets a given bool value (returned as an `int`) from the QMM config file.

    You can get nested values using `/` as a separator.

* `pfnConfigGetArrayStr` / `QMM_CFG_GETARRAYSTR`  
    ```C
    const char** QMM_CFG_GETARRAYSTR(const char* key);
    ```
    Gets a given string array value from the QMM config file.

    You can get nested values using `/` as a separator.
	
    Similar to `QMM_VARARGS`, this uses an internal rotating buffer for the return values.

    The return value is an array of `const char*`, with a NULL one to terminate the list; assuming the following qmm2.json file, you would get `{ "str1", "str2", NULL }` from the key `"myplugin/key1"`:
    ```json
    {
        "myplugin": {
            "key1": [
                "str1",
                "str2"
            ]
        }
    }
    ```

* `pfnConfigGetArrayInt` / `QMM_CFG_GETARRAYINT`  
    ```C
    int* QMM_CFG_GETARRAYINT(const char* key);
    ```
    Gets a given integer array value from the QMM config file.

    You can get nested values using `/` as a separator.

    Similar to `QMM_VARARGS`, this uses an internal rotating buffer for the return values.

    The return value is an array of `int`, with the first index containing the amount of remaining indexes; assuming the following qmm2.json file, you would get `{ 4, 1, 2, 3, 4 }` from the key `"myplugin/key1"`:
    ```json
    {
        "myplugin": {
            "key1": [ 1, 2, 3, 4 ]
        }
    }
    ```

* <a name="pfnGetConfigString"></a>`pfnGetConfigString` / `QMM_GETCONFIGSTRING`  
    ```C
    void QMM_GETCONFIGSTRING(intptr_t argn, char* buf, intptr_t buflen);
    ```
    Gets a given configstring from the engine.

    Similar to calling `QMM_SYSCALL(G_GET_CONFIGSTRING, index, buf, buflen)` in some engines, except it also handles engine types that return the value directly by copying that return value into the given buffer, similar to:
    ```C
    char configstring0[MAX_INFO_STRING];
    strncpy(configstring0, (const char*)QMM_SYSCALL(G_GET_CONFIGSTRING, 0), sizeof(configstring0));
    configstring0[sizeof(configstring0) - 1] = '\0';
    ```

* <a name="pfnPluginBroadcast"></a>`pfnPluginBroadcast` / `QMM_PLUGIN_BROADCAST`  
    ```C
    int QMM_PLUGIN_BROADCAST(const char* message, void* buf, intptr_t buflen);
    ```
    Send given message and data to all other plugins' `QMM_PluginMessage` function.

    Note the `message`, `buf`, and `buflen` arguments are sent verbatim to all plugins. QMM does not marshal or store any of the data.

* <a name="pfnPluginSend"></a>`pfnPluginSend` / `QMM_PLUGIN_SEND`  
    ```C
    int QMM_PLUGIN_SEND(plugin_id to_plid, const char* message, void* buf, intptr_t buflen);
    ```
    Send given message and data to the `QMM_PluginMessage` function of the plugin identified with `to_plid`.

    Note the `message`, `buf`, and `buflen` arguments are sent verbatim to the other plugin. QMM does not marshal or store any of the data.

* <a name="pfnQVMRegisterFunc"></a>`pfnQVMRegisterFunc` / `QMM_QVM_REGISTER_FUNC`  
    ```C
    int QMM_QVM_REGISTER_FUNC();
    ```
    Returns a new function ID for a QVM function hook. This ID is tied to the calling plugin. Returns 0 if the mod is not a QVM.

    If this function ID is assigned to a QVM function pointer (e.g. `ent->die = (decltype(ent->die))funcid;`), then this plugin's [`QMM_QVMHandler`](#QMM_QVMHandler) will be called with this ID as the `func` argument when that function (e.g. `ent->die(...)`) is called.

* <a name="pfnQVMExecFunc"></a>`pfnQVMExecFunc` / `QMM_QVM_EXEC_FUNC`  
    ```C
    int QMM_QVM_EXEC_FUNC(int funcid, int argc, int* argv);
    ```
    Executes a QVM function based on ID.

    If you obtain a QVM function pointer (e.g. `int old_die = (int)ent->die;`), then you can pass `old_die` to `QMM_QVM_EXEC_FUCN` to run it. This allows you to still call the original function of a QVM function hook.

* `pfnArgv2` / `QMM_ARGV2`  
    ```C
    const char* QMM_ARGV2(intptr_t argn);
    ```
	This performs the same function as [`QMM_ARGV`](#pfnArgv), except this returns the value instead of placing it in a provided buffer.

    Similar to `QMM_VARARGS`, this uses an internal rotating buffer for the return value.

* `pfnGetConfigString2` / `QMM_GETCONFIGSTRING2`  
	```C
	const char* QMM_GETCONFIGSTRING2(intptr_t index);
    ```
	This performs the same function as [`QMM_GETCONFIGSTRING`](#pfnGetConfigString), except this returns the value instead of placing it in a provided buffer.

    Similar to `QMM_VARARGS`, this uses an internal rotating buffer for the return value.

* `pfnModDir` / `QMM_GETMODDIR`  
	```C
	const char* QMM_GETMODDIR();
    ```
	This returns the current loaded mod directory based on the engine-specific cvar (typically `fs_game` or `game`).

    This returns the permanent value stored internally by QMM, so there are no life-time issues.

## plugin_vars
A plugin also needs to create an instance of the `plugin_vars` struct, which will receive a list of helper variables from QMM. The [`QMM_GIVE_PINFO()`](#qmm_give_pinfo) macro assumes this `plugin_vars` instance is called `g_pluginvars`.

This type is defined as:

```C
typedef struct {
    // Base address of the QVM memory block (automatically added to pointer args in syscalls). See GETPTR and SETPTR macros.
    intptr_t vmbase;
    // This is the function pointer used to call into the engine with a given G_ value and optional arguments. 
    eng_syscall syscall;
    // This is the function pointer used to call into the engine with a given G_ value and optional arguments packed in an intptr_t array.
    eng_syscall_args syscall_args;
    // This is the function pointer used to call into the mod with a given GAME_ value and optional arguments.
    mod_vmMain vMmain;
    // This is the function pointer used to call into the mod with a given GAME_ value and optional arguments packed in an intptr_t array.
    mod_vmMain_args vmMain_args;
} plugin_vars;
```

Many macros assume the struct pointer is stored in a `plugin_vars` named `g_pluginvars`:

```C
// Convert "ptr" from a QVM pointer to a real pointer, and cast to "cast" type. Generally only needed for pointers inside objects,
// like gent->client, as the pointers passed directly as syscall arguments (e.g. ent) are already converted by QMM.
#define GETPTR(ptr, cast)     ((ptr) ? (cast)((intptr_t)(ptr) + g_pluginvars.vmbase) : NULL)
// Convert "ptr" from a real pointer to a QVM pointer, and cast to "cast" type. This should only be used to refer to an object
// that already exists within the QVM, but you have a real pointer to (e.g. from GETPTR()). Giving the address of a real object
// to the QVM will likely result in a QVM run-time error due to access protection.
#define SETPTR(ptr, cast)     ((ptr) ? (cast)((intptr_t)(ptr) - g_pluginvars.vmbase) : NULL)

// Call the engine with varargs
#define QMM_SYSCALL         (g_pluginvars.syscall)
// Call the engine with intptr_t array of args
#define QMM_SYSCALL_ARGS    (g_pluginvars.syscall_args)
// Call the mod with varargs
#define QMM_VMMAIN          (g_pluginvars.vmMain)
// Call the mod with intptr_t array of args
#define QMM_VMMAIN_ARGS     (g_pluginvars.vmMain_args)
```

* `GETPTR(ptr, cast)` and `SETPTR(ptr, cast)`  
    ```C
    // Base address of the QVM memory block (automatically added to pointer args in syscalls). See GETPTR and SETPTR macros.
	intptr_t vmbase;
    #define GETPTR(ptr, cast)     ((ptr) ? (cast)((intptr_t)(ptr) + g_pluginvars.vmbase) : NULL)
    #define SETPTR(ptr, cast)     ((ptr) ? (cast)((intptr_t)(ptr) - g_pluginvars.vmbase) : NULL)
    ```
    `vmbase` holds the base address of a QVM's data segment. Pointers in a QVM are stored as a relative offset to that, and so must be converted when accessing. QMM handles this automatically for arguments and return values in/out of the QVM, but for any other pointer, such as a `gentity_t*`'s `client` member (i.e. `ent->client`), you must convert it with one of these macros. `GETPTR` will take a QVM pointer and make a real pointer:  

    ```C
    gentity_t* ent = /* get entity */;
    gclient_t* client = GETPTR(ent->client, gclient_t*);
    ```
    `SETPTR` will take a real pointer and make a QVM pointer:

    ```C
    // arbitrary example to set an entity's classname to "mypluginentity"
    gentity_t* ent = /* get entity */;
    ent->classname = SETPTR("mypluginentity", char*);
    ```
    Note that these 2 macros work even if the mod is not a QVM, so you don't need to do any additional checks. Also note that unless you set "verifydata" to false in the qmm2.json config file, using `SETPTR` to store pointers that did not originate from the QVM will likely result in a run-time error upon access.

* `QMM_SYSCALL`  
    ```C
	#define QMM_SYSCALL         (g_pluginvars.syscall)
	```
	This is how a plugin will call directly into the engine with varargs arguments.
	
* `QMM_SYSCALL_ARGS`  
    ```C
	#define QMM_SYSCALL_ARGS    (g_pluginvars.syscall_args)
	```
	This is how a plugin will call directly into the engine with an `intptr_t` array of arguments (like are passed to the hook functions themselves).
	
* `QMM_VMMAIN`  
    ```C
	#define QMM_VMMAIN          (g_pluginvars.vmMain)
	```
	This is how a plugin will call directly into the mod with varargs arguments.
	
* `QMM_VMMAIN_ARGS`  
    ```C
	#define QMM_VMMAIN_ARGS     (g_pluginvars.vmMain_args)
	```
	This is how a plugin will call directly into the mod with an `intptr_t` array of arguments (like are passed to the hook functions themselves).
	
# Other Macros
## QMM_GIVE_PINFO()
This macro is to be used inside `QMM_Query` to give QMM the plugin's struct pointers:

```C
// Pass pointers to QMM in QMM_Query
#define QMM_GIVE_PINFO() do { \
            *plugininfo = &g_plugininfo; \
            *pluginfuncs = &g_pluginfuncs; \
            *pluginvars = &g_pluginvars; \
        } while (0)

C_DLLEXPORT void QMM_Query(plugin_info** plugininfo, plugin_funcs** pluginfuncs, plugin_vars** pluginvars) {
    // Give QMM our struct pointers
    QMM_GIVE_PINFO();
}
```
It assumes the global structs is named `g_plugininfo`, `g_pluginfuncs`, and `g_pluginvars`.

# Functions
QMM plugins *must* export the following functions:

```C
C_DLLEXPORT void QMM_Query(plugin_info** plugininfo, plugin_funcs** pluginfuncs, plugin_vars** pluginvars);
C_DLLEXPORT int QMM_Attach();
C_DLLEXPORT void QMM_Detach();
C_DLLEXPORT intptr_t QMM_vmMain(result_vars* results, intptr_t cmd, intptr_t* args);
C_DLLEXPORT intptr_t QMM_vmMain_Post(result_vars* results, intptr_t cmd, intptr_t* args);
C_DLLEXPORT intptr_t QMM_syscall(result_vars* results, intptr_t cmd, intptr_t* args);
C_DLLEXPORT intptr_t QMM_syscall_Post(result_vars* results, intptr_t cmd, intptr_t* args);
```

They may optionally export the following functions if they desire the functionality:
```C
C_DLLEXPORT void QMM_PluginMessage(plugin_id from_plid, const char* message, void* buf, intptr_t buflen, int is_broadcast);
C_DLLEXPORT int QMM_QVMHandler(int func, int* args);
```

## `QMM_Query`  
```C
C_DLLEXPORT void QMM_Query(plugin_info** plugininfo, plugin_funcs** pluginfuncs, plugin_vars** pluginvars);
```
This is the first function called in a QMM plugin. It is only to provide plugin pointers and information to QMM, especially the plugin interface version (PIFV) variables which it immediately checks for compatibility. This function should pretty much only call the [`QMM_GIVE_PINFO()`](#qmm_give_pinfo) macro and nothing else.

## `QMM_Attach`  
```C
C_DLLEXPORT int QMM_Attach();
```
This is the next function called. It allows for initialization with a matching de-initialization call later (`QMM_Detach`). You can use QMM helper functions here, and some calls into the engine with `QMM_SYSCALL` may work as well depending on the game.

The return from this function is treated as a boolean. Return `0` to signal load failure to QMM, or any other value to signal load success.  

## QMM_Detach
```C
C_DLLEXPORT void QMM_Detach();
```
Provided `QMM_Attach` was called, this is the last function called in a QMM plugin. It is provided to give a plugin a chance to perform any cleanup for resources that it may have initialized in `QMM_Attach`. This is typically empty (but must be provided).

## QMM_vmMain
```C
C_DLLEXPORT intptr_t QMM_vmMain(result_vars* results, intptr_t cmd, intptr_t* args);
```
This function is called in all plugins *before* the mod's `vmMain` is called. `cmd` is the `GAME_` message for this call and `args` is an array of arguments. The same array is passed to all plugins (including the `QMM_vmMain_Post` callback) and the mod, so you can modify an argument in-place to affect the call-chain.

You should do engine-dependent initialization in a `if (cmd == GAME_INIT) {` block, like print a version message, register cvars, etc:

```C
C_DLLEXPORT intptr_t QMM_vmMain(result_vars* results, intptr_t cmd, intptr_t* args) {
    if (cmd == GAME_INIT) {
        // init msg
        QMM_WRITEQMMLOG(QMMLOG_INFO, "MyPlugin v1.0.0 by Kevin Masterson is loaded\n");
        // register cvars
        QMM_SYSCALL(G_CVAR_REGISTER, nullptr, "myplugin_version", "1.0.0", CVAR_ROM | CVAR_SERVERINFO);
    }

    QMM_RET_IGNORED(0);
}
```

Note that in `GAME_INIT`, the mod has been loaded into memory but it hasn't run its own initialization code yet, so it is best not to call into the mod with `QMM_VMMAIN` or `QMM_VMMAIN_ARGS`.

From here, you can get information about the current running return value with the [`QMM_VAR_FINAL_RETURN`](#final_return), and [`QMM_VAR_HIGH_RES`](#high_result) macros.

## QMM_vmMain_Post
```C
C_DLLEXPORT intptr_t QMM_vmMain_Post(result_vars* results, intptr_t cmd, intptr_t* args);
```
This function is called in all plugins *after* the mod's `vmMain` is called. `cmd` is the `GAME_` message for this call and `args` is an array of arguments.

From here, you can get information about the mod's `vmMain` return value with the [`QMM_VAR_FINAL_RETURN`](#final_return), [`QMM_VAR_REAL_RETURN`](#real_return), and [`QMM_VAR_HIGH_RES`](#high_result) macros.

Note that in `GAME_SHUTDOWN`, the mod's `vmMain(GAME_SHUTDOWN)` has been called already, but the mod has not yet been unloaded from memory, so it is best not to call into the mod with `QMM_VMMAIN` or `QMM_VMMAIN_ARGS`.

## QMM_syscall
```C
C_DLLEXPORT intptr_t QMM_syscall(result_vars* results, intptr_t cmd, intptr_t* args);
```
This function is called in all plugins *before* the engine's `syscall` is called. `cmd` is the `G_` message for this call and `args` is an array of arguments. The same array is passed to all plugins (including the `QMM_syscall_Post` callback) and the engine, so you can modify an argument in-place to affect the call-chain.

From here, you can get information about the current running return value with the [`QMM_VAR_FINAL_RETURN`](#final_return), and [`QMM_VAR_HIGH_RES`](#high_result) macros.

A common sight in this function is a check for `cmd == G_LOCATE_GAME_DATA`. This is the engine function games call to tell the engine where the game entity data is located. _(Note some engines only provide entity data, not client data in this call)_. This is generally how a plugin will access this information in the future:

```C
gentity_t* g_gents = nullptr;
intptr_t g_numgents = 0;
intptr_t g_gentsize = 0;
gclient_t* g_clients = nullptr;
intptr_t g_clientsize = 0;

C_DLLEXPORT intptr_t QMM_syscall(result_vars* results, intptr_t cmd, intptr_t* args) {
    if (cmd == G_LOCATE_GAME_DATA) {
        g_gents = (gentity_t*)(args[0]);
        g_numgents = args[1];
        g_gentsize = args[2];
        g_clients = (gclient_t*)(args[3]);
        g_clientsize = args[4];
    }

    QMM_RET_IGNORED(0);
}
```

Assuming you save the variables from `G_LOCATE_GAME_DATA` with the names in the code example above, there are some macros to facilitate accessing entities:

```C
/* Some helpful macros assuming you've stored entity/client info in a G_LOCATE_GAME_DATA hook */

// Get a gentity_t* by entity number (check g_gents for NULL first)
#define ENT_FROM_NUM(index)     ((gentity_t*)((unsigned char*)g_gents + g_gentsize * (index)))
// Get a entity number by gentity_t* (check g_gents for NULL and g_gentsize for 0 first)
#define NUM_FROM_ENT(ent)       ((int)((unsigned char*)(ent) - (unsigned char*)g_gents) / g_gentsize)
// Get a gclient_t* by client number (check g_clients for NULL first)
#define CLIENT_FROM_NUM(index)  ((gclient_t*)((unsigned char*)g_clients + g_clientsize * (index)))
// Get a client number by gclient_t* (check g_clients for NULL and g_clientsize for 0 first)
#define NUM_FROM_CLIENT(client) ((int)((unsigned char*)(client) - (unsigned char*)g_clients) / g_clientsize)
```

* `ENT_FROM_NUM(index)`  
This will return the *index*th entity as a `gentity_t*`:

    ```C
    C_DLLEXPORT intptr_t QMM_vmMain(result_vars* results, intptr_t cmd, intptr_t* args) {
        if (cmd == GAME_CLIENT_BEGIN) {
            gentity_t* ent = ENT_FROM_NUM(args[0]);
            gclient_t* client = GETPTR(ent->client, gclient_t*);
            /* do things with this player's ent or client pointers */
        }

        QMM_RET_IGNORED(0);
    }
    ```

* `NUM_FROM_ENT(ent)`  
    If you have a gentity_t*, this will convert it into the index of the entities array.

* `CLIENT_FROM_NUM(index)`  
    This will return the *index*th client as a `gclient_t*`:

    ```C
    C_DLLEXPORT intptr_t QMM_vmMain(result_vars* results, intptr_t cmd, intptr_t* args) {
        if (cmd == GAME_CLIENT_BEGIN) {
            gclient_t* client = CLIENT_FROM_NUM(args[0]);
            /* do things with this player's client pointer */
        }

        QMM_RET_IGNORED(0);
    }
    ```

* `NUM_FROM_CLIENT(client)`  
    If you have a gclient_t*, this will convert it into the index of the clients array.

## QMM_syscall_Post
```C
C_DLLEXPORT intptr_t QMM_syscall_Post(result_vars* results, intptr_t cmd, intptr_t* args);
```
This function is called in all plugins *after* the engine's `syscall` is called. `cmd` is the `G_` message for this call and `args` is an array of arguments.

From here, you can get information about the engine's `syscall` return value with the [`QMM_VAR_FINAL_RETURN`](#final_return), [`QMM_VAR_REAL_RETURN`](#real_return), and [`QMM_VAR_HIGH_RES`](#high_result) macros.

## QMM_PluginMessage
```C
C_DLLEXPORT void QMM_PluginMessage(plugin_id from_plid, const char* message, void* buf, intptr_t buflen, int is_broadcast);
```
This function receives messages from other plugins using the [`QMM_PLUGIN_BROADCAST`](#pfnPluginBroadcast) and [`QMM_PLUGIN_SEND`](#pfnPluginSend) functions. `from_plid` is the `plugin_id` of the calling plugin. You can use this if sending a message back using [`QMM_PLUGIN_SEND`](#pfnPluginSend).

## QMM_QVMHandler
```C
C_DLLEXPORT int QMM_QVMHandler(int func, int* args);
```
This function receives callbacks for registered QVM funcs. `func` is the function ID that was previously registered with [`QMM_QVM_REGISTER_FUNC`](#pfnQVMRegisterFunc).

This example installs a new function hook into each player's `ent->die` pointer, so that this plugin's `new_die_real` function is called instead. In `new_die_real`, the original `die` function is called. It checks `QMM_ISQVM()` before calling `old_die` to determine whether to just call it directly or to use [`QMM_QVM_EXEC_FUNC`](#pfnQVMExecFunc).

```C
// function pointer for old ent->die function
void (*old_die)(gentity_t*, gentity_t*, gentity_t*, int, int) = nullptr;

// new hook function
void new_die_real(gentity_t* self, gentity_t* inflictor, gentity_t* attacker, int damage, int mod) {
    /* do something when 'self' player dies */

    if (QMM_ISQVM(PLID)) {
        int args[5] = { SETPTR(self, int), SETPTR(inflictor, int), SETPTR(attacker, int), damage, mod };
        QMM_QVM_EXEC_FUNC((int)old_die, 5, args);
    }
    else
        old_die(self, inflictor, attacker, damage, mod);
}

// function pointer for new ent->die function (default to new_die_real)
void (*new_die)(gentity_t*, gentity_t*, gentity_t*, int, int) = new_die_real;

C_DLLEXPORT intptr_t QMM_vmMain(result_vars* results, intptr_t cmd, intptr_t* args) {
    if (cmd == GAME_INIT) {
        // if QVM, register QVM func ID for new_die. don't overwrite pointer if not QVM
        if (QMM_ISQVM(PLID))
            new_die = (decltype(new_die))QMM_QVM_REGISTER_FUNC(PLID);
    }
    else if (cmd == GAME_CLIENT_THINK) {
        gentity_t* ent = ENT_FROM_NUM(args[0]);
        if (!ent)
            QMM_RET_IGNORED(0);
        gclient_t* client = GETPTR(ent->client, gclient_t*);
        // player just spawned, replace die function
        if (client && (client->ps.pm_flags & PMF_RESPAWNED) == PMF_RESPAWNED) {
            if (!old_die)
                old_die = ent->die;
            ent->die = new_die;
        }
    }
    QMM_RET_IGNORED(0);
}

C_DLLEXPORT int QMM_QVMHandler(int func, int* args) {
    if (func == (int)new_die) {
        new_die_real(GETPTR(args[0], gentity_t*), GETPTR(args[1], gentity_t*), GETPTR(args[2], gentity_t*), args[3], args[4]);
    }
    return 0;
}
```

# Notes

## Changes
Prior versions of the QMM API used different type names that ended with `_t`. To reduce clashes with reserved symbol names, they have all been renamed to the ones shown in this document.

## Quake 2 differences
Most Quake 2 games (QUAKE2, Q2R, SIN) will only pass server commands to the gamedll when run with the "sv" server command built into the engine. For example, to get the output of "qmm help" on a Quake 2 server, you will need to run:

    sv qmm help

This "sv" argument is passed directly to the gamedll as-is, so make sure to check for "sv" in your `GAME_CONSOLE_COMMAND` handler before jumping to the next argument for the actual command, like:

    // handle stripper_dump command
    else if (cmd == GAME_CONSOLE_COMMAND) {
        const char* arg = QMM_ARGV2(0);
        
        // if command is "sv", then check the next arg
        if (str_striequal(arg, "sv"))
            arg = QMM_ARGV2(1);

        if (str_striequal(arg, "stripper_dump") || str_striequal(arg, "/stripper_dump")) {
            // do whatever
        }
    }

Note that stripper_qmm also checks for the command with a leading "/" since some engines automatically prepend this to commands. This is the general best practice for generically handling server commands.

Another Quake 2 game, Soldier of Fortune, does not provide any gamedll command functionality. To fake it, QMM uses the `cvarcommand_t` field of the cvars in this engine. Whenever the value of a cvar is changed that has a `cvarcommand_t` callback function pointer, it will be executed. QMM will then grab the string value of the cvar, split it into args, call QMM's vmMain(GAME_CONSOLE_COMMAND) handler and provide the args through the normal `G_ARGC`/`G_ARGC`/`G_ARGS` mechanisms. QMM provides a simple way to "register" server commands for plugins for `GAME_SOF`, where you only need to add 1 call in `GAME_INIT`:

    #if defined(GAME_SOF)
        // register cmd for SOF
        // void G_QMM_REGISTER_CONSOLE_COMMAND(const char *cmd)
        QMM_SYSCALL(G_QMM_REGISTER_CONSOLE_COMMAND, "stripper_dump");
    #endif
 
After this, the standard `GAME_CONSOLE_COMMAND` you already have for all the other game engines will work the same. The only caveat is that arg-less commands will not work, as the cvar callback is only fired when the cvar value is changed, requiring a dummy argument to trigger, like:

    stripper_dump x

instead of just:

    stripper_dump