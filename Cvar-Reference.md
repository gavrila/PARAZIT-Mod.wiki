# Server cvar reference

Generated from public source registrations. Empty private defaults are shown without reading local configuration. See [server configuration](Server-Configuration) for the application order and version-specific overrides.

| Cvar | Compiled default | Flags | Description |
| --- | --- | --- | --- |
| `bot_enable` | `0` | `0` |  |
| `cg_letterbox` | `0` | `CVAR_TEMP` |  |
| `dedicated` | `0` | `0` | set server mode. |
| `developer` | `0` | `CVAR_TEMP` |  |
| `fraglimit` | `0` | `CVAR_ARCHIVE \| CVAR_NORESTART` |  |
| `g_admin` | `empty` | `CVAR_ARCHIVE \| CVAR_LATCH` | Admin command system; set to 1 to enable (!help, !levedit, etc.). |
| `g_adminChat` | `1` | `CVAR_ARCHIVE` | enables admin chat visibility for privileged players. |
| `g_adminLog` | `admin.log` | `CVAR_ARCHIVE` | set filename used for admin command logging. |
| `g_alliedmapxp` | `0` | `CVAR_ROM` |  |
| `g_alliedmaxlives` | `0` | `CVAR_LATCH\|CVAR_SERVERINFO` | sets maximum number of lives for Allied players. |
| `g_alliedwins` | `0` | `CVAR_ROM` |  |
| `g_allowDropWeapon` | `0` | `CVAR_ARCHIVE` | allow players to drop their primary weapon. |
| `g_altStopwatchMode` | `0` | `CVAR_ARCHIVE` | enable/disable alternative stopwatch gametype. |
| `g_ammoFireDelayNudge` | `0` | `CVAR_PARAZITINFO` | adjusts the fire delay for weapons in milliseconds. |
| `g_ammoNextDelayNudge` | `0` | `CVAR_PARAZITINFO` | adjusts the next-shot delay for weapons in milliseconds. |
| `g_ammoRechargeTime` | `60000` | `CVAR_ARCHIVE` | set time interval between ammo-pack cabinet respawns. |
| `g_ammoUnlimited` | `0` | `CVAR_PARAZITINFO` | enables unlimited ammunition for all weapons. |
| `g_antilag` | `1` | `CVAR_ROM \| CVAR_SERVERINFO` |  |
| `g_antirush` | `0` | `CVAR_ARCHIVE` | 0 = off; 1 = legacy name rules; 2 = native Antirush. See ANTIRUSH.md. |
| `g_antirushTime` | `30` | `CVAR_ARCHIVE` | Protection seconds for legacy mode 1 only. Mode 2 uses antirush/antirush.cfg. |
| `g_antiwarp` | `1` | `0` | enable/set bitflags for antiwarp functionality. |
| `g_artilleryHints` | `1` | `CVAR_ARCHIVE` | enable friendly artillery zone warnings. |
| `g_autoFireteams` | `1` | `CVAR_ARCHIVE` | enables/disables automatic fireteam placement. |
| `g_autoReferee` | `empty` | `0` |  |
| `g_autoShoutcaster` | `empty` | `0` |  |
| `g_axismapxp` | `0` | `CVAR_ROM` |  |
| `g_axismaxlives` | `0` | `CVAR_LATCH\|CVAR_SERVERINFO` | sets maximum number of lives for Axis players. |
| `g_axiswins` | `0` | `CVAR_ROM` |  |
| `g_balancedteams` | `0` | `CVAR_SERVERINFO \| CVAR_ROM` |  |
| `g_banIPs` | `empty` | `CVAR_ARCHIVE` |  |
| `g_bannerLocation` | `0` | `CVAR_ARCHIVE` | set banner location. |
| `g_banners` | `0` | `CVAR_ARCHIVE` | set number of banners to display. |
| `g_bannerTime` | `5` | `CVAR_ARCHIVE` | set the duration of display for each banner. |
| `g_bluelimbotime` | `30000` | `CVAR_SERVERINFO \| CVAR_LATCH` | the amount of time between Allied team respawns. |
| `g_bulletmode` | `0` | `CVAR_PARAZITINFO` | set active bulletmode. |
| `g_bulletmodeDebug` | `0` | `0` | set bitflags for bulletmode debugging. |
| `g_bulletmodeReference` | `1` | `0` | set reference bulletmode for comparison. |
| `g_bulletmodeTrail` | `0` | `0` | set maximum number of bullet trails to render. |
| `g_campaignFile` | `empty` | `0` | set campaign filename. |
| `g_canisterKick` | `0` | `CVAR_ARCHIVE` | Enables kicking eligible grenades, loose unarmed dynamite, smoke and gas canisters, and bombs. Armed dynamite stays fixed. |
| `g_canisterKickDistance` | `250` | `CVAR_ARCHIVE` | Sets horizontal kick speed; values are clamped to 50-1000. |
| `g_canisterKickOwner` | `0` | `CVAR_ARCHIVE` | Transfers eligible projectile ownership to the player who kicked it; dynamite armed state is preserved. |
| `g_censor` | `0` | `0` | enable/disable word-censor feature. |
| `g_censorPenalty` | `0` | `0` | set bitflags for censorship penalties. |
| `g_classChange` | `0` | `CVAR_ARCHIVE` | enables/disables friendly corpse class tealing. |
| `g_classesMaxHP` | `0 0 0 0 0` | `CVAR_ARCHIVE` | override maximum HP per player class. |
| `g_complaintlimit` | `6` | `CVAR_ARCHIVE` | sets the maximum number of complaints a player can receive per map. |
| `g_countryflags` | `1` | `CVAR_ARCHIVE` | enables country flag display next to player names. |
| `g_covertops` | `0` | `CVAR_ARCHIVE \| CVAR_PARAZITINFO` | set bitflags for covertops behavior. |
| `g_covertopsChargeTime` | `30000` | `CVAR_LATCH` | set amount of time for covertops to recharge. |
| `g_currentCampaign` | `empty` | `CVAR_WOLFINFO \| CVAR_ROM` |  |
| `g_currentCampaignMap` | `0` | `CVAR_WOLFINFO \| CVAR_ROM` |  |
| `g_currentRound` | `0` | `CVAR_WOLFINFO` |  |
| `g_damageweapons` | `0` | `CVAR_ARCHIVE` | controls weapon damage modifications. |
| `g_damagexp` | `0` | `0` | enables XP for weapons damage awarded based on damage inflicted. |
| `g_debugAlloc` | `0` | `0` | enables debugging of the game's server stack. |
| `g_debugConstruct` | `0` | `CVAR_CHEAT` | enables a smaller charge penalty for constructing. |
| `g_debugDamage` | `0` | `CVAR_CHEAT` | enables debug information for inflicted damage. |
| `g_debugMove` | `0` | `0` | enables debug information for player movement. |
| `g_debugSkills` | `0` | `0` | enables debugging of the skills system. |
| `g_defaultSkills` | `empty` | `CVAR_ARCHIVE` | Optional starting skill levels; leave empty for the built-in defaults. |
| `g_disableComplaints` | `0` | `CVAR_ARCHIVE` | disables fiendly death complaints for certain weapons. |
| `g_djHeight` | `1.4` | `CVAR_PARAZITINFO` | set double jump height multiplier. |
| `g_doubleJump` | `0` | `CVAR_PARAZITINFO` | toggle double jump. |
| `g_doWarmup` | `0` | `CVAR_ARCHIVE` |  |
| `g_dragCorpse` | `0` | `CVAR_ARCHIVE` | enables corpse dragging. |
| `g_dropAmmo` | `0` | `CVAR_ARCHIVE` | enables ammo crate drops on field ops death. |
| `g_dropHealth` | `0` | `CVAR_ARCHIVE` | enables heath pack drops on medic death. |
| `g_dropObj` | `0` | `CVAR_ARCHIVE` | set how many times per life a player can drop an objective. |
| `g_dualSMG` | `0` | `CVAR_ARCHIVE` | enables dual SMG akimbo weapons. |
| `g_dynamiteTime` | `30` | `CVAR_PARAZITINFO` | sets the timer for dynamite in seconds. |
| `g_enforcemaxlives` | `1` | `CVAR_ARCHIVE` | enables player tracking to enforce max lives between connects. |
| `g_engineerChargeTime` | `30000` | `CVAR_LATCH` | set amount of time for engineer to recharge. |
| `g_engineers` | `0` | `CVAR_ARCHIVE` | set bitflags for engineer behavior. |
| `g_fastres` | `0` | `CVAR_ARCHIVE` | enables fast player revives. |
| `g_fear` | `0` | `CVAR_ARCHIVE` | awards a kill to on attacker if their victim suicides. |
| `g_filterBan` | `1` | `CVAR_ARCHIVE` | filters players joining the server. |
| `g_filtercams` | `0` | `CVAR_ARCHIVE` | removes players from camera views. |
| `g_fixedphysics` | `1` | `CVAR_PARAZITINFO` | enable/disable physics corrections. |
| `g_fixedphysicsfps` | `125` | `CVAR_PARAZITINFO` | sets the emulated FPS used for fixed physics. |
| `g_forcerespawn` | `0` | `0` | forces a player to go into limbo after a specified amount of time. |
| `g_friendlyFire` | `1` | `CVAR_SERVERINFO \| CVAR_ARCHIVE` | set bitflags for friendly fire behavior. |
| `g_gametype` | `4` | `CVAR_SERVERINFO \| CVAR_LATCH` | set general mode of gameplay. |
| `g_glow` | `0` | `CVAR_PARAZITINFO` | makes all players emit a colored glow. |
| `g_goomba` | `0` | `CVAR_ARCHIVE` | enables damage from above. |
| `g_gravity` | `800` | `0` | sets the amount of gravity. |
| `g_headshot` | `0` | `CVAR_ARCHIVE` | set bitflags for headshot beahvior. |
| `g_healthRechargeTime` | `10000` | `CVAR_ARCHIVE` | set time interval between ammo-pack cabinet respawns. |
| `g_heavyWeaponRestriction` | `100` | `CVAR_ARCHIVE\|CVAR_SERVERINFO` | sets a limit of heavy weapons that can be used at once per team. |
| `g_hitmode` | `0` | `CVAR_PARAZITINFO` | set active hitmode. |
| `g_hitmodeAntilag` | `800` | `0` | set maximum amount of antilag in milliseconds. |
| `g_hitmodeAntilagLerp` | `1` | `0` | enable/disable antilag lerping. |
| `g_hitmodeDebug` | `0` | `0` | set bitflags for hitmode debugging. |
| `g_hitmodeFat` | `0` | `0` | set increased torso-box size in inches. |
| `g_hitmodeGhosting` | `0` | `0` | set lifetime of hit ghosting in milliseconds. |
| `g_hitmodeReference` | `1` | `0` | set reference hitmode for comparison. |
| `g_hitmodeZone` | `1` | `0` | set zone for debugging. |
| `g_inactivity` | `0` | `0` | set player inactivity limit. |
| `g_inactivityOptions` | `0` | `0` | set bitflags for inactivity behavior. |
| `g_instantJoinTeam` | `0` | `CVAR_ARCHIVE` | bypass reinforcement wave wait when joining a team. |
| `g_instantSpawn` | `0` | `CVAR_ARCHIVE` | enables instant spawning without waiting for the next spawn wave. |
| `g_intermissionReadyPercent` | `100` | `0` | sets the percentage of 'readied' players needed to end intermission. |
| `g_intermissionTime` | `60` | `0` | sets the intermission duration. |
| `g_ipcomplaintlimit` | `3` | `CVAR_ARCHIVE` | set maximum number of unique complaints allowed for a player. |
| `g_kickMessage` | `You have been kicked for ^G$TIME^*.` | `0` | set kick message. |
| `g_kickTime` | `2m` | `CVAR_PARAZITCB_INIT` | set duration to ban kicked players. |
| `g_killAssistances` | `1` | `CVAR_ARCHIVE` | enables kill assistance tracking and announcements. |
| `g_killingSpree` | `0` | `CVAR_LATCH` | set killing spree mode. |
| `g_killSpreeLevels` | `empty` | `0` | Space-separated kill counts; empty uses built-in spree thresholds. |
| `g_knifeonly` | `0` | `0` | enable/disable knife-only game mode. |
| `g_knockback` | `1000` | `0` | set knockback effect. |
| `g_landminetimeout` | `1` | `CVAR_ARCHIVE` | enable/disable landmine and tripmine cleanup upon owner disconnect. |
| `g_levels_battlesense` | `empty` | `CVAR_ARCHIVE` | graduated levels of battlesense XP. |
| `g_levels_covertops` | `empty` | `CVAR_ARCHIVE` | graduated levels of covertops XP. |
| `g_levels_engineer` | `empty` | `CVAR_ARCHIVE` | graduated levels of engineer XP. |
| `g_levels_fieldops` | `empty` | `CVAR_ARCHIVE` | graduated levels of fieldops XP. |
| `g_levels_lightweapons` | `empty` | `CVAR_ARCHIVE` | graduated levels of lightweapons XP. |
| `g_levels_medic` | `empty` | `CVAR_ARCHIVE` | graduated levels of medic XP. |
| `g_levels_soldier` | `empty` | `CVAR_ARCHIVE` | graduated levels of soldier XP. |
| `g_lms_currentMatch` | `0` | `CVAR_ROM` |  |
| `g_lms_followTeamOnly` | `1` | `CVAR_ARCHIVE` | enable/disable same-team spectator restriction. |
| `g_lms_lockTeams` | `0` | `CVAR_ARCHIVE` | enable/disable locked teams during match play. |
| `g_lms_matchlimit` | `2` | `CVAR_ARCHIVE` | set maximum number of matches to play before nextmap. |
| `g_lms_roundlimit` | `3` | `CVAR_ARCHIVE` | set maximum number of rounds to play before match ends. |
| `g_lms_teamForceBalance` | `1` | `CVAR_ARCHIVE` | enable/disable passive team balancing. |
| `g_log` | `empty` | `CVAR_ARCHIVE` | set game log output file. |
| `g_logOptions` | `0` | `0` | Flags: 1 = date/time, 2 = weapon stats, 4 = reserved, 8 = bans, 16 = legacy date/time, 32 = objectives. |
| `g_logSync` | `0` | `CVAR_ARCHIVE` | enable/disable log file sync. |
| `g_loseSpreeLevels` | `empty` | `0` | Space-separated death counts; empty uses built-in losing-spree thresholds. |
| `g_LTChargeTime` | `40000` | `CVAR_LATCH` | set amount of time for fieldops to recharge. |
| `g_mapConfigs` | `empty` | `CVAR_ARCHIVE` | Optional directory for per-map cfg files; empty disables per-map overrides. |
| `g_mapRecords` | `1` | `CVAR_ARCHIVE` | 0 = off; 1 = SQLite map records. Commands: !records and !stats. |
| `g_mapScriptDirectory` | `empty` | `0` | Loose map-script directory; the starter selects the supplied mapscripts folder. |
| `g_maxGameClients` | `0` | `CVAR_LATCH \| CVAR_ARCHIVE` | sets the maximum number of players that can be in the game at one time. |
| `g_maxlives` | `0` | `CVAR_ARCHIVE\|CVAR_LATCH\|CVAR_SERVERINFO` | sets maximum number of lives for all players. |
| `g_maxlivesRespawnPenalty` | `0` | `CVAR_ARCHIVE\|CVAR_LATCH` | sets the penalty for a player after their lives have run out. |
| `g_medicChargeTime` | `45000` | `CVAR_LATCH` | set amount of time for medic to recharge. |
| `g_medics` | `0` | `CVAR_ARCHIVE` | set bitflags for medic behavior. |
| `g_medicSelfHealDelay` | `0` | `CVAR_ARCHIVE` | set self-healing delay for medic in milliseconds. |
| `g_minGameClients` | `8` | `CVAR_SERVERINFO` |  |
| `g_misc` | `0` | `CVAR_PARAZITINFO` | set various bitflags. |
| `g_missileCams` | `63` | `CVAR_ARCHIVE \| CVAR_PARAZITINFO` | Server allow-list for Panzer, mortar, rifle grenade, hand grenade, landmine, and artillery cameras. The distributed development config enables all six; clear individual bits to disable feeds. |
| `g_moverScale` | `1.0` | `CVAR_ARCHIVE` | adjusts the speed of movers. |
| `g_movespeed` | `76` | `CVAR_CHEAT` | sets the movement speed of players. |
| `g_multiReviveTime` | `2000` | `CVAR_ARCHIVE` | sets the time window in milliseconds for counting consecutive revives as a multi-revive. |
| `g_muteTime` | `0` | `0` | specifies how long a mute should last. |
| `g_needpass` | `0` | `CVAR_SERVERINFO \| CVAR_ROM` |  |
| `g_nextTimeLimit` | `0` | `CVAR_WOLFINFO` |  |
| `g_noAttackInvul` | `0` | `CVAR_ARCHIVE` | prevents players from attacking while spawn-invulnerable. |
| `g_noCharge` | `0` | `CVAR_ARCHIVE \| CVAR_PARAZITINFO` | disables class ability charge bars, giving unlimited ability usage. |
| `g_noReload` | `0` | `CVAR_ARCHIVE \| CVAR_PARAZITINFO` | disables weapon reloading, giving unlimited clip ammunition. |
| `g_noTeamSwitching` | `0` | `CVAR_ARCHIVE` | disables team switching during a match. |
| `g_oldCampaign` | `empty` | `CVAR_ROM` |  |
| `g_oss` | `2047` | `CVAR_SERVERINFO` | Supported-client OS/architecture bitmask advertised to the server browser. |
| `g_packDistance` | `1` | `CVAR_ARCHIVE` | sets the multiplier of throw distance for ammo and health packs. |
| `g_panzerWar` | `0` | `CVAR_PARAZITINFO` | enable/disable panzer-war game mode. |
| `g_password` | `empty` | `CVAR_TEMP` | set password for connecting clients. |
| `g_pickAnyWeapon` | `0` | `CVAR_ARCHIVE` | allow players to pick up any weapon regardless of class. |
| `g_playDead` | `0` | `CVAR_ARCHIVE` | enables players to play dead. |
| `g_poisonSyringes` | `0` | `CVAR_PARAZITINFO` | enables the use of poison syringes. |
| `g_privateMessages` | `0` | `CVAR_ARCHIVE` | enables private messaging. |
| `g_proneDelay` | `0` | `CVAR_PARAZITINFO` | enable/disable extended prone dela. |
| `g_protestMessage` | `Visit ^/www.myserver.com^* to file a protest` | `0` | sets a short footer message for players disconnected as punishment. |
| `g_redlimbotime` | `30000` | `CVAR_SERVERINFO \| CVAR_LATCH` | the amount of time between Axis team respawns. |
| `g_reflectFriendlyFire` | `100` | `CVAR_ARCHIVE` | sets the percentage of friendly fire to reflect to the attacker. |
| `g_restarted` | `0` | `CVAR_ROM` |  |
| `g_revenge` | `0` | `CVAR_ARCHIVE` | enables the revenge feature which announces when a player kills someone who recently killed them. |
| `g_reviveSpreeOptions` | `1` | `CVAR_ARCHIVE` | controls revive spree announcement options. |
| `g_saveCampaignStats` | `1` | `CVAR_ARCHIVE` | enables persistent stats across all the maps in a campaign. |
| `g_scriptDebug` | `0` | `CVAR_CHEAT` | enables debug of map script parsing. |
| `g_scriptDebugLevel` | `0` | `CVAR_CHEAT` | enables script generated debug output. |
| `g_scriptName` | `empty` | `CVAR_CHEAT` | sets an alternative mapscript to use on a map. |
| `g_shortcuts` | `0` | `CVAR_ARCHIVE` | enable/disable text shortcuts. |
| `g_shoutcastpassword` | `empty` | `0` | set password for clients to use shoutcasting. |
| `g_shove` | `0` | `CVAR_ARCHIVE` | set player shoving distance. |
| `g_shoveNoZ` | `0` | `CVAR_ARCHIVE` | enable/disable supression of Z-axis shoving. |
| `g_shutdownExit` | `0` | `0` |  |
| `g_sk5_battle` | `1` | `CVAR_PARAZITINFO` | set bitflags for 5th-level battle-sense skill. |
| `g_sk5_cvops` | `7` | `CVAR_PARAZITINFO` | set bitflags for 5th-level covertops skill. |
| `g_sk5_eng` | `127` | `CVAR_PARAZITINFO` | set bitflags for 5th-level engineer skill. |
| `g_sk5_fdops` | `3` | `CVAR_PARAZITINFO` | set bitflags for 5th-level fieldops skill. |
| `g_sk5_lightweap` | `1` | `CVAR_PARAZITINFO` | set bitflags for 5th-level light-weapons skill. |
| `g_sk5_medic` | `243` | `CVAR_PARAZITINFO` | set bitflags for 5th-level medic skill. |
| `g_sk5_soldier` | `7` | `CVAR_PARAZITINFO` | set bitflags for 5th-level soldier skill. |
| `g_skills` | `0` | `CVAR_PARAZITINFO` | set bitflags for skills related behavior. |
| `g_slashKill` | `0` | `CVAR_ARCHIVE` | set client /kill behavior mode. |
| `g_smoothClients` | `1` | `0` | enable/disable missed client frames smoothing. |
| `g_snap` | `7` | `0` | set bitflags for server floating point value snapping. |
| `g_sniperWar` | `0` | `CVAR_PARAZITINFO` | enable/disable sniper-war game mode. |
| `g_soldierChargeTime` | `20000` | `CVAR_LATCH` | set amount of time for soldier to recharge. |
| `g_soldiers` | `0` | `CVAR_ARCHIVE` | set bitflags for soldier behavior. |
| `g_spawnInvul` | `3` | `CVAR_ARCHIVE` | sets spawn invulnerability period for players. |
| `g_spawnInvulNoClip` | `0` | `CVAR_ARCHIVE \| CVAR_PARAZITINFO` | enables noclip during spawn invulnerability, allowing players to pass through teammates. |
| `g_spectator` | `0` | `CVAR_ARCHIVE` | set bitflags for spectator actions. |
| `g_spectatorInactivity` | `0` | `0` | set spectator inactivity limit. |
| `g_spectatorNames` | `1` | `CVAR_ARCHIVE \| CVAR_SERVERINFO` | controls whether spectator names are visible to other players. |
| `g_speed` | `320` | `0` | set player baseline speed. |
| `g_swapteams` | `0` | `CVAR_ROM` |  |
| `g_teamChangeDelay` | `0` | `CVAR_ARCHIVE` | sets the delay in seconds before a player can switch teams again. |
| `g_teamDamageMinHits` | `6` | `0` | set friendly-fire tolerance minimum hits. |
| `g_teamDamageRestriction` | `0` | `0` | set friendly-fire tolerance percentage. |
| `g_teamForceBalance` | `0` | `CVAR_ARCHIVE` | force team balance. |
| `g_test` | `0` | `0` |  |
| `g_truePing` | `1` | `0` | enable/disable true ping calculation. |
| `g_userAlliedRespawnTime` | `0` | `0` | the amount of time between Allied team respawns. |
| `g_userAxisRespawnTime` | `0` | `0` | the amount of time between Axis team respawns. |
| `g_userConfig` | `parazit.db` | `CVAR_ARCHIVE` | SQLite user database filename. Keep the existing database when updating. |
| `g_userTimeLimit` | `0` | `0` |  |
| `g_voiceChatsAllowed` | `4` | `CVAR_ARCHIVE` | set maximum number of voice chats per 30 second period. |
| `g_vpnBlockerApiKey1` | `empty` | `CVAR_ARCHIVE` | VPN provider key. Leave empty here; put private keys in server-private.cfg. |
| `g_vpnBlockerApiKey2` | `empty` | `CVAR_ARCHIVE` | ipapi.is provider key. Leave empty here; put private keys in server-private.cfg. |
| `g_vpnBlockerBanMessageBlacklist` | `empty` | `CVAR_ARCHIVE` | Connection rejection message for manually blacklisted addresses; empty uses the built-in fallback. |
| `g_vpnBlockerBanMessageVPN` | `VPN/proxy connections are not allowed on this server.` | `CVAR_ARCHIVE` | Connection rejection message for detected VPN/proxy addresses. |
| `g_vpnBlockerDBPath` | `vpnblocker.sqlite` | `CVAR_ARCHIVE` | Separate SQLite VPN database for IP allow/block lists and authenticated GUID exceptions; compatible with the old JAR schema. |
| `g_vpnBlockerEnabled` | `0` | `CVAR_ARCHIVE` | 0 = off; 1 = asynchronous VPN/blacklist checks. See VPN_BLOCKER.md. |
| `g_vpnBlockerMaxLevel` | `0` | `CVAR_ARCHIVE` | Authenticated admin levels ABOVE this value bypass VPN checks. |
| `g_warmup` | `60` | `0` | sets warmup period before match begins. |
| `g_warnBanLevel` | `100` | `0` | sets the warning level at which a player is automatically banned. |
| `g_warnDecay` | `1` | `0` | enables automatic decay of player warning levels over time. |
| `g_warnMuteLevel` | `50` | `0` | sets the warning level at which a player is automatically muted. |
| `g_watermark` | `PARAZIT-Mod` | `CVAR_ARCHIVE` | set server watermark used for client display. |
| `g_watermarkFadeAfter` | `60` | `CVAR_ARCHIVE` | set amount of time before watermark begins to fade. |
| `g_watermarkFadeTime` | `60` | `CVAR_ARCHIVE` | set amount of time to fade watermark. |
| `g_weapons` | `0` | `CVAR_PARAZITINFO` | set bitflags for various weapons behavior. |
| `g_weaponScriptsDir` | `empty` | `CVAR_ARCHIVE \| CVAR_SERVERINFO \| CVAR_LATCH` | Custom weapon script directory. Must be distributed to clients; restart the map after changing. |
| `g_weaponsenable` | `0` | `CVAR_PARAZITINFO` | enable/disable special weapons. |
| `g_wolfrof` | `0` | `CVAR_PARAZITINFO` | enable/disable &rtcw:name; rate of fire. |
| `g_xpCap` | `0` | `CVAR_ARCHIVE` | set XP-limit action. |
| `g_xpMax` | `0` | `CVAR_ARCHIVE` | set XP-limit amount. |
| `g_xpSave` | `0` | `CVAR_ARCHIVE \| CVAR_LATCH` | enable/disable XP-save feature. |
| `g_xpSaveTimeout` | `1h` | `CVAR_ARCHIVE` | set XP-save duration. |
| `gamedate` | `<build-dependent>` | `CVAR_ROM` |  |
| `gamename` | `<build-dependent>` | `CVAR_SERVERINFO \| CVAR_ROM` |  |
| `gameState` | `-1` | `CVAR_WOLFINFO \| CVAR_ROM` |  |
| `mapname` | `empty` | `CVAR_ROM \| CVAR_SERVERINFO` |  |
| `match_latejoin` | `1` | `0` | enable/disable allowing players to join a match in progress. |
| `match_minplayers` | `4` | `0` | set minimum number of players required for match to begin. |
| `match_mutespecs` | `0` | `0` | enable/disable muting of spectators. |
| `match_readypercent` | `100` | `0` | set percentage of players required to be ready. |
| `match_timeoutcount` | `3` | `0` | set maximum number of times non-referees can pause the match. |
| `match_timeoutlength` | `180` | `0` | set duration of player-timeout. |
| `match_warmupDamage` | `1` | `0` | enable/disable damage during warmup. |
| `mod_binary` | `<build-dependent>` | `CVAR_SERVERINFO \| CVAR_ROM` |  |
| `mod_url` | `<build-dependent>` | `CVAR_SERVERINFO \| CVAR_ROM` |  |
| `mod_version` | `<build-dependent>` | `CVAR_SERVERINFO \| CVAR_ROM` |  |
| `nextcampaign` | `empty` | `CVAR_TEMP` |  |
| `nextmap` | `empty` | `CVAR_TEMP` |  |
| `omnibot_enable` | `1` | `CVAR_ARCHIVE \| CVAR_SERVERINFO_NOUPDATE \| CVAR_NORESTART` | Enable native Omni-bot support. Set omnibot_path to the matching bot installation. |
| `omnibot_flags` | `0` | `CVAR_ARCHIVE \| CVAR_NORESTART` |  |
| `omnibot_path` | `empty` | `CVAR_ARCHIVE \| CVAR_NORESTART` | Directory containing the architecture-matched Omni-bot library. |
| `omnibot_playing` | `0` | `CVAR_SERVERINFO_NOUPDATE \| CVAR_ROM` |  |
| `P` | `empty` | `CVAR_SERVERINFO_NOUPDATE` |  |
| `pmove_fixed` | `0` | `CVAR_SYSTEMINFO` |  |
| `pmove_msec` | `8` | `CVAR_SYSTEMINFO` |  |
| `przac_antiTamper` | `1` | `CVAR_ARCHIVE \| CVAR_PARAZITINFO` |  |
| `przac_autoBan` | `0` | `CVAR_ARCHIVE` | Permanent SQLite admin ban after cheat screenshot completes or fails. 0: GAMEHACK still kicks; 1: ban. Requires authenticated identity and writable database. |
| `przac_autoKick` | `1` | `CVAR_ARCHIVE` |  |
| `przac_cheatCvarFile` | `przac/przac_cvarscan.cfg` | `CVAR_ARCHIVE` |  |
| `przac_cheatDbFile` | `przac/przac_cheats.cfg` | `CVAR_ARCHIVE` |  |
| `przac_cheatFile` | `przac/przac_cheats.cfg` | `CVAR_ARCHIVE` |  |
| `przac_checkCvars` | `1` | `CVAR_ARCHIVE` |  |
| `przac_checkSpeedhack` | `0` | `CVAR_ARCHIVE` |  |
| `przac_checkWallhack` | `1` | `CVAR_ARCHIVE \| CVAR_PARAZITINFO` |  |
| `przac_cvarFile` | `przac/przac_cvars.cfg` | `CVAR_ARCHIVE` | Optional legacy PRZAC cvar-list file. See PRZAC.md for current rule files. |
| `przac_cvarScan` | `0` | `CVAR_ARCHIVE` |  |
| `przac_cvarScanDelay` | `750` | `CVAR_ARCHIVE` |  |
| `przac_cvarScanInterval` | `300000` | `CVAR_ARCHIVE` |  |
| `przac_cvarScanMaxWarnings` | `1` | `CVAR_ARCHIVE` |  |
| `przac_cvarScanWait` | `10000` | `CVAR_ARCHIVE` |  |
| `przac_enable` | `1` | `CVAR_ARCHIVE \| CVAR_PARAZITINFO` |  |
| `przac_forceCvarFile` | `przac/przac_forcecvar.cfg` | `CVAR_ARCHIVE` | Forced client cvars; reload with !przac_reload after editing. |
| `przac_heartbeatTimeout` | `60000` | `CVAR_ARCHIVE` |  |
| `przac_logFile` | `przac/przac.log` | `CVAR_ARCHIVE` |  |
| `przac_md5File` | `przac/przac_md5.cfg` | `CVAR_ARCHIVE` | Local MD5 denylist; GAMEHACK screenshot then kick or przac_autoBan, no masterserver. Reload: !przac_reload. |
| `przac_moduleScan` | `1` | `CVAR_ARCHIVE \| CVAR_PARAZITINFO` | Loaded-module hashes and SHA-1/MD5 reports. See PRZAC.md. |
| `przac_memoryScan` | `0` | `CVAR_ARCHIVE \| CVAR_PARAZITINFO` | Opt-in Windows process-memory fingerprint scan; disabled by default. |
| `przac_screenshotPath` | `przac/screenshots/` | `CVAR_ARCHIVE` |  |
| `przac_screenshotQuality` | `85` | `CVAR_ARCHIVE` |  |
| `refereePassword` | `empty` | `0` | set password for client referee promotion. |
| `server_autoconfig` | `0` | `0` |  |
| `server_motd0` | `^NEnemy Territory ^7MOTD` | `0` | set server message-of-the-day. |
| `server_motd1` | `empty` | `0` | set server message-of-the-day. |
| `server_motd2` | `empty` | `0` | set server message-of-the-day. |
| `server_motd3` | `empty` | `0` | set server message-of-the-day. |
| `server_motd4` | `empty` | `0` | set server message-of-the-day. |
| `server_motd5` | `empty` | `0` | set server message-of-the-day. |
| `sv_cheats` | `empty` | `0` |  |
| `sv_cpu` | `empty` | `CVAR_ROM` |  |
| `sv_fps` | `20` | `CVAR_SYSTEMINFO \| CVAR_ARCHIVE` | set server frequency. |
| `sv_mapname` | `empty` | `CVAR_SERVERINFO \| CVAR_ROM` |  |
| `sv_maxclients` | `20` | `CVAR_SERVERINFO \| CVAR_LATCH \| CVAR_ARCHIVE` | set maximum number of connected clients. |
| `sv_maxRate` | `90000` | `CVAR_SYSTEMINFO \| CVAR_ARCHIVE` | set maximum network bandwidth per client. |
| `sv_privatepassword` | `empty` | `CVAR_TEMP` | set password for reserved private player slots. |
| `sv_tempBanMessage` | `empty` | `CVAR_ROM` |  |
| `sv_uptime` | `empty` | `CVAR_ROM` |  |
| `sv_uptimeStamp` | `-1` | `CVAR_ROM` |  |
| `team_maxArtillery` | `6` | `CVAR_ARCHIVE \| CVAR_PARAZITINFO` | sets the maximum number of artillery or airstrikes per minute. |
| `team_maxCovertOps` | `-1` | `CVAR_PARAZITINFO` | sets the maximum number of covert-ops per team. |
| `team_maxEngineers` | `-1` | `CVAR_PARAZITINFO` | sets the maximum number of engineers per team. |
| `team_maxFieldOps` | `-1` | `CVAR_PARAZITINFO` | sets the maximum number of field-ops per team. |
| `team_maxFlamers` | `-1` | `CVAR_PARAZITINFO` | sets the maximum number of flamethrowers per team. |
| `team_maxGrenLaunchers` | `-1` | `CVAR_PARAZITINFO` | sets the maximum number of grenade launchers per team. |
| `team_maxLandmines` | `10` | `0` | sets the maximum number of landmines per team. |
| `team_maxM97s` | `-1` | `CVAR_PARAZITINFO` | sets the maximum number of M97s per team. |
| `team_maxMedics` | `-1` | `CVAR_PARAZITINFO` | sets the maximum number of medics per team. |
| `team_maxMG42s` | `-1` | `CVAR_PARAZITINFO` | sets the maximum number of MG42s per team. |
| `team_maxMortars` | `-1` | `CVAR_PARAZITINFO` | sets the maximum number of mortars per team. |
| `team_maxPanzers` | `-1` | `CVAR_PARAZITINFO` | sets maximum number of panzerfausts per team. |
| `team_maxplayers` | `0` | `0` | sets maximum number of players per team. |
| `team_maxPPSHs` | `-1` | `CVAR_PARAZITINFO` |  |
| `team_maxTripmines` | `3` | `0` | sets the maximum number of tripmines per team. |
| `team_nocontrols` | `1` | `0` | enable/disable arbitrary control of teams. |
| `timelimit` | `0` | `CVAR_SERVERINFO \| CVAR_ARCHIVE \| CVAR_NORESTART` |  |
| `URL` | `empty` | `CVAR_ARCHIVE` |  |
| `vote_allow_balancedteams` | `1` | `0` | enable/disable balanced teams. |
| `vote_allow_comp` | `1` | `0` | enable/disable competition settings. |
| `vote_allow_friendlyfire` | `1` | `0` | enable/disable friendly-fire. |
| `vote_allow_gametype` | `1` | `0` | enable/disable gametype. |
| `vote_allow_generic` | `1` | `0` | enable/disable generic. |
| `vote_allow_kick` | `1` | `0` | enable/disable kick. |
| `vote_allow_map` | `1` | `0` | enable/disable map. |
| `vote_allow_matchreset` | `1` | `0` | enable/disable matchreset. |
| `vote_allow_matchrestart` | `1` | `0` | enable/disable matchrestart. |
| `vote_allow_mutespecs` | `1` | `0` | enable/disable mutespecs. |
| `vote_allow_muting` | `1` | `0` | enable/disable muting. |
| `vote_allow_nextmap` | `1` | `0` | enable/disable nextmap. |
| `vote_allow_pub` | `1` | `0` | enable/disable pub. |
| `vote_allow_referee` | `0` | `0` | enable/disable referee. |
| `vote_allow_shuffleteamsxp` | `1` | `0` | enable/disable shuffleteamsxp. |
| `vote_allow_startmatch` | `1` | `0` | allows players to call a vote to start the match. |
| `vote_allow_swapteams` | `1` | `0` | enable/disable swapteams. |
| `vote_allow_timelimit` | `0` | `0` | enable/disable timelimit. |
| `vote_allow_warmupdamage` | `1` | `0` | enable/disable warmupdamage. |
| `vote_limit` | `5` | `0` | set maximum number of times a vote may be called. |
| `vote_minPercent` | `0` | `0` | sets the minimum percentage of eligible voters that must vote for a vote to be valid. |
| `vote_percent` | `50` | `0` | set percentage of votes required for it to pass. |
| `vote_voteBased` | `0` | `0` | enables vote-based voting where votes are counted based on the total number of voters rather than total eligible players. |
| `voteFlags` | `0` | `CVAR_TEMP\|CVAR_ROM\|CVAR_SERVERINFO` |  |
| `z_serverflags` | `0` | `0` |  |

