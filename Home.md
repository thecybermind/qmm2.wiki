**QMM** is a server-side plugin manager for games based on the Quake 3 engine. Originally created in 2004, it functions similar to [Metamod](http://metamod.org/) for Half-Life and [Metamod:Source](https://www.sourcemm.net/) for the Source engine (Half-Life 2).

It hooks communication between the server engine and the game logic (the mod). It allows for plugins to be loaded in-between which can add or change functionality without having to change the mod itself.

#### How to use 
* [Installation](https://github.com/thecybermind/qmm2/wiki/Installation)
* [Game support list](https://github.com/thecybermind/qmm2/wiki/Game-support)
* [Plugin list](https://github.com/thecybermind/qmm2/wiki/Plugin-List)  

#### Developer information
* [How QMM works](https://github.com/thecybermind/qmm2/wiki/How-QMM-works)
* [QVM information](https://github.com/thecybermind/qmm2/wiki/QVM)
* [Building QMM](https://github.com/thecybermind/qmm2/wiki/Building-QMM)
* [Adding game support](https://github.com/thecybermind/qmm2/wiki/Adding-game-support)
* [Writing a QMM plugin](https://github.com/thecybermind/qmm2/wiki/Writing-a-QMM-plugin)

#### History

I began writing QMM while at University of Maryland in 2004, and the code was originally hosted on SourceForge while the main site was hosted on PlanetQuake.

[Originally](https://github.com/thecybermind/qmm-beta/), it only supported DLL mods, and QVM interpreting was done with a separate DLL called [QMMVM](https://github.com/thecybermind/qmmvm/) that would be loaded by QMM as the mod DLL. It originally only supported Quake 3.

Eventually (still in 2004, I believe), I [rewrote QMM](https://github.com/thecybermind/qmm/) to contain the QVM interpreter built-in, and slowly added support for other games, including Jedi Knight II: Jedi Outcast, Jedi Knight: Jedi Academy, Return to Castle Wolfenstein (Multiplayer and Singleplayer), and Wolfenstein: Enemy Territory. Game support at the time required a different binary for every game.

Eventually, I stopped working on it, and only did anything related to it when a few people emailed me.

In 2015, long after PlanetQuake disappeared and SourceForge went downhill, I moved code to repos here on GitHub, but otherwise left them untouched.

Starting in March 2025, I have begun working on QMM (and various plugins) again as QMM2.