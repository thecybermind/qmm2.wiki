## Full Support
| Game | QMM code | API type | QVM support | 64-bit support | Notes |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- |
| [Call of Duty (MP)](https://store.steampowered.com/app/1938090/Call_of_Duty/) | CODMP | vmMain | | ❌ | v1.5+, same API as CoDUO. No 64-bit engine known. |
| [Call of Duty: United Offensive (MP)](https://store.steampowered.com/app/2640/Call_of_Duty_United_Offensive/) | CODUOMP | vmMain | | ❌ | v1.5+, same API as CoDMP. No 64-bit engine known. |
| [Call of Duty v1.1 (MP)](https://store.steampowered.com/app/1938090/Call_of_Duty/) | COD11MP | vmMain | | ❌ | Older API, won't be auto-detected (set `game` to "COD11MP" in qmm2.json). No 64-bit engine known. |
| [Kingpin: Life of Crime](https://www.gog.com/en/game/kingpin_life_of_crime) | KINGPIN | GetGameApi | | ❌ | No 64-bit engine known. |
| [Medal of Honor: Allied Assault](https://www.gog.com/en/game/medal_of_honor_allied_assault_war_chest) | MOHAA | GetGameAPI | | ❓ | 64-bit support with [OpenMoHAA](https://www.openmohaa.org/) untested/unsupported (different API). |
| [Medal of Honor: Breakthrough](https://www.gog.com/en/game/medal_of_honor_allied_assault_war_chest) | MOHBT | GetGameAPI | | ❓ | 64-bit support with [OpenMoHAA](https://www.openmohaa.org/) untested/unsupported (different API). |
| [Medal of Honor: Spearhead](https://www.gog.com/en/game/medal_of_honor_allied_assault_war_chest) | MOHSH | GetGameAPI | | ❓ | 64-bit support with [OpenMoHAA](https://www.openmohaa.org/) untested/unsupported (different API). |
| [Quake 2](https://www.gog.com/en/game/quake_ii_quad_damage) | QUAKE2 | GetGameAPI | | ✔️ | Works with [Q2 RTX](https://www.gog.com/en/game/quake_ii_rtx). Will look into Yamagi engine. |
| [Quake 2 Remastered](https://store.steampowered.com/app/2320/Quake_II/) | Q2R | GetGameAPI | | ✔️ | Engine is 64-bit Windows only, with no dedicated server. This is called [Quake 2 Enhanced](https://www.gog.com/en/game/quake_ii_quad_damage) on GOG. |
| [Quake 3 Arena](https://store.steampowered.com/app/2200/Quake_III_Arena/) | Q3A | vmMain | ✔️ | ❓ | 64-bit support with [ioquake3](https://ioquake3.org/) untested/unsupported (issue #37). |
| [Return to Castle Wolfenstein (MP)](https://store.steampowered.com/app/9010/Return_to_Castle_Wolfenstein/) | RTCWMP | vmMain | ✔️ | ✔️ | [ioRTCW](https://github.com/iortcw/iortcw) provides 64-bit + QVM support; QMM supports QVM even if loaded in retail engine. |
| [Return to Castle Wolfenstein (SP)](https://store.steampowered.com/app/9010/Return_to_Castle_Wolfenstein/) | RTCWSP | vmMain | | ✔️ | [ioRTCW](https://github.com/iortcw/iortcw) provides 64-bit support. |
| [SiN](https://www.gog.com/en/game/sin_gold) | SIN | GetGameAPI | | ❌ | |
| [Soldier of Fortune II: Double Helix (MP)](https://www.gog.com/en/game/soldier_of_fortune_ii_double_helix_gold_edition) | SOF2MP | vmMain | ✔️ | ❌ | No 64-bit engine known. |
| [Star Trek Voyager: Elite Force (SP)](https://www.gog.com/en/game/star_trek_voyager_elite_force) | STVOYSP | GetGameAPI | | ❌ | No 64-bit engine known. |
| [Star Trek Voyager: Elite Force (Holomatch)](https://www.gog.com/en/game/star_trek_voyager_elite_force) | STVOYHM | vmMain | ✔️ | ❓ | 64-bit support with [efport](http://thilo.tjps.eu/efport-progress/) untested/unsupported (unsure if it is even completed). |
| [Star Trek: Elite Force II](https://www.gog.com/en/game/star_trek_elite_force_ii) | STEF2 | GetGameAPI | | ❌ | No 64-bit engine known. |
| [Star Wars Jedi Knight: Jedi Academy (SP)](https://store.steampowered.com/app/6020/STAR_WARS_Jedi_Knight__Jedi_Academy/) | JASP | GetGameAPI | | ✔️ | 64-bit support with [OpenJK](https://openjk.org). |
| [Star Wars Jedi Knight: Jedi Academy (MP)](https://store.steampowered.com/app/6020/STAR_WARS_Jedi_Knight__Jedi_Academy/) | JAMP | vmMain or GetGameAPI | | ✔️ | 64-bit support with [OpenJK](https://openjk.org). |
| [Star Wars Jedi Knight II: Jedi Outcast (SP)](https://store.steampowered.com/app/6030/STAR_WARS_Jedi_Knight_II__Jedi_Outcast/) | JK2SP | GetGameAPI | | ❌ | [OpenJK](https://openjk.org) is not fully ready for SP yet (maybe [JK2MV](https://jk2mv.org/)?). |
| [Star Wars Jedi Knight II: Jedi Outcast (MP)](https://store.steampowered.com/app/6030/STAR_WARS_Jedi_Knight_II__Jedi_Outcast/) | JK2MP | vmMain | ✔️ | ❌ | [OpenJK](https://openjk.org) does not play MP yet (maybe [JK2MV](https://jk2mv.org/)?). |
| [Wolfenstein: Enemy Territory](https://store.steampowered.com/app/1873030/Wolfenstein_Enemy_Territory/) | WET | vmMain | | ❓ | 64-bit support with [ETLegacy](https://etlegacy.com) untested/unsupported (issue #36). |

## Experimental Support
| Game | QMM code | API type | QVM support | 64-bit support | Notes |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- |
| [Soldier of Fortune](https://www.gog.com/en/game/soldier_of_fortune_platinum_edition) | SOF | GetGameAPI | | ❌ | QMM loads and operates barebones with no issues. No 64-bit or Linux engine known. Plugin development may be difficult as the currently-available v1.1 SDK differs vastly from the existing 1.07f binary from GOG, and there are numerous offset/virtual-dispatch issues trying to interface with entities and player inventories. [Stripper](https://github.com/thecybermind/stripper_qmm/) works, but I could not get [RocketMod](https://github.com/thecybermind/rocketmod_qmm/) to manage the inventory. |
| [Soldier of Fortune II: Double Helix (SP)](https://www.gog.com/en/game/soldier_of_fortune_ii_double_helix_gold_edition) | SOF2SP | GetGameAPI | | ❌ | QMM loads and operates barebones with no issues. Plugin development may be difficult as there is no official SDK, and not all imports/exports known. No 64-bit engine known. See [qmm_sdks repo](https://github.com/thecybermind/qmm_sdks/tree/master/sof2sp) for bare-bones import/export headers. [Stripper](https://github.com/thecybermind/stripper_qmm/) works but edict_t modification is hit-or-miss. |

## Other games

### I do have the game
| Game | QMM code | API type | QVM support | 64-bit support | Notes |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- |
| [Anachronox](https://www.gog.com/en/game/anachronox) | ANA | GetGameAPI❓ | ❌ | ❓ | [SDK](https://code.idtech.space/ion-storm/anachronox-sdk), but does not appear to have mod DLL source available. gamex86.dll appears to have (in addition to GetGameAPI and "QDllEntry"?) many more exported functions related to entities, similar to Half-Life mod DLLs. See [dev_anachronox branch](https://github.com/thecybermind/qmm2/tree/dev_anachronox). |
| [Hexen 2](https://www.gog.com/en/game/hexen_ii) | ❌ | ❓ | ❓ | ❓ | [SDK](https://code.idtech.space/raven/hexen2), but does not appear to have a separate game logic mod DLL design. |

### I do not have the game
| Game | QMM code | API type | QVM support | 64-bit support | Notes |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- |
| [American McGee's Alice](https://www.gog.com/dreamlist/game/american-mcgee-s-alice) (GOG Dreamlist) | ❌ | ❓ | ❓ | ❓ | |
| [Heavy Metal: F.A.K.K. 2](https://www.gog.com/dreamlist/game/heavy-metal-f-a-k-k-2) (GOG Dreamlist) | ❌ | GetGameAPI | ❓ | ❓ | [SDK](https://code.idtech.space/ritual/fakk2-sdk) |
| [Heretic 2](https://www.gog.com/dreamlist/game/heretic-ii) (GOG Dreamlist) | ❌ | GetGameApi | ❓ | ❓ | [SDK](https://code.idtech.space/raven/heretic2-sdk). Look into [Heretic2R](https://github.com/m-x-d/Heretic2R) source port? |

### No existing SDK/source
| Game | QMM code | API type | QVM support | 64-bit support | Notes |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- |
| [Blood 2: The Chosen](https://www.gog.com/en/game/blood_2_the_chosen_expansion) | ❌ | CreateServerShell? | ❌ | ❓ | [SDK?](https://github.com/videogamepreservation/blood2/), but does not appear to have a separate game logic mod DLL design. |
| [Call of Duty (SP)](https://store.steampowered.com/app/1938090/Call_of_Duty/) | CODSP | vmMain | | ❌ | Same API as CODUOSP? gamex86.dll. No 64-bit engine known. |
| [Call of Duty: United Offensive (SP)](https://store.steampowered.com/app/2640/Call_of_Duty_United_Offensive/) | CODUOSP | vmMain | | ❌ | Same API as CODSP? uo_gamex86.dll. No 64-bit engine known. |

## Add game support
Please see the [Adding game support](https://github.com/thecybermind/qmm2/wiki/Adding-game-support) article for information on how you can add new game support to QMM.
