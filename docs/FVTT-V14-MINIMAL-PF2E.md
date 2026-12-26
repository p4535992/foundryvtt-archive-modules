# Foundry VTT v14 - Pathfinder 2e minimal module profile

Catalog snapshot: 2026-12-25. Target: [Foundry VTT 14.371](https://foundryvtt.com/releases/14.371) and [Pathfinder 2e 8.7.2](https://foundryvtt.com/packages/pf2e).

[Full system catalog](FVTT-V14-MODULES-PF2E.md) · [Full shared catalog](FVTT-V14-MODULES-SHARED.md) · [Asset guidelines](FVTT-ASSET-GUIDELINES.md) · [Repository index](../README.md)

A curated, non-cosmetic shortlist focused on combat speed, useful automation, campaign management and high-value content. **17 entries, including 2 paid options.** This is a shortlist, not an enable-all preset or tested dependency lockfile.

Native PF2e first. Its rule elements, degrees of success, damage and conditions remain authoritative. Use the established Workbench, Toolbelt and Dailies suite selectively and add rule-specific automation only where it fills a real gap.

## Unified module selection

| Priority | Module / official package | Source repository | Access | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- | --- | --- |
| Recommended | [PF2e Workbench](https://foundryvtt.com/packages/xdy-pf2e-workbench) | [xdy/xdy-pf2e-workbench](https://github.com/xdy/xdy-pf2e-workbench) | Free / public | 14.365 | Combat reminders, roll workflow and automation helpers. Disable features already supplied by core or Toolbelt. |
| Recommended | [PF2e Toolbelt](https://foundryvtt.com/packages/pf2e-toolbelt) | [reonZ/pf2e-toolbelt](https://github.com/reonZ/pf2e-toolbelt) | Free / public | 14.371 | Consolidated utility and targeting workflows; choose non-overlapping features. |
| Recommended | [PF2e Dailies](https://foundryvtt.com/packages/pf2e-dailies) | [reonZ/pf2e-dailies](https://github.com/reonZ/pf2e-dailies) | Free / public | 14.371 | Automate daily preparations and supported class/resource routines; 4.24.1 is the reviewed V14.371 release. |
| Recommended | [PF2e Modifiers Matter](https://foundryvtt.com/packages/pf2e-modifiers-matter) | [shemetz/pf2e-modifiers-matter](https://github.com/shemetz/pf2e-modifiers-matter) | Free / public | 14 | Reveal which modifiers changed the outcome of a roll. |
| Recommended | [Monk's Enhanced Journal](https://foundryvtt.com/packages/monks-enhanced-journal) | [ironmonk108/monks-enhanced-journal](https://github.com/ironmonk108/monks-enhanced-journal) | Free / public | 14 | Campaign journals, quests, notes and tabs. Release 14.02; verify journal permissions and system-specific tools. |
| Recommended | [Sephral's Token Tooltips](https://foundryvtt.com/packages/sephrals-token-tooltips) | [Sephral/sephrals-token-tooltips](https://github.com/Sephral/sephrals-token-tooltips) | Free / public | 14.371 | Consolidated passive token/health information; use the PF2e preset and verify visibility. |
| Conditional | [PF2e Automations](https://foundryvtt.com/packages/pf2e-automations) | [reyzor1991/pf2e-automations](https://github.com/reyzor1991/pf2e-automations) | Free / public | 14.360 | Additional actions, feats and spell/condition automation. Verify PF2e 8.7.2 support and test Sync Rules on a clone before applying it to campaign actors/items. |
| Conditional | [PF2e HUD](https://foundryvtt.com/packages/pf2e-hud) | [reonZ/pf2e-hud](https://github.com/reonZ/pf2e-hud) | Free / public | 14.370 | Faster access to strikes, spells and actions. Disable redundant passive information when using Sephral's tooltips. |
| Conditional | [PF2e Ranged Combat](https://foundryvtt.com/packages/pf2e-ranged-combat) | [JDCalvert/FVTT-PF2e-Ranged-Combat](https://github.com/JDCalvert/FVTT-PF2e-Ranged-Combat) | Free / public | 14 | Automated loading, ammunition and reload routines only when the party needs them; verify native weapon behavior first. |
| Recommended | [Monk's Little Details](https://foundryvtt.com/packages/monks-little-details) | [ironmonk108/monks-little-details](https://github.com/ironmonk108/monks-little-details) | Free / public | 14 | General-purpose 14.01: quick status controls, token finding, release targets and sheet access. Keep native status definitions and disable cosmetic or overlapping features. |
| Recommended | [Monk's Combat Details](https://foundryvtt.com/packages/monks-combat-details) | [ironmonk108/monks-combat-details](https://github.com/ironmonk108/monks-combat-details) | Free / public | 14 | General-purpose 14.03: turn reminders, initiative readiness checks, combatant selection, tracker and round management, placeholders. Select only compatible functions; per-system testing is still required. |
| Preparation | [Pathmuncher](https://foundryvtt.com/packages/pathmuncher) | [MrPrimate/pathmuncher](https://github.com/MrPrimate/pathmuncher) | Free / public | 14 | Import authorized Pathbuilder data and validate the resulting character. |
| Optional | [Ownership Viewer](https://foundryvtt.com/packages/permission_viewer) | [mclemente/fvtt-ownership-viewer](https://github.com/mclemente/fvtt-ownership-viewer) | Free / public | 14 | Inspect ownership when preparing or diagnosing player access. |
| Preparation | [Baileywiki Mass Edit](https://foundryvtt.com/packages/multi-token-edit) | [Aedif/multi-token-edit](https://github.com/Aedif/multi-token-edit) | Free / public | 14.367 | Bulk scene editing and reusable presets; only enable when useful. |
| Preparation | [Pin Cushion](https://foundryvtt.com/packages/pin-cushion) | [p4535992/foundryvtt-pin-cushion](https://github.com/p4535992/foundryvtt-pin-cushion) | Free / public | 14 | Create linked map notes efficiently; keep native pins if sufficient. |
| Premium content | [Pathfinder Beginner Box](https://foundryvtt.com/packages/pf2e-beginner-box) | — | Paid | 14 | Ready-to-play official introduction; choose if teaching new players. |
| Premium content | [Pathfinder: Abomination Vaults](https://foundryvtt.com/packages/pf2e-abomination-vaults) | — | Paid | 14 | Official campaign with prepared actors, encounters, journals and maps; buy only if running it. |

**Priority:** Recommended = first-choice operational candidate; Conditional = enable only for a specific need; Dependency = install when required by the chosen feature; Optional / Preparation = add only when useful; Premium content = a licensed purchase for the campaign, not a required technical dependency. Paid tools and content are deliberately included in the same table. A dash in the source column means no public source link is established; use the official package page to access paid distribution. Public-source links do not certify every license.

Install the system first, then resolve mandatory dependencies declared by the exact installed manifests (for example [libWrapper](https://foundryvtt.com/packages/lib-wrapper) and [socketlib](https://foundryvtt.com/packages/socketlib) only when required). Do not install all conditional rows at once. No purely animated, cosmetic dice or effects-only modules are selected. If an optional tool requires a visual library that you do not want, omit that tool rather than bypassing mandatory dependencies.

## Compatibility and conflict policy

Monk's Little Details and Monk's Combat Details are complementary general-purpose utilities, not a second rules engine. Keep native PF2e conditions, damage and initiative authoritative. Avoid duplicates with Workbench, Toolbelt and PF2e HUD; do not treat 0 HP as automatic defeat without validating the system rules. Neither module declares a game-system restriction, but individual functions still need validation. Keep nonessential visual features off.

Use the native system as the rule engine and choose one helper for automatic damage, persistent damage and conditions. Prefer Workbench/Toolbelt over adding a second full combat controller. Native inventory and loot are sufficient for the minimum profile. No Midi-QOL/DAE. Paid adventures are campaign choices rather than rules-engine dependencies; the native system already supplies its rules compendiums.

[Token Variant Art](https://github.com/Aedif/TokenVariants) remains the preferred artwork mapper when V14 validation is established; use native art selection meanwhile.

## Quick acceptance test

Test a strike, critical, saving throw, damage, persistent damage, condition and daily preparation. Verify effects and resources apply once. If using the HUD, ranged-combat helper or Automations, test their actions on the exact current PF2e version.

Use a cloned world and the exact installed core, system and module versions. Core verification is a publisher declaration, not independent runtime certification. Most source links and version evidence are inherited from the full catalogs; the new journal and paid-tool entries were checked against their published manifests or listings. No runtime tests, purchases, settings imports or workflow executions were performed.
