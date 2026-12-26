# Foundry VTT v14 - D&D 5e modules

Last reviewed: 2026-12-25.

Target reference stack: Foundry VTT **14.371** with [Dungeons & Dragons Fifth Edition (dnd5e)](https://foundryvtt.com/packages/dnd5e) **6.1.2**. The official system listing declares a minimum core version of 14.367 for that system release. This is a review baseline, not a tested or pinned installation.

This page contains 22 D&D-specific operational entries, plus 5 premium packages. Start with the [shared v14 module catalog](FVTT-V14-MODULES-SHARED.md) for general utilities, then add the modules below. Other systems have separate [Pathfinder](FVTT-V14-MODULES-PF2E.md) and [Warhammer Fantasy Roleplay 4e](FVTT-V14-MODULES-WFRP4E.md) catalogs. See also the [Black Flag Roleplaying](FVTT-V14-MODULES-BLACK-FLAG.md) catalog.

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

## Recommended profiles

**Lean/native:** start with the D&D5e system and shared quality-of-life modules; add Custom D&D 5e or a HUD only if you need it. Keep native activities, roll cards, damage and concentration as the default until you establish a working baseline.

**Advanced automation:** the reviewed starting pair is Midi-QOL 14.7.5 and DAE 14.6.14 on core 14.371. These releases are in the publisher-stated D&D5e v6 compatibility branches, but the complete combination has not been run here. Layer them over the baseline. Add one premade library at a time, checking its current dependencies and whether the same item already has automation. Do not assume a v14 release for a module built against D&D5e 5.x works with D&D5e 6.x. In a clone of the world, test attacks, saves, damage, healing, concentration, reaction prompts, rest and item use before adding animations.

## Midi-QOL integration and conflict policy

| Workflow | Preferred owner | Other modules |
| --- | --- | --- |
| Attack, damage, saves, concentration and reactions | Midi-QOL | Nik's DnD5e Tweaks explicitly defers overlapping features; confirm this with the exact installed versions. No independent auto-damage or roll-workflow replacement. |
| Advanced effect handling | DAE and Midi-QOL | Avoid a second condition engine; use compatible premades. |
| Item automation | Cauldron / Gambit's / Midi Item Showcase | Select one implementation per item. Cauldron lists Gambit's, Midi Item Showcase, Tidy5e, D&D Beyond Importer and several visual tools as optional supported integrations. |
| Turn handling | Monk's Combat Details | Complementary scope, not verified interoperability. Review target restoration, initiative, placeholders and automatic sheet opening against Nik's features and Midi-QOL reactions. |
| Passive token info | Sephral's Token Tooltips | No competing health overlay; verify GM/player information visibility. |

[Nik's documented Midi-QOL behavior](https://foundryvtt.com/packages/niks-dnd5e-tweaks), [Monk's feature list](https://foundryvtt.com/packages/monks-combat-details), [Cauldron integration list](https://foundryvtt.com/packages/chris-premades), [Midi-QOL release compatibility](https://foundryvtt.com/packages/midi-qol). These are explicit publisher statements where noted; the combined stack has not been tested here. Avoid Ready Set Roll, Auto Damage Rolls and other parallel attack/damage pipelines in the Midi-QOL profile unless a specific supported integration is demonstrated. No settings exports.

## Rules and quality of life

| Priority | Module / official package | Source repository | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- | --- |
| Conditional | [Custom D&D 5e](https://foundryvtt.com/packages/custom-dnd5e) | [Larkinabout/fvtt-custom-dnd5e](https://github.com/Larkinabout/fvtt-custom-dnd5e) | 14.369 | D&D-specific rules and interface adjustments; only enable features that do not overlap Midi-QOL or Nik's tweaks; no blanket compatibility claim. |
| Optional | [Tidy 5e Sheets](https://foundryvtt.com/packages/tidy5e-sheet) | [kgar/foundry-vtt-tidy-5e-sheets](https://github.com/kgar/foundry-vtt-tidy-5e-sheets) | 14 | Alternative actor and item sheets; choose a release matching the exact system version. |
| Optional | [Token Action HUD D&D 5e](https://foundryvtt.com/packages/token-action-hud-dnd5e) | [Larkinabout/fvtt-token-action-hud-dnd5e](https://github.com/Larkinabout/fvtt-token-action-hud-dnd5e) | 14.368 | Version 2.2.0 is a selected snapshot. Requires Token Action HUD Core, now listed in the shared catalog; check the core/adapter pair and the exact D&D version. |
| Conditional | [Variant Encumbrance Dnd5e](https://foundryvtt.com/packages/variant-encumbrance-dnd5e) | [p4535992/foundryvtt-variant-encumbrance-dnd5e](https://github.com/p4535992/foundryvtt-variant-encumbrance-dnd5e) | 14 | Weight or bulk rules; do not combine competing encumbrance implementations. |
| Optional | [Vision 5e](https://foundryvtt.com/packages/vision-5e) | [dev7355608/vision-5e](https://github.com/dev7355608/vision-5e) | 14 | D&D-specific senses and detection automation; check interaction with native vision and Perceptive. |
| Optional | [Rest Recovery for 5e](https://foundryvtt.com/packages/rest-recovery) | [roth-michael/FoundryVTT-RestRecovery](https://github.com/roth-michael/FoundryVTT-RestRecovery) | 14.371 | Version 7.0.2 is a selected snapshot. Extended rest rules; use as an alternative to native recovery where needed. |
| Optional | [Wild Magic Surge 5e](https://foundryvtt.com/packages/wild-magic-surge-5e) | [johnnolan/wild-magic-surge-5e](https://github.com/johnnolan/wild-magic-surge-5e) | 14.367 | Reinstated after a v14 registry verification appeared. Test the chosen 2014/2024 Wild Magic rules and the current system release. |
| Dependency | [Item Piles D&D5e](https://foundryvtt.com/packages/itempilesdnd5e) | [fantasycalendar/FoundryVTT-ItemPilesDND5e](https://github.com/fantasycalendar/FoundryVTT-ItemPilesDND5e) | 14 | System adapter for Item Piles; version 1.2.0 is a selected snapshot. Install only with a compatible Item Piles release. |
| Conditional | [Beaver's Looting](https://foundryvtt.com/packages/beavers-looting) | [AngryBeaver/beavers-looting](https://github.com/AngryBeaver/beavers-looting) | 14 | Release 2.4.0 manifest verified with D&D5e 6.1.2; requires Beaver's Crafting 5.5.0+. Automates body searches and harvesting. Keep a single source of generated treasure; test GM authority, repeated harvest prevention and Item Piles coexistence. |
| Conditional | [Beaver's Imbued Gear](https://foundryvtt.com/packages/beavers-imbued-gear) | [AngryBeaver/beavers-imbued-gear](https://github.com/AngryBeaver/beavers-imbued-gear) | 14 | Release 1.6.1 manifest supports D&D5e 6.0+ (verified 6.1.2); requires Looting 2.4.0+ and Crafting 5.3.2+ (effectively 5.5.0+ through Looting). Socket and essence progression using native effects or Midi-QOL; publisher declares both workflows. Test effects and loot once per event before adoption; do not combine with another socket system. Code MIT; bundled images have separate restrictions. |

## Combat automation and effects

| Priority | Module / official package | Source repository | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- | --- |
| Recommended | [Midi Quality of Life Improvements](https://foundryvtt.com/packages/midi-qol) | [tposney/midi-qol](https://gitlab.com/tposney/midi-qol) | 14.371 | Version 14.7.5 is a selected snapshot; publisher states 14.7.4+ supports D&D5e 6.1+. Minimum core 14.371. Use only for an intentional automation workflow. |
| Dependency | [Dynamic Active Effects](https://foundryvtt.com/packages/dae) | [tposney/dae](https://gitlab.com/tposney/dae) | 14.371 | Version 14.6.14 is a selected snapshot; publisher states 14.6.0+ supports D&D5e v6 and is incompatible with earlier D&D versions. This is not a PF2e or WFRP rules dependency. |
| Recommended | [Cauldron of Plentiful Resources (Chris's Premades)](https://foundryvtt.com/packages/chris-premades) | [chrisk123999/chris-premades](https://github.com/chrisk123999/chris-premades) | 14 | Version 2.2.1 is a selected snapshot. Requires Midi-QOL, DAE and other dependencies; check the entire dependency chain and the exact v6 release before enabling. |
| Conditional | [Gambit's Premades](https://foundryvtt.com/packages/gambits-premades) | [gambit07/gambits-premades](https://github.com/gambit07/gambits-premades) | 14 | Version 3.0.8 is a selected snapshot. Requires Midi-QOL and DAE; verify D&D5e 6.1.2 with this release and avoid duplicate premades. |
| Conditional | [Midi Item Showcase - Community](https://foundryvtt.com/packages/midi-item-showcase-community) | [txm3278/midi-item-showcase-community](https://github.com/txm3278/midi-item-showcase-community) | 14.364 | Registry snapshot 2.0.2 reviewed; explicitly requires Midi-QOL. Verify D&D5e 6.1.2 and the current dependency chain; choose one automation provider per item. Do not rely on an older catalog version number. |
| Conditional | [DFreds Convenient Effects](https://foundryvtt.com/packages/dfreds-convenient-effects) | [DFreds/dfreds-convenient-effects](https://github.com/DFreds/dfreds-convenient-effects) | 14 | Library of ready-made effects for D&D5e. Do not duplicate native conditions or another premade provider; check system dependencies. |
| Recommended | [Nik's DnD5e Tweaks](https://foundryvtt.com/packages/niks-dnd5e-tweaks) | [nschoenwald/niks-dnd5e-tweaks](https://github.com/nschoenwald/niks-dnd5e-tweaks) | 14.371 | Publisher explicitly states overlapping features step aside when Midi-QOL handles them. Requires Nik's Foundry Tweaks. Prefer selectively enabled complementary features; test individual switches against Midi-QOL and Monk's Combat Details. |
| Dependency | [Coven's Automation Toolkit](https://foundryvtt.com/packages/cat) | [chrisk123999/covens-automation-toolkit](https://github.com/chrisk123999/covens-automation-toolkit) | 14 | Extends Midi-QOL workflow API for premade authors and macro writers; contains no standalone automations. Install when required by the selected automation package or custom macro. |

## Animations

| Priority | Module / official package | Source repository | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- | --- |
| Conditional | [D&D5e Animations](https://foundryvtt.com/packages/dnd5e-animations) | [MrVauxs/dnd5e-animations](https://github.com/MrVauxs/dnd5e-animations) | 14 | System animation presets; use with the matching Automated Animations/Sequencer/asset releases and verify v6 compatibility. |

## Content and adventures

| Priority | Module / official package | Source repository | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- | --- |
| Optional | [Kris's Compendium of Trade Goods - D&D5e](https://foundryvtt.com/packages/kctg-5e) | [kristkos/KCTG-5e](https://github.com/kristkos/KCTG-5e) | 14 | Trade goods and worldbuilding items for D&D5e. |
| Experimental | [Character Builder (DnD 5e - 2024)](https://foundryvtt.com/packages/dnd5e-character-builder) | [hammer-PvP/DnD-5e-Character-Builder](https://github.com/hammer-PvP/DnD-5e-Character-Builder) | 14 | Candidate for guided creation and level-up. Publisher declares D&D5e 6.0–6.1 compatibility; live QA pending. Requires the specified content and libWrapper. |
| Optional | [D&D Beyond Importer](https://foundryvtt.com/packages/ddb-importer) | [MrPrimate/ddb-importer](https://github.com/MrPrimate/ddb-importer) | 14 | Import content you are authorized to access through your own account. Check supported editions, data availability, dependencies and import results. |

## Premium packages — separate from the operational stack

| Priority | Module / official package | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- |
| Content | [Player's Handbook (2024)](https://foundryvtt.com/packages/dnd-players-handbook) | 14 | Official character creation, advancement, spells and rules. |
| Content | [Dungeon Master's Guide (2024)](https://foundryvtt.com/packages/dnd-dungeon-masters-guide) | 14 | Official GM rules, items, encounter guidance and prepared scenes. |
| Content | [Monster Manual (2024)](https://foundryvtt.com/packages/dnd-monster-manual) | 14 | Official creature stat blocks and artwork; test any additional Midi-QOL automation separately. |
| Content | [Dungeons of Drakkenheim](https://foundryvtt.com/packages/drakkenheim-core) | 14 | Commercial campaign content; purchase/license required; test imports on a fresh world. |
| Content | [Abomination Vaults (D&D 5e)](https://foundryvtt.com/packages/dnd-abomination-vaults) | 14 | Licensed 2024 D&D5e adventure package; version 2.0.0 is a selected snapshot. It is separate from the PF2e implementation. |

Paid packages are optional purchases, not automation dependencies. Verify the licensed release and system requirements before installing. Core verification is a publisher declaration, not a runtime test.

## Migration notes - not active recommendations

| Historical package | Source repository | Evidence / last verified | v14 action |
| --- | --- | --- | --- |
| [Times Up](https://foundryvtt.com/packages/times-up) | [tposney/times-up](https://gitlab.com/tposney/times-up) | 13.351; maintainer explicitly states there will be no v14 release | Use core effect expiration and the remaining special-duration functionality in current DAE. |
| [Build-a-Bonus](https://foundryvtt.com/packages/babonus) | [krbz999/babonus](https://github.com/krbz999/babonus) | 12 | Hold; review native activities/effects and supported rule automation. |
| [Too Many Tokens - DnD](https://foundryvtt.com/packages/too-many-tokens-dnd) | [IsThisMyRealName/too-many-tokens-dnd](https://github.com/IsThisMyRealName/too-many-tokens-dnd) | 12 | Hold as an installable package; use only properly licensed media compatible with the new world. |
| [Magic Items](https://foundryvtt.com/packages/magicitems) | [PwQt/magic-items-2](https://github.com/PwQt/magic-items-2) | 12.331; max 13.999 | Do not use this upstream release on v14. The repository catalog lists a separate v14 source implementation; check its release and system constraints first. |
| [Ready Set Roll for D&D5e](https://foundryvtt.com/packages/ready-set-roll-5e) | [MangoFVTT/fvtt-ready-set-roll-5e](https://github.com/MangoFVTT/fvtt-ready-set-roll-5e) | 13.345 | Hold; use native rolls or the verified automation stack, not both competing roll-card replacements. |
| [Item Linking](https://foundryvtt.com/packages/item-linking) | [elizeuangelo/fvtt-module-item-linking](https://github.com/elizeuangelo/fvtt-module-item-linking) | 11.307 | Hold. |
| [Metron](https://foundryvtt.com/packages/metron) | [Ethaks/FVTT-Metron](https://github.com/Ethaks/FVTT-Metron) | 12 | Hold; review native units and back up documents before conversions. |
| [Heists & Havoc](https://foundryvtt.com/packages/thedmlair-heists-and-havoc) | Not confirmed | 11 | Do not assume current adventure compatibility; check the publisher's new release. |
| [Replacements in the Ice](https://foundryvtt.com/packages/thedmlair-replacements-in-the-ice) | Not confirmed | 11 | Same caution for importing old adventure content. |
| [D&D5e Item Creator](https://foundryvtt.com/packages/dnd5e-item-creator) | [hammer-PvP/DnD-5e-Item-Creator](https://github.com/hammer-PvP/DnD-5e-Item-Creator) | Core v14; documented for D&D5e 5.3.x | Hold for D&D5e 6.1.2 until a compatible release or explicit test is available. |
| [D&D5e Crafting Core](https://foundryvtt.com/packages/dnd5e-crafting-core) | [hammer-PvP/Crafting-Core-DnD-5e](https://github.com/hammer-PvP/Crafting-Core-DnD-5e) | Core v14; documented for D&D5e 5.3.3 | Hold for D&D5e 6.1.2; use native crafting or evaluate a compatible alternative. |

D&D5e Combat Difficulty is excluded after source review: fixed ally XP weighting, approximate CR-to-level conversion and no located automated tests. The archive's Encounter Builder 2024 is a candidate for separate validation, not an automatic replacement.

Other historical packages (including summoning, older encounter/actor tools, campaign interfaces and localization) remain outside this initial release-verified shortlist until their current packages are checked. The [repository catalog](../README.md) also contains v14-declared source variants, including encounter builders, rest recovery and item utilities; source manifests are not interchangeable with released-package/runtime verification.

## System-specific smoke tests

- Create a PC and NPC, prepare and use a spell, roll an attack/save, apply damage/healing, and run rests.
- Verify conditions, effect expiration, concentration and reactions in the chosen native or automated workflow.
- Check player sheet access and HUD behavior, inventory transfers and encumbrance.
- Test an animation once per action and confirm that no duplicate effect or roll fires.
- Import a small compendium sample into a disposable world; never test a migration against the only copy.

See the [shared catalog](FVTT-V14-MODULES-SHARED.md) for the general validation procedure and the [asset guidelines](FVTT-ASSET-GUIDELINES.md) for media preparation.
