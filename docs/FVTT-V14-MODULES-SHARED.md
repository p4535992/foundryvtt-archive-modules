# Foundry VTT v14 - Shared modules

Last reviewed: 2026-12-25.

This is the shared part of the rebuilt campaign module catalog. It contains 50 packages with a published v14 verification declaration. Use it with **[D&D5e](FVTT-V14-MODULES-DND5E.md)** or **[Pathfinder 2e](FVTT-V14-MODULES-PF2E.md)**. System-sensitive utilities are conditional, not a claim that every feature works identically on both systems.

[Repository catalog](../README.md) | [Asset guidelines](FVTT-ASSET-GUIDELINES.md)

## How to read this catalog

- **Recommended:** useful starting point, not a mandatory dependency.
- **Optional:** add only if your table needs the feature.
- **Dependency:** install when required by a selected module.
- **Conditional:** enable only after checking system support, dependencies, and overlapping features.
- **Content:** install for the relevant adventure or library, with the appropriate license.

The **Core verified** column records the publisher-declared Foundry version visible on the linked official package page when reviewed. It is not the module's own version and is not an independent runtime test. A higher verified build or an open-ended compatibility range does not guarantee support on every v14 build. Open the package page and select a release whose manifest explicitly permits your exact Foundry and game-system versions. Follow the published dependency relationships rather than treating this list as a lockfile. No settings exports are included.

## Start with a small stack

