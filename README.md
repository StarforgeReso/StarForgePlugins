# StarForge Plugins Catalog

Central registry of official and community pure-Lua plugins for **StarForge Studio**.

## Listed Plugins (18)

| Plugin | Version | Category | Description | Repo |
| --- | --- | --- | --- | --- |
| **Camera UID Pull & Place Studio** (`starforge_camera_uid_studio`) | `v2.1.0` | `photography` | Spawn ANY player by UID or Name with 100% accurate face, hair, outfit, accessories, and dyes using Stellar's G | [Source](https://github.com/StarForgeProtocol/StarForgeCameraUidStudioPlugin) |
| **Custom Outfits Pack (Supabase)** (`starforge_cloud_outfits`) | `v1.0.0` | `appearance` | Opt-in Supabase Custom Outfits install pack. Downloads verified additive custom outfits (zero stock replacemen | [Source](https://github.com/StarForgeProtocol/StarForgeCloudOutfitsPlugin) |
| **Smart Module Auto-Locker & 6/6/6+ Combo Solver** (`starforge_module_locker`) | `v3.3.1` | `qol` | Endgame DPSDayo/ZDPS-style 5-slot Power Module solver: ALWAYS protects ALL Life Wave & DMG Stack modules + Tea | [Source](https://github.com/StarForgeProtocol/StarForgeModuleLockerPlugin) |
| **FPS Presets, Memory & Clock Guard** (`starforge_perf_guard`) | `v1.2.0` | `qol` | Opt-in 1-click FPS preset switcher (Stock / Low 200+ MaxFPS / Medium / High DLSS / Max Photo) that leaves your | [Source](https://github.com/StarForgeProtocol/StarForgePerfGuardPlugin) |
| **Smart Tab Targeting** (`starforge_smart_tab_target`) | `v1.1.0` | `combat` | Smart combat Tab targeting: Elite/Boss & Highest-HP priority modes, Focus Target + 3 Assignable Lock-On Slots  | [Source](https://github.com/StarForgeProtocol/StarForgeSmartTabTargetPlugin) |
| **Chat Tools & Quick Phrases** (`stellar_chat_tools`) | `v3.4.0` | `social` | Chat timestamps, quick phrase macro buttons, whisper alerts, and channel convenience utilities. | [Source](https://github.com/StarForgeProtocol/starforge-studio/tree/main/runtime/packs/starforge_unified/Lua/plugins/stellar_chat_tools) |
| **Combat Meter & Leader Bar** (`stellar_combat_meter`) | `v3.1.0` | `combat` | Real-time party DPS/HPS overlay with role colors, encounter tracking, and 1-click leader tools (Ready Check, P | [Source](https://github.com/StarForgeProtocol/starforge-studio/tree/main/runtime/packs/starforge_unified/Lua/plugins/stellar_combat_meter) |
| **Cooldown & Buff Tracker** (`stellar_cooldown_bar`) | `v2.4.2` | `combat` | Tracks your key skill cooldowns, Ultimate charge, Imagine cooldowns, and active self-buff durations with decim | [Source](https://github.com/StarForgeProtocol/starforge-studio/tree/main/runtime/packs/starforge_unified/Lua/plugins/stellar_cooldown_bar) |
| **Dungeon Hub & Fast Confirm** (`stellar_dungeon_hub`) | `v2.0.0` | `gameplay` | Full Hero Dungeon & Raid switcher window + F1 quick-cycle actions (Normal/Hard/Master, Unstable Space, all Rai | [Source](https://github.com/StarForgeProtocol/starforge-studio/tree/main/runtime/packs/starforge_unified/Lua/plugins/stellar_dungeon_hub) |
| **Entity & Gear Inspector** (`stellar_entity_inspector`) | `v2.5.0` | `utilities` | Inspect yourself or nearby targets: Ability Score, UID, class/spec, world coordinates, and quick player card l | [Source](https://github.com/StarForgeProtocol/starforge-studio/tree/main/runtime/packs/starforge_unified/Lua/plugins/stellar_entity_inspector) |
| **Quick Loadout Switcher** (`stellar_loadout_switcher`) | `v2.10.0` | `gameplay` | One-click combat build & talent preset switcher with quick F1 controls and notification feedback. | [Source](https://github.com/StarForgeProtocol/starforge-studio/tree/main/runtime/packs/starforge_unified/Lua/plugins/stellar_loadout_switcher) |
| **Minimal Nameplates** (`stellar_minimal_nameplate`) | `v2.3.2` | `visuals` | Declutter crowded towns and raids by stripping verbose overhead titles & guild tags while keeping clean player | [Source](https://github.com/StarForgeProtocol/starforge-studio/tree/main/runtime/packs/starforge_unified/Lua/plugins/stellar_minimal_nameplate) |
| **MultiTool QoL Hub** (`stellar_multitool`) | `v1.4.0` | `qol` | Auto-accept party/social invites, auto-close daily monthly card popup, two-column merged Wardrobe tabs, party  | [Source](https://github.com/StarForgeProtocol/starforge-studio/tree/main/runtime/packs/starforge_unified/Lua/plugins/stellar_multitool) |
| **Stellar Photo Studio Essentials** (`stellar_photo_essentials`) | `v1.0.0` | `photography` | Pure-reflection JP/SEA Photo Studio tools: Hide Me, ModelShow Clone/Summon Ghost Visibility Fix, 3-Point Multi | [Source](https://github.com/StarForgeProtocol/starforge-studio/tree/main/runtime/packs/starforge_unified/Lua/plugins/stellar_photo_essentials) |
| **Raid Manager & Pull Timer** (`stellar_raid_manager`) | `v2.9.1` | `combat` | Enhanced raid pull countdown overlay, boss mechanic warning banners, death recap tracker, and quick party mark | [Source](https://github.com/StarForgeProtocol/starforge-studio/tree/main/runtime/packs/starforge_unified/Lua/plugins/stellar_raid_manager) |
| **Live Stat Inspector HUD** (`stellar_stat_inspector`) | `v2.3.0` | `combat` | Live telemetry of your real-time Crit, Haste, Mastery, Versatility, Luck, and Attack Power — updates dynamical | [Source](https://github.com/StarForgeProtocol/starforge-studio/tree/main/runtime/packs/starforge_unified/Lua/plugins/stellar_stat_inspector) |
| **Target Lens & Cast Bar** (`stellar_target_lens`) | `v2.0.0` | `combat` | Enhanced target telemetry showing exact boss HP & percentage, break/stagger bar, shield value, and boss cast a | [Source](https://github.com/StarForgeProtocol/starforge-studio/tree/main/runtime/packs/starforge_unified/Lua/plugins/stellar_target_lens) |
| **Wardrobe Loadout Switcher** (`stellar_wardrobe_loadout`) | `v1.6.0` | `appearance` | Save unlimited client-side outfit + dye + weapon skin presets and swap between them with 1 click outside Camer | [Source](https://github.com/StarForgeProtocol/starforge-studio/tree/main/runtime/packs/starforge_unified/Lua/plugins/stellar_wardrobe_loadout) |

## Submit Your Community Plugin

1. Build your plugin in its own public repo using **[StarForgePluginTemplate](https://github.com/StarForgeProtocol/StarForgePluginTemplate)**.
2. Tag a release (`v1.0.0`) so GitHub Actions generates your verified release `.zip`.
3. Fork this repository, add your plugin entry to `plugins.json`, and open a Pull Request!
4. Automated CI validates your manifest schema; once merged, your plugin is listed for everyone.