## PARAZIT-Mod 2.5.0 Player Evolution (development)

These optional settings apply to the unreleased Player Profile and progression
features. Set `g_parazitPersistentStats` to `1` on the server to enable saving
authenticated human statistics and profile progression.

| Cvar | Default | Valid values | Description |
| --- | --- | --- | --- |
| `g_parazitPersistentStats` | `0` | `0` or `1` | Enable persistent authenticated player totals and profile progression. |
| `g_parazitRankStep` | `100` | `1`–`100000` | Eligible kills required per permanent profile level. |
| `g_parazitDailyGoal` | `10` | `1`–`1000` | Eligible kills for the daily challenge. Progress resets at 00:00 UTC. |
| `g_parazitWeeklyGoal` | `40` | `1`–`10000` | Eligible kills for the weekly challenge. Progress resets Monday at 00:00 UTC. |

## PARAZIT-Mod 2.5.1 Combat Experience (draft)

These optional settings are in the open development pull request. Keep them
disabled unless the server is ready to test the feature.

| Cvar | Default | Valid values | Description |
| --- | --- | --- | --- |
| `g_parazitBounty` | `0` | `0` or `1` | Announce and reward a human kill that ends the current highest eligible kill streak. |
| `g_parazitBountyMinStreak` | `5` | `1`-`100` | Minimum streak required to become a bounty target. |
| `g_parazitBountyXP` | `5` | `0`-`100` | Battle Sense points for claiming a bounty. |
| `g_parazitFirstBlood` | `0` | `0` or `1` | Enable the first-blood announcement independently of the legacy kill-spree setting. |
| `g_parazitKillCam` | `1` | `0` or `1` | Permit a 2.5-second private post-death camera from the attacker's entity only when it is present in the victim's normal client snapshot. The distributed development config enables it. |
| `g_parazitObjectiveCam` | `1` | `0` or `1` | Authorize Limbo objective camera requests from dead players in Limbo or spectators. Disabled requests are rejected server-side and cached client feeds are stopped. |
| `g_parazitMVP` | `0` | `0` or `1` | Announce the highest-scoring eligible human at live match end. |
| `g_parazitNemesis` | `0` | `0` or `1` | Enable repeated-opponent nemesis announcements and rewards. |
| `g_parazitNemesisKills` | `3` | `2`-`100` | Eligible human kills of the same opponent needed to trigger nemesis status. |
| `g_parazitNemesisXP` | `2` | `0`-`100` | Battle Sense points for reaching the nemesis threshold. |