Start with the unmodified game system, then add dependencies and a small set of quality-of-life modules (Ownership Viewer, Cautious Gamemaster's Pack, Safety Tools, and Dice So Nice if desired). Add preparation tools when needed. Add combat, inventory, and audiovisual automation in separate batches, testing as a GM and a player. Avoid installing multiple modules that modify the same hook, roll, vision rule, calendar, tracker or interface.

## Libraries and foundations

| Priority | Module / official package | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- |
| Dependency | [libWrapper](https://foundryvtt.com/packages/lib-wrapper) | 14 | Install when required; shared method-wrapper library. |
| Dependency | [socketlib](https://foundryvtt.com/packages/socketlib) | 14 | Install when required for cross-client execution. |
| Dependency | [Sequencer](https://foundryvtt.com/packages/sequencer) | 14 | Animation and sound sequencing; required by many animation workflows. |
| Dependency | [Tagger](https://foundryvtt.com/packages/tagger) | 14 | Identify scene objects by tags; useful for macros and automation. |
| Conditional | [Advanced Macros](https://foundryvtt.com/packages/advanced-macros) | 14 | Advanced macro execution and arguments. Only run trusted macros; GM execution is privileged. Recent releases require 14.371+. |
| Conditional | [Library: Scene Packer](https://foundryvtt.com/packages/scene-packer) | 14 | Preserve scene and document references in portable content; install for packages that require it. |

## GM and player quality of life

| Priority | Module / official package | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- |
| Recommended | [Cautious Gamemaster's Pack](https://foundryvtt.com/packages/CautiousGamemastersPack) | 14 | Prevent accidental out-of-character or GM speaker mistakes and improve chat handling. |
| Recommended | [Ownership Viewer](https://foundryvtt.com/packages/permission_viewer) | 14 | See who can access documents; formerly Permission Viewer. |
| Recommended | [Safety Tools](https://foundryvtt.com/packages/safety-tools) | 14 | Provide quick access to table safety signals. |
| Recommended | [Dice So Nice!](https://foundryvtt.com/packages/dice-so-nice) | 14.371 | 3D dice; optional cosmetics on low-powered devices. |
| Optional | [Chat Portrait](https://foundryvtt.com/packages/chat-portrait) | 14 | Character portraits and speaker identification in chat. |
| Optional | [Chat Media](https://foundryvtt.com/packages/chat-media) | 14 | Share images and compatible video links in chat. |
| Optional | [Share Media](https://foundryvtt.com/packages/share-media) | 14 | Present handouts and artwork to players. |
| Optional | [Monk's Little Details](https://foundryvtt.com/packages/monks-little-details) | 14 | Interface and token control improvements; check overlap with system features. |
| Optional | [Zoom/Pan Options](https://foundryvtt.com/packages/zoom-pan-options) | 14 | Mouse and touchpad camera improvements. |
| Optional | [Comprehend Languages](https://foundryvtt.com/packages/comprehend-languages) | 14 | Translate document text while preserving supported links and formatting; review provider privacy before sending content. |

## Campaign preparation and content

| Priority | Module / official package | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- |
| Recommended | [Pin Cushion](https://foundryvtt.com/packages/pin-cushion) | 14 | Link map notes to journals and customize pins; requires libWrapper. |
| Recommended | [Monk's Scene Navigation](https://foundryvtt.com/packages/monks-scene-navigation) | 14 | Organize scene navigation and access. |
| Recommended | [Monk's Wall Enhancement](https://foundryvtt.com/packages/monks-wall-enhancement) | 14 | Speed up editing connected walls. |
| Recommended | [Baileywiki Mass Edit](https://foundryvtt.com/packages/multi-token-edit) | 14.367 | Bulk edit placeables and maintain reusable presets. |
| Optional | [Better Rolltables](https://foundryvtt.com/packages/better-rolltables) | 14 | Enhanced tables for random encounters, loot and other generated content; check system-specific loot features. |
| Optional | [Simple Calendar Reborn](https://foundryvtt.com/packages/foundryvtt-simple-calendar-reborn) | 14 | Campaign dates and events; successor to Simple Calendar. Use one authoritative calendar. |
| Optional | [Background Scaler](https://foundryvtt.com/packages/background-scaler) | 14 | Align a map's background with the grid. |
| Conditional | [Monk's Active Tile Triggers](https://foundryvtt.com/packages/monks-active-tiles) | 14 | Scripted interactive tiles and traps; evaluate native Scene Regions first. |

## Exploration and tokens

| Priority | Module / official package | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- |
| Recommended | [Arms Reach](https://foundryvtt.com/packages/arms-reach) | 14 | Limit interaction distance for doors and other scene objects. |
| Optional | [Rideable](https://foundryvtt.com/packages/rideable) | 14 | Mounted characters and moving vehicles. |
| Conditional | [Lock & Key](https://foundryvtt.com/packages/locknkey) | 14 | Keys, locks and door/loot interaction; test inventory integration in your system. |
| Conditional | [Perceptive](https://foundryvtt.com/packages/perceptive) | 14 | Additional vision and door-peeking behavior; check native detection and scene levels. |
| Optional | [Limits](https://foundryvtt.com/packages/limits) | 14 | Region-based limits on senses and sound. |
| Optional | [Token Z](https://foundryvtt.com/packages/token-z) | 14 | Adjust visual stacking of tokens; test across scene levels. |
| Optional | [Token Factions](https://foundryvtt.com/packages/token-factions) | 14 | Color-coded token faction or disposition frames. |

## Combat and targeting

| Priority | Module / official package | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- |
| Recommended | [Monk's Combat Details](https://foundryvtt.com/packages/monks-combat-details) | 14 | Turn cues and combat tracker enhancements; review overlap with the game system. |
| Optional | [Monk's Bloodsplats](https://foundryvtt.com/packages/monks-bloodsplats) | 14 | Visual markings for defeated tokens. |
| Conditional | [Monk's TokenBar](https://foundryvtt.com/packages/monks-tokenbar) | 14 | Party overview and roll requests; confirm the selected system's support. |
| Optional | [Smart Target](https://foundryvtt.com/packages/smarttarget) | 14 | Alternative targeting shortcuts and indicators. |
| Optional | [Manage Player Targets](https://foundryvtt.com/packages/manage-player-targets) | 14 | GM-assisted targeting for players. |
| Optional | [Tactical Grid](https://foundryvtt.com/packages/aedifs-tactical-grid) | 14.363 | Distance and range overlays; check system-native ruler and targeting. |
| Optional | [Carousel Combat Tracker](https://foundryvtt.com/packages/combat-tracker-dock) | 14 | Alternative initiative display; avoid competing tracker interfaces. |
| Optional | [Visual Active Effects](https://foundryvtt.com/packages/visual-active-effects) | 14 | Display and inspect temporary token effects. |
| Conditional | [Damage Log](https://foundryvtt.com/packages/damage-log) | 14 | Track health changes and undo supported changes; test system HP and automation interactions. |

## Inventory and crafting

| Priority | Module / official package | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- |
| Conditional | [Item Piles](https://foundryvtt.com/packages/item-piles) | 14 | Loot containers, merchants and distribution. Confirm the correct system adapter and compatible version before installing. |
| Conditional | [Item Delete Check](https://foundryvtt.com/packages/item-delete-check) | 14 | Warn before inventory deletion; confirm supported document/system behavior. |
| Conditional | [Beaver's Crafting Module](https://foundryvtt.com/packages/beavers-crafting) | 14 | Recipe and downtime automation; use only with the appropriate system integration. |

## Visual effects and audio

| Priority | Module / official package | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- |
| Optional | [Gambit's FXMaster](https://foundryvtt.com/packages/fxmaster) | 14 | Scene weather, particles and filters; V8 supports Scene Levels. |
| Optional | [JB2A - Animated Assets (Free Content)](https://foundryvtt.com/packages/JB2A_DnD5e) | 14 | Reusable animation library for multiple systems; premium content is separate. |
| Conditional | [Automated Animations](https://foundryvtt.com/packages/autoanimations) | 14 | Assign animations to actions using Sequencer and assets. Confirm the system integration and choose one animation owner. |
| Optional | [Token Magic FX](https://foundryvtt.com/packages/tokenmagic) | 14.363 | Visual filters and effects for tokens, tiles and templates. |
| Optional | [Tile Scroll](https://foundryvtt.com/packages/tile-scroll) | 14 | Animate scrolling or rotating tile textures. |
| Optional | [Monk's Sound Enhancements](https://foundryvtt.com/packages/monks-sound-enhancements) | 14 | Playlist and sound workflow improvements. |
| Optional | [Media Optimizer](https://foundryvtt.com/packages/media-optimizer) | 14 | Optional paid conversion tool for uploaded media; retain originals before processing. |

## Migration notes - not part of the recommended v14 stack

The following packages from the historical list have older verification declarations or explicit retirement notices. They are not counted above. Do not copy their previous settings or force-enable them. Absence of a v14 declaration is not by itself proof that a package cannot work.

| Historical package | Evidence / last verified | v14 action |
| --- | --- | --- |
| [Simple Calendar](https://foundryvtt.com/packages/foundryvtt-simple-calendar) | 12 | Prefer [Simple Calendar Reborn](https://foundryvtt.com/packages/foundryvtt-simple-calendar-reborn); back up old calendar data and test migration. |
| [Wall Height](https://foundryvtt.com/packages/wall-height) | 13; explicitly discontinued | Use [native Scene Levels](https://foundryvtt.com/releases/14.359); validate imported walls and elevations. |
| [Quick Grid Align](https://foundryvtt.com/packages/quick-grid-align) | 11; discontinued | Use [Background Scaler](https://foundryvtt.com/packages/background-scaler) or the native scene grid tools. |
| [Universal Animations](https://foundryvtt.com/packages/universal-animations) | 13.348 | Prefer verified animation tools and system-specific presets. |
| [Token Variant Art](https://foundryvtt.com/packages/token-variants) | 13 | Hold until a suitable v14 release is confirmed; use native token image selection meanwhile. |
| [Token Attacher](https://foundryvtt.com/packages/token-attacher) | 13 | Hold; evaluate core and Mass Edit attachment workflows on copies of scenes. |
| [Item Macro](https://foundryvtt.com/packages/itemacro) | 13.344 | Hold; evaluate native activities or maintained macro tooling. |
| [Active Token Effects](https://foundryvtt.com/packages/ATL) | 13 | Hold; check native system effect handling. |
| [Monk's Combat Marker](https://foundryvtt.com/packages/monks-combat-marker) | 12 | Hold; evaluate native turn markers and combat details. |
| [Combat Tracker Extensions](https://foundryvtt.com/packages/combat-tracker-extensions) | 11 | Hold; prefer a verified tracker or the native one. |
| [Token Aura Ring](https://foundryvtt.com/packages/token-aura-ring) | 13 | Hold; evaluate native auras and templates. |
| [Let Me Roll That For You](https://foundryvtt.com/packages/lmrtfy) | 10 | Use native roll requests where supported, or evaluate Monk's TokenBar. |
| [Forien's Copy Environment](https://foundryvtt.com/packages/forien-copy-environment) | 13 | Hold; use the built-in backup and package/version inventory workflow. |
| [Module Management+](https://foundryvtt.com/packages/module-credits) | 11 | Hold; use native package management. |
| [Tile Sort](https://foundryvtt.com/packages/tile-sort) | 13 | Hold; review native canvas controls and Mass Edit. |
| [Anonymous](https://foundryvtt.com/packages/anonymous) | 12.331 | Hold; review core permissions and name visibility. |
| [Condition Lab & Triggler](https://foundryvtt.com/packages/condition-lab-triggler) | 13; end-of-life notice | Use core/system-specific conditions and maintained automation. |
| [Sidebar Macros](https://foundryvtt.com/packages/sidebar-macros) | 12.327 | Hold; use the native macro directory and hotbar. |
| [Walled Templates](https://foundryvtt.com/packages/walledtemplates) | 13.351 | Hold; evaluate v14 region-powered templates and system support. |
| [TouchVTT](https://foundryvtt.com/packages/touch-vtt) | 13.351 | Hold; test the native interface on the actual device. |
| [PopOut!](https://foundryvtt.com/packages/popout) | 13.350; range extends to 14 | Candidate only; not verified v14. Test with browser and the specific applications. |
| [Oronder](https://foundryvtt.com/packages/oronder) | 13; range extends to 14 | Candidate only; external integration not validated. |

The historical list also contained smaller utilities, translations, older map packs, premium collections and unregistered projects. They are not automatically carried into the active list: review each package's current release or its successor before adding it. In particular, do not install an upstream module and a fork with the same package ID together. The [repository catalog](../README.md) lists additional maintained source projects separately from this release-oriented shortlist.

## Smoke-test checklist

- Back up Foundry user data and clone the world before migration.
- Record the exact core, game system and module versions.
- Start the world with modules disabled; confirm that sheets, initiative, rolls, damage, journals and compendiums work.
- Add module groups one at a time; resolve all dependency warnings.
- Test player permissions, private/public chat, movement, doors, targeting, scene levels, audio and effects from a non-GM browser.
- Test inventory transfers and item/effect workflows with the chosen system before enabling automation.
- Recheck after each core or system update; keep the last known working backup.
