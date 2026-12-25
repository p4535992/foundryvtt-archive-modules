# Foundry VTT v14 - Black Flag Roleplaying / Tales of the Valiant modules

Last reviewed: 2026-12-25.

Target reference stack: [Foundry VTT 14.371](https://foundryvtt.com/releases/14.371) with [Black Flag Roleplaying](https://foundryvtt.com/packages/black-flag) **3.0.079** (system ID: `black-flag`). The [published system release](https://github.com/koboldpress/black-flag/releases/tag/3.0.079) is dated 2026-10-16; the manifest declares core 14.359+ and verification on v14. This is a review baseline, not a fully tested installation or a dependency lockfile.

Black Flag is the free 5E-compatible Foundry system for Kobold Press's Tales of the Valiant. It provides its own actor and item sheets, activities and reference compendiums. It is not the `dnd5e` game system.

| Game system | Source repository | System release | Core verified |
| --- | --- | --- | --- |
| [Black Flag Roleplaying](https://foundryvtt.com/packages/black-flag) | [koboldpress/black-flag](https://github.com/koboldpress/black-flag) | 3.0.079 | 14 |

[System documentation](https://github.com/koboldpress/black-flag-docs) · [Shared modules](FVTT-V14-MODULES-SHARED.md) · [Asset guidelines](FVTT-ASSET-GUIDELINES.md) · [Repository catalog](../README.md)

Other systems: [D&D5e](FVTT-V14-MODULES-DND5E.md) · [PF2e](FVTT-V14-MODULES-PF2E.md) · [WFRP4e](FVTT-V14-MODULES-WFRP4E.md).

## How to read this catalog

- **Recommended:** a useful, preferred candidate for the intended workflow, not a universal dependency.
- **Optional:** install only for a feature the campaign actually uses.
- **Dependency:** install only when required by an enabled package.
- **Conditional:** enable only after checking the exact core, system and dependency versions and any competing workflows.
- **Alternative:** choose instead of an overlapping tool.
- **Experimental:** evaluate in a disposable world before adopting; never a default requirement.
- **On hold:** the reviewed release or evidence is insufficient for the current stack.

The **Core verified** column records a publisher declaration in a registry listing or source manifest, not our own test result. Where registry pages lag Git releases, the reviewed version is identified explicitly. Source links identify the associated public Git projects; public availability does not itself establish a software or content license. Some newer projects have limited tests or disclose AI-assisted development. Judge their behavior and maintenance evidence rather than treating compatibility flags, popularity or code generation method as proof of quality.

No settings exports are included. Dice-rendering cosmetics and duplicate token information modules remain outside the operational selection.

## Recommended profiles

**Lean/native:** begin with the free system, the chosen content packs, the native combat tracker, activity workflows and reference compendiums. Add Black Flag Token Bar if the GM regularly requests party rolls or checks conditions. Use the shared quality-of-life and scene-preparation tools selectively.

**Doom-enabled campaign:** add Black Flag Doom Panel only if the campaign uses the Monster Vault Doom rules or the optional expanded Doom rules from the Game Master's Guide. Validate encounter setup, the correct Doom calculation and manual or automatic changes with the chosen edition of the rules. Do not run a second Doom automation simultaneously.

**Inventory and shops:** use Item Piles with its specific Black Flag adapter, or use Loot Parcels for simpler handouts. Test currency denominations, ownership and transfers in isolation. Keep only one Item Piles system integration enabled.

## System-specific operational candidates

| Priority | Module / official package | Source repository | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- | --- |
| Recommended | [Black Flag Token Bar](https://foundryvtt.com/packages/black-flag-token-bar) | [ghost00-Ricgames/black-flag-token-bar](https://github.com/ghost00-Ricgames/black-flag-token-bar) | 14.370 (manifest) | [1.2.2](https://github.com/ghost00-Ricgames/black-flag-token-bar/releases/tag/v1.2.2), released 2026-12-07; requires Black Flag 3.0.079+. GM party overview, native roll requests and condition controls. Source contains checks for v14.371 APIs and roll visibility; the verified field remains 14.370. Prefer this over a second party token bar. |
| Optional | [Black Flag Doom Panel](https://foundryvtt.com/packages/black-flag-doom-panel) | [ghost00-Ricgames/black-flag-doom-panel](https://github.com/ghost00-Ricgames/black-flag-doom-panel) | 14 (manifest) | [2.1.0](https://github.com/ghost00-Ricgames/black-flag-doom-panel/releases/tag/v2.1.0), released 2026-12-07; requires Black Flag 3.0.079+. Encounter Doom bank and optional expanded rules. Mock tests cover encounter CR, spending, recovery, separate combats and GM authority. The tests were inspected, not run; compare their expectations with the purchased rules. |
| Conditional | [Item Piles: Black Flag / Tales of the Valiant](https://foundryvtt.com/packages/item-piles-black-flag) | [jonmichaels/item-piles-black-flag](https://github.com/jonmichaels/item-piles-black-flag) | 14 | Release 0.1.3; requires Item Piles 3.2.7+, manifest verified with Item Piles 3.3.2 and Black Flag 3.0.075. Adds shops, loot and currency support. Limited integration-guard tests were found; currency conversion, stacking, permissions and transfers still require tests on 3.0.079. Conflicts with the integrated adapter in Black Flag Improvements. |
| Alternative | [Loot Parcels](https://foundryvtt.com/packages/loot-parcels) | [sweetrpg/lootparcels-foundryvtt](https://github.com/sweetrpg/lootparcels-foundryvtt) | 14 | Release 0.26.0 explicitly lists Black Flag support. Prepared journal-based loot handouts; simpler alternative when shops or persistent loot piles are unnecessary. Test item resolution and denomination handling. |

## Experimental combat and preparation tools

These packages have v14 declarations, but do not enter the recommended baseline merely for that reason.

| Priority | Module / official package | Source repository | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- | --- |
| Experimental | [Compendium Browser - Black Flag](https://foundryvtt.com/packages/compendium-browser-bf) | [jonmichaels/compendium-browser-bf](https://github.com/jonmichaels/compendium-browser-bf) | 14 | Release 1.1.0; manifest verified on system 3.0.0. Adds structured searches and filters for Black Flag documents. Evaluate only if native compendium browsing is insufficient; no dedicated automated tests located in the reviewed tree. |
| Experimental | [Damage Context Menu - Black Flag](https://foundryvtt.com/packages/bf-damage-menu) | [jonmichaels/bf-damage-menu](https://github.com/jonmichaels/bf-damage-menu) | 14 | Release 1.0.1. Manual chat-menu shortcuts call the native actor damage API. The source also accepts generic numeric rolls; accidental application or duplicate damage is possible if used alongside the native controls. No dedicated automated tests located. Prefer native damage handling. |
| Experimental | [Argon - Combat HUD (Black Flag)](https://foundryvtt.com/packages/enhancedcombathud-black-flag) | [jonmichaels/enhancedcombathud-black-flag](https://github.com/jonmichaels/enhancedcombathud-black-flag) | 14 | Release 1.2; manifest verified with system 3.0.075 and requires Argon Core 3.0.4+. Verify the current Argon Core major version, action buttons, activity resource consumption, spell circles and ownership before adoption. Keep only one action HUD. |
| Dependency | [Argon - Combat HUD (CORE)](https://foundryvtt.com/packages/enhancedcombathud) | [theripper93/enhancedcombathud](https://github.com/theripper93/enhancedcombathud) | 14 | The registry lists 6.0.9; the Black Flag adapter predates that major version. Do not assume compatibility. Install only after establishing a compatible core/adapter release pair in a disposable world. |

The three Jon Michaels combat/preparation projects above and the Item Piles adapter are community implementations. Their publisher discloses AI-assisted development for several packages. The source review is limited; no full audit or combined runtime validation was performed.

## Shared module choices and conflict policy

Start with the [shared catalog](FVTT-V14-MODULES-SHARED.md) for registry links, source repositories, compatibility evidence and details. The following table describes how to apply that catalog to Black Flag, without duplicating all of its entries.

| Workflow | Preferred choice | Compatibility and overlap notes |
| --- | --- | --- |
| Permissions and preparation | Ownership Viewer, Monk's Enhanced Journal, Pin Cushion, Baileywiki Mass Edit | General-purpose candidates. Check journal permissions, document edits, v14 scene levels and system-specific journal/shop support. |
| Turn management | Native tracker; Monk's Combat Details if needed | The shared module has a v14 declaration; no dedicated Black Flag integration was established in this review. Validate initiative, targeting and turn transitions. |
| Party rolls and conditions | Black Flag Token Bar | Prefer its native actor-roll calls over Monk's TokenBar or another party bar; do not assume other systems' roll adapters support Black Flag. |
| Token information | Sephral's Token Tooltips, if needed | No dedicated Black Flag preset was found in the reviewed presets file. Validate custom fields, Luck, HP and defenses, and test player visibility. Do not enable Health Estimate or a competing passive overlay. |
| Artwork and compendiums | Native art selection; Token Variant Art when validated | Follow the shared pending-validation policy. Use separate portrait, token and item collections. |
| Attacks, saves, damage, healing and effects | Black Flag native activities and actor APIs | Do not install Midi-QOL, DAE or D&D5e-specific premade libraries as if Black Flag were D&D5e. Do not add independent damage/concentration engines without an explicit Black Flag integration. |
| Loot and merchants | Native inventory; one Item Piles Black Flag adapter if needed | Loot Parcels is an alternative for straightforward distribution. Do not enable two Item Piles integrations. |
| Animations | Optional Sequencer/JB2A/Token Magic FX | Asset libraries and visual effects may be useful; no automatic Black Flag activity adapter is assumed. Avoid duplicating native effects or resource consumption. |

## Premium packages - separate from the operational stack

Official products are optional licensed content, not universal automation dependencies. Use the Foundry package page to reach the authorized distributor. Do not assume that access to the free system includes paid content. Check the release available to your account, especially when a package listing shows a v13-era version.

| Priority | Module / official package | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- |
| Content | [Tales of the Valiant Player's Guide](https://foundryvtt.com/packages/kp-tov-players-guide) | 14 | Reviewed listing includes 3.0.009 for v14+. Core character options, talents, lineages, spells and player-facing rules. |
| Content | [Tales of the Valiant Monster Vault](https://foundryvtt.com/packages/kp-tov-monster-vault) | 14.369 | Reviewed release 14.0.0. Licensed creature compendiums, artwork and optional Doom guidance. |
| On hold | [Tales of the Valiant Game Master's Guide](https://foundryvtt.com/packages/kp-tov-game-masters-guide) | 13 in reviewed listing | Release 13.0.0 in the reviewed registry. Useful GM rules, hazards, treasure and expanded Doom; confirm a current v14-compatible content release before purchasing for this stack. |
| On hold | [The Old Margreve](https://foundryvtt.com/packages/kp-tov-old-margreve) | 13 in reviewed listing | Release 13.0.5 in the reviewed registry. Campaign setting and level 1-10 adventure; listing may lag newer distribution. Verify v14 package compatibility and journal/scene migration first. |

## On hold and migration notes - not active recommendations

| Historical package | Source repository | Evidence / last verified | v14 action |
| --- | --- | --- | --- |
| [Black Flag Improvements](https://foundryvtt.com/packages/black-flag-improvements) | [RedPandaSweg/black-flag-improvements](https://github.com/RedPandaSweg/black-flag-improvements) | 1.4.7 / 13 | Adds macro/enchantment activities, weapon customization and an embedded Item Piles integration. Registry lists a v14 range, but the reviewed manifest is verified on 13, no dedicated automated tests or clear license file were located, and a GitHub latest release was not available. Re-evaluate only for a concrete missing feature. Never combine with Item Piles: Black Flag. |
| [Black Flag QOL](https://foundryvtt.com/packages/bf-qol) | [Niii989/bf-qol](https://github.com/Niii989/bf-qol) | 0.0.5 / 13; system verified 2.0.074 | Concentration and weapon-option automation. Hold pending v14 and system 3.x validation; check native behavior first. |
| [Token Action HUD Black Flag](https://foundryvtt.com/packages/token-action-hud-bf) | [Foundry-Workshop/token-action-hud-bf](https://github.com/Foundry-Workshop/token-action-hud-bf) | 0.1.1 / 12.331 | Hold; a newer Token Action HUD Core does not guarantee a working system adapter. Use native actions or evaluate the experimental Argon adapter instead. |
| [Kobold Press OGL Compendium (Black Flag)](https://foundryvtt.com/packages/koboldpressogl-bf) | Not confirmed | 0.32 / 13 | Unofficial automatic conversion; its author warns that item types and automation may be incorrect. Do not import it indiscriminately. Verify every record and its applicable license. |
| [Black Flag Content (old playtest)](https://foundryvtt.com/packages/black-flag-content) | Not confirmed | 0.0.2 / 11 | Exclude the obsolete playtest pack; use the current free reference compendiums or licensed content. |
| [Temporary Black Flag Content for D&D5e](https://foundryvtt.com/packages/black-flag-content-dnd5e) | Not confirmed | 0.0.4 / 10 | Exclude; intended for a historical D&D5e playtest, not the current Black Flag system. |

## System-specific smoke tests

- Start with a fresh world and the unmodified system. Create a PC and NPC; check lineage, heritage, talents, Luck, advancement and rest.
- Verify native attack, spell-circle, save, concentration, damage/healing and resistance workflows, including resource consumption and conditions.
- Add Token Bar and test GM requests, owner permissions, hidden targets, blind death saves and native condition handling from a player client.
- If Doom is used, compare encounter starting values, spending, recovery and expanded Doom to the applicable rules; test concurrent GM clients and independent combats.
- If Item Piles or Loot Parcels is enabled, verify denomination conversion, merchant prices, transfers, stacking and unauthorized access.
- If a combat HUD or extra damage menu is enabled, verify that each action, resource and damage application occurs exactly once.
- Install one licensed content package at a time; check document links, activities, journal permissions, scenes and imported assets.
- Save the exact compatible versions before upgrading. Keep the existing campaign and its backup separate from experiments.

Evidence reviewed: official Foundry package pages linked in the tables, associated source manifests, source trees and selected test files (in particular the Token Bar compatibility checks and Doom Panel mock smoke tests). No tests were executed in a live Foundry world. Public registry results may lag the underlying release records.
