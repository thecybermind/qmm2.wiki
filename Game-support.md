## Full support
| Game | QMM code | API type | QVM support | Notes |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| Call of Duty (MP) | CODMP | vmMain | no | v1.5+, same API as CoDUO |
| Call of Duty: United Offensive (MP) | CODUOMP | vmMain | no | same API as CoD v1.5 |
| Call of Duty v1.1 (MP) | COD11MP | vmMain | no | older API, won't be auto-detected; set `game` to "COD11MP" in qmm2.json |
| Medal of Honor: Allied Assault | MOHAA | GetGameAPI | no | [64-bit support](https://www.openmohaa.org/) untested/unsupported (different API) |
| Medal of Honor: Breakthrough | MOHBT | GetGameAPI | no | same API as MOH: Spearhead |
| Medal of Honor: Spearhead | MOHSH | GetGameAPI | no | same API as MOH: Breakthrough |
| Quake 2 | QUAKE2 | GetGameAPI | no | |
| Quake 2 Remastered | Q2R | GetGameAPI | no | engine is 64-bit Windows only |
| Quake 3 Arena | Q3A | vmMain | yes | [64-bit support](https://ioquake3.org/) |
| Return to Castle Wolfenstein (MP) | RTCWMP | vmMain | no | [64-bit support](https://github.com/iortcw/iortcw) untested/unsupported |
| Return to Castle Wolfenstein (SP) | RTCWSP | vmMain | no | [64-bit support](https://github.com/iortcw/iortcw) untested/unsupported |
| SiN | SIN | GetGameAPI | no | |
| Soldier of Fortune II: Double Helix (MP) | SOF2MP | vmMain | yes | |
| Soldier of Fortune II: Double Helix (SP) | SOF2MP | GetGameAPI | no | no SDK, still discovering some syscalls |
| Star Trek Voyager: Elite Force (SP) | STVOYSP | GetGameAPI | no | |
| Star Trek Voyager: Elite Force (Holomatch) | STVOYHM | vmMain | yes | [64-bit support](http://thilo.tjps.eu/efport-progress/) untested/unsupported |
| Star Trek: Elite Force II | STEF2 | GetGameAPI | no | |
| Star Wars Jedi Knight: Jedi Academy (SP) | JASP | GetGameAPI | no | |
| Star Wars Jedi Knight: Jedi Academy (MP) | JAMP | vmMain | no | [64-bit support](https://github.com/JACoders/OpenJK) untested/unsupported |
| Star Wars Jedi Knight II: Jedi Outcast (SP) | JK2SP | GetGameAPI | no | |
| Star Wars Jedi Knight II: Jedi Outcast (MP) | JK2MP | vmMain | yes | [unfinished 64-bit support](https://github.com/JACoders/OpenJK) untested/unsupported |
| Wolfenstein: Enemy Territory | WET | vmMain | no | [64-bit support](https://github.com/etfdevs/ETe) untested/unsupported |

## Experimental support
### Have game
| Game | QMM code | API type | QVM support | Notes |
| ----------- | ----------- | ----------- | ----------- | ----------- |

### Do not have game
| Game | QMM code | API type | QVM support | Notes |
| ----------- | ----------- | ----------- | ----------- | ----------- |

## No support
| Game | QMM code | API type | QVM support | Notes |
| ----------- | ----------- | ----------- | ----------- | ----------- |

## No existing SDK/source
| Game | QMM code | API type | QVM support | Notes |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| Call of Duty (SP) | CODSP | vmMain | no | gamex86.dll |
| Call of Duty: United Offensive (SP) | CODUOSP | vmMain | no | same API as CoD? uo_gamex86.dll |

## Add game support
* [Adding game support](https://github.com/thecybermind/qmm2/wiki/Adding-game-support)