Bounty and nemesis tracking exclude bots, team kills, suicides and warmup. The
client can disable kill-camera display with `cg_parazitKillCam 0`; server
permission remains required. These cvars are not part of a stable release.
Clients can opt out of the Limbo objective camera with
`cg_parazitObjectiveCam 0`; the server must also permit it with
`g_parazitObjectiveCam 1`.

## PARAZIT-Mod 2.5.2 Game Modes (draft)

These settings are in combined draft [PR #15](https://github.com/gavrila/PARAZIT-Mod/pull/15). Objective gameplay and random events remain unchanged by default. Restart the server after changing the latched mode selector.

| Cvar | Default | Valid values | Description |
| --- | --- | --- | --- |
| `g_parazitGameMode` | `0` | `0` Objective, `1` Gun Game, `2` Zombie Mode | Select native game rules. Latched; restart the server to apply reliably. |
| `g_parazitGunGameKillsPerLevel` | `1` | `1`–`10` | Eligible enemy kills needed to advance each weapon stage. |
| `g_parazitZombieRespawnDelay` | `0` | `0`–`60` seconds | Delay before an infected human moves to the zombie team. |
| `g_parazitRandomEvents` | `0` | `0` off, `1` on | Enable timed movement events independently of the selected mode. |
| `g_parazitRandomEventInterval` | `180` | `60`–`3600` seconds | Time between random events; values outside the range are clamped. |
| `g_parazitRandomEventDuration` | `30` | `5`–`300` seconds | Event duration; values outside the range are clamped. |
| `g_parazitRandomEventTypes` | `7` | bitmask `0`–`7` | Bit `1` low gravity, bit `2` speed boost, bit `4` combined event. A zero mask selects no events. |

Use the [Game Modes](Game-Modes) page for setup and behavior. These settings
are still in draft and are not part of a stable release.
