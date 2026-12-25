# Foundry VTT v14 - D&D 5e modules

Last reviewed: 2026-12-25.

Target reference stack: Foundry VTT **14.371** with [Dungeons & Dragons Fifth Edition (dnd5e)](https://foundryvtt.com/packages/dnd5e) **6.1.2**. The official system listing declares a minimum core version of 14.367 for that system release. This is a review baseline, not a tested or pinned installation.

This page contains 21 D&D-specific package entries (including conditional candidates and dependencies). Start with the [shared v14 module catalog](FVTT-V14-MODULES-SHARED.md) for general utilities, then add the modules below. Other systems have separate [Pathfinder](FVTT-V14-MODULES-PF2E.md) and [Warhammer Fantasy Roleplay 4e](FVTT-V14-MODULES-WFRP4E.md) catalogs.

## How to read this catalog

- **Recommended:** useful starting point, not a mandatory dependency.
- **Optional:** add only if your table needs the feature.
- **Dependency:** install when required by a selected module.
- **Conditional:** enable only after checking system support, dependencies, and overlapping features.
- **Content:** install for the relevant adventure or library, with the appropriate license.

The **Core verified** column records the publisher-declared Foundry version visible on the linked official package page when reviewed. It is not the module's own version and is not an independent runtime test. A higher verified build or an open-ended compatibility range does not guarantee support on every v14 build. Open the package page and select a release whose manifest explicitly permits your exact Foundry and game-system versions. Follow the published dependency relationships rather than treating this list as a lockfile. No settings exports are included.

**Review scope:** official package listings for the selected entries were reviewed against the current v14 ecosystem on 2026-12-25. Registry verification values are reproduced as displayed; individual release records may lag, and a system shown as supported is not proof of testing with its latest release. Release numbers in notes are selected snapshots, not a fully resolved dependency set. Migration tables retain historical evidence where a package has not been re-reviewed. Treat every conditional entry as a candidate for a cloned-world test, not a certified combination.

## Recommended profiles

**Lean/native:** start with the D&D5e system and shared quality-of-life modules; add Custom D&D 5e or a HUD only if you need it. Keep native activities, roll cards, damage and concentration as the default until you establish a working baseline.

**Advanced automation:** the reviewed starting pair is Midi-QOL 14.7.5 and DAE 14.6.14 on core 14.371. These releases are in the publisher-stated D&D5e v6 compatibility branches, but the complete combination has not been run here. Layer them over the baseline. Add one premade library at a time, checking its current dependencies and whether the same item already has automation. Do not assume a v14 release for a module built against D&D5e 5.x works with D&D5e 6.x. In a clone of the world, test attacks, saves, damage, healing, concentration, reaction prompts, rest and item use before adding animations.

## Rules and quality of life

| Priority | Module / official package | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- |
| Recommended | [Custom D&D 5e](https://foundryvtt.com/packages/custom-dnd5e) | 14.369 | D&D-specific rules and interface adjustments; avoid changing the same rules in other modules. |
| Optional | [Tidy 5e Sheets](https://foundryvtt.com/packages/tidy5e-sheet) | 14 | Alternative actor and item sheets; choose a release matching the exact system version. |
| Optional | [Token Action HUD D&D 5e](https://foundryvtt.com/packages/token-action-hud-dnd5e) | 14.368 | Version 2.2.0 is a selected snapshot. Requires Token Action HUD Core, now listed in the shared catalog; check the core/adapter pair and the exact D&D version. |
| Conditional | [Variant Encumbrance Dnd5e](https://foundryvtt.com/packages/variant-encumbrance-dnd5e) | 14 | Weight or bulk rules; do not combine competing encumbrance implementations. |
| Optional | [Vision 5e](https://foundryvtt.com/packages/vision-5e) | 14 | D&D-specific senses and detection automation; check interaction with native vision and Perceptive. |
| Optional | [Rest Recovery for 5e](https://foundryvtt.com/packages/rest-recovery) | 14.371 | Version 7.0.2 is a selected snapshot. Extended rest rules; use as an alternative to native recovery where needed. |
| Optional | [Wild Magic Surge 5e](https://foundryvtt.com/packages/wild-magic-surge-5e) | 14.367 | Reinstated after a v14 registry verification appeared. Test the chosen 2014/2024 Wild Magic rules and the current system release. |
| Dependency | [Item Piles D&D5e](https://foundryvtt.com/packages/itempilesdnd5e) | 14 | System adapter for Item Piles; version 1.2.0 is a selected snapshot. Install only with a compatible Item Piles release. |
| Optional | [D&D5e Combat Difficulty](https://foundryvtt.com/packages/dnd5e-combat-difficulty) | 14 | Encounter budgets for the 2024 rules; verify D&D5e 6.1 compatibility and do not apply the 2024 budget method to a 2014 campaign. |

## Combat automation and effects

| Priority | Module / official package | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- |
| Conditional | [Midi Quality of Life Improvements](https://foundryvtt.com/packages/midi-qol) | 14.371 | Version 14.7.5 is a selected snapshot; publisher states 14.7.4+ supports D&D5e 6.1+. Minimum core 14.371. Use only for an intentional automation workflow. |
| Conditional | [Dynamic Active Effects](https://foundryvtt.com/packages/dae) | 14.371 | Version 14.6.14 is a selected snapshot; publisher states 14.6.0+ supports D&D5e v6 and is incompatible with earlier D&D versions. This is not a PF2e or WFRP rules dependency. |
| Conditional | [Cauldron of Plentiful Resources (Chris's Premades)](https://foundryvtt.com/packages/chris-premades) | 14 | Version 2.2.1 is a selected snapshot. Requires Midi-QOL, DAE and other dependencies; check the entire dependency chain and the exact v6 release before enabling. |
| Conditional | [Gambit's Premades](https://foundryvtt.com/packages/gambits-premades) | 14 | Version 3.0.8 is a selected snapshot. Requires Midi-QOL and DAE; verify D&D5e 6.1.2 with this release and avoid duplicate premades. |
| Conditional | [Midi Item Showcase - Community](https://foundryvtt.com/packages/midi-item-showcase-community) | 14.369 | Version 2.6.1 is a selected snapshot; requires Midi-QOL. Verify the current dependency chain and do not assign two automation providers to the same item. |
| Conditional | [DFreds Convenient Effects](https://foundryvtt.com/packages/dfreds-convenient-effects) | 14 | Library of ready-made effects for D&D5e. Do not duplicate native conditions or another premade provider; check system dependencies. |

## Animations

| Priority | Module / official package | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- |
| Conditional | [D&D5e Animations](https://foundryvtt.com/packages/dnd5e-animations) | 14 | System animation presets; use with the matching Automated Animations/Sequencer/asset releases and verify v6 compatibility. |

## Content and adventures

| Priority | Module / official package | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- |
| Optional | [Kris's Compendium of Trade Goods - D&D5e](https://foundryvtt.com/packages/kctg-5e) | 14 | Trade goods and worldbuilding items for D&D5e. |
| Content | [Dungeons of Drakkenheim](https://foundryvtt.com/packages/drakkenheim-core) | 14 | Commercial campaign content; purchase/license required; test imports on a fresh world. |
| Conditional | [Character Builder (DnD 5e - 2024)](https://foundryvtt.com/packages/dnd5e-character-builder) | 14 | Candidate for guided creation and level-up. Publisher declares D&D5e 6.0–6.1 compatibility; live QA pending. Requires the specified content and libWrapper. |
| Optional | [D&D Beyond Importer](https://foundryvtt.com/packages/ddb-importer) | 14 | Import content you are authorized to access through your own account. Check supported editions, data availability, dependencies and import results. |
| Content | [Abomination Vaults (D&D 5e)](https://foundryvtt.com/packages/dnd-abomination-vaults) | 14 | Licensed 2024 D&D5e adventure package; version 2.0.0 is a selected snapshot. It is separate from the PF2e implementation. |

## Migration notes - not active recommendations

| Historical package | Evidence / last verified | v14 action |
| --- | --- | --- |
| [Times Up](https://foundryvtt.com/packages/times-up) | 13.351; maintainer explicitly states there will be no v14 release | Use core effect expiration and the remaining special-duration functionality in current DAE. |
| [Build-a-Bonus](https://foundryvtt.com/packages/babonus) | 12 | Hold; review native activities/effects and supported rule automation. |
| [Too Many Tokens - DnD](https://foundryvtt.com/packages/too-many-tokens-dnd) | 12 | Hold as an installable package; use only properly licensed media compatible with the new world. |
| [Magic Items](https://foundryvtt.com/packages/magicitems) | 12.331; max 13.999 | Do not use this upstream release on v14. The repository catalog lists a separate v14 source implementation; check its release and system constraints first. |
| [Ready Set Roll for D&D5e](https://foundryvtt.com/packages/ready-set-roll-5e) | 13.345 | Hold; use native rolls or the verified automation stack, not both competing roll-card replacements. |
| [Item Linking](https://foundryvtt.com/packages/item-linking) | 11.307 | Hold. |
| [Metron](https://foundryvtt.com/packages/metron) | 12 | Hold; review native units and back up documents before conversions. |
| [Heists & Havoc](https://foundryvtt.com/packages/thedmlair-heists-and-havoc) | 11 | Do not assume current adventure compatibility; check the publisher's new release. |
| [Replacements in the Ice](https://foundryvtt.com/packages/thedmlair-replacements-in-the-ice) | 11 | Same caution for importing old adventure content. |
| [D&D5e Item Creator](https://foundryvtt.com/packages/dnd5e-item-creator) | Core v14; documented for D&D5e 5.3.x | Hold for D&D5e 6.1.2 until a compatible release or explicit test is available. |
| [D&D5e Crafting Core](https://foundryvtt.com/packages/dnd5e-crafting-core) | Core v14; documented for D&D5e 5.3.3 | Hold for D&D5e 6.1.2; use native crafting or evaluate a compatible alternative. |

Other historical packages (including summoning, older encounter/actor tools, campaign interfaces and localization) remain outside this initial release-verified shortlist until their current packages are checked. The [repository catalog](../README.md) also contains v14-declared source variants, including encounter builders, rest recovery and item utilities; source manifests are not interchangeable with released-package/runtime verification.

## System-specific smoke tests

- Create a PC and NPC, prepare and use a spell, roll an attack/save, apply damage/healing, and run rests.
- Verify conditions, effect expiration, concentration and reactions in the chosen native or automated workflow.
- Check player sheet access and HUD behavior, inventory transfers and encumbrance.
- Test an animation once per action and confirm that no duplicate effect or roll fires.
- Import a small compendium sample into a disposable world; never test a migration against the only copy.

See the [shared catalog](FVTT-V14-MODULES-SHARED.md) for the general validation procedure and the [asset guidelines](FVTT-ASSET-GUIDELINES.md) for media preparation.
