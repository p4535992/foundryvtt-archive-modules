# Foundry VTT v14 - Shared modules

Last reviewed: 2026-12-25.

This is the shared part of the rebuilt campaign module catalog. It contains 58 operational packages with a published v14 verification declaration, plus a separate shortlist of preferred tools awaiting v14 validation. Use it with **[D&D5e](FVTT-V14-MODULES-DND5E.md)**, **[Pathfinder 2e](FVTT-V14-MODULES-PF2E.md)**, **[Warhammer Fantasy Roleplay 4e](FVTT-V14-MODULES-WFRP4E.md)** or **[Black Flag Roleplaying](FVTT-V14-MODULES-BLACK-FLAG.md)**. The baseline is [Foundry VTT 14.371](https://foundryvtt.com/releases/14.371). System-sensitive utilities are conditional, not a claim that every feature works identically on both systems.

[Repository catalog](../README.md) | [Asset guidelines](FVTT-ASSET-GUIDELINES.md)

## How to read this catalog

- **Recommended:** useful starting point, not a mandatory dependency.
- **Optional:** add only if your table needs the feature.
- **Dependency:** install when required by a selected module.
- **Conditional:** enable only after checking system support, dependencies, and overlapping features.
- **Alternative:** choose instead of an overlapping module.
- **Experimental:** evaluate only in a disposable world; not part of the default stack.
- **Content:** campaign-specific data; paid products are listed separately.

Selection prioritizes useful session workflows, maintainability, explicit integration, test evidence where available, and avoiding duplicate automation. Cosmetic dice replacements are deliberately outside the operational catalog.

The **Core verified** column records the publisher-declared Foundry version visible on the linked official package page when reviewed. It is not the module's own version and is not an independent runtime test. A higher verified build or an open-ended compatibility range does not guarantee support on every v14 build. Open the package page and select a release whose manifest explicitly permits your exact Foundry and game-system versions. Follow the published dependency relationships rather than treating this list as a lockfile. No settings exports are included.

**Source repository:** links point to the associated public Git project when identified (GitHub, GitLab, Gitea or Forgejo), preferring the package's published source over historical forks. Older entries may link to the historical project. A public repository is not proof of an open-source license: check the repository's license and any separate content or commercial restrictions. `Not confirmed` means that no reliable Git link was established in this review. Premium tables retain the official distribution links.

**Review scope:** official package listings for the selected entries were reviewed against the current v14 ecosystem on 2026-12-25. Registry verification values are reproduced as displayed; individual release records may lag, and a system shown as supported is not proof of testing with its latest release. Release numbers in notes are selected snapshots, not a fully resolved dependency set. Migration tables retain historical evidence where a package has not been re-reviewed. Treat every conditional entry as a candidate for a cloned-world test, not a certified combination.

## Start with a small stack

Start with the unmodified game system, then add dependencies and a small set of quality-of-life modules (Ownership Viewer, Cautious Gamemaster's Pack, Monk's Enhanced Journal). Add preparation tools when needed. Add combat, inventory, and audiovisual automation in separate batches, testing as a GM and a player. Avoid installing multiple modules that modify the same hook, roll, vision rule, calendar, tracker or interface.

**Choose one workflow per feature:** native calendar or one calendar extension; native effects or one display extension; native combat tracker or one tracker replacement; native token artwork selection or one indexing workflow. Add system-specific rules automation only from the appropriate system catalog. In particular, do not install the D&D5e automation stack in PF2e, WFRP4e or Black Flag. Avoid treating the shared catalog as an enable-all preset. For Black Flag, prefer its native activity and damage workflows, its system-specific Token Bar and one Item Piles integration if needed. The shared catalog does not establish support for all Black Flag adapters; consult the dedicated system catalog.

## Libraries and foundations

| Priority | Module / official package | Source repository | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- | --- |
| Dependency | [libWrapper](https://foundryvtt.com/packages/lib-wrapper) | [ruipin/fvtt-lib-wrapper](https://github.com/ruipin/fvtt-lib-wrapper) | 14 | Install when required; shared method-wrapper library. |
| Dependency | [socketlib](https://foundryvtt.com/packages/socketlib) | [farling42/foundryvtt-socketlib](https://github.com/farling42/foundryvtt-socketlib) | 14 | Install when required for cross-client execution. |
| Dependency | [Sequencer](https://foundryvtt.com/packages/sequencer) | [fantasycalendar/FoundryVTT-Sequencer](https://github.com/fantasycalendar/FoundryVTT-Sequencer) | 14 | Animation and sound sequencing; required by many animation workflows. |
| Dependency | [Tagger](https://foundryvtt.com/packages/tagger) | [fantasycalendar/FoundryVTT-Tagger](https://github.com/fantasycalendar/FoundryVTT-Tagger) | 14 | Identify scene objects by tags; useful for macros and automation. |
| Conditional | [Advanced Macros](https://foundryvtt.com/packages/advanced-macros) | [mclemente/fvtt-advanced-macros](https://github.com/mclemente/fvtt-advanced-macros) | 14 | Advanced macro execution and arguments. Only run trusted macros; GM execution is privileged. Recent releases require 14.371+. |
| Conditional | [Library: Scene Packer](https://foundryvtt.com/packages/scene-packer) | [League-of-Foundry-Developers/scene-packer](https://github.com/League-of-Foundry-Developers/scene-packer) | 14 | Preserve scene and document references in portable content; install for packages that require it. |
| Dependency | [Token Action HUD Core](https://foundryvtt.com/packages/token-action-hud-core) | [Larkinabout/fvtt-token-action-hud-core](https://github.com/Larkinabout/fvtt-token-action-hud-core) | 14.468 (listing anomaly) | Shared dependency for the D&D5e and WFRP adapters. Version 2.1.2 lists a core range of 13.351–14.999; the registry's verified build 14.468 is anomalous, not the current stable core. Select compatible core and adapter releases together; 2.1.1 was listed as verified on 14.360. |

## GM and player quality of life

| Priority | Module / official package | Source repository | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- | --- |
| Recommended | [Cautious Gamemaster's Pack](https://foundryvtt.com/packages/CautiousGamemastersPack) | [cs96and/FoundryVTT-CGMP](https://github.com/cs96and/FoundryVTT-CGMP) | 14 | Prevent accidental out-of-character or GM speaker mistakes and improve chat handling. |
| Recommended | [Ownership Viewer](https://foundryvtt.com/packages/permission_viewer) | [mclemente/fvtt-ownership-viewer](https://github.com/mclemente/fvtt-ownership-viewer) | 14 | See who can access documents; formerly Permission Viewer. |
| Optional | [Chat Portrait](https://foundryvtt.com/packages/chat-portrait) | [p4535992/foundryvtt-chat-portrait](https://github.com/p4535992/foundryvtt-chat-portrait) | 14 | Character portraits and speaker identification in chat. |
| Optional | [Chat Media](https://foundryvtt.com/packages/chat-media) | [p4535992/foundryvtt-chat-media](https://github.com/p4535992/foundryvtt-chat-media) | 14 | Share images and compatible video links in chat. |
| Optional | [Share Media](https://foundryvtt.com/packages/share-media) | [DarKDinDoN/share-media](https://github.com/DarKDinDoN/share-media) | 14 | Present handouts and artwork to players. |
| Optional | [Zoom/Pan Options](https://foundryvtt.com/packages/zoom-pan-options) | [shemetz/ZoomPanOptions](https://github.com/shemetz/ZoomPanOptions) | 14 | Mouse and touchpad camera improvements. |
| Optional | [Comprehend Languages](https://foundryvtt.com/packages/comprehend-languages) | [p4535992/foundryvtt-comprehend-languages](https://github.com/p4535992/foundryvtt-comprehend-languages) | 14 | Translate document text while preserving supported links and formatting; review provider privacy before sending content. |
| Optional | [Polyglot](https://foundryvtt.com/packages/polyglot) | [mclemente/fvtt-module-polyglot](https://github.com/mclemente/fvtt-module-polyglot) | 14 | Language-dependent chat rendering. Confirm a working provider for the selected system; avoid duplicating native language workflows. |
| Recommended | [Nik's Foundry Tweaks](https://foundryvtt.com/packages/niks-foundry-tweaks) | [nschoenwald/niks-foundry-tweaks](https://github.com/nschoenwald/niks-foundry-tweaks) | 14.371 | Shared dependency of Nik's DnD5e Tweaks. Individual switches for core usability fixes. Avoid overlapping targeting and automatic combatant insertion with Monk's Combat Details or other automation. |

## Campaign preparation and content

| Priority | Module / official package | Source repository | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- | --- |
| Recommended | [Monk's Enhanced Journal](https://foundryvtt.com/packages/monks-enhanced-journal) | [ironmonk108/monks-enhanced-journal](https://github.com/ironmonk108/monks-enhanced-journal) | 14 | Release 14.02. Journal types, tabs, search, bookmarks and private notes; central campaign-management tool. Verify system-specific shop and encounter features and journal permissions. Use one inventory or merchant automation owner. |
| Recommended | [Pin Cushion](https://foundryvtt.com/packages/pin-cushion) | [p4535992/foundryvtt-pin-cushion](https://github.com/p4535992/foundryvtt-pin-cushion) | 14 | Link map notes to journals and customize pins; requires libWrapper. |
| Alternative | [Monk's Scene Navigation](https://foundryvtt.com/packages/monks-scene-navigation) | [ironmonk108/monks-scene-navigation](https://github.com/ironmonk108/monks-scene-navigation) | 14 | Organize scene navigation and access. |
| Recommended | [Monk's Wall Enhancement](https://foundryvtt.com/packages/monks-wall-enhancement) | [ironmonk108/monks-wall-enhancement](https://github.com/ironmonk108/monks-wall-enhancement) | 14 | Speed up editing connected walls. |
| Recommended | [Baileywiki Mass Edit](https://foundryvtt.com/packages/multi-token-edit) | [Aedif/multi-token-edit](https://github.com/Aedif/multi-token-edit) | 14.367 | Aedif 3.3.9. Bulk editing, reusable presets, field randomization, linked/attached placeables and multi-layer selection. Requires libWrapper. Prefer this over separate legacy attachment and selection utilities where its workflow suffices. Paid-content creators need the appropriate commercial license. |
| Optional | [Better Rolltables](https://foundryvtt.com/packages/better-rolltables) | [p4535992/foundryvtt-better-rolltables](https://github.com/p4535992/foundryvtt-better-rolltables) | 14 | Enhanced tables for random encounters, loot and other generated content; check system-specific loot features. |
| Alternative | [Simple Calendar Reborn](https://foundryvtt.com/packages/foundryvtt-simple-calendar-reborn) | [Fireblight-Studios/foundryvtt-simple-calendar](https://github.com/Fireblight-Studios/foundryvtt-simple-calendar) | 14 | Campaign dates and events; successor to Simple Calendar. Use one authoritative calendar. |
| Optional | [Background Scaler](https://foundryvtt.com/packages/background-scaler) | [xaukael/background-scaler](https://github.com/xaukael/background-scaler) | 14 | Align a map's background with the grid. |
| Conditional | [Monk's Active Tile Triggers](https://foundryvtt.com/packages/monks-active-tiles) | [ironmonk108/monks-active-tiles](https://github.com/ironmonk108/monks-active-tiles) | 14 | Scripted interactive tiles and traps; evaluate native Scene Regions first. |
| Optional | [Calendaria](https://foundryvtt.com/packages/calendaria) | [Sayshal/Calendaria](https://github.com/Sayshal/Calendaria) | 14 | Calendar and weather workflow; use as an alternative to native calendar features or Simple Calendar Reborn, not alongside another calendar authority. |
| Optional | [Moulinette](https://foundryvtt.com/packages/moulinette) | [Moulinette-Craft/moulinette-foundryvtt-module](https://github.com/Moulinette-Craft/moulinette-foundryvtt-module) | 14 | Media browsing and indexing, including local collections. Subscription content is separate; follow the asset guide for the simplified shared folders. |

## Exploration and tokens

| Priority | Module / official package | Source repository | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- | --- |
| Optional | [Arms Reach](https://foundryvtt.com/packages/arms-reach) | [p4535992/foundryvtt-arms-reach](https://github.com/p4535992/foundryvtt-arms-reach) | 14 | Limit interaction distance for doors and other scene objects when native interaction rules are insufficient. |
| Optional | [Rideable](https://foundryvtt.com/packages/rideable) | [Saibot393/Rideable](https://github.com/Saibot393/Rideable) | 14 | Mounted characters and moving vehicles. |
| Conditional | [Lock & Key](https://foundryvtt.com/packages/locknkey) | [Saibot393/LocknKey](https://github.com/Saibot393/LocknKey) | 14 | Keys, locks and door/loot interaction; test inventory integration in your system. |
| Conditional | [Perceptive](https://foundryvtt.com/packages/perceptive) | [Saibot393/perceptive](https://github.com/Saibot393/perceptive) | 14 | Additional vision and door-peeking behavior; check native detection and scene levels. |
| Optional | [Limits](https://foundryvtt.com/packages/limits) | [dev7355608/limits](https://github.com/dev7355608/limits) | 14 | Region-based limits on senses and sound. |
| Optional | [Token Z](https://foundryvtt.com/packages/token-z) | [theripper93/token-z](https://github.com/theripper93/token-z) | 14 | Adjust visual stacking of tokens; test across scene levels. |
| Optional | [Token Factions](https://foundryvtt.com/packages/token-factions) | [p4535992/foundryvtt-token-factions](https://github.com/p4535992/foundryvtt-token-factions) | 14 | Color-coded token faction or disposition frames. |
| Conditional | [Move That for You](https://foundryvtt.com/packages/move-that-for-you) | [Aedif/move-that-for-you](https://github.com/Aedif/move-that-for-you) | 14 | Aedif 4.0.0. Allows GM-authorized players to move or rotate selected tiles and tokens, with region-based movement restrictions. Requires libWrapper. Useful for puzzles, furniture and vehicles; test player permissions and overlap with Rideable. |

## Combat and targeting

| Priority | Module / official package | Source repository | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- | --- |
| Recommended | [Monk's Little Details](https://foundryvtt.com/packages/monks-little-details) | [ironmonk108/monks-little-details](https://github.com/ironmonk108/monks-little-details) | 14 | Release 14.01. Shared combat QoL: status-effect names and quick controls, release all targets, find a token and open the last actor sheet quickly. General-purpose, with no system restriction in the manifest; keep system-native condition definitions, and disable overlapping HUD/targeting changes and purely cosmetic features. |
| Recommended | [Monk's Combat Details](https://foundryvtt.com/packages/monks-combat-details) | [ironmonk108/monks-combat-details](https://github.com/ironmonk108/monks-combat-details) | 14 | Release 14.03. Shared combat workflow: next-turn notifications, initiative readiness checks, tracker visibility, current combatant selection, sheet opening, round messages and placeholders. Complementary to Little Details, which no longer owns combat automation. No system restriction in the manifest; not proof of per-system compatibility. Test automatic defeated status, target clearing/restoration and initiative changes against the native rules or Midi-QOL/Nik's Tweaks. Disable duplicate health bars, approximate encounter CR and cosmetic options when unnecessary. |
| Optional | [Monk's Bloodsplats](https://foundryvtt.com/packages/monks-bloodsplats) | [ironmonk108/monks-bloodsplats](https://github.com/ironmonk108/monks-bloodsplats) | 14 | Visual markings for defeated tokens. |
| Conditional | [Monk's TokenBar](https://foundryvtt.com/packages/monks-tokenbar) | [ironmonk108/monks-tokenbar](https://github.com/ironmonk108/monks-tokenbar) | 14 | Party overview and roll requests. Confirm the selected system adapter and compare against native party/roll-request workflows. |
| Alternative | [Smart Target](https://foundryvtt.com/packages/smarttarget) | [theripper93/Smart-Target](https://github.com/theripper93/Smart-Target) | 14 | Alternative targeting shortcuts and indicators. |
| Optional | [Manage Player Targets](https://foundryvtt.com/packages/manage-player-targets) | [dev7355608/manage-player-targets](https://github.com/dev7355608/manage-player-targets) | 14 | GM-assisted targeting for players. |
| Optional | [Tactical Grid](https://foundryvtt.com/packages/aedifs-tactical-grid) | [Aedif/tactical-grid](https://github.com/Aedif/tactical-grid) | 14.363 | Aedif; registry release 2.6.2, default-branch manifest 2.6.3 at review time. Distance and range overlays, selective grid display and cover integration. Requires libWrapper; verify the system adapter and compare with native rulers. Use the released version rather than assuming the source version is published. |
| Alternative | [Carousel Combat Tracker](https://foundryvtt.com/packages/combat-tracker-dock) | [theripper93/combat-tracker-dock](https://github.com/theripper93/combat-tracker-dock) | 14 | Alternative initiative display; avoid competing tracker interfaces. |
| Alternative | [Visual Active Effects](https://foundryvtt.com/packages/visual-active-effects) | [Zhell / Forgejo](https://git.gay/Zhell/visual-active-effects) (publisher link; access not checked) | 14 | Display and inspect temporary token effects. Choose one effect display workflow and keep native rule processing. |
| Conditional | [Damage Log](https://foundryvtt.com/packages/damage-log) | [cs96and/FoundryVTT-damage-log](https://github.com/cs96and/FoundryVTT-damage-log) | 14 | Track health changes and undo supported changes; test system HP and automation interactions. |
| Recommended | [Sephral's Token Tooltips](https://foundryvtt.com/packages/sephrals-token-tooltips) | [Sephral/sephrals-token-tooltips](https://github.com/Sephral/sephrals-token-tooltips) | 14.371 | Release 1.0.14. Consolidates health estimates, hover information, defenses, movement and conditions, with per-field audience rules and visibility preview. Prefer this over separate Health Estimate and tooltip modules. D&D5e and PF2e have dedicated presets; WFRP4e uses generic/custom fields and needs runtime validation.; source includes automated tests for visibility, fields, formatting, presets and hit chance. Tests were inspected, not run. |
| Optional | [DFreds Effects Panel](https://foundryvtt.com/packages/dfreds-effects-panel) | [DFreds/dfreds-effects-panel](https://github.com/DFreds/dfreds-effects-panel) | 14 | Alternative effect display; choose this or another effect HUD, and do not assume it automates system rules. |

## Inventory and crafting

| Priority | Module / official package | Source repository | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- | --- |
| Conditional | [Item Piles](https://foundryvtt.com/packages/item-piles) | [fantasycalendar/FoundryVTT-ItemPiles](https://github.com/fantasycalendar/FoundryVTT-ItemPiles) | 14 | Loot containers, merchants and distribution. Install only with the correct D&D5e or WFRP system adapter where required; PF2e native loot/merchant actors are the starting point. Verify exact system support. |
| Conditional | [Item Delete Check](https://foundryvtt.com/packages/item-delete-check) | [tposney/item-delete-check](https://gitlab.com/tposney/item-delete-check) | 14 | Warn before inventory deletion; confirm supported document/system behavior. |
| Conditional | [Beaver's Crafting Module](https://foundryvtt.com/packages/beavers-crafting) | [AngryBeaver/beavers-crafting](https://github.com/AngryBeaver/beavers-crafting) | 14 | Publisher test matrix dated 2026-12-22 lists 5.5.0 with Beaver's System Interface 2.7.1 on core 14.371 with D&D5e 6.1.2 and WFRP4e 10.2.1. The listed PF2e test is 7.12.2 on core 13.351; hold for PF2e 8.7.2 pending a current test. |

## Visual effects and audio

| Priority | Module / official package | Source repository | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- | --- |
| Optional | [Gambit's FXMaster](https://foundryvtt.com/packages/fxmaster) | [gambit07/fxmaster](https://github.com/gambit07/fxmaster) | 14 | Scene weather, particles and filters; V8 supports Scene Levels. |
| Optional | [JB2A - Animated Assets (Free Content)](https://foundryvtt.com/packages/JB2A_DnD5e) | [Jules-Bens-Aa/JB2A_DnD5e](https://github.com/Jules-Bens-Aa/JB2A_DnD5e) | 14 | Reusable animation library for multiple systems; premium content is separate. |
| Conditional | [Automated Animations](https://foundryvtt.com/packages/autoanimations) | [theripper93/autoanimations](https://github.com/theripper93/autoanimations) | 14 | Assign animations to actions using Sequencer and assets. Confirm the system integration and choose one animation owner. |
| Optional | [Token Magic FX](https://foundryvtt.com/packages/tokenmagic) | [Feu-Secret/Tokenmagic](https://github.com/Feu-Secret/Tokenmagic) | 14.363 | Registry release 0.8.4, maintained by Aedif. Animated filters for tokens, tiles, drawings and templates. Use the official registry release, not the old v10 manifest in Aedif's fork. Test GPU performance and coordinate effects with Sequencer and token-art overlays. |
| Optional | [Tile Scroll](https://foundryvtt.com/packages/tile-scroll) | [theripper93/tile-scroll](https://github.com/theripper93/tile-scroll) | 14 | Animate scrolling or rotating tile textures. |
| Optional | [Monk's Sound Enhancements](https://foundryvtt.com/packages/monks-sound-enhancements) | [ironmonk108/monks-sound-enhancements](https://github.com/ironmonk108/monks-sound-enhancements) | 14 | Playlist and sound workflow improvements. |
| Optional | [Playlist Importer](https://foundryvtt.com/packages/playlist_import) | [p4535992/foundryvtt-playlist-import](https://github.com/p4535992/foundryvtt-playlist-import) | 14 | Import local audio folders into playlists; v14.0.2 is a selected release snapshot. Check paths and permissions before importing. |
| Optional | [Soundbrett](https://foundryvtt.com/packages/soundbrett) | [xFeirefizx/soundbrett](https://github.com/xFeirefizx/soundbrett) | 14 | Soundboard for scene audio and effects, including a WFRP theme; optional alternative to other audio-control workflows. |

## Premium shared utilities — optional purchases

| Priority | Module / official package | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- |
| Optional | [Media Optimizer](https://foundryvtt.com/packages/media-optimizer) | 14 | Paid upload conversion utility; prefer offline asset preparation for reproducibility. Not necessary during sessions. |
| Conditional | [Volumetric Templates](https://foundryvtt.com/packages/levelsvolumetrictemplates) | 14 | Release 4.0.9. Paid 3D area measurement and auto-targeting; publisher explicitly states Midi-QOL compatibility. Use only for multi-level or height-sensitive encounters where native targeting is insufficient. Verify exact system behavior and disable overlapping auto-targeting. |
| Conditional | [Mindful Encounters](https://foundryvtt.com/packages/mindful-encounters) | 14 | Release 1.3.7. Paid exploration turns, movement and action budgets, dungeon clock and overland mode. Useful for campaigns that need structured exploration rather than another combat engine; validate native exploration and time workflows. |
| Conditional | [Peddler](https://foundryvtt.com/packages/peddler) | 14 | Paid release 1.1.2. Merchant dialogues, haggling, stock/restocking, item drops and player trades. [Publisher adapter documentation](https://wiki.3deathsaves.com/peddler/system-adapters/) lists D&D5e, PF2e, D&D4e, Daggerheart, CoC7e and Draw Steel; WFRP4e and Black Flag use the limited generic fallback, not dedicated adapters. Requires free 3DS:ATLAS per documentation. Choose one commerce/loot workflow rather than enabling overlapping Item Piles or Monk's Enhanced Journal trading. |

See the individual system catalogs for paid books and campaigns. No paid utility is required for the recommended baseline.

## Excluded from the default selection

Dice So Nice and Swift Dice are intentionally omitted: dice rendering is not an operational requirement. Simple Negotiation Tracker is a niche tool rather than a baseline recommendation.

## Preferred tools awaiting v14 validation

Reviewed against [Aedif's public repositories](https://github.com/Aedif?tab=repositories), source manifests and [official Foundry package list](https://foundryvtt.com/community/aedif/packages) on 2026-12-25. This shortlist is deliberately separate from the v14-verified operational entries. A v13 verification with no declared maximum is not evidence that a module works on v14. Do not force-enable these packages in a production world or change their manifests to bypass compatibility checks.

| Priority for re-evaluation | Module / official package | Source repository | Release / core verified | Purpose and decision |
| --- | --- | --- | --- | --- |
| First choice | [Token Variant Art](https://foundryvtt.com/packages/token-variants) | [Aedif/TokenVariants](https://github.com/Aedif/TokenVariants) | 6.1.3 / 13 | Preferred artwork-management module across D&D5e, PF2e, WFRP4e and Black Flag, pending a supported v14 release or a successful controlled runtime evaluation. Supports fuzzy file search, separate actor portraits/prototype tokens, wildcards, image mappings, and batch mapping of Actor, Item, Cards, Macro and RollTable compendiums. Requires libWrapper. |
| High | [Sound of Token](https://foundryvtt.com/packages/aedifs-token-sounds) | [Aedif/token-sounds](https://github.com/Aedif/token-sounds) | 3.0.0 / 13 | Positional sounds attached to moving tokens, useful for creatures, NPCs and vehicles. Requires libWrapper. Validate audio, movement, scene levels and GM/player behavior before enabling. |
| Medium | [Aedif's Compendium Search](https://foundryvtt.com/packages/aedifs-compendium-search) | [Aedif/compendium-search](https://github.com/Aedif/compendium-search) | 2.0.0 / 13 | Search pack contents from the sidebar; only consider if native v14 search is insufficient for the campaign. |
| Medium | [Snap Me Maybe](https://foundryvtt.com/packages/aedifs-snap-me-maybe) | [Aedif/snap-me-maybe](https://github.com/Aedif/snap-me-maybe) | 2.0.0 / 13 | Snaps tokens against one another on gridless scenes. Useful only for gridless campaigns; check native movement and collision behavior first. |
| Low | [Community Gallery](https://foundryvtt.com/packages/community-gallery) | [Aedif/foundry-community-gallery](https://github.com/Aedif/foundry-community-gallery) | 1.0.0 / 13 | Browse or submit reusable scene-object data to a community service. Evaluate Mass Edit presets and local assets first; review licenses, imported data and privacy before using external submissions. |
| Dependency only | [Data Storage](https://foundryvtt.com/packages/data-storage) | [Aedif/foundry-data-storage](https://github.com/Aedif/foundry-data-storage) | 1.0.0 / 13 | Library for data records in compendiums. Do not install as a general GM utility; revisit only if a chosen module requires it and supports v14. |
| Low | [Drawings of You](https://foundryvtt.com/packages/aedifs-drawings-of-you) | [Aedif/drawings-of-you](https://github.com/Aedif/drawings-of-you) | 1.0.1 / 12 | Per-user drawing visibility. Hold; test native v14 visibility and permissions first. |
| Low | Aedif's Animated Fog of War (source only) | [Aedif/aedifs-animated-fow](https://github.com/Aedif/aedifs-animated-fow) | 1.1.3 / 11 (source manifest) | Animated fog effect. No confirmed v14 release in this review; depends on Token Magic FX. Prefer current native fog and maintained visual effects. |

### Artwork policy

Token Variant Art is the preferred long-term choice, not a mandatory dependency. Its [Compendium Mapper](https://github.com/Aedif/TokenVariants/blob/master/token-variants/applications/compendiumMap.js) also supports Item packs, so do not adopt a second general-purpose icon mapper by default. Smart Icons is intentionally excluded from the active stack: its distinct features are matching icons already used by compendium items and stepping through the items embedded in an actor's inventory. Revisit it only if those specific workflows are necessary. Until Token Variant Art is validated for v14, use native image selection in production.

Use the asset guide's `images/shared/actors/`, `images/shared/tokens/` and `images/shared/items/` directories as separate art sources; preserve portrait and token suffix conventions (`_PRT`, `_TKN`). Index the appropriate installed media directories, not a duplicated copy of the assets. In an isolated test world, validate actor creation, token HUD art changes, item icon mapping, compendium writes, wildcards, and effect overlays with the exact core and game-system versions. Keep Moulinette optional for general media browsing; it does not replace this mapping workflow.

Other repositories under Aedif's account include forks and non-Foundry projects. Do not add old forks of Active-Auras, Token Attacher, Select Tool Everywhere, Tokenizer, SmallTime or Monk's Active Tile Triggers as new packages merely because they appear under that account. Use the actual maintained upstream package and its current compatibility; the existing shared catalog already lists Monk's Active Tile Triggers.

## Token information and visibility policy

Use Sephral's Token Tooltips as the single passive token-information workflow. Do not enable Health Estimate, legacy token tooltip packages or a second hover-information overlay by default. An action HUD is a separate workflow; keep it only if it provides distinct controls for rolls and actions. Disable overlapping passive panels.

The module's audience and disposition controls are useful for displaying descriptive enemy health instead of exact HP. Before using it in a live world, verify hidden tokens, exact enemy HP, defenses, status effects, party information and custom fields from a non-GM browser. Do not treat client-side visibility as a security boundary: data already delivered to a browser may be inspectable. Leave hit-chance, distance and cover estimates disabled until their system-specific behavior and information disclosure have been checked. The publisher declares generic system support, not a dedicated WFRP4e preset. No settings exports are provided.

## Migration notes - not part of the recommended v14 stack

The following packages from the historical list have older verification declarations or explicit retirement notices. They are not counted above. Do not copy their previous settings or force-enable them. Absence of a v14 declaration is not by itself proof that a package cannot work.

| Historical package | Source repository | Evidence / last verified | v14 action |
| --- | --- | --- | --- |
| [Health Estimate](https://foundryvtt.com/packages/healthEstimate) | [mclemente/healthEstimate](https://github.com/mclemente/healthEstimate) | 14; intentionally removed from the active stack | Prefer Sephral's Token Tooltips to consolidate passive health and token information. |
| [Simple Calendar](https://foundryvtt.com/packages/foundryvtt-simple-calendar) | [vigoren/foundryvtt-simple-calendar](https://github.com/vigoren/foundryvtt-simple-calendar) | 12 | Prefer [Simple Calendar Reborn](https://foundryvtt.com/packages/foundryvtt-simple-calendar-reborn); back up old calendar data and test migration. |
| [Wall Height](https://foundryvtt.com/packages/wall-height) | [theripper93/wall-height](https://github.com/theripper93/wall-height) | 13; explicitly discontinued | Use [native Scene Levels](https://foundryvtt.com/releases/14.359); validate imported walls and elevations. |
| [Quick Grid Align](https://foundryvtt.com/packages/quick-grid-align) | [theripper93/quick-grid-align](https://github.com/theripper93/quick-grid-align) | 11; discontinued | Use [Background Scaler](https://foundryvtt.com/packages/background-scaler) or the native scene grid tools. |
| [Universal Animations](https://foundryvtt.com/packages/universal-animations) | [Autumn225/universal-animations](https://github.com/Autumn225/universal-animations) | 13.348 | Prefer verified animation tools and system-specific presets. |
| [Token Attacher](https://foundryvtt.com/packages/token-attacher) | [KayelGee/token-attacher](https://github.com/KayelGee/token-attacher) | 13 | Hold; prefer Baileywiki Mass Edit's linking and attachment workflow where sufficient. Do not install Aedif's legacy fork as a replacement. Test prefab movement, rotation and scene levels before migrating. |
| [Item Macro](https://foundryvtt.com/packages/itemacro) | [Kekilla0/Item-Macro](https://github.com/Kekilla0/Item-Macro) | 13.344 | Hold; evaluate native activities or maintained macro tooling. |
| [Active Token Effects](https://foundryvtt.com/packages/ATL) | [kandashi/Active-Token-Lighting](https://github.com/kandashi/Active-Token-Lighting) | 13 | Hold; check native system effect handling. |
| [Monk's Combat Marker](https://foundryvtt.com/packages/monks-combat-marker) | [ironmonk108/monks-combat-marker](https://github.com/ironmonk108/monks-combat-marker) | 12 | Hold; evaluate native turn markers and combat details. |
| [Combat Tracker Extensions](https://foundryvtt.com/packages/combat-tracker-extensions) | [Anderware/Combat-Tracker-Extensions](https://github.com/Anderware/Combat-Tracker-Extensions) | 11 | Hold; prefer a verified tracker or the native one. |
| [Token Aura Ring](https://foundryvtt.com/packages/token-aura-ring) | [AnthonyEdmonds/token-aura-ring](https://github.com/AnthonyEdmonds/token-aura-ring) | 13 | Hold; evaluate native auras and templates. |
| [Let Me Roll That For You](https://foundryvtt.com/packages/lmrtfy) | [League-of-Foundry-Developers/fvtt-module-lmrtfy](https://github.com/League-of-Foundry-Developers/fvtt-module-lmrtfy) | 10 | Use native roll requests where supported, or evaluate Monk's TokenBar. |
| [Forien's Copy Environment](https://foundryvtt.com/packages/forien-copy-environment) | [League-of-Foundry-Developers/foundryvtt-forien-copy-environment](https://github.com/League-of-Foundry-Developers/foundryvtt-forien-copy-environment) | 13 | Hold; use the built-in backup and package/version inventory workflow. |
| [Module Management+](https://foundryvtt.com/packages/module-credits) | [mouse0270/module-credits](https://github.com/mouse0270/module-credits) | 11 | Hold; use native package management. |
| [Tile Sort](https://foundryvtt.com/packages/tile-sort) | [theripper93/tile-sort](https://github.com/theripper93/tile-sort) | 13 | Hold; review native canvas controls and Mass Edit. |
| [Anonymous](https://foundryvtt.com/packages/anonymous) | [reonZ/anonymous](https://github.com/reonZ/anonymous) | 12.331 | Hold; review core permissions and name visibility. |
| [Condition Lab & Triggler](https://foundryvtt.com/packages/condition-lab-triggler) | [mclemente/fvtt-condition-lab-triggler](https://github.com/mclemente/fvtt-condition-lab-triggler) | 13; end-of-life notice | Use core/system-specific conditions and maintained automation. |
| [Sidebar Macros](https://foundryvtt.com/packages/sidebar-macros) | [Foundry-Workshop/sidebar-macros](https://github.com/Foundry-Workshop/sidebar-macros) | 12.327 | Hold; use the native macro directory and hotbar. |
| [Walled Templates](https://foundryvtt.com/packages/walledtemplates) | [caewok/fvtt-walled-templates](https://github.com/caewok/fvtt-walled-templates) | 13.351 | Hold; evaluate v14 region-powered templates and system support. |
| [TouchVTT](https://foundryvtt.com/packages/touch-vtt) | [Oromis/touch-vtt](https://github.com/Oromis/touch-vtt) | 13.351 | Hold; test the native interface on the actual device. |
| [PopOut!](https://foundryvtt.com/packages/popout) | [kakaroto/fvtt-module-popout](https://github.com/kakaroto/fvtt-module-popout) | 13.350; range extends to 14 | Candidate only; not verified v14. Test with browser and the specific applications. |
| [Oronder](https://foundryvtt.com/packages/oronder) | No public Git link in listing | 13; range extends to 14 | Candidate only; external integration not validated. |

The historical list also contained smaller utilities, translations, older map packs, premium collections and unregistered projects. They are not automatically carried into the active list: review each package's current release or its successor before adding it. In particular, do not install an upstream module and a fork with the same package ID together. The [repository catalog](../README.md) lists additional maintained source projects separately from this release-oriented shortlist.

## Smoke-test checklist

- Back up Foundry user data and clone the world before migration.
- Record the exact core, game system and module versions.
- Start the world with modules disabled; confirm that sheets, initiative, rolls, damage, journals and compendiums work.
- Add module groups one at a time; resolve all dependency warnings.
- Test player permissions, private/public chat, movement, doors, targeting, scene levels, audio and effects from a non-GM browser.
- Test inventory transfers and item/effect workflows with the chosen system before enabling automation.
- Recheck after each core or system update; keep the last known working backup.
