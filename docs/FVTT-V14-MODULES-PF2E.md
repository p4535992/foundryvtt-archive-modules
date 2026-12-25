# Foundry VTT v14 - Pathfinder 2e modules

Last reviewed: 2026-12-25.

Target reference stack: Foundry VTT **14.371** with [Pathfinder Second Edition (pf2e)](https://foundryvtt.com/packages/pf2e) **8.7.2**. The system's official package listing declares 14.371 as the minimum and verified core build for that release. This is a review baseline, not a tested or pinned installation.

This page contains 23 PF2e-specific non-premium entries, plus 5 premium packages. Start with the [shared v14 module catalog](FVTT-V14-MODULES-SHARED.md) and enable only the system additions you need. Other systems have separate [D&D5e](FVTT-V14-MODULES-DND5E.md) and [Warhammer Fantasy Roleplay 4e](FVTT-V14-MODULES-WFRP4E.md) catalogs. See also the [Black Flag Roleplaying](FVTT-V14-MODULES-BLACK-FLAG.md) catalog.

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

**Lean/native:** the PF2e system already implements many rules and automation features. Start with the unmodified system, then selectively add Workbench, Toolbelt, Dailies and Modifiers Matter if their current features suit your table; none is a mandatory bundle. Add PF2e HUD only if a separate action interface is useful.

**Extended automation:** add PF2e Automations, PF2e Macros and other specific utilities only after checking for overlap with native rule elements, party/exploration tools, Workbench and Toolbelt. Use a single animation workflow. Treat adventures, map packs and companion content as optional additions rather than dependencies. Do not use D&D5e's Midi-QOL/DAE stack; PF2e already provides a rule-element and condition workflow.

## Core quality of life

| Priority | Module / official package | Source repository | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- | --- |
| Recommended | [PF2e Workbench](https://foundryvtt.com/packages/xdy-pf2e-workbench) | [xdy/xdy-pf2e-workbench](https://github.com/xdy/xdy-pf2e-workbench) | 14.365 | Version 7.7.6 is a selected snapshot. Check which features are now native and which overlap Toolbelt. |
| Recommended | [PF2e Toolbelt](https://foundryvtt.com/packages/pf2e-toolbelt) | [reonZ/pf2e-toolbelt](https://github.com/reonZ/pf2e-toolbelt) | 14.371 | Version 3.62.2 is a selected snapshot. Consolidated utilities, including successors to several retired standalone packages; enable only the needed features. |
| Recommended | [PF2e Dailies](https://foundryvtt.com/packages/pf2e-dailies) | [reonZ/pf2e-dailies](https://github.com/reonZ/pf2e-dailies) | 14.371 | Version 4.24.1 is a selected snapshot. Daily preparations and supported resource routines; verify the actor's options. |
| Recommended | [PF2e Modifiers Matter](https://foundryvtt.com/packages/pf2e-modifiers-matter) | [shemetz/pf2e-modifiers-matter](https://github.com/shemetz/pf2e-modifiers-matter) | 14 | Highlight modifiers that change check outcomes. |
| Optional | [PF2e HUD](https://foundryvtt.com/packages/pf2e-hud) | [reonZ/pf2e-hud](https://github.com/reonZ/pf2e-hud) | 14.370 | Version 2.57.1 is a selected snapshot. Actor action controls; choose this over legacy HUD adapters unless another compatible interface is required. For passive token information prefer Sephral's Token Tooltips from the shared catalog; disable overlapping HUD displays. |
| Optional | [PF2e Dorako UI](https://foundryvtt.com/packages/pf2e-dorako-ui) | [Dorako/pf2e-Dorako-UI](https://github.com/Dorako/pf2e-Dorako-UI) | 14 | Interface theme; test together with HUDs and other visual modifications. |

## Combat and rules

| Priority | Module / official package | Source repository | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- | --- |
| Conditional | [PF2e Automations](https://foundryvtt.com/packages/pf2e-automations) | [reyzor1991/pf2e-automations](https://github.com/reyzor1991/pf2e-automations) | 14.360 | Additional action, feat and spell automation; successor to Action Support. Test overlaps with core and Workbench. |
| Optional | [PF2e Macros](https://foundryvtt.com/packages/pf2e-macros) | [reyzor1991/pf2e-macros](https://github.com/reyzor1991/pf2e-macros) | 14.361 | Macros for complex actions and exploration; another successor to Action Support. |
| Optional | [PF2e Utility Buttons](https://foundryvtt.com/packages/pf2e-flatcheck-helper) | [oWave/pf2e-flatcheck-helper](https://github.com/oWave/pf2e-flatcheck-helper) | 14 | Flat checks, delay and other utility controls. |
| Optional | [PF2e Hands Management (Reminder)](https://foundryvtt.com/packages/pf2e-notification) | [reyzor1991/foundry-vtt-pf2e-notification](https://github.com/reyzor1991/foundry-vtt-pf2e-notification) | 14.360 | Reminders about occupied hands. |
| Optional | [PF2e Ranged Combat](https://foundryvtt.com/packages/pf2e-ranged-combat) | [JDCalvert/FVTT-PF2e-Ranged-Combat](https://github.com/JDCalvert/FVTT-PF2e-Ranged-Combat) | 14 | Additional ranged weapon and reload automation; verify against current system mechanics. |
| Optional | [PF2e Extempore Effects](https://foundryvtt.com/packages/pf2e-extempore-effects) | [shemetz/pf2e-extempore-effects](https://github.com/shemetz/pf2e-extempore-effects) | 14 | Create temporary effects from chat items for cases not automated by the system. |

## GM preparation

| Priority | Module / official package | Source repository | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- | --- |
| Recommended | [PF2e See Simple Scale Statistics](https://foundryvtt.com/packages/pf2e-see-simple-scale-statistics) | [shemetz/pf2e-see-simple-scale-statistics](https://github.com/shemetz/pf2e-see-simple-scale-statistics) | 14 | Compare NPC statistics against creature-building benchmarks. |
| Optional | [PF2e Companion Compendia](https://foundryvtt.com/packages/pf2e-animal-companions) | [TikaelSol/PF2e-Animal-Companions](https://github.com/TikaelSol/PF2e-Animal-Companions) | 14 | Build animal and construct companions and summoner eidolons. |
| Optional | [Kris's Compendium of Trade Goods - PF2e](https://foundryvtt.com/packages/kctg-2e) | [kristkos/KCTG-2e](https://github.com/kristkos/KCTG-2e) | 14 | System-specific trade goods; successor to the discontinued common package. |
| Experimental | [PF2e Cinematic Merchant](https://foundryvtt.com/packages/pf2e-cinematic-merchant) | [Iceman1991/Foundry-PF2-Merchant](https://github.com/Iceman1991/Foundry-PF2-Merchant) | 14 | Alternative merchant presentation using native loot/merchant actors. Publisher lists PF2e 6+; test 8.7.2 and avoid competing inventory workflows. |

## Character creation and imports

| Priority | Module / official package | Source repository | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- | --- |
| Optional | [Pathmuncher](https://foundryvtt.com/packages/pathmuncher) | [MrPrimate/pathmuncher](https://github.com/MrPrimate/pathmuncher) | 14 | Version 2.1.0 is a selected snapshot. Import authorized Pathbuilder character data; dual-class characters are not supported per publisher. Verify feats, ancestry, spells and equipment. |
| Experimental | [Wayfinder](https://foundryvtt.com/packages/wayfinder-pf2e) | [bestlux/wayfinder](https://github.com/bestlux/wayfinder) | 14.367 | Early-access character-building workflow. Evaluate on disposable actors, check exact PF2e support, and avoid competing builders. |

## Animations

| Priority | Module / official package | Source repository | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- | --- |
| Conditional | [PF2e Animation Macros](https://foundryvtt.com/packages/pf2e-jb2a-macros) | [MrVauxs/pf2e-jb2a-macros](https://github.com/MrVauxs/pf2e-jb2a-macros) | 14 | PF2e animations; check asset/Sequencer dependencies and avoid duplicate playback. |

## Adventure-specific content

| Priority | Module / official package | Source repository | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- | --- |
| Content | [PF2e - Kingdom Building, Camping & Weather](https://foundryvtt.com/packages/pf2e-kingmaker-tools) | [BernhardPosselt/pf2e-kingmaker-tools](https://github.com/BernhardPosselt/pf2e-kingmaker-tools) | 14 | Kingmaker campaign utilities; install only when relevant. |
| Content | [Pathfinder - Kingmaker Map Remake (Unofficial)](https://foundryvtt.com/packages/pf2e-kingmaker-map-remake) | [BernhardPosselt/pf2e-kingmaker-map-remake](https://github.com/BernhardPosselt/pf2e-kingmaker-map-remake) | 14 | Kingmaker map collection; review its license and use only for the relevant campaign. |
| Content | [Abomination Vaults Add-ons](https://foundryvtt.com/packages/abomination-vaults-addons) | [ChasarooniZ/Abomination-Vault-Addons](https://github.com/ChasarooniZ/Abomination-Vault-Addons) | 14 | Optional additions for the PF2e adventure; check the base adventure, prerequisites and exact package release. |
| Conditional | [V&K Kingdom Turn Helper](https://foundryvtt.com/packages/vk-kingdom-turn-helper) | [cmarmor87/vk-kingdom-turn-helper](https://github.com/cmarmor87/vk-kingdom-turn-helper) | 14 | Optional extension for Kingmaker Tools; evaluate campaign house rules and overlap with other kingdom automation. |

## Premium packages — separate from the operational stack

| Priority | Module / official package | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- |
| Content | [Pathfinder: Kingmaker](https://foundryvtt.com/packages/pf2e-kingmaker) | 14 | Licensed official adventure implementation; selected snapshot 2.4.0 requires core 14.361+. Verify the purchased package and current PF2e support before migration. |
| Content | [Pathfinder Beginner Box](https://foundryvtt.com/packages/pf2e-beginner-box) | 14 | Official introductory adventure and teaching materials. |
| Content | [Pathfinder: Abomination Vaults](https://foundryvtt.com/packages/pf2e-abomination-vaults) | 14 | Official complete adventure path; optional purchase. |
| Content | [Pathfinder Tokens: Monster Core](https://foundryvtt.com/packages/pf2e-tokens-monster-core) | 14 | Official portrait and token art, not rules automation. |
| Content | [Pathfinder Tokens: Monster Core 2](https://foundryvtt.com/packages/pf2e-tokens-monster-core-2) | 14 | Additional official creature art. |

Paid packages are optional purchases, not automation dependencies. Verify the licensed release and system requirements before installing. Core verification is a publisher declaration, not a runtime test.

## Migration notes - not active recommendations

| Historical package | Source repository | Evidence / last verified | v14 action |
| --- | --- | --- | --- |
| [PF2e Action Support](https://foundryvtt.com/packages/pf2e-action-support) | [reyzor1991/foundry-vtt-pf2e-action-support](https://github.com/reyzor1991/foundry-vtt-pf2e-action-support) | 11; explicitly superseded | Use [PF2e Automations](https://foundryvtt.com/packages/pf2e-automations) and/or [PF2e Macros](https://foundryvtt.com/packages/pf2e-macros). |
| [PF2e Effect Description](https://foundryvtt.com/packages/pf2e-effect-description) | [reonZ/pf2e-effect-description](https://github.com/reonZ/pf2e-effect-description) | 11; retired | Use the maintained [PF2e Toolbelt](https://foundryvtt.com/packages/pf2e-toolbelt). |
| [PF2e Giveth](https://foundryvtt.com/packages/pf2e-giveth) | [reonZ/pf2e-giveth](https://github.com/reonZ/pf2e-giveth) | 11; retired | Use Toolbelt. |
| [PF2e Automatic Rune Progression](https://foundryvtt.com/packages/pf2e-arp) | [reonZ/pf2e-arp](https://github.com/reonZ/pf2e-arp) | 11; retired | Use Toolbelt and confirm interaction with native variant rules. |
| [PF2e Interactive Token Tooltip](https://foundryvtt.com/packages/pf2e-token-hud) | [reonZ/pf2e-token-hud](https://github.com/reonZ/pf2e-token-hud) | 12.327; unmaintained | Prefer [Sephral's Token Tooltips](https://foundryvtt.com/packages/sephrals-token-tooltips) for passive hover information; use PF2e HUD only for distinct action controls. Avoid overlapping displays. |
| [Token Action HUD Pathfinder 2](https://foundryvtt.com/packages/token-action-hud-pf2e) | [Larkinabout/fvtt-token-action-hud-pf2e](https://github.com/Larkinabout/fvtt-token-action-hud-pf2e) | 13.345; max 13.999 | Do not install the older system adapter just because its core library has a newer release; use PF2e HUD instead. |
| [PF2e Exploration Activities](https://foundryvtt.com/packages/pf2e-exploration-activities) | [IcyLemonZ/pf2e-exploration-activities](https://github.com/IcyLemonZ/pf2e-exploration-activities) | 10 | Review the native party/exploration tools and current PF2e Macros. |
| [PF2e Exploration Effects](https://foundryvtt.com/packages/pf2e-exploration-effects) | [silvative/pf2e-exploration-effects](https://github.com/silvative/pf2e-exploration-effects) | Older package documents v11 | Hold pending a current v14 verification; review system effects. |
| [PF2e Token Markers](https://foundryvtt.com/packages/pf2e-color-effects) | [InfamousSky/pf2e-color-effects](https://gitlab.com/InfamousSky/pf2e-color-effects) | 11 | Hold; evaluate native effect markers. |
| [PF2e Target Damage](https://foundryvtt.com/packages/pf2e-target-damage) | [MrVauxs/PF2e-Target-Damage](https://github.com/MrVauxs/PF2e-Target-Damage) | 11 | Hold; use current native damage workflow first. |
| [PF2e Staves](https://foundryvtt.com/packages/pf2e-staves) | [jessev14/pf2e-staves](https://github.com/jessev14/pf2e-staves) | 10 | Review Dailies and native staff support before enabling old scripts. |
| [Pathfinder 2e Bardic Inspiration](https://foundryvtt.com/packages/pf2e-bardic-inspiration) | [excalibeur/pf2e-bardic-inspiration](https://github.com/excalibeur/pf2e-bardic-inspiration) | 11.315 | Hold; use current remaster actions and effects. |
| [PF2e Magaambya](https://foundryvtt.com/packages/pf2e-magaambya) | [MrVauxs/pf2e-magaambya](https://github.com/MrVauxs/pf2e-magaambya) | 11 | Hold pending an updated campaign package. |
| [PF2e Heroic Crafting Automation](https://foundryvtt.com/packages/pf2e-heroic-crafting-automation) | [Cerapter/pf2e-heroic-crafting-automation](https://github.com/Cerapter/pf2e-heroic-crafting-automation) | 13 | Hold; verify both the supplement and automation releases. |
| [PF2e Darth & Drow's Brewery](https://foundryvtt.com/packages/pf2e-darth-and-drow) | [yoshisman8/pf2e_darth_and_drow](https://github.com/yoshisman8/pf2e_darth_and_drow) | 11 | Hold; review current homebrew compatibility. |
| [Kris's Compendium of Trade Goods (common)](https://foundryvtt.com/packages/kctg-common) | [kristkos/kctg-common](https://github.com/kristkos/kctg-common) | 12.324; discontinued | Use the separate PF2e edition. |
| [PF2e Stances](https://foundryvtt.com/packages/pf2e-stances) | [reonZ/pf2e-stances](https://github.com/reonZ/pf2e-stances) | Older v11 package; functionality absorbed into Toolbelt | Prefer native actions and the maintained Toolbelt feature if needed. |
| [Beaver's Crafting Module](https://foundryvtt.com/packages/beavers-crafting) | [AngryBeaver/beavers-crafting](https://github.com/AngryBeaver/beavers-crafting) | Core v14; publisher's 2026-12-22 test matrix lists PF2e 7.12.2 on core 13.351 | Hold for PF2e 8.7.2 until a current system test is confirmed. Use native crafting first. |

PF2e Encounter Builder is excluded pending correction and tests of hazard XP: the reviewed calculator treated simple hazards as creatures and complex hazards as creatures four levels higher. PF2e Ratings is outside the operational selection because external community ratings are not necessary for play.

The previous inventory also listed drag-ruler integrations, variant rules, localized packages and additional adventure/map packs. These are not treated as v14-ready without a checked current release; evaluate the native ruler and current system options first. This is not a blanket claim that unlisted packages are abandoned.

## System-specific smoke tests

- Test PC and NPC sheets, strikes, degrees of success, damage application, saves and persistent damage.
- Test daily preparation, spell resources, hands, ammunition, exploration activity and party visibility.
- Test status/circumstance modifiers, rule elements, temporary effects and companion creation.
- Verify that native automation and added utilities do not apply the same effect or damage twice.
- Import a map or adventure into a separate test world, checking journal links and levels.

See the [shared catalog](FVTT-V14-MODULES-SHARED.md) for the general validation procedure and the [asset guidelines](FVTT-ASSET-GUIDELINES.md) for media preparation.
