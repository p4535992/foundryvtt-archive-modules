# Foundry VTT v14 - Warhammer Fantasy Roleplay 4e modules

Last reviewed: 2026-12-25.

Target reference stack: [Foundry VTT 14.371](https://foundryvtt.com/releases/14.371) with [Warhammer Fantasy Roleplay (wfrp4e)](https://foundryvtt.com/packages/wfrp4e) **10.2.1**. The current system listing covers 4th / 5th Edition; this catalog is for a **4th Edition campaign** only. Do not assume compatibility of fifth-edition rules, The Old World or other Warhammer game systems. This is a review baseline, not a tested or pinned installation.

This page contains 9 operational and homebrew entries, plus 16 separate premium content packages. Begin with the [shared v14 module catalog](FVTT-V14-MODULES-SHARED.md), then install only the content and tools needed for the campaign. See also [D&D5e](FVTT-V14-MODULES-DND5E.md), [PF2e](FVTT-V14-MODULES-PF2E.md) and [asset guidelines](FVTT-ASSET-GUIDELINES.md). See also the [Black Flag Roleplaying](FVTT-V14-MODULES-BLACK-FLAG.md) catalog.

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

**Lean/native:** install the free WFRP system, the licensed 4e core module if available, and the relevant official adventure. Keep native opposed tests, Success Levels, wounds, criticals, armour, weapon qualities, conditions, careers and advancement. Test either standard Advantage or the chosen optional Group Advantage rules. Up in Arms and Winds of Magic are optional supplements, not universal dependencies.

**GM preparation:** add Generators and Enemy Forge only if their workflows are useful. Use shared modules selectively: Ownership Viewer, Pin Cushion, Polyglot, audio/playlist tools and optional media indexing. For crafting, the publisher of Beaver's Crafting reports testing the combination 5.5.0 + Beaver's System Interface 2.7.1 with WFRP 10.2.1 and core 14.371. That is a publisher test, not a test of this entire stack.

**Additional automation:** choose at most one combat/action HUD. Prefer native money, trade and item workflows before adding Item Piles and its WFRP adapter. Check native night vision, conditions and critical tables before enabling replacements. Do not use the D&D5e Midi-QOL/DAE stack or PF2e-specific rules utilities.

## Premium packages — official rules and campaign supplements

| Priority | Module / official package | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- |
| Content | [Warhammer Fantasy Roleplay 4e - Core Module](https://foundryvtt.com/packages/wfrp4e-core) | 14 | Licensed 4e core rulebook content; selected snapshot 8.0.2. Required by some supplements. The free system can run without this paid content. |
| Content | [Middenheim: City of the White Wolf](https://foundryvtt.com/packages/wfrp4e-middenheim) | 14 | Official city sourcebook; useful for northern Empire campaigns. |
| Content | [Warhammer Fantasy Roleplay 4e - Starter Set](https://foundryvtt.com/packages/wfrp4e-starter-set) | 14 | Licensed beginner adventure, pregenerated characters and Ubersreik material. |
| Content | [Rough Nights & Hard Days](https://foundryvtt.com/packages/wfrp4e-rnhd) | 14 | Licensed collection of interlocking adventures. |
| Content | [Up in Arms](https://foundryvtt.com/packages/wfrp4e-up-in-arms) | 14 | Licensed combat and martial rules supplement; choose whether to use its optional combat and group Advantage rules. |
| Content | [Winds of Magic](https://foundryvtt.com/packages/wfrp4e-wom) | 14 | Licensed magic rules, careers and spell content; use the relevant edition's rules. |
| Content | [Archives of the Empire, Volume I](https://foundryvtt.com/packages/wfrp4e-archives1) | 14 | Licensed additional Old World lore and rules. |
| Content | [Archives of the Empire, Volume II](https://foundryvtt.com/packages/wfrp4e-archives2) | 14 | Licensed additional Old World lore and rules. |
| Content | [Archives of the Empire, Volume III](https://foundryvtt.com/packages/wfrp4e-archives3) | 14 | Licensed additional Old World lore and rules. |
| Content | [Dwarfs - official supplement](https://foundryvtt.com/packages/wfrp4e-dwarfs) | 14 | Licensed Dwarf-focused lore and rules; see package page for contents. |
| Content | [Deft Steps, Light Fingers](https://foundryvtt.com/packages/wfrp4e-dslf) | 14 | Licensed rogue-focused supplement; check the package's dependencies. |

These are licensed commercial content packages from the official ecosystem. Purchase or obtain access through the authorized distributor if required; the listing is not a download entitlement. Registry verification on v14 does not prove that every purchased supplement has been tested with system 10.2.1. Verify the exact premium release and dependencies, choose the 4e implementation, and test imports in a disposable world.


## Premium packages — The Enemy Within campaign order

| Priority | Module / official package | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- |
| Content | [1. Enemy in Shadows](https://foundryvtt.com/packages/wfrp4e-eis) | 14 | First volume of The Enemy Within. |
| Content | [2. Death on the Reik](https://foundryvtt.com/packages/wfrp4e-dotr) | 14 | Second volume of The Enemy Within. |
| Content | [3. Power Behind the Throne](https://foundryvtt.com/packages/wfrp4e-pbtt) | 14 | Third volume of The Enemy Within. |
| Content | [4. The Horned Rat](https://foundryvtt.com/packages/wfrp4e-horned-rat) | 14 | Fourth volume of The Enemy Within. |
| Content | [5. Empire in Ruins](https://foundryvtt.com/packages/wfrp4e-empire-ruins) | 14 | Fifth volume of The Enemy Within. |

Use the official adventure import workflow for the volumes you own; do not assume fan-made maps are necessary or compatible.

## System utilities and GM preparation

| Priority | Module / official package | Source repository | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- | --- |
| Optional | [WFRP4e Generators](https://foundryvtt.com/packages/wfrp4e-generators) | [Dentatum/wfrp4-generators](https://github.com/Dentatum/wfrp4-generators) | 14 | Version 2.2.0 is a selected snapshot; random generation for GM preparation. |
| Conditional | [WFRP4e Pursuits](https://foundryvtt.com/packages/wfrp4e-pursuits) | [Tiamanti/WFRP4e-Pursuits](https://github.com/Tiamanti/WFRP4e-Pursuits) | 14 | Simple/complex pursuit workflow in chat; complex pursuits require Up in Arms. Verify chosen chase rules. |
| Conditional | [WFRP4e Night Vision](https://foundryvtt.com/packages/wfrp4e-night-vision) | [TheFirst05/fvtt-wfrp4e-night-vision](https://github.com/TheFirst05/fvtt-wfrp4e-night-vision) | 14 | Night vision extension; start with native traits and detection, and check interaction with other vision modules. |
| Dependency | [Item Piles - Warhammer adapter](https://foundryvtt.com/packages/item-piles-warhammer) | [TomWa-Foundry-VTT-Workshop/item-piles-warhammer](https://github.com/TomWa-Foundry-VTT-Workshop/item-piles-warhammer) | 14 | WFRP currency and items adapter for Item Piles. Install only when the shared Item Piles workflow is explicitly chosen. |
| Optional | [Enemy Forge (WFRP4e NPC Templates)](https://foundryvtt.com/packages/wfrp4e-npc-templates) | [TomWa-Foundry-VTT-Workshop/wfrp4e-npc-templates](https://github.com/TomWa-Foundry-VTT-Workshop/wfrp4e-npc-templates) | 14 | Version 0.9.1 is a selected snapshot; publisher specifies WFRP 10+ and core v14. Source has validation, lint and tests; runtime not tested here. Full skill, talent and item content requires the licensed core module. |
| Optional | [Warhammer Battle HUD](https://foundryvtt.com/packages/warhammer-battle-hud) | [TomWa-Foundry-VTT-Workshop/warhammer-battle-hud](https://github.com/TomWa-Foundry-VTT-Workshop/warhammer-battle-hud) | 14 | Preferred candidate for a combat HUD; source has system adapters and automated tests, not run here. Choose one HUD and compare opposed tests, Advantage and native roll cards. |
| Alternative | [Token Action HUD WFRP4e](https://foundryvtt.com/packages/token-action-hud-wfrp4e) | [Foundry-Workshop/token-action-hud-wfrp4e](https://github.com/Foundry-Workshop/token-action-hud-wfrp4e) | 14.360 | Version 3.3.0 is a selected snapshot; requires compatible Token Action HUD Core. Check optional Up in Arms integration and avoid a second HUD. |

## Optional homebrew and rule variants

| Priority | Module / official package | Source repository | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- | --- |
| Conditional | [WFRP4e Unofficial Grimoire](https://foundryvtt.com/packages/wfrp4e-unofficial-grimoire) | [UBERWALD / Gitea](https://www.uberwald.me/gitea/public/wfrp4e-unofficial-grimoire) | 14 | Version 14.0.1 is a selected snapshot. Unofficial spells and careers; GM approval required, not official rules. |
| Conditional | [Artantares' Advanced Criticals](https://foundryvtt.com/packages/artantares-advanced-criticals) | [artptz/wfrp4e-advanced-criticals](https://github.com/artptz/wfrp4e-advanced-criticals) | 14 | Version 2.0.0 is a selected snapshot. Optional alternative critical table rules; do not combine with another critical replacement. |

## Migration notes - not active recommendations

| Historical package | Source repository | Evidence / last verified | v14 action |
| --- | --- | --- | --- |
| [Forien's Armoury](https://foundryvtt.com/packages/forien-armoury) | [Forien/foundryvtt-forien-armoury](https://github.com/Forien/foundryvtt-forien-armoury) | 13.342 | Hold until a compatible core/system release or credible runtime test exists. Use official and native item rules first. |
| [Enemy in Shadows fan maps](https://foundryvtt.com/packages/wfrp4e-eis-maps) | [LeRatierBretonnien/wfrp4e-eis-maps](https://gitlab.com/LeRatierBretonnien/wfrp4e-eis-maps) | 12 | Hold; verify walls, lights, scenes, notes and journal references before using on v14. |
| [Death on the Reik fan maps](https://foundryvtt.com/packages/wfrp4e-dotr-maps) | Not confirmed | 12 | Hold; prefer the licensed adventure scenes as a baseline. |
| [Power Behind the Throne fan maps](https://foundryvtt.com/packages/wfrp4e-pbth-maps) | Not confirmed | 12 | Hold; test imports in a disposable world before adopting. |
| [Italian localization](https://foundryvtt.com/packages/FoundryVTT-wfrp4e-it) | [riccisi/foundryvtt-wfrp4e-lang-it-it](https://gitlab.com/riccisi/foundryvtt-wfrp4e-lang-it-it) | No verified release in the reviewed registry listing | Do not assume v14/system 10 compatibility. Check current system translations and any maintained localization separately. |
| [Times Up](https://foundryvtt.com/packages/times-up) | [tposney/times-up](https://gitlab.com/tposney/times-up) | 13.351; maintainer announced no v14 release | Use core and system effect expiration. |
| [Active Token Effects](https://foundryvtt.com/packages/ATL) | [kandashi/Active-Token-Lighting](https://github.com/kandashi/Active-Token-Lighting) | 13 | Hold; use native vision/light and supported rules first. |

## System-specific smoke tests

- Test percentile characteristic and skill rolls, Success Levels, opposed rolls, difficulties and critical/fumble outcomes.
- Test attacks and defense, weapon qualities/flaws, armour, wounds, critical injuries and conditions.
- Verify the chosen Advantage rule, initiative, combat turns and player/GM permissions.
- Test casting, channeling, miscasts, corruption and mutation using the selected 4e rulebooks.
- Check career advancement, XP, encumbrance, inventory and currency conversions (crowns, shillings and pennies).
- Verify optional HUD actions match native rolls; check merchant and crafting workflows separately if enabled.
- Import the licensed adventure in a new disposable world and check scenes, walls, levels, journal links and player permissions.
- Back up world data and record the precise core, system, dependency and content versions before upgrading a live campaign.

See the [shared catalog](FVTT-V14-MODULES-SHARED.md) and [asset guidelines](FVTT-ASSET-GUIDELINES.md) for general validation and content preparation.
