# Foundry VTT v14 - D&D 5e minimal module profile

Catalog snapshot: 2026-12-25. Target: [Foundry VTT 14.371](https://foundryvtt.com/releases/14.371) and [D&D 5e 6.1.2](https://foundryvtt.com/packages/dnd5e).

[Full system catalog](FVTT-V14-MODULES-DND5E.md) · [Full shared catalog](FVTT-V14-MODULES-SHARED.md) · [Asset guidelines](FVTT-ASSET-GUIDELINES.md) · [Repository index](../README.md)

A curated, non-cosmetic shortlist focused on combat speed, useful automation, campaign management and high-value content. **21 entries, including 5 paid options.** This is a shortlist, not an enable-all preset or tested dependency lockfile.

Midi-QOL-first. Keep combat resolution with Midi-QOL and select complementary modules rather than stacking independent damage or reaction engines. Start with a native baseline, then enable the recommended rows and any required dependencies one at a time.

## Unified module selection

| Priority | Module / official package | Source repository | Access | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- | --- | --- |
| Recommended | [Midi Quality of Life Improvements](https://foundryvtt.com/packages/midi-qol) | [tposney/midi-qol](https://gitlab.com/tposney/midi-qol) | Free / public | 14.371 | Main attack, save, damage, effect and reaction automation. Reviewed 14.7.5 snapshot; the publisher declares 14.7.4+ supports D&D5e 6.1+. |
| Recommended | [Dynamic Active Effects](https://foundryvtt.com/packages/dae) | [tposney/dae](https://gitlab.com/tposney/dae) | Free / public | 14.371 | Advanced effect handling for the selected Midi-QOL automation stack. Use a matching v6-compatible release. |
| Dependency | [Nik's Foundry Tweaks](https://foundryvtt.com/packages/niks-foundry-tweaks) | [nschoenwald/niks-foundry-tweaks](https://github.com/nschoenwald/niks-foundry-tweaks) | Free / public | 14.371 | Required by Nik's DnD5e Tweaks; enable only useful core changes. |
| Recommended | [Nik's DnD5e Tweaks](https://foundryvtt.com/packages/niks-dnd5e-tweaks) | [nschoenwald/niks-dnd5e-tweaks](https://github.com/nschoenwald/niks-dnd5e-tweaks) | Free / public | 14.371 | Complementary rules and workflow automation; author explicitly states matching features step aside when Midi-QOL owns them. |
| Recommended | [Monk's Little Details](https://foundryvtt.com/packages/monks-little-details) | [ironmonk108/monks-little-details](https://github.com/ironmonk108/monks-little-details) | Free / public | 14 | General-purpose 14.01: quick status controls, token finding, release targets and sheet access. Keep native status definitions and disable cosmetic or overlapping features. |
| Recommended | [Monk's Combat Details](https://foundryvtt.com/packages/monks-combat-details) | [ironmonk108/monks-combat-details](https://github.com/ironmonk108/monks-combat-details) | Free / public | 14 | General-purpose 14.03: turn reminders, initiative readiness checks, combatant selection, tracker and round management, placeholders. Select only compatible functions; per-system testing is still required. |
| Recommended | [Cauldron of Plentiful Resources (Chris's Premades)](https://foundryvtt.com/packages/chris-premades) | [chrisk123999/chris-premades](https://github.com/chrisk123999/chris-premades) | Free / public | 14 | Cauldron: automate spells, items and class features using Midi-QOL and DAE. The publisher lists animations as optional integrations; keep those disabled. |
| Recommended | [Monk's Enhanced Journal](https://foundryvtt.com/packages/monks-enhanced-journal) | [ironmonk108/monks-enhanced-journal](https://github.com/ironmonk108/monks-enhanced-journal) | Free / public | 14 | Campaign journals, quests, notes and tabs. Release 14.02; verify journal permissions and system-specific tools. |
| Recommended | [Sephral's Token Tooltips](https://foundryvtt.com/packages/sephrals-token-tooltips) | [Sephral/sephrals-token-tooltips](https://github.com/Sephral/sephrals-token-tooltips) | Free / public | 14.371 | Health and hover information in one tool; verify enemy data is not revealed. |
| Conditional | [Gambit's Premades](https://foundryvtt.com/packages/gambits-premades) | [gambit07/gambits-premades](https://github.com/gambit07/gambits-premades) | Free / public | 14 | Additional Midi-QOL/DAE item and reaction automation. Add only where Cauldron lacks the desired implementation; never assign two premades to one item. |
| Conditional | [Rest Recovery for 5e](https://foundryvtt.com/packages/rest-recovery) | [roth-michael/FoundryVTT-RestRecovery](https://github.com/roth-michael/FoundryVTT-RestRecovery) | Free / public | 14.371 | Automate campaign-specific rest and recovery rules only where native recovery is insufficient. |
| Conditional | [Item Piles](https://foundryvtt.com/packages/item-piles) | [fantasycalendar/FoundryVTT-ItemPiles](https://github.com/fantasycalendar/FoundryVTT-ItemPiles) | Free / public | 14 | Loot, merchants and inventory automation; use one shop/loot engine, not overlapping journal shop automations. |
| Dependency | [Item Piles D&D5e](https://foundryvtt.com/packages/itempilesdnd5e) | [fantasycalendar/FoundryVTT-ItemPilesDND5e](https://github.com/fantasycalendar/FoundryVTT-ItemPilesDND5e) | Free / public | 14 | Matching D&D5e adapter, only required when using Item Piles. |
| Conditional | [Volumetric Templates](https://foundryvtt.com/packages/levelsvolumetrictemplates) | — | Paid | 14 | Paid 4.0.9; 3D area measurement/targeting, explicitly Midi-QOL-compatible. Only if native templates are insufficient; avoid duplicate target selection. |
| Conditional | [Mindful Encounters](https://foundryvtt.com/packages/mindful-encounters) | — | Paid | 14 | Paid 1.3.7; structured exploration turns, movement budgets and dungeon time. Use only if your campaign needs it, separate from combat initiative and native timekeeping. |
| Optional | [Ownership Viewer](https://foundryvtt.com/packages/permission_viewer) | [mclemente/fvtt-ownership-viewer](https://github.com/mclemente/fvtt-ownership-viewer) | Free / public | 14 | Inspect ownership when preparing or diagnosing player access. |
| Preparation | [Baileywiki Mass Edit](https://foundryvtt.com/packages/multi-token-edit) | [Aedif/multi-token-edit](https://github.com/Aedif/multi-token-edit) | Free / public | 14.367 | Bulk scene editing and reusable presets; only enable when useful. |
| Preparation | [Pin Cushion](https://foundryvtt.com/packages/pin-cushion) | [p4535992/foundryvtt-pin-cushion](https://github.com/p4535992/foundryvtt-pin-cushion) | Free / public | 14 | Create linked map notes efficiently; keep native pins if sufficient. |
| Premium content | [Player's Handbook (2024)](https://foundryvtt.com/packages/dnd-players-handbook) | — | Paid | 14 | Official 2024 character options and spells; ready-to-use records reduce preparation. Choose only the edition played. |
| Premium content | [Monster Manual (2024)](https://foundryvtt.com/packages/dnd-monster-manual) | — | Paid | 14 | Official 2024 NPC stat blocks and creature abilities; useful for faster encounter preparation. |
| Premium content | [Dungeon Master's Guide (2024)](https://foundryvtt.com/packages/dnd-dungeon-masters-guide) | — | Paid | 14 | Official 2024 GM rules and items, maps and campaign resources; optional purchase. |

**Priority:** Recommended = first-choice operational candidate; Conditional = enable only for a specific need; Dependency = install when required by the chosen feature; Optional / Preparation = add only when useful; Premium content = a licensed purchase for the campaign, not a required technical dependency. Paid tools and content are deliberately included in the same table. A dash in the source column means no public source link is established; use the official package page to access paid distribution. Public-source links do not certify every license.

Install the system first, then resolve mandatory dependencies declared by the exact installed manifests (for example [libWrapper](https://foundryvtt.com/packages/lib-wrapper) and [socketlib](https://foundryvtt.com/packages/socketlib) only when required). Do not install all conditional rows at once. No purely animated, cosmetic dice or effects-only modules are selected. If an optional tool requires a visual library that you do not want, omit that tool rather than bypassing mandatory dependencies.

## Compatibility and conflict policy

Monk's Little Details and Monk's Combat Details are complementary general-purpose utilities, not a second rules engine. Keep Midi-QOL in charge of combat resolution and conditions. Coordinate target clearing/restoration, initiative and defeated-status handling with Nik's Tweaks; do not enable competing automation. Neither module declares a game-system restriction, but individual functions still need validation. Keep nonessential visual features off.

Prefer Cauldron as the first premade library and add Gambit's only for distinct item automation. Paid NPC-autopilot products are not recommended merely because they advertise Midi-QOL flanking: full attack/damage/reaction compatibility must be established. For 3D templates keep one owner of auto-targeting. Test journals and shopping features before enabling a second commerce workflow.

[Token Variant Art](https://github.com/Aedif/TokenVariants) remains the preferred artwork mapper when V14 validation is established; use native art selection meanwhile.

## Quick acceptance test

Test attack, save, damage/healing, concentration, reaction, legendary action or turn transition, and one item-resource expenditure. Run a premade and verify it resolves exactly once. Check enemy information, journal permissions and the target selection for a spell.

Use a cloned world and the exact installed core, system and module versions. Core verification is a publisher declaration, not independent runtime certification. Most source links and version evidence are inherited from the full catalogs; the new journal and paid-tool entries were checked against their published manifests or listings. No runtime tests, purchases, settings imports or workflow executions were performed.
