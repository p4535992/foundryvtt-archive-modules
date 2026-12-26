# Foundry VTT Modules and Templates

A catalog of [p4535992](https://github.com/p4535992)’s public projects for Foundry Virtual Tabletop. Last updated December 25, 2026.

## Campaign module catalogs and asset guidelines (v14)

These practical, release-oriented guides complement the source-project archive below. Package compatibility is based on publisher declarations, not a runtime certification. The operational selection favors useful, complementary tools; premium content is listed separately for each system. D&D5e uses a Midi-QOL-first automation profile.

- [Shared v14 modules](docs/FVTT-V14-MODULES-SHARED.md) - libraries, general utilities, combat, scenes, media and migration notes.
- [D&D 5e v14 modules](docs/FVTT-V14-MODULES-DND5E.md) - system-specific quality of life, automation and content.
- [Pathfinder 2e v14 modules](docs/FVTT-V14-MODULES-PF2E.md) - system-specific utilities, automation and adventure content.
- [Warhammer Fantasy Roleplay 4e v14 modules](docs/FVTT-V14-MODULES-WFRP4E.md) - licensed 4e content, campaign volumes, system utilities and migration notes.
- [Black Flag / Tales of the Valiant v14 modules](docs/FVTT-V14-MODULES-BLACK-FLAG.md) - system-specific combat, party management, loot and licensed content.
- [Asset management guidelines](docs/FVTT-ASSET-GUIDELINES.md) - English, text-only media organization, optimization, tools and Git workflow.

## Minimal operational profiles (v14)

These single-table shortlists prioritize combat automation and practical campaign tools without purely animated or cosmetic add-ons. Free and paid options appear together, with priorities and dependencies distinguished. Counts include conditional, preparation and premium entries, not additional transitive dependencies.

| System | Minimal profile | Shortlist entries | Paid options |
| --- | --- | ---: | ---: |
| D&D 5e | [Minimal module profile](docs/FVTT-V14-MINIMAL-DND5E.md) | 20 | 5 |
| Pathfinder 2e | [Minimal module profile](docs/FVTT-V14-MINIMAL-PF2E.md) | 16 | 2 |
| Warhammer Fantasy Roleplay 4e | [Minimal module profile](docs/FVTT-V14-MINIMAL-WFRP4E.md) | 14 | 3 |
| Black Flag / Tales of the Valiant | [Minimal module profile](docs/FVTT-V14-MINIMAL-BLACK-FLAG.md) | 13 | 3 |

## Reference templates

| Template | Use case | Verified Foundry version |
| --- | --- | --- |
| [JavaScript](https://github.com/p4535992/foundryvtt-module-template) | Build JavaScript modules with Vite. | [v14](https://github.com/p4535992/foundryvtt-module-template/blob/main/src/module.json) |
| [TypeScript](https://github.com/p4535992/foundryvtt-module-template-ts) | Build TypeScript modules with Vite. | [v14](https://github.com/p4535992/foundryvtt-module-template-ts/blob/main/src/module.json) |
| [Svelte](https://github.com/p4535992/foundryvtt-module-template-svelte) | Build modules with Svelte 5, TypeScript, and Vite. | [v14](https://github.com/p4535992/foundryvtt-module-template-svelte/blob/main/src/module.json) |
| [Compendium and Adventure](https://github.com/p4535992/foundryvtt-module-compendium-template) | Create content modules with compendiums, journals, and scenes. Includes Compendium and Adventure profiles. | [v14](https://github.com/p4535992/foundryvtt-module-compendium-template/blob/main/src/module.json) |

## Modules for Foundry VTT v14

Modules marked **TODO** still need a v14 update. Each manifest link shows the last verified Foundry version.

| Module | What it does | Default branch manifest |
| --- | --- | --- |
| [Arms Reach](https://github.com/p4535992/foundryvtt-arms-reach) | Limits how far players can reach to interact with doors, tokens, and other objects in a scene. | [v14](https://github.com/p4535992/foundryvtt-arms-reach/blob/main/src/module.json) |
| [Better Roll Tables](https://github.com/p4535992/foundryvtt-better-rolltables) | Extends roll tables with options for generating treasure and magic items. | [v14](https://github.com/p4535992/foundryvtt-better-rolltables/blob/master/src/module.json) |
| [Border Control](https://github.com/p4535992/foundryvtt-border-control) | Lets you customize token borders and toggle them from the token HUD. | [v14](https://github.com/p4535992/foundryvtt-border-control/blob/main/src/module.json) |
| [Chat Media](https://github.com/p4535992/foundryvtt-chat-media) | Adds image and video support to chat messages. | [v14](https://github.com/p4535992/foundryvtt-chat-media/blob/main/src/module.json) |
| [Chat Portrait](https://github.com/p4535992/foundryvtt-chat-portrait) | Displays the actor’s portrait and colors in chat messages. | [v14](https://github.com/p4535992/foundryvtt-chat-portrait/blob/main/src/module.json) |
| [Choices Plus](https://github.com/p4535992/foundryvtt-choices-plus) **TODO** | Presents players with choices in a visual novel style. | [v11](https://github.com/p4535992/foundryvtt-choices-plus/blob/master/src/module.json) |
| [Compendium Themer](https://github.com/p4535992/foundryvtt-compendium-themer) | Customizes banners, colors, and styles in the compendium directory. | [v14](https://github.com/p4535992/foundryvtt-compendium-themer/blob/main/src/module.json) |
| [Comprehend Languages](https://github.com/p4535992/foundryvtt-comprehend-languages) | Translates journal entries, item descriptions, and actor biographies while preserving HTML formatting, document links, and inline rolls. | [v14](https://github.com/p4535992/foundryvtt-comprehend-languages/blob/master/src/module.json) |
| [External Actor Viewer](https://github.com/p4535992/foundryvtt-external-actor-viewer) **TODO** | Lets you view characters from worlds that aren’t currently loaded. | [v12](https://github.com/p4535992/foundryvtt-external-actor-viewer/blob/main/foundryvtt-module/src/module.json) |
| [Hidden Entity Links](https://github.com/p4535992/foundryvtt-hidden-entity-links) **TODO** | Hides entries from players with limited permissions. Direct links still respect ownership settings. | [v12](https://github.com/p4535992/foundryvtt-hidden-entity-links/blob/master/src/module.json) |
| [Introduce Me](https://github.com/p4535992/foundryvtt-introduce-me) **TODO** | Adds dramatic introductions for player characters, NPCs, and monsters. | [v11](https://github.com/p4535992/foundryvtt-introduce-me/blob/main/src/module.json) |
| [Item Piles QoL](https://github.com/p4535992/foundryvtt-item-piles-qol) | Adds tools for transferring inventory, distributing loot, and managing banks and auctions in Item Piles. | [v14](https://github.com/p4535992/foundryvtt-item-piles-qol/blob/main/src/module.json) |
| [Magic Items](https://github.com/p4535992/foundryvtt-magic-items) | Lets characters use spells and feats granted by magic items such as staves and wands. | [v14](https://github.com/p4535992/foundryvtt-magic-items/blob/main/src/module.json) |
| [Pin Cushion](https://github.com/p4535992/foundryvtt-pin-cushion) | Links map pins to journal entries and lets you customize pin icons and labels. | [v14](https://github.com/p4535992/foundryvtt-pin-cushion/blob/main/src/module.json) |
| [Playlist Importer](https://github.com/p4535992/foundryvtt-playlist-import) | Imports audio files into Foundry playlists. | [v14](https://github.com/p4535992/foundryvtt-playlist-import/blob/main/src/module.json) |
| [PnP - Pointer and Pings!](https://github.com/p4535992/foundryvtt-pointer) | Adds customizable pointers and pings to scenes. | [v14](https://github.com/p4535992/foundryvtt-pointer/blob/main/src/module.json) |
| [Sadness Chan](https://github.com/p4535992/foundryvtt-sadness-chan) **TODO** | Posts tongue-in-cheek messages in chat after unlucky rolls. | [v11](https://github.com/p4535992/foundryvtt-sadness-chan/blob/master/src/module.json) |
| [Scene Transitions](https://github.com/p4535992/foundryvtt-scene-transitions) **TODO** | Adds scene transitions and displays narration slides from journals or macros. | [v13](https://github.com/p4535992/foundryvtt-scene-transitions/blob/master/src/module.json) |
| [Soft Delete](https://github.com/p4535992/foundryvtt-soft-delete) | Lets GMs review, move, or soft-delete multiple files in the File Picker. | [v14](https://github.com/p4535992/foundryvtt-soft-delete/blob/main/src/module.json) |
| [Theatre Inserts](https://github.com/p4535992/foundryvtt-module-theatre-variant) | Displays portraits and dialogue in a visual novel style. | [v14](https://github.com/p4535992/foundryvtt-module-theatre-variant/blob/master/src/module.json) |
| [Token Factions](https://github.com/p4535992/foundryvtt-token-factions) | Sets each token’s base color from its disposition or its actor’s folder color. | [v14](https://github.com/p4535992/foundryvtt-token-factions/blob/main/src/module.json) |
| [Variant Encumbrance Dnd5e](https://github.com/p4535992/foundryvtt-variant-encumbrance-dnd5e) | Applies the D&D 5e variant encumbrance rules and adds a Bulk inventory system. | [v14](https://github.com/p4535992/foundryvtt-variant-encumbrance-dnd5e/blob/main/src/module.json) |
| [Vision Toolkit](https://github.com/p4535992/foundryvtt-vision-toolkit) **TODO** | Controls how token vision works as you drag tokens across the canvas. | [v12](https://github.com/p4535992/foundryvtt-vision-toolkit/blob/master/src/module.json) |

## Very Interesting Foundry VTT Modules

This section lists interesting public Foundry VTT projects, including maintained `-variant` repositories and selected external projects. Each Foundry version links to the module manifest on the default branch. Standalone tools are listed without a Foundry version.

| Project | What it does | Verified Foundry version |
| --- | --- | --- |
| [Advanced Macros](https://github.com/p4535992/foundryvtt-advanced-macros-variant) | Runs macros from chat with arguments or for specific users. | [v14](https://github.com/p4535992/foundryvtt-advanced-macros-variant/blob/main/src/module.json) |
| [Automated Evocations Variant – Companion Manager](https://github.com/p4535992/foundryvtt-automated-evocations-variant) | Manages companions and automates spell summons with animations. | [v11](https://github.com/p4535992/foundryvtt-automated-evocations-variant/blob/master/src/module.json) |
| [Automatic Journal Icon Numbers](https://github.com/p4535992/foundryvtt-journal_icon_numbers-variant) | Assigns numbered icons to map notes, with optional letter prefixes or suffixes. | [v14.359](https://github.com/p4535992/foundryvtt-journal_icon_numbers-variant/blob/master/module.json) |
| [Batch Media Optimizer](https://github.com/p4535992/foundryvtt-batch-media-optimizer-variant) | Converts images, video, and audio in bulk and updates references in world documents. | [v14.364](https://github.com/p4535992/foundryvtt-batch-media-optimizer-variant/blob/main/module.json) |
| [Big Bad Module Manager](https://github.com/p4535992/foundryvtt-bbmm-variant) | Saves presets for modules and settings, syncs user preferences, and reports changes. | [v14](https://github.com/p4535992/foundryvtt-bbmm-variant/blob/main/module.json) |
| [Calendaria](https://github.com/p4535992/foundryvtt-calendaria-variant) | Tracks daylight and moon phases on a campaign calendar with reminders for in-game events. | [v14](https://github.com/p4535992/foundryvtt-calendaria-variant/blob/main/module.json) |
| [Character Chat Selector](https://github.com/rlavkvmflzk/character-chat-selector) | Switch between owned actors in chat without scene tokens, including quick commands, hotkeys and portrait customization. System-agnostic; the 4.1.0 manifest declares v14 while the README still mentions v13. Review unpinned external CDN scripts before use. | [v14](https://github.com/rlavkvmflzk/character-chat-selector/blob/main/module.json) |
| [D&D 5e Item Generator](https://github.com/p4535992/foundryvtt-item-generator-dnd5e-variant) | Creates magic items in the current world from short descriptions. | [v14](https://github.com/p4535992/foundryvtt-item-generator-dnd5e-variant/blob/main/module.json) |
| [Don't Forget!](https://github.com/p4535992/foundryvtt-dont-forget-variant) | Gives each player a private task list for quests, character goals, and reminders. | [v14](https://github.com/p4535992/foundryvtt-dont-forget-variant/blob/main/module.json) |
| [Downtime (D&D 5e)](https://github.com/p4535992/foundryvtt-downtime-dnd5e-variant) | Adds a character sheet tab for tracking training, spell scribing, faction reputation, and other downtime activities. | [v14](https://github.com/p4535992/foundryvtt-downtime-dnd5e-variant/blob/main/src/module.json) |
| [Encounter Builder (2024 Rules)](https://github.com/p4535992/foundryvtt-encounter-builder-2024-variant) | Builds encounters from compendium monsters and calculates XP budgets using the 2024 D&D rules. | [v14](https://github.com/p4535992/foundryvtt-encounter-builder-2024-variant/blob/master/module.json) |
| [Foundry Community Macros Collection Variant](https://github.com/p4535992/foundryvtt-community-macros-variant) | Collects community macros for items, character features, and spells. | [v10](https://github.com/p4535992/foundryvtt-community-macros-variant/blob/main/src/module.json) |
| [FoundryVTT MCP Server](https://github.com/p4535992/foundryvtt-mcp-variant) | Lets AI assistants query world data and roll dice through the Model Context Protocol. | [Standalone server](https://github.com/p4535992/foundryvtt-mcp-variant#readme) |
| [FoundryVTT Signpost](https://github.com/p4535992/foundryvtt-signpost-variant) | Shows the active world and game system for each Foundry server on a self-hosted status page. | [Standalone service](https://github.com/p4535992/foundryvtt-signpost-variant/blob/main/package.json) |
| [Gambit's Premades](https://github.com/p4535992/foundryvtt-gambits-premades-variant) | Provides a collection of ready-to-use spells, items, and feats. | [v14](https://github.com/p4535992/foundryvtt-gambits-premades-variant/blob/main/module.json) |
| [Glyph – Active Region Triggers](https://github.com/p4535992/foundryvtt-glyph-variant) | Triggers actions when tokens enter, leave, or move through a region. | [v14](https://github.com/p4535992/foundryvtt-glyph-variant/blob/main/module.json) |
| [GM Tools – Encounter Forge](https://github.com/p4535992/foundryvtt-encounter-forge-variant) | Creates D&D 5e encounters by combining creature archetypes, traits, and actions at a chosen challenge rating. | [v14](https://github.com/p4535992/foundryvtt-encounter-forge-variant/blob/master/module.json) |
| [GM Tools – Lore Reference Board](https://github.com/p4535992/foundryvtt-lore-reference-board-variant) | Organizes maps, portraits, faction relationships, and campaign notes for the GM. | [v14](https://github.com/p4535992/foundryvtt-lore-reference-board-variant/blob/master/module.json) |
| [GM Tools – Perceived Reality](https://github.com/p4535992/foundryvtt-perceived-reality-variant) | Uses perception groups to control which tokens, tiles, doors, and lights each player sees. | [v14](https://github.com/p4535992/foundryvtt-perceived-reality-variant/blob/master/module.json) |
| [GM Tools – Upgradable Runic Items](https://github.com/p4535992/foundryvtt-gm-runic-items-variant) | Adds runes to weapons and armor to grant spells, feats, and combat bonuses. | [v14](https://github.com/p4535992/foundryvtt-gm-runic-items-variant/blob/master/module.json) |
| [Health Estimate](https://github.com/p4535992/foundryvtt-health-estimate-variant) | Shows players an estimate of a token’s remaining health. | [v14](https://github.com/p4535992/foundryvtt-health-estimate-variant/blob/master/src/module.json) |
| [Item Piles](https://github.com/p4535992/foundryvtt-item-piles-variant) | Lets players drop items on the map and pick them up. | [v14](https://github.com/p4535992/foundryvtt-item-piles-variant/blob/master/module.json) |
| [Item Piles – Auctioneer](https://github.com/p4535992/foundryvtt-item-piles-auctioneer-variant) | Adds an auctioneer NPC so players can buy and sell items to one another. | [v14](https://github.com/p4535992/foundryvtt-item-piles-auctioneer-variant/blob/master/module.json) |
| [Item Piles – Bankers](https://github.com/p4535992/foundryvtt-item-piles-bankers-variant) | Adds banker NPCs who can create and open multiple vaults. | [v11](https://github.com/p4535992/foundryvtt-item-piles-bankers-variant/blob/master/module.json) |
| [Item Piles – D&D 5e](https://github.com/p4535992/foundryvtt-item-piles-dnd5e-variant) | Connects Item Piles to the D&D 5e game system. | [v14](https://github.com/p4535992/foundryvtt-item-piles-dnd5e-variant/blob/master/module.json) |
| [Jack Kerouac’s Animated Spell Effects](https://github.com/p4535992/foundryvtt-jackkerouac-animated-spell-effects-variant) | Provides transparent, top-down spell animations for use on battle maps. | [v0.7.9](https://github.com/p4535992/foundryvtt-jackkerouac-animated-spell-effects-variant/blob/master/module.json) |
| [Jack Kerouac’s Animated Spell Effects – Cartoon](https://github.com/p4535992/foundryvtt-jackkerouac-animated-spell-effects-cartoon-variant) | Provides cartoon-style spell animations with transparent backgrounds. | [v10.230](https://github.com/p4535992/foundryvtt-jackkerouac-animated-spell-effects-cartoon-variant/blob/main/module.json) |
| [Jack Kerouac’s Spell Effects Sequencer Plugin](https://github.com/p4535992/foundryvtt-jackkerouac-sequencer-database-variant) 📦 **Archived** | Makes Jack Kerouac’s spell animations available in Sequencer. | [v10](https://github.com/p4535992/foundryvtt-jackkerouac-sequencer-database-variant/blob/master/module.json) |
| [Note Licker](https://github.com/p4535992/foundryvtt-note-licker-variant) | Generates numbered map pins from journal titles and links notes to journal headings. | [v14](https://github.com/p4535992/foundryvtt-note-licker-variant/blob/main/module-template.json) |
| [Phantom Tokens](https://github.com/p4535992/foundryvtt-phantomtokens-variant) | Lets you disable specific functions for individual tokens. | [v14](https://github.com/p4535992/foundryvtt-phantomtokens-variant/blob/main/module.json) |
| [Polyglot](https://github.com/p4535992/foundryvtt-polyglot-variant) | Displays chat in fantasy scripts when a character does not understand the language. | [v14](https://github.com/p4535992/foundryvtt-polyglot-variant/blob/master/src/module.json) |
| [Rest Recovery for 5e](https://github.com/p4535992/foundryvtt-rest-recovery-variant) | Automates short and long rests, including Hit Dice healing and optional D&D 5e rules. | [v14.370](https://github.com/p4535992/foundryvtt-rest-recovery-variant/blob/main/module.json) |
| [Roll Call](https://github.com/p4535992/foundryvtt-roll-call-variant) | Puts the combat tracker on the canvas with health estimates, turn reminders, and a timer. | [v14](https://github.com/p4535992/foundryvtt-roll-call-variant/blob/main/module.json) |
| [Scenery – Background Image Variation Manager](https://github.com/p4535992/foundryvtt-scenery-variant) | Switches between scene backgrounds and lets the GM and players see different versions. | [v14.360](https://github.com/p4535992/foundryvtt-scenery-variant/blob/master/module.json) |
| [SC – Item Rarity Colors](https://github.com/p4535992/foundryvtt-sc-item-rarity-colors-variant) | Colors item sheets by rarity, with optional gradients and glowing outlines for legendary items and artifacts. | [v14](https://github.com/p4535992/foundryvtt-sc-item-rarity-colors-variant/blob/main/module.json) |
| [SC – Simple Sockets](https://github.com/p4535992/foundryvtt-sc-simple-sockets-variant) | Adds gem sockets to D&D 5e items and includes compendiums of gems and macros. | [v14](https://github.com/p4535992/foundryvtt-sc-simple-sockets-variant/blob/main/module.json) |
| [Simple Calendar Reborn](https://github.com/p4535992/foundryvtt-simple-calendar-variant) | Tracks in-game dates and events on a campaign calendar. | [v14](https://github.com/p4535992/foundryvtt-simple-calendar-variant/blob/main/src/module.json) |
| [Smart Target](https://github.com/p4535992/foundryvtt-smart-target-variant) | Adds shortcuts for targeting individual tokens or all tokens inside a template. | [v14](https://github.com/p4535992/foundryvtt-smart-target-variant/blob/main/module.json) |
| [Spell Book](https://github.com/p4535992/foundryvtt-spell-book-variant) | Lets players filter spells by class, mark favorites, and save sets of prepared D&D 5e spells. | [v14](https://github.com/p4535992/foundryvtt-spell-book-variant/blob/main/module.json) |
| [Tagger](https://github.com/p4535992/foundryvtt-tagger-variant) | Lets you tag scene objects and find or edit them as a group. | [v14](https://github.com/p4535992/foundryvtt-tagger-variant/blob/master/module.json) |
| [Theatre Inserts](https://github.com/p4535992/foundryvtt-module-theatre-variant) | Displays portraits and dialogue in a visual novel style. | [v14](https://github.com/p4535992/foundryvtt-module-theatre-variant/blob/master/src/module.json) |
| [Token Attacher](https://github.com/p4535992/foundryvtt-token-attacher-variant) | Attaches scene objects to a token so they move and rotate with it. | [v13](https://github.com/p4535992/foundryvtt-token-attacher-variant/blob/master/module.json) |
| [Too Many Tokens – D&D](https://github.com/p4535992/foundryvtt-too-many-tokens-dnd-variant) 📦 **Archived** | Provides token art for D&D monsters with a challenge rating of 10 or lower. | [v11](https://github.com/p4535992/foundryvtt-too-many-tokens-dnd-variant/blob/main/module.json) |
| [Too Many Tokens – Pathfinder 2e](https://github.com/p4535992/foundryvtt-too-many-tokens-pf-variant) | Provides token art for Pathfinder 2e monsters of level 5 or lower. | [v12](https://github.com/p4535992/foundryvtt-too-many-tokens-pf-variant/blob/main/module.json) |
| [Tyler's Premade Kit](https://github.com/p4535992/foundryvtt-tylers-premade-kit-variant) | Adds D&D 5e spells, items, features, and stat blocks with automated rolls, conditions, and animations. | [v14.367](https://github.com/p4535992/foundryvtt-tylers-premade-kit-variant/blob/main/module.json) |
| [Upgradable Item Slots](https://github.com/p4535992/foundryvtt-upgradable-items-variant) | Adds slots for upgrades that grant items new features and bonuses. | [v12](https://github.com/p4535992/foundryvtt-upgradable-items-variant/blob/main/module.json) |
| [Wild Magic Surge 5e](https://github.com/p4535992/foundryvtt-wild-magic-surge-5e-variant) | Reminds you to roll a d20 when a character with Wild Magic Surge casts a spell. | [v14.367](https://github.com/p4535992/foundryvtt-wild-magic-surge-5e-variant/blob/main/module.json) |

## Pre-v14

| Module (TODO) | Last verified Foundry version |
| --- | --- |
| [Battle Transitions](https://github.com/p4535992/foundryvtt-battle-transitions) | [v13](https://github.com/p4535992/foundryvtt-battle-transitions/blob/main/module.json) |
| [NOVA Multi-AI (Chat + TTS)](https://github.com/p4535992/foundryvtt-nova-multiai) | [v13](https://github.com/p4535992/foundryvtt-nova-multiai/blob/main/module.json) |
| [Additional FoundryVTT Cards](https://github.com/p4535992/foundryvtt-additional-cards) 📦 **Archived** | [v12](https://github.com/p4535992/foundryvtt-additional-cards/blob/master/src/module.json) |
| [Additional Icons](https://github.com/p4535992/foundryvtt-additional-icons) 📦 **Archived** | [v12](https://github.com/p4535992/foundryvtt-additional-icons/blob/main/src/module.json) |
| [Additional Token Frames](https://github.com/p4535992/foundryvtt-additional-token-frames) 📦 **Archived** | [v12](https://github.com/p4535992/foundryvtt-additional-token-frames/blob/master/src/module.json) |
| [Broderick's Compendium: Plants and Fungi Across the Realm](https://github.com/p4535992/foundryvtt-brodericks-compendium) | [v12](https://github.com/p4535992/foundryvtt-brodericks-compendium/blob/master/src/module.json) |
| [Compendiums Mix for DnD5e Public](https://github.com/p4535992/foundryvtt-compendiums-mix-dnd5e) | [v12](https://github.com/p4535992/foundryvtt-compendiums-mix-dnd5e/blob/master/src/module.json) |
| [Echoes of Ethos](https://github.com/p4535992/foundryvtt-echoes-of-ethos) | [v12](https://github.com/p4535992/foundryvtt-echoes-of-ethos/blob/main/module.json) |
| [Foundry REST API](https://github.com/p4535992/foundryvtt-rest-api) | [v12](https://github.com/p4535992/foundryvtt-rest-api/blob/main/src/module.json) |
| [Héros et Dragons SRD](https://github.com/p4535992/foundryvtt-compendiums-SRD-Heros-et-Dragons) | [v12](https://github.com/p4535992/foundryvtt-compendiums-SRD-Heros-et-Dragons/blob/main/module.json) |
| [Potion Crafting & Gathering](https://github.com/p4535992/foundryvtt-potion-crafting-and-gathering) | [v12](https://github.com/p4535992/foundryvtt-potion-crafting-and-gathering/blob/master/src/module.json) |
| [ViNo - Visual Interactive Novel Overlay](https://github.com/p4535992/foundryvtt-vino) | [v12](https://github.com/p4535992/foundryvtt-vino/blob/master/src/module.json) |
| [Better Harvesting & Looting (previous repository)](https://github.com/p4535992/foundryvtt-harvester-old) | [v11.315](https://github.com/p4535992/foundryvtt-harvester-old/blob/master/src/module.json) |
| [Group Roll Checks and Saves](https://github.com/p4535992/foundryvtt-grouproll) | [v11.315](https://github.com/p4535992/foundryvtt-grouproll/blob/master/module.json) |
| [Item Linking](https://github.com/p4535992/foundryvtt-item-linking) | [v11.315](https://github.com/p4535992/foundryvtt-item-linking/blob/main/module.json) |
| [Magic Items](https://github.com/p4535992/magic-items-2) 📦 **Archived** | [v11.315](https://github.com/p4535992/magic-items-2/blob/master/src/module.json) |
| [Fabricate](https://github.com/p4535992/foundryvtt-fabricate) | [v11.308.0](https://github.com/p4535992/foundryvtt-fabricate/blob/master/src/public/module.json) |
| [Automated Polymorpher Manager](https://github.com/p4535992/foundryvtt-automated-polymorpher) | [v11](https://github.com/p4535992/foundryvtt-automated-polymorpher/blob/main/src/module.json) |
| [Boss Splash Screen](https://github.com/p4535992/foundryvtt-boss-splash) | [v11](https://github.com/p4535992/foundryvtt-boss-splash/blob/main/module.json) |
| [Combat HP Display](https://github.com/p4535992/foundryvtt-combat-hp-display) | [v11](https://github.com/p4535992/foundryvtt-combat-hp-display/blob/main/src/module.json) |
| [Creature Loot Crafting & Gathering](https://github.com/p4535992/foundryvtt-creature-loot-crafting-and-gathering) 📦 **Archived** | [v11](https://github.com/p4535992/foundryvtt-creature-loot-crafting-and-gathering/blob/master/src/module.json) |
| [Drakkenheim Landing Page](https://github.com/p4535992/foundryvtt-drakkenheim-landing-page) | [v11](https://github.com/p4535992/foundryvtt-drakkenheim-landing-page/blob/main/module.json) |
| [Equipment Paper Doll](https://github.com/p4535992/foundryvtt-equipement-paper-doll) | [v11](https://github.com/p4535992/foundryvtt-equipement-paper-doll/blob/master/src/module.json) |
| [Foundry Monster Importer](https://github.com/p4535992/foundryvtt-markdown-importer) | [v11](https://github.com/p4535992/foundryvtt-markdown-importer/blob/master/module.json) |
| [FoundryVTT Compendiums Mix Dnd5e Map](https://github.com/p4535992/foundryvtt-compendiums-mix-dnd5e-map) | [v11](https://github.com/p4535992/foundryvtt-compendiums-mix-dnd5e-map/blob/main/src/module.json) |
| [Go to or pull player](https://github.com/p4535992/foundryvtt-go-to-or-pull-player) 📦 **Archived** | [v11](https://github.com/p4535992/foundryvtt-go-to-or-pull-player/blob/master/src/module.json) |
| [Item automatic bonus dnd5e](https://github.com/p4535992/foundryvtt-item-automatic-bonus-dnd5e) 📦 **Archived** | [v11](https://github.com/p4535992/foundryvtt-item-automatic-bonus-dnd5e/blob/main/src/module.json) |
| [Item Piles: Workbench](https://github.com/p4535992/foundryvtt-itempiles-workbench) | [v11](https://github.com/p4535992/foundryvtt-itempiles-workbench/blob/main/src/module.json) |
| [Items Link Tree](https://github.com/p4535992/foundryvtt-item-link-tree) | [v11](https://github.com/p4535992/foundryvtt-item-link-tree/blob/main/src/module.json) |
| [Journal Font Scaler](https://github.com/p4535992/foundryvtt-journal-font-scaler) | [v11](https://github.com/p4535992/foundryvtt-journal-font-scaler/blob/master/module.json) |
| [Lazy Money](https://github.com/p4535992/foundryvtt-lazymoney-dnd5e) | [v11](https://github.com/p4535992/foundryvtt-lazymoney-dnd5e/blob/master/src/module.json) |
| [Library: Fuzzy Foundry Lib](https://github.com/p4535992/foundryvtt-fuzzy-foundry-lib) | [v11](https://github.com/p4535992/foundryvtt-fuzzy-foundry-lib/blob/master/src/module.json) |
| [Luck Points (Dnd5e)](https://github.com/p4535992/foundryvtt-luckpoints-dnd5e) | [v11](https://github.com/p4535992/foundryvtt-luckpoints-dnd5e/blob/master/src/module.json) |
| [Lyynix – More Journal Enrichers](https://github.com/p4535992/foundryvtt-more-journal-enrichers) | [v11](https://github.com/p4535992/foundryvtt-more-journal-enrichers/blob/main/module.json) |
| [Sweet Nothings](https://github.com/p4535992/foundryvtt-sweetnothings) | [v11](https://github.com/p4535992/foundryvtt-sweetnothings/blob/main/module.json) |
| [Terre Selvagge (Dnd5e)](https://github.com/p4535992/foundryvtt-terre-selvagge-dnd5e) 📦 **Archived** | [v11](https://github.com/p4535992/foundryvtt-terre-selvagge-dnd5e/blob/main/src/module.json) |
| [Tidy doll-inventory](https://github.com/p4535992/foundryvtt-tidy-doll-inventory) | [v11](https://github.com/p4535992/foundryvtt-tidy-doll-inventory/blob/master/src/module.json) |
| [Token Hotbar](https://github.com/p4535992/foundryvtt-token-hotbar) | [v11](https://github.com/p4535992/foundryvtt-token-hotbar/blob/master/src/module.json) |
| [Token Says](https://github.com/p4535992/foundryvtt-token-says) | [v11](https://github.com/p4535992/foundryvtt-token-says/blob/main/module.json) |
| [EarthQuake](https://github.com/p4535992/foundryvtt-earthquake) | [v10.291](https://github.com/p4535992/foundryvtt-earthquake/blob/main/earthquake/module.json) |
| [Token Color Marker](https://github.com/p4535992/foundryvtt-token-color-marker) | [v10.285](https://github.com/p4535992/foundryvtt-token-color-marker/blob/main/module.json) |
| [Ip Dip](https://github.com/p4535992/foundryvtt-ipdip) | [v10.283](https://github.com/p4535992/foundryvtt-ipdip/blob/master/module.json) |
| [Additional Animated Effects](https://github.com/p4535992/foundryvtt-additional-animated-effects) 📦 **Archived** | [v10](https://github.com/p4535992/foundryvtt-additional-animated-effects/blob/main/src/module.json) |
| [Character Actions List dnd5e (Variant)](https://github.com/p4535992/foundryvtt-character-actions-dnd5e) | [v10](https://github.com/p4535992/foundryvtt-character-actions-dnd5e/blob/main/src/module.json) |
| [Classic Fantasy Compendium](https://github.com/p4535992/foundryvtt-classicfantasycompendium) | [v10](https://github.com/p4535992/foundryvtt-classicfantasycompendium/blob/main/module.json) |
| [Conditional Visibility (2023)](https://github.com/p4535992/foundryvtt-conditional-visibility) | Unconfirmed · [the README mentions v10](https://github.com/p4535992/foundryvtt-conditional-visibility#readme) |
| [Environment Interaction Multisystem](https://github.com/p4535992/foundryvtt-environment-interaction-multisystem) | [v10](https://github.com/p4535992/foundryvtt-environment-interaction-multisystem/blob/main/src/module.json) |
| [Final Blow](https://github.com/p4535992/foundryvtt-final-blow) | [v10](https://github.com/p4535992/foundryvtt-final-blow/blob/main/src/module.json) |
| [Game-icons.net](https://github.com/p4535992/foundryvtt-game-icons) | [v10](https://github.com/p4535992/foundryvtt-game-icons/blob/master/module.json) |
| [Kobold DM Kingmaker Maps (Remakes)](https://github.com/p4535992/foundryvtt-free-kingmaker-remakes) | [v10](https://github.com/p4535992/foundryvtt-free-kingmaker-remakes/blob/master/module.json) |
| [Library: Active effect manager](https://github.com/p4535992/foundryvtt-active-effect-manager-lib) 📦 **Archived** | [v10](https://github.com/p4535992/foundryvtt-active-effect-manager-lib/blob/main/src/module.json) |
| [LightsHUD+ATE](https://github.com/p4535992/foundryvtt-lights-hud-ate) | [v10](https://github.com/p4535992/foundryvtt-lights-hud-ate/blob/master/src/module.json) |
| [Multiclass Spellbook Filter](https://github.com/p4535992/foundryvtt-spell-class-filter-dnd5e) | [v10](https://github.com/p4535992/foundryvtt-spell-class-filter-dnd5e/blob/main/src/module.json) |
| [Sidebar Context](https://github.com/p4535992/foundryvtt-sidebar-context) | [v10](https://github.com/p4535992/foundryvtt-sidebar-context/blob/master/src/module.json) |
| [Small World Plus](https://github.com/p4535992/foundryvtt-small-world) | [v10](https://github.com/p4535992/foundryvtt-small-world/blob/master/src/module.json) |
| [Smart Doors](https://github.com/p4535992/foundryvtt-smart-doors) | [v10](https://github.com/p4535992/foundryvtt-smart-doors/blob/develop/src/module.json) |
| [Bellows 2 – Electric Boogaloo](https://github.com/p4535992/foundryvtt-bellows2) | [v9](https://github.com/p4535992/foundryvtt-bellows2/blob/master/static/module.json) |
| [CommunityLighting by Blitz](https://github.com/p4535992/fvtt-CommunityLighting) | [v9](https://github.com/p4535992/fvtt-CommunityLighting/blob/master/src/module.json) |
| [Grit & Glory](https://github.com/p4535992/foundryvtt-grit-n-glory) | [v9](https://github.com/p4535992/foundryvtt-grit-n-glory/blob/main/module-template.json) (template) |
| [Drag Ruler](https://github.com/p4535992/foundryvtt-drag-ruler) | [v0.8.9](https://github.com/p4535992/foundryvtt-drag-ruler/blob/develop/module.json) |
| [Speak As](https://github.com/p4535992/foundryVTT-speak-as) | [v0.8.9](https://github.com/p4535992/foundryVTT-speak-as/blob/main/module.json) |
| [Forien's Quest Log](https://github.com/p4535992/foundryvtt-forien-quest-log) | [v0.7.9](https://github.com/p4535992/foundryvtt-forien-quest-log/blob/master/module.json) |

## Other Foundry VTT projects

These repositories cover game systems, assets, macros, and server tools. They have no `module.json` on the default branch. The Witcher TRPG declares its Foundry version in `system.json`.

| Project | Contents |
| --- | --- |
| [Asteroid](https://github.com/p4535992/foundryvtt-asteroid) 📦 **Archived** | Foundry VTT assets. |
| [Cutscene Macro Maker](https://github.com/p4535992/foundryvtt-cutscene-macro-maker) | Macro for building animated sequences without writing JavaScript. |
| [D&D 5e Base Game Configuration](https://github.com/p4535992/FOUNDRYVTT-DnD5e-Base-Game-Configuration) | Module list and exported settings for D&D 5e automation. |
| [Docker Compose Base (public)](https://github.com/p4535992/foundryvtt-docker-compose-base-public) | Docker Compose setup for a Foundry server and its REST API relay. |
| [Docker Compose Base v1](https://github.com/p4535992/foundryvtt-docker-compose-base-v1) | Version 1 of the base Docker Compose configuration for Foundry. |
| [FoundryMacros-1](https://github.com/p4535992/foundryvtt-macros-FoundryMacros-1) | Foundry macro collection with Midi-QOL settings. |
| [Foundry REST API Relay](https://github.com/p4535992/foundryvtt-rest-api-relay) | Server that relays messages for the Foundry REST API module. |
| [FoundryVTT Docker](https://github.com/p4535992/foundryvtt-docker) | Docker packaging and startup utilities for a Foundry server. |
| [FoundryVTT Docker Compose](https://github.com/p4535992/FoundryVTT-docker-compose) | Docker Compose configuration for deploying Foundry servers. |
| [FoundryVTT Macros](https://github.com/p4535992/FoundryVTT-Macros) | Collection of macros for Foundry VTT. |
| [Harvester](https://github.com/p4535992/foundryvtt-harvester) | Empty repository. The previous version of Better Harvesting & Looting is listed under [Pre-v14](#pre-v14). |
| [JB2A Sequencer Spell Macros](https://github.com/p4535992/foundryvtt-jb2a-sequencer-spell-macros) | Spell animation macros for JB2A and Sequencer. |
| [Masel’s FoundryVTT Macros](https://github.com/p4535992/foundryvtt-macros-masels-foundryvtt-macros) | Collection of D&D 5e macros. |
| [Spirit](https://github.com/p4535992/foundryvtt-discord-bot-spirit-public) | Discord bot for Foundry VTT. |
| [The Witcher TRPG](https://github.com/p4535992/foundryvtt-system-the-witche-trpg) | Game system for The Witcher TRPG, verified for [v11](https://github.com/p4535992/foundryvtt-system-the-witche-trpg/blob/main/system.json). |
| [Update Image Macro](https://github.com/p4535992/foundryvtt-update-image-macro) | Macro for updating images. |

## Archived public modules

The archive label reflects each repository’s status on GitHub. Unlabeled entries in this table redirect to repositories that are not archived. The Foundry version comes from the last available manifest on each repository’s default branch.

| Module | Repository | Verified Foundry version |
| --- | --- | --- |
| 1001 Fish 📦 **Archived** | [FoundryVTT-1000-Fish](https://github.com/p4535992/FoundryVTT-1000-Fish) | [v11](https://github.com/p4535992/FoundryVTT-1000-Fish/blob/master/module.json) |
| Actor Journal Helper 📦 **Archived** | [foundryvtt-actor-journal-helper](https://github.com/p4535992/foundryvtt-actor-journal-helper) | [v11](https://github.com/p4535992/foundryvtt-actor-journal-helper/blob/main/module.json) |
| Advanced Macros | [fvtt-advanced-macros](https://github.com/p4535992/fvtt-advanced-macros) | [v11](https://github.com/p4535992/fvtt-advanced-macros/blob/main/src/module.json) |
| Adventure Bundler 📦 **Archived** | [foundryvtt-adventure-bundler](https://github.com/p4535992/foundryvtt-adventure-bundler) | [v13](https://github.com/p4535992/foundryvtt-adventure-bundler/blob/main/module/module.json) |
| Arcane Artifex 📦 **Archived** | [foundryvtt-arcane-artifex](https://github.com/p4535992/foundryvtt-arcane-artifex) | [v11](https://github.com/p4535992/foundryvtt-arcane-artifex/blob/master/module.json) |
| Better Rolls for 5e 📦 **Archived** | [FoundryVTT-BetterRolls5e](https://github.com/p4535992/FoundryVTT-BetterRolls5e) | [v9](https://github.com/p4535992/FoundryVTT-BetterRolls5e/blob/master/src/module.json) |
| Boss Bar 📦 **Archived** | [FoundryVTT-BossBar](https://github.com/p4535992/FoundryVTT-BossBar) | [v10](https://github.com/p4535992/FoundryVTT-BossBar/blob/master/module.json) |
| Combat Details 📦 **Archived** | [combatdetails](https://github.com/p4535992/combatdetails) | [v0.7.9](https://github.com/p4535992/combatdetails/blob/main/src/module.json) |
| Combat Numbers 📦 **Archived** | [foundryvtt-combat-numbers](https://github.com/p4535992/foundryvtt-combat-numbers) | [v9.238](https://github.com/p4535992/foundryvtt-combat-numbers/blob/main/module.json) |
| Conditional Visibility 📦 **Archived** | [conditional-visibility](https://github.com/p4535992/conditional-visibility) | [v9](https://github.com/p4535992/conditional-visibility/blob/master/src/module.json) |
| Conditions for D&D 5e 📦 **Archived** | [foundryvtt-conditions5e](https://github.com/p4535992/foundryvtt-conditions5e) | [v0.6.6](https://github.com/p4535992/foundryvtt-conditions5e/blob/master/module.json) |
| Crash's Tracking & Training (5e) 📦 **Archived** | [foundryvtt-5e-training](https://github.com/p4535992/foundryvtt-5e-training) | [v10](https://github.com/p4535992/foundryvtt-5e-training/blob/master/module.json) |
| Custom Narrative Sheet 📦 **Archived** | [foundryvtt-custom-narrative-sheet](https://github.com/p4535992/foundryvtt-custom-narrative-sheet) | [v11](https://github.com/p4535992/foundryvtt-custom-narrative-sheet/blob/master/module.json) |
| Cycle Token Stack 📦 **Archived** | [foundryvtt-cycle-token-stack](https://github.com/p4535992/foundryvtt-cycle-token-stack) | [v0.6.5](https://github.com/p4535992/foundryvtt-cycle-token-stack/blob/master/module.json) |
| Deprecated Modules 📦 **Archived** | [FoundryVTT-Deprecated-Modules](https://github.com/p4535992/FoundryVTT-Deprecated-Modules) | [v0.7.9](https://github.com/p4535992/FoundryVTT-Deprecated-Modules/blob/master/src/module.json) |
| Downtime (Dnd5e) | [foundryvtt-downtime-dnd5e](https://github.com/p4535992/foundryvtt-downtime-dnd5e) | [v13](https://github.com/p4535992/foundryvtt-downtime-dnd5e/blob/main/src/module.json) |
| Drag Upload (Get Over Here!) 📦 **Archived** | [foundryvtt-Drag-Upload](https://github.com/p4535992/foundryvtt-Drag-Upload) | [v9](https://github.com/p4535992/foundryvtt-Drag-Upload/blob/master/module.json) |
| Easy Exports 📦 **Archived** | [foundryvtt-easy-exports](https://github.com/p4535992/foundryvtt-easy-exports) | [v11](https://github.com/p4535992/foundryvtt-easy-exports/blob/master/src/module.json) |
| Entity Tiles 📦 **Archived** | [foundryvtt-entity-tiles](https://github.com/p4535992/foundryvtt-entity-tiles) | [v0.8.7](https://github.com/p4535992/foundryvtt-entity-tiles/blob/master/module.json) |
| Ethck's 5e Downtime Tracking 📦 **Archived** | [foundryvtt-ethck-s-downtime-tracking](https://github.com/p4535992/foundryvtt-ethck-s-downtime-tracking) | [v9](https://github.com/p4535992/foundryvtt-ethck-s-downtime-tracking/blob/master/module.json) |
| Forien's Unidentified Items 📦 **Archived** | [foundryvtt-forien-unidentified-items](https://github.com/p4535992/foundryvtt-forien-unidentified-items) | [v11](https://github.com/p4535992/foundryvtt-forien-unidentified-items/blob/master/src/module.json) |
| Foundry Community Macros Collection Variant 📦 **Archived** | [foundryvtt-community-macros-variant-old](https://github.com/p4535992/foundryvtt-community-macros-variant-old) | [v9](https://github.com/p4535992/foundryvtt-community-macros-variant-old/blob/master/src/module.json) |
| Foundry Meters, Grams and Liters 📦 **Archived** | [foundryvtt-mgl](https://github.com/p4535992/foundryvtt-mgl) | [v10](https://github.com/p4535992/foundryvtt-mgl/blob/master/module.json) |
| FoundryVTT Art Gallery 📦 **Archived** | [foundryvtt-art-gallery](https://github.com/p4535992/foundryvtt-art-gallery) | [v0.8.9](https://github.com/p4535992/foundryvtt-art-gallery/blob/main/src/module.json) |
| FoundryVTT Compendiums World Stormsteel 📦 **Archived** | [foundryvtt-compendiums-world-stormsteel](https://github.com/p4535992/foundryvtt-compendiums-world-stormsteel) | [v11](https://github.com/p4535992/foundryvtt-compendiums-world-stormsteel/blob/master/src/module.json) |
| FoundryVTT DnD5e WildShape 📦 **Archived** | [DnD5e-WildShape](https://github.com/p4535992/DnD5e-WildShape) | [v0.7.9](https://github.com/p4535992/DnD5e-WildShape/blob/master/src/module.json) |
| Foundryvtt folder thumbnail 📦 **Archived** | [foundryvtt-folder-thumbnail](https://github.com/p4535992/foundryvtt-folder-thumbnail) | [v0.8.9](https://github.com/p4535992/foundryvtt-folder-thumbnail/blob/master/src/module.json) |
| FoundryVTT Loot Generator 📦 **Archived** | [foundryvtt-loot-generator](https://github.com/p4535992/foundryvtt-loot-generator) | [v0.7.9](https://github.com/p4535992/foundryvtt-loot-generator/blob/master/src/module.json) |
| FoundryVTT Tokens Effects 📦 **Archived** | [foundryvtt-tokeneffects](https://github.com/p4535992/foundryvtt-tokeneffects) | [v0.7.9](https://github.com/p4535992/foundryvtt-tokeneffects/blob/master/src/module.json) |
| FoundryVTT Voice Actor Chatter 📦 **Archived** | [foundryvtt-voice-actor-chatter](https://github.com/p4535992/foundryvtt-voice-actor-chatter) | [v0.8.9](https://github.com/p4535992/foundryvtt-voice-actor-chatter/blob/master/src/module.json) |
| Health Monitor 📦 **Archived** | [health-monitor](https://github.com/p4535992/health-monitor) | [v0.7.9](https://github.com/p4535992/health-monitor/blob/master/src/module.json) |
| Iconizer 📦 **Archived** | [foundryvtt-iconizer](https://github.com/p4535992/foundryvtt-iconizer) | [v10](https://github.com/p4535992/foundryvtt-iconizer/blob/master/src/module.json) |
| Input Expressions 📦 **Archived** | [foundryvtt-input-expressions](https://github.com/p4535992/foundryvtt-input-expressions) | [v10](https://github.com/p4535992/foundryvtt-input-expressions/blob/master/module.json) |
| Inventory+ 📦 **Archived** | [foundryvtt-inventory-plus](https://github.com/p4535992/foundryvtt-inventory-plus) | [v10](https://github.com/p4535992/foundryvtt-inventory-plus/blob/main/src/module.json) |
| Inventory+ 📦 **Archived** | [inventory-plus](https://github.com/p4535992/inventory-plus) | [v9](https://github.com/p4535992/inventory-plus/blob/master/src/module.json) |
| Italian Modules Translation 📦 **Archived** | [foundryvtt-italian-modules-translation](https://github.com/p4535992/foundryvtt-italian-modules-translation) | [v11.315](https://github.com/p4535992/foundryvtt-italian-modules-translation/blob/main/module.json) |
| Item Macro 📦 **Archived** | [foundryvtt-item-Macro](https://github.com/p4535992/foundryvtt-item-Macro) | [v10](https://github.com/p4535992/foundryvtt-item-Macro/blob/master/module.json) |
| Item Placeable 📦 **Archived** | [foundryvtt-item-placeable](https://github.com/p4535992/foundryvtt-item-placeable) | [v0.8.9](https://github.com/p4535992/foundryvtt-item-placeable/blob/main/src/module.json) |
| Items with Rollable Tables (D&D 5e) 📦 **Archived** | [foundryvtt-items-with-rolltables-dnd5e](https://github.com/p4535992/foundryvtt-items-with-rolltables-dnd5e) | Unconfirmed · [minimum v10](https://github.com/p4535992/foundryvtt-items-with-rolltables-dnd5e/blob/main/module.json) |
| Just – Popcorn Initiative 📦 **Archived** | [foundryvtt-just-popcorn-initiative](https://github.com/p4535992/foundryvtt-just-popcorn-initiative) | [v11](https://github.com/p4535992/foundryvtt-just-popcorn-initiative/blob/main/module.json) |
| Lights, Camera, Action! (Journal Custom Link) 📦 **Archived** | [foundryvtt-journal-custom-link](https://github.com/p4535992/foundryvtt-journal-custom-link) | [v10.291](https://github.com/p4535992/foundryvtt-journal-custom-link/blob/master/module.json) |
| Logic Rolls 📦 **Archived** | [foundryvtt-logic-rolls](https://github.com/p4535992/foundryvtt-logic-rolls) | [v10](https://github.com/p4535992/foundryvtt-logic-rolls/blob/main/module.json) |
| Mildly Magical Inspiration 📦 **Archived** | [foundryvtt-mildly-magical-inspiration](https://github.com/p4535992/foundryvtt-mildly-magical-inspiration) | [v0.8.6](https://github.com/p4535992/foundryvtt-mildly-magical-inspiration/blob/master/module.json) |
| M.I.N.D.M.A.P. 📦 **Archived** | [foundryvtt-mindmap](https://github.com/p4535992/foundryvtt-mindmap) | [v0.8.6](https://github.com/p4535992/foundryvtt-mindmap/blob/master/src/module.json) |
| Magic Items 3 | [foundryvtt-magic-items-3](https://github.com/p4535992/foundryvtt-magic-items-3) | [v11](https://github.com/p4535992/foundryvtt-magic-items-3/blob/main/src/module.json) |
| Mount Up! 📦 **Archived** | [foundryvtt-mountup](https://github.com/p4535992/foundryvtt-mountup) | [v10](https://github.com/p4535992/foundryvtt-mountup/blob/master/src/module.json) |
| Movable Squares 📦 **Archived** | [foundryvtt-movable-squares](https://github.com/p4535992/foundryvtt-movable-squares) | [v10](https://github.com/p4535992/foundryvtt-movable-squares/blob/main/module.json) |
| Multiattack 5e 📦 **Archived** | [foundryvtt-multiattack-dnd5e](https://github.com/p4535992/foundryvtt-multiattack-dnd5e) | [v10](https://github.com/p4535992/foundryvtt-multiattack-dnd5e/blob/main/src/module.json) |
| Narrator Tools 📦 **Archived** | [fvtt-module-narrator-tools](https://github.com/p4535992/fvtt-module-narrator-tools) | [v9](https://github.com/p4535992/fvtt-module-narrator-tools/blob/master/src/module.json) |
| Ownership Viewer 📦 **Archived** | [foundryvtt-permission-viewer](https://github.com/p4535992/foundryvtt-permission-viewer) | [v10](https://github.com/p4535992/foundryvtt-permission-viewer/blob/master/module.json) |
| PF2E Toolbox 📦 **Archived** | [FVTT-PF2EToolbox](https://github.com/p4535992/FVTT-PF2EToolbox) | Unconfirmed · [the manifest lists a different name](https://github.com/p4535992/FVTT-PF2EToolbox/blob/master/src/module.json) |
| Pick-Up-Stix 📦 **Archived** | [pick-up-stix](https://github.com/p4535992/pick-up-stix) | [v0.8.8](https://github.com/p4535992/pick-up-stix/blob/master/src/module.json) |
| Pin Cushion (former repository) 📦 **Archived** | [pin-cushion](https://github.com/p4535992/pin-cushion) | Moved to [Pin Cushion](https://github.com/p4535992/foundryvtt-pin-cushion) |
| Pin Fixer 📦 **Archived** | [foundryvtt-pin-fixer](https://github.com/p4535992/foundryvtt-pin-fixer) | [v9](https://github.com/p4535992/foundryvtt-pin-fixer/blob/master/src/module.json) |
| Pin Fixer (TyphonJS/Svelte template) 📦 **Archived** | [foundryvtt-pin-fixer-typhonjs](https://github.com/p4535992/foundryvtt-pin-fixer-typhonjs) | [v10](https://github.com/p4535992/foundryvtt-pin-fixer-typhonjs/blob/main/src/module.json) |
| Pings Light 📦 **Archived** | [foundryvtt-pings-light](https://github.com/p4535992/foundryvtt-pings-light) | [v10](https://github.com/p4535992/foundryvtt-pings-light/blob/master/src/module.json) |
| Point of Interest Teleporter 📦 **Archived** | [foundryvtt-poi-teleport](https://github.com/p4535992/foundryvtt-poi-teleport) | [v10](https://github.com/p4535992/foundryvtt-poi-teleport/blob/master/module.json) |
| Rarity Colors 📦 **Archived** | [foundryvtt-rarity-colors](https://github.com/p4535992/foundryvtt-rarity-colors) | [v12](https://github.com/p4535992/foundryvtt-rarity-colors/blob/master/src/module.json) |
| Reset Doors And Fog - Remastered 📦 **Archived** | [resetdoorsandfog](https://github.com/p4535992/resetdoorsandfog) | [v0.7.9](https://github.com/p4535992/resetdoorsandfog/blob/master/src/module.json) |
| Riddle One 📦 **Archived** | [foundryvtt-riddle-one](https://github.com/p4535992/foundryvtt-riddle-one) | [v0.8.9](https://github.com/p4535992/foundryvtt-riddle-one/blob/main/src/module.json) |
| R-Maps 📦 **Archived** | [foundryvtt-r-maps](https://github.com/p4535992/foundryvtt-r-maps) | [v11](https://github.com/p4535992/foundryvtt-r-maps/blob/main/module.json) |
| Roll Table Importer 📦 **Archived** | [foundryvtt-roll-table-importer](https://github.com/p4535992/foundryvtt-roll-table-importer) | [v10](https://github.com/p4535992/foundryvtt-roll-table-importer/blob/master/src/module.json) |
| Ropes & Tethers (Variant) 📦 **Archived** | [ropes-variant](https://github.com/p4535992/ropes-variant) | [v9](https://github.com/p4535992/ropes-variant/blob/main/src/module.json) |
| Sense Walls Multisystem 📦 **Archived** | [fvtt-sense-walls-multisystem](https://github.com/p4535992/fvtt-sense-walls-multisystem) | [v9](https://github.com/p4535992/fvtt-sense-walls-multisystem/blob/main/src/module.json) |
| Show Door Controls 📦 **Archived** | [ShowDoorIcons](https://github.com/p4535992/ShowDoorIcons) | [v0.7.9](https://github.com/p4535992/ShowDoorIcons/blob/master/src/module.json) |
| Simplefog - Manual Fog of War 📦 **Archived** | [simplefog](https://github.com/p4535992/simplefog) | [v11.306](https://github.com/p4535992/simplefog/blob/master/src/module.json) |
| Smart and Easy Target 📦 **Archived** | [foundryvtt-smarteasy-target](https://github.com/p4535992/foundryvtt-smarteasy-target) | [v0.8.9](https://github.com/p4535992/foundryvtt-smarteasy-target/blob/main/src/module.json) |
| Spellbook Master 📦 **Archived** | [foundryvtt-spellbook-master](https://github.com/p4535992/foundryvtt-spellbook-master) | [v9](https://github.com/p4535992/foundryvtt-spellbook-master/blob/master/module.json) |
| Summoner 📦 **Archived** | [foundryvtt-summoner](https://github.com/p4535992/foundryvtt-summoner) | [v0.8.8](https://github.com/p4535992/foundryvtt-summoner/blob/main/src/module.json) |
| Super's Homebrew Compendium 📦 **Archived** | [foundryvtt-compendiums-supernar3k-homebrew](https://github.com/p4535992/foundryvtt-compendiums-supernar3k-homebrew) | [v0.8.8](https://github.com/p4535992/foundryvtt-compendiums-supernar3k-homebrew/blob/master/SupersHomebrewPack/module.json) |
| Target Enhancements 📦 **Archived** | [target-enhancements](https://github.com/p4535992/target-enhancements) | [v0.7.9](https://github.com/p4535992/target-enhancements/blob/master/src/module.json) |
| Template World Moto Moto dnd5e 📦 **Archived** | [foundryvtt-template-world-moto-moto-dnd5e](https://github.com/p4535992/foundryvtt-template-world-moto-moto-dnd5e) | [v10](https://github.com/p4535992/foundryvtt-template-world-moto-moto-dnd5e/blob/main/module.json) |
| Theatre Inserts (TypeScript) 📦 **Archived** | [fvtt-module-theatre-ts](https://github.com/p4535992/fvtt-module-theatre-ts) | [v10](https://github.com/p4535992/fvtt-module-theatre-ts/blob/main/src/module.json) |
| Tidy5e Sheet 📦 **Archived** | [tidy5e-sheet](https://github.com/p4535992/tidy5e-sheet) | [v11](https://github.com/p4535992/tidy5e-sheet/blob/master/src/module.json) |
| Token Elevator 📦 **Archived** | [foundryvtt-token-elevator](https://github.com/p4535992/foundryvtt-token-elevator) | [v10.284](https://github.com/p4535992/foundryvtt-token-elevator/blob/main/module.json) |
| Token Hotbar 📦 **Archived** | [foundry-tokenhotbar-js](https://github.com/p4535992/foundry-tokenhotbar-js) | [v10](https://github.com/p4535992/foundry-tokenhotbar-js/blob/master/src/module.json) |
| Token Story 📦 **Archived** | [foundryvtt-token-story](https://github.com/p4535992/foundryvtt-token-story) | [v0.8.9](https://github.com/p4535992/foundryvtt-token-story/blob/main/src/module.json) |
| Token Tooltip Alt 📦 **Archived** | [foundryvtt-token-tooltip-alt](https://github.com/p4535992/foundryvtt-token-tooltip-alt) | [v10](https://github.com/p4535992/foundryvtt-token-tooltip-alt/blob/master/module.json) |
| Transfer Stuff & BackPack Manager 📦 **Archived** | [foundryvtt-transfer-stuff-manager](https://github.com/p4535992/foundryvtt-transfer-stuff-manager) | [v14](https://github.com/p4535992/foundryvtt-transfer-stuff-manager/blob/main/src/module.json) |
| Translation Editor 📦 **Archived** | [foundryvtt-translation-editor](https://github.com/p4535992/foundryvtt-translation-editor) | [v9](https://github.com/p4535992/foundryvtt-translation-editor/blob/master/module.json) |
| Trigger Happy 📦 **Archived** | [fvtt-module-trigger-happy](https://github.com/p4535992/fvtt-module-trigger-happy) | [v9](https://github.com/p4535992/fvtt-module-trigger-happy/blob/master/src/module.json) |
| Variant Flanking 📦 **Archived** | [foundryvtt-variant-flanking](https://github.com/p4535992/foundryvtt-variant-flanking) | Unconfirmed · [the manifest lists a different name](https://github.com/p4535992/foundryvtt-variant-flanking/blob/main/src/module.json) |
| Vox Ludorum – Text-to-Speech-to-Text 📦 **Archived** | [foundryvtt-vox-ludos-speech](https://github.com/p4535992/foundryvtt-vox-ludos-speech) | [v0.8.5](https://github.com/p4535992/foundryvtt-vox-ludos-speech/blob/master/module.json) |
| Warfare 📦 **Archived** | [foundryvtt-warfare-sheet](https://github.com/p4535992/foundryvtt-warfare-sheet) | [v11](https://github.com/p4535992/foundryvtt-warfare-sheet/blob/main/src/module.json) |
| Warpgate (Open License) 📦 **Archived** | [foundryvtt-warpgate-open-license](https://github.com/p4535992/foundryvtt-warpgate-open-license) | Unconfirmed · no `module.json` on `master` |
| Workshop's Party Unit Frames 📦 **Archived** | [party-unit-frames](https://github.com/p4535992/party-unit-frames) | [v0.7.9](https://github.com/p4535992/party-unit-frames/blob/master/src/module.json) |
| World Currency 5e 📦 **Archived** | [foundryvtt-world-currency-5e](https://github.com/p4535992/foundryvtt-world-currency-5e) | [v11.315](https://github.com/p4535992/foundryvtt-world-currency-5e/blob/master/module.json) |
| World Scripter 📦 **Archived** | [World-Scripter](https://github.com/p4535992/World-Scripter) | [v10](https://github.com/p4535992/World-Scripter/blob/main/module.json) |
| World Template (legacy) 📦 **Archived** | [foundryvtt-world-template-old](https://github.com/p4535992/foundryvtt-world-template-old) | Unconfirmed · [template targets v9](https://github.com/p4535992/foundryvtt-world-template-old/blob/main/module.json) |
| Your Turn! (Rikshy's fork) 📦 **Archived** | [foundryvtt-your-turn](https://github.com/p4535992/foundryvtt-your-turn) | [v11](https://github.com/p4535992/foundryvtt-your-turn/blob/main/module.json) |

### How to read the catalog

For active forks, signs of maintenance include distributing the module from the fork, publishing releases under this account, or documenting development work. The catalog uses `compatibility.verified` in the Foundry manifest to report compatibility, or `compatibleCoreVersion` for older modules.
