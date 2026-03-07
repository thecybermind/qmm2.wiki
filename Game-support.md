## Full support
| Game | QMM code | API type | QVM support | 64-bit support | Notes |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- |
| Call of Duty (MP) | CODMP | vmMain | | ❌ | v1.5+, same API as CoDUO |
| Call of Duty: United Offensive (MP) | CODUOMP | vmMain | | ❌ | v1.5+, same API as CoDMP |
| Call of Duty v1.1 (MP) | COD11MP | vmMain | | ❌ | older API, won't be auto-detected (set `game` to "COD11MP" in qmm2.json) |
| Medal of Honor: Allied Assault | MOHAA | GetGameAPI | | ❓ | 64-bit support with [OpenMoHAA](https://www.openmohaa.org/) untested/unsupported (different API) |
| Medal of Honor: Breakthrough | MOHBT | GetGameAPI | | ❓ | same API as MOH: Spearhead |
| Medal of Honor: Spearhead | MOHSH | GetGameAPI | | ❓ | same API as MOH: Breakthrough |
| Quake 2 | QUAKE2 | GetGameAPI | | ❓ | will look into Yamagi |
| Quake 2 Remastered | Q2R | GetGameAPI | | ✔️ | engine is 64-bit Windows only (no dedicated server) |
| Quake 3 Arena | Q3A | vmMain | ✔️ | ❓ | 64-bit support with [ioquake3](https://ioquake3.org/) untested/unsupported (issue #37) |
| Return to Castle Wolfenstein (MP) | RTCWMP | vmMain | ✔️ | ✔️ | 64-bit + QVM support with [ioRTCW](https://github.com/iortcw/iortcw) |
| Return to Castle Wolfenstein (SP) | RTCWSP | vmMain | | ✔️ | 64-bit support with [ioRTCW](https://github.com/iortcw/iortcw) |
| SiN | SIN | GetGameAPI | | ❌ | |
| Soldier of Fortune II: Double Helix (MP) | SOF2MP | vmMain | ✔️ | ❌ | |
| Soldier of Fortune II: Double Helix (SP) | SOF2MP | GetGameAPI | | ❌ | no SDK, not all imports/exports known |
| Star Trek Voyager: Elite Force (SP) | STVOYSP | GetGameAPI | | ❌ | |
| Star Trek Voyager: Elite Force (Holomatch) | STVOYHM | vmMain | ✔️ | ❓ | 64-bit support with [efport](http://thilo.tjps.eu/efport-progress/) untested/unsupported (unsure if it is even completed) |
| Star Trek: Elite Force II | STEF2 | GetGameAPI | | ❌ | |
| Star Wars Jedi Knight: Jedi Academy (SP) | JASP | GetGameAPI | | ✔️ | 64-bit support with [OpenJK](https://openjk.org) |
| Star Wars Jedi Knight: Jedi Academy (MP) | JAMP | vmMain or GetGameAPI | | ✔️ | 64-bit support with [OpenJK](https://openjk.org) |
| Star Wars Jedi Knight II: Jedi Outcast (SP) | JK2SP | GetGameAPI | | ❌ | [OpenJK](https://openjk.org) is not fully ready for SP yet (JK2MV?) |
| Star Wars Jedi Knight II: Jedi Outcast (MP) | JK2MP | vmMain | ✔️ | ❌ | [OpenJK](https://openjk.org) does not play MP yet (JK2MV?) |
| Wolfenstein: Enemy Territory | WET | vmMain | | ❓ | 64-bit support with [ETLegacy](https://etlegacy.com) untested/unsupported (issue #36) |

## Experimental support
### Have game
| Game | QMM code | API type | QVM support | 64-bit support | Notes |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- |
| | | | | | |

### Do not have game
| Game | QMM code | API type | QVM support | 64-bit support | Notes |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- |
| | | | | | |

## No support
| Game | QMM code | API type | QVM support | 64-bit support | Notes |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- |
| | | | | | |

## No existing SDK/source
| Game | QMM code | API type | QVM support | 64-bit support | Notes |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- |
| Call of Duty (SP) | CODSP | vmMain | | ❌ | gamex86.dll |
| Call of Duty: United Offensive (SP) | CODUOSP | vmMain | | ❌ | same API as CODSP? uo_gamex86.dll |

## Add game support
* [Adding game support](https://github.com/thecybermind/qmm2/wiki/Adding-game-support)
