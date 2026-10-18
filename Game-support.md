## Full support
| Game | QMM code | API type | QVM support | 64-bit support | Notes |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- |
| Call of Duty (MP) | CODMP | vmMain | | ❌ | v1.5+, same API as CoDUO. no 64-bit engine known |
| Call of Duty: United Offensive (MP) | CODUOMP | vmMain | | ❌ | v1.5+, same API as CoDMP. no 64-bit engine known |
| Call of Duty v1.1 (MP) | COD11MP | vmMain | | ❌ | older API, won't be auto-detected (set `game` to "COD11MP" in qmm2.json). no 64-bit engine known |
| Medal of Honor: Allied Assault | MOHAA | GetGameAPI | | ❓ | 64-bit support with [OpenMoHAA](https://www.openmohaa.org/) untested/unsupported (different API) |
| Medal of Honor: Breakthrough | MOHBT | GetGameAPI | | ❓ | 64-bit support with [OpenMoHAA](https://www.openmohaa.org/) untested/unsupported (different API) |
| Medal of Honor: Spearhead | MOHSH | GetGameAPI | | ❓ | 64-bit support with [OpenMoHAA](https://www.openmohaa.org/) untested/unsupported (different API) |
| Quake 2 | QUAKE2 | GetGameAPI | | ❓ | will look into Yamagi |
| Quake 2 Remastered | Q2R | GetGameAPI | | ✔️ | engine is 64-bit Windows only (no dedicated server) |
| Quake 3 Arena | Q3A | vmMain | ✔️ | ❓ | 64-bit support with [ioquake3](https://ioquake3.org/) untested/unsupported (issue #37) |
| Return to Castle Wolfenstein (MP) | RTCWMP | vmMain | ✔️ | ✔️ | [ioRTCW](https://github.com/iortcw/iortcw) provides 64-bit + QVM support; QMM supports QVM even if loaded in retail engine |
| Return to Castle Wolfenstein (SP) | RTCWSP | vmMain | | ✔️ | [ioRTCW](https://github.com/iortcw/iortcw) provides 64-bit support  |
| SiN | SIN | GetGameAPI | | ❌ | |
| Soldier of Fortune | SOF | GetGameAPI | | ❌ | no 64-bit or Linux engine known. the current v1.1 SDK differs vastly from the existing 1.07f binary from GOG, and there are numerous offset/virtual issues trying to interface with entities and player inventories |
| Soldier of Fortune II: Double Helix (MP) | SOF2MP | vmMain | ✔️ | ❌ | no 64-bit engine known |
| Soldier of Fortune II: Double Helix (SP) | SOF2SP | GetGameAPI | | ❌ | no SDK, not all imports/exports known. no 64-bit engine known |
| Star Trek Voyager: Elite Force (SP) | STVOYSP | GetGameAPI | | ❌ | no 64-bit engine known |
| Star Trek Voyager: Elite Force (Holomatch) | STVOYHM | vmMain | ✔️ | ❓ | 64-bit support with [efport](http://thilo.tjps.eu/efport-progress/) untested/unsupported (unsure if it is even completed) |
| Star Trek: Elite Force II | STEF2 | GetGameAPI | | ❌ | no 64-bit engine known |
| Star Wars Jedi Knight: Jedi Academy (SP) | JASP | GetGameAPI | | ✔️ | 64-bit support with [OpenJK](https://openjk.org) |
| Star Wars Jedi Knight: Jedi Academy (MP) | JAMP | vmMain or GetGameAPI | | ✔️ | 64-bit support with [OpenJK](https://openjk.org) |
| Star Wars Jedi Knight II: Jedi Outcast (SP) | JK2SP | GetGameAPI | | ❌ | [OpenJK](https://openjk.org) is not fully ready for SP yet (maybe [JK2MV](https://jk2mv.org/)?) |
| Star Wars Jedi Knight II: Jedi Outcast (MP) | JK2MP | vmMain | ✔️ | ❌ | [OpenJK](https://openjk.org) does not play MP yet (maybe [JK2MV](https://jk2mv.org/)?) |
| Wolfenstein: Enemy Territory | WET | vmMain | | ❓ | 64-bit support with [ETLegacy](https://etlegacy.com) untested/unsupported (issue #36) |

## Other games

### Have game
| Game | QMM code | API type | QVM support | 64-bit support | Notes |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- |
| Anachronox | ❌ | GetGameAPI❓ | ❌ | ❓ | [SDK](https://code.idtech.space/ion-storm/anachronox-sdk) - does not appear to have mod DLL source available. gamex86.dll appears to have (in addition to GetGameAPI and "QDllEntry?") many more exported functions related to entities, similar to Half-Life mod DLLs. Beginning work in [dev_anachronox](https://github.com/thecybermind/qmm2/tree/dev_anachronox) branch |

### Do not have game
| Game | QMM code | API type | QVM support | 64-bit support | Notes |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- |
| American McGee's Alice| ❌ | ❓ | ❓ | ❓ | game is on the ["GOG Dreamlist"](https://www.gog.com/dreamlist/game/american-mcgee-s-alice) |
| Blood 2: The Chosen | ❌ | CreateServerShell? | ❌ | ❓ | [SDK?](https://github.com/videogamepreservation/blood2/) |
| Heavy Metal: F.A.K.K. 2 | ❌ | GetGameAPI | ❓ | ❓ | [SDK](https://code.idtech.space/ritual/fakk2-sdk) - game is on the ["GOG Dreamlist"](https://www.gog.com/dreamlist/game/heavy-metal-f-a-k-k-2) |
| Hexen 2 | ❌ | ❓ | ❓ | ❓ | [SDK](https://code.idtech.space/raven/hexen2) - does not appear to have a separate mod DLL design |
| Heretic 2 | ❌ | GetGameApi | ❓ | ❓ | [SDK](https://code.idtech.space/raven/heretic2-sdk) - game not available on GOG |
| Kingpin: Life of Crime | ❌ | GetGameApi | ❌ | ❓ | [SDK](https://code.idtech.space/xatrix/kingpin-sdk) |

### No support
| Game | QMM code | API type | QVM support | 64-bit support | Notes |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- |
| | | | | | |

### No existing SDK/source
| Game | QMM code | API type | QVM support | 64-bit support | Notes |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- |
| Call of Duty (SP) | CODSP | vmMain | | ❌ | gamex86.dll. no 64-bit engine known |
| Call of Duty: United Offensive (SP) | CODUOSP | vmMain | | ❌ | same API as CODSP? uo_gamex86.dll. no 64-bit engine known |

## Add game support
* [Adding game support](https://github.com/thecybermind/qmm2/wiki/Adding-game-support)
