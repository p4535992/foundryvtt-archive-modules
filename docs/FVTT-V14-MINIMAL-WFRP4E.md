# Foundry VTT v14 - Warhammer Fantasy Roleplay 4e minimal module profile

Catalog snapshot: 2026-12-25. Target: [Foundry VTT 14.371](https://foundryvtt.com/releases/14.371) and [Warhammer Fantasy Roleplay 4e 10.2.1](https://foundryvtt.com/packages/wfrp4e).

[Full system catalog](FVTT-V14-MODULES-WFRP4E.md) · [Full shared catalog](FVTT-V14-MODULES-SHARED.md) · [Asset guidelines](FVTT-ASSET-GUIDELINES.md) · [Repository index](../README.md)

A curated, non-cosmetic shortlist focused on combat speed, useful automation, campaign management and high-value content. **15 entries, including 3 paid options.** This is a shortlist, not an enable-all preset or tested dependency lockfile.

Native WFRP4e combat rules plus a practical action HUD. Preserve opposed tests, Success Levels, armour, wounds, criticals and the chosen Advantage rules rather than replacing them with generic automation.

## Unified module selection

| Priority | Module / official package | Source repository | Access | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- | --- | --- |
| Recommended | [Warhammer Battle HUD](https://foundryvtt.com/packages/warhammer-battle-hud) | [TomWa-Foundry-VTT-Workshop/warhammer-battle-hud](https://github.com/TomWa-Foundry-VTT-Workshop/warhammer-battle-hud) | Free / public | 14 | TomWa's system-aware action HUD uses native sheet calls for attacks, spells, skills, conditions and Advantage. Verify the 4e mode; use only one action HUD. |
| Recommended | [Monk's Enhanced Journal](https://foundryvtt.com/packages/monks-enhanced-journal) | [ironmonk108/monks-enhanced-journal](https://github.com/ironmonk108/monks-enhanced-journal) | Free / public | 14 | Campaign journals, quests, notes and tabs. Release 14.02; verify journal permissions and system-specific tools. |
| Recommended | [Monk's Little Details](https://foundryvtt.com/packages/monks-little-details) | [ironmonk108/monks-little-details](https://github.com/ironmonk108/monks-little-details) | Free / public | 14 | General-purpose 14.01: quick status controls, token finding, release targets and sheet access. Keep native status definitions and disable cosmetic or overlapping features. |
| Recommended | [Monk's Combat Details](https://foundryvtt.com/packages/monks-combat-details) | [ironmonk108/monks-combat-details](https://github.com/ironmonk108/monks-combat-details) | Free / public | 14 | General-purpose 14.03: turn reminders, initiative readiness checks, combatant selection, tracker and round management, placeholders. Select only compatible functions; per-system testing is still required. |
| Conditional | [Sephral's Token Tooltips](https://foundryvtt.com/packages/sephrals-token-tooltips) | [Sephral/sephrals-token-tooltips](https://github.com/Sephral/sephrals-token-tooltips) | Free / public | 14.371 | Generic/custom WFRP fields; test wounds, defenses and GM-only visibility before use. |
| Conditional | [WFRP4e Pursuits](https://foundryvtt.com/packages/wfrp4e-pursuits) | [Tiamanti/WFRP4e-Pursuits](https://github.com/Tiamanti/WFRP4e-Pursuits) | Free / public | 14 | Chase procedures only for campaigns using the relevant rules. Test with Up in Arms when required. |
| Conditional | [Item Piles](https://foundryvtt.com/packages/item-piles) | [fantasycalendar/FoundryVTT-ItemPiles](https://github.com/fantasycalendar/FoundryVTT-ItemPiles) | Free / public | 14 | Loot, merchants and inventory automation; use one shop/loot engine, not overlapping journal shop automations. |
| Dependency | [Item Piles - Warhammer adapter](https://foundryvtt.com/packages/item-piles-warhammer) | [TomWa-Foundry-VTT-Workshop/item-piles-warhammer](https://github.com/TomWa-Foundry-VTT-Workshop/item-piles-warhammer) | Free / public | 14 | Matching WFRP currency/item adapter; validate transfers and conversions. |
| Preparation | [Enemy Forge (WFRP4e NPC Templates)](https://foundryvtt.com/packages/wfrp4e-npc-templates) | [TomWa-Foundry-VTT-Workshop/wfrp4e-npc-templates](https://github.com/TomWa-Foundry-VTT-Workshop/wfrp4e-npc-templates) | Free / public | 14 | Enemy Forge for NPC generation; source contains validation/lint/tests. Full talent and item data requires licensed core content. |
| Optional | [Ownership Viewer](https://foundryvtt.com/packages/permission_viewer) | [mclemente/fvtt-ownership-viewer](https://github.com/mclemente/fvtt-ownership-viewer) | Free / public | 14 | Inspect ownership when preparing or diagnosing player access. |
| Preparation | [Baileywiki Mass Edit](https://foundryvtt.com/packages/multi-token-edit) | [Aedif/multi-token-edit](https://github.com/Aedif/multi-token-edit) | Free / public | 14.367 | Bulk scene editing and reusable presets; only enable when useful. |
| Preparation | [Pin Cushion](https://foundryvtt.com/packages/pin-cushion) | [p4535992/foundryvtt-pin-cushion](https://github.com/p4535992/foundryvtt-pin-cushion) | Free / public | 14 | Create linked map notes efficiently; keep native pins if sufficient. |
| Premium content | [Warhammer Fantasy Roleplay 4e - Core Module](https://foundryvtt.com/packages/wfrp4e-core) | — | Paid | 14 | First content purchase to consider: licensed 4e careers, skills, talents, items and rules; useful for native automation and NPC preparation. |
| Premium content | [Up in Arms](https://foundryvtt.com/packages/wfrp4e-up-in-arms) | — | Paid | 14 | Optional combat and equipment supplement; choose only if using its rules, including the applicable Advantage variant. |
| Premium content | [Winds of Magic](https://foundryvtt.com/packages/wfrp4e-wom) | — | Paid | 14 | Magic careers, spells and rules if needed for the campaign. |

**Priority:** Recommended = first-choice operational candidate; Conditional = enable only for a specific need; Dependency = install when required by the chosen feature; Optional / Preparation = add only when useful; Premium content = a licensed purchase for the campaign, not a required technical dependency. Paid tools and content are deliberately included in the same table. A dash in the source column means no public source link is established; use the official package page to access paid distribution. Public-source links do not certify every license.

Install the system first, then resolve mandatory dependencies declared by the exact installed manifests (for example [libWrapper](https://foundryvtt.com/packages/lib-wrapper) and [socketlib](https://foundryvtt.com/packages/socketlib) only when required). Do not install all conditional rows at once. No purely animated, cosmetic dice or effects-only modules are selected. If an optional tool requires a visual library that you do not want, omit that tool rather than bypassing mandatory dependencies.

## Compatibility and conflict policy

Monk's Little Details and Monk's Combat Details are complementary general-purpose utilities, not a second rules engine. Preserve native opposed tests, wounds, criticals and Advantage. Verify defeated-status handling and initiative; avoid duplicate condition controls with Warhammer Battle HUD. Neither module declares a game-system restriction, but individual functions still need validation. Keep nonessential visual features off.

The system itself handles most combat automation. Do not mix the Warhammer HUD with another action HUD or D&D5e combat engines. Use exactly the selected 4e Advantage variant and avoid duplicate condition automation. Enable paid supplements only when their rules are used.

[Token Variant Art](https://github.com/Aedif/TokenVariants) remains the preferred artwork mapper when V14 validation is established; use native art selection meanwhile.

## Quick acceptance test

Test opposed attack and defense, Success Levels, armour, wounds, criticals, conditions and Advantage. Check the HUD and native sheet produce equivalent actions. Validate merchant currency and player permissions if enabled.

Use a cloned world and the exact installed core, system and module versions. Core verification is a publisher declaration, not independent runtime certification. Most source links and version evidence are inherited from the full catalogs; the new journal and paid-tool entries were checked against their published manifests or listings. No runtime tests, purchases, settings imports or workflow executions were performed.
