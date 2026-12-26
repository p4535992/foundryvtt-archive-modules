# Foundry VTT v14 - Black Flag / Tales of the Valiant minimal module profile

Catalog snapshot: 2026-12-25. Target: [Foundry VTT 14.371](https://foundryvtt.com/releases/14.371) and [Black Flag / Tales of the Valiant 3.0.079](https://foundryvtt.com/packages/black-flag).

[Full system catalog](FVTT-V14-MODULES-BLACK-FLAG.md) · [Full shared catalog](FVTT-V14-MODULES-SHARED.md) · [Asset guidelines](FVTT-ASSET-GUIDELINES.md) · [Repository index](../README.md)

A curated, non-cosmetic shortlist focused on combat speed, useful automation, campaign management and high-value content. **14 entries, including 3 paid options.** This is a shortlist, not an enable-all preset or tested dependency lockfile.

Native Black Flag first. Use system-specific roll requests and condition tools, with Doom only if the campaign uses that rule. Black Flag is not the D&D5e game system.

## Unified module selection

| Priority | Module / official package | Source repository | Access | Core verified | Purpose and compatibility notes |
| --- | --- | --- | --- | --- | --- |
| Recommended | [Black Flag Token Bar](https://foundryvtt.com/packages/black-flag-token-bar) | [ghost00-Ricgames/black-flag-token-bar](https://github.com/ghost00-Ricgames/black-flag-token-bar) | Free / public | 14.370 (manifest) | System-native roll requests and condition controls. Release 1.2.2 targets 3.0.079+; manifest verified on 14.370, with source checks for 14.371. |
| Recommended | [Monk's Enhanced Journal](https://foundryvtt.com/packages/monks-enhanced-journal) | [ironmonk108/monks-enhanced-journal](https://github.com/ironmonk108/monks-enhanced-journal) | Free / public | 14 | Campaign journals, quests, notes and tabs. Release 14.02; verify journal permissions and system-specific tools. |
| Conditional | [Black Flag Doom Panel](https://foundryvtt.com/packages/black-flag-doom-panel) | [ghost00-Ricgames/black-flag-doom-panel](https://github.com/ghost00-Ricgames/black-flag-doom-panel) | Free / public | 14 (manifest) | Release 2.1.0; automate the Doom bank only with the relevant Monster Vault/expanded rules. Compare starting values and spending to the rules. |
| Recommended | [Monk's Little Details](https://foundryvtt.com/packages/monks-little-details) | [ironmonk108/monks-little-details](https://github.com/ironmonk108/monks-little-details) | Free / public | 14 | General-purpose 14.01: quick status controls, token finding, release targets and sheet access. Keep native status definitions and disable cosmetic or overlapping features. |
| Recommended | [Monk's Combat Details](https://foundryvtt.com/packages/monks-combat-details) | [ironmonk108/monks-combat-details](https://github.com/ironmonk108/monks-combat-details) | Free / public | 14 | General-purpose 14.03: turn reminders, initiative readiness checks, combatant selection, tracker and round management, placeholders. Select only compatible functions; per-system testing is still required. |
| Conditional | [Sephral's Token Tooltips](https://foundryvtt.com/packages/sephrals-token-tooltips) | [Sephral/sephrals-token-tooltips](https://github.com/Sephral/sephrals-token-tooltips) | Free / public | 14.371 | No dedicated Black Flag preset was established; validate generic/custom fields and player visibility. |
| Conditional | [Item Piles](https://foundryvtt.com/packages/item-piles) | [fantasycalendar/FoundryVTT-ItemPiles](https://github.com/fantasycalendar/FoundryVTT-ItemPiles) | Free / public | 14 | Loot, merchants and inventory automation; use one shop/loot engine, not overlapping journal shop automations. |
| Dependency | [Item Piles: Black Flag / Tales of the Valiant](https://foundryvtt.com/packages/item-piles-black-flag) | [jonmichaels/item-piles-black-flag](https://github.com/jonmichaels/item-piles-black-flag) | Free / public | 14 | Single Black Flag adapter; its verified system snapshot was 3.0.075, so test against 3.0.079. |
| Conditional | [Mindful Encounters](https://foundryvtt.com/packages/mindful-encounters) | — | Paid | 14 | Paid exploration turns and dungeon clock if needed. Do not confuse its exploration threat clock with Black Flag's combat Doom or automate the same resource twice. |
| Optional | [Ownership Viewer](https://foundryvtt.com/packages/permission_viewer) | [mclemente/fvtt-ownership-viewer](https://github.com/mclemente/fvtt-ownership-viewer) | Free / public | 14 | Inspect ownership when preparing or diagnosing player access. |
| Preparation | [Baileywiki Mass Edit](https://foundryvtt.com/packages/multi-token-edit) | [Aedif/multi-token-edit](https://github.com/Aedif/multi-token-edit) | Free / public | 14.367 | Bulk scene editing and reusable presets; only enable when useful. |
| Preparation | [Pin Cushion](https://foundryvtt.com/packages/pin-cushion) | [p4535992/foundryvtt-pin-cushion](https://github.com/p4535992/foundryvtt-pin-cushion) | Free / public | 14 | Create linked map notes efficiently; keep native pins if sufficient. |
| Premium content | [Tales of the Valiant Player's Guide](https://foundryvtt.com/packages/kp-tov-players-guide) | — | Paid | 14 | Licensed player options, spells, talents and lineages for the actual Black Flag system. |
| Premium content | [Tales of the Valiant Monster Vault](https://foundryvtt.com/packages/kp-tov-monster-vault) | — | Paid | 14.369 | Release 14.0.0, verified 14.369; prepared monsters and Doom guidance for encounters. |

**Priority:** Recommended = first-choice operational candidate; Conditional = enable only for a specific need; Dependency = install when required by the chosen feature; Optional / Preparation = add only when useful; Premium content = a licensed purchase for the campaign, not a required technical dependency. Paid tools and content are deliberately included in the same table. A dash in the source column means no public source link is established; use the official package page to access paid distribution. Public-source links do not certify every license.

Install the system first, then resolve mandatory dependencies declared by the exact installed manifests (for example [libWrapper](https://foundryvtt.com/packages/lib-wrapper) and [socketlib](https://foundryvtt.com/packages/socketlib) only when required). Do not install all conditional rows at once. No purely animated, cosmetic dice or effects-only modules are selected. If an optional tool requires a visual library that you do not want, omit that tool rather than bypassing mandatory dependencies.

## Compatibility and conflict policy

Monk's Little Details and Monk's Combat Details are complementary general-purpose utilities, not a second rules engine. Preserve native activities, conditions, initiative, Luck and Doom. Coordinate quick status controls with Black Flag Token Bar; verify automatic defeated status before use. Neither module declares a game-system restriction, but individual functions still need validation. Keep nonessential visual features off.

Keep native activities, attacks, damage, Luck and resources authoritative. Do not install Midi-QOL/DAE or D&D5e premades. Prefer the system-specific Token Bar over a second party bar. The experimental HUD and damage-context menu stay outside the shortlist. The Game Master's Guide remains outside until a V14-compatible licensed release is confirmed.

[Token Variant Art](https://github.com/Aedif/TokenVariants) remains the preferred artwork mapper when V14 validation is established; use native art selection meanwhile.

## Quick acceptance test

Test attacks, saves, damage, conditions and Luck; verify Token Bar requests respect ownership and blind death saves. If Doom is used, test starting values, spending, recovery and independent combats.

Use a cloned world and the exact installed core, system and module versions. Core verification is a publisher declaration, not independent runtime certification. Most source links and version evidence are inherited from the full catalogs; the new journal and paid-tool entries were checked against their published manifests or listings. No runtime tests, purchases, settings imports or workflow executions were performed.
