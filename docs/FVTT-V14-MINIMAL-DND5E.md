# Foundry VTT v14 - D&D 5e minimal module profile

Catalog snapshot: 2026-12-25. Target: [Foundry VTT 14.371](https://foundryvtt.com/releases/14.371) and [D&D 5e 6.1.2](https://foundryvtt.com/packages/dnd5e).

[Full system catalog](FVTT-V14-MODULES-DND5E.md) · [Full shared catalog](FVTT-V14-MODULES-SHARED.md) · [Asset guidelines](FVTT-ASSET-GUIDELINES.md) · [Repository index](../README.md)

This is a deliberately small, standalone operational selection drawn from the existing catalogs. **8 selected packages** in the starting profile, excluding the game system and any additional mandatory dependencies. It is not a tested lockfile. No purely animated or cosmetic add-ons, duplicate displays, experimental alternatives or settings exports are included in the starting selection.

Midi-QOL-first. Establish a native system baseline in a disposable world, then use Midi-QOL as the single attack, damage, save, concentration and reaction workflow. The following is the lean automation profile, not a claim that the system cannot run without it.

## Starting profile

| Role | Module / official package | Source repository | Core verified | Why include it |
| --- | --- | --- | --- | --- |
| Base | [Ownership Viewer](https://foundryvtt.com/packages/permission_viewer) | [mclemente/fvtt-ownership-viewer](https://github.com/mclemente/fvtt-ownership-viewer) | 14 | Inspect document ownership and player access. |
| Base | [Safety Tools](https://foundryvtt.com/packages/safety-tools) | [p4535992/foundryvtt-safety-tools](https://github.com/p4535992/foundryvtt-safety-tools) | 14 | Quick access to agreed table safety signals. |
| Base | [Sephral's Token Tooltips](https://foundryvtt.com/packages/sephrals-token-tooltips) | [Sephral/sephrals-token-tooltips](https://github.com/Sephral/sephrals-token-tooltips) | 14.371 | Consolidate passive token information and descriptive health; use the system-specific preset and validate player visibility. |
| Automation core | [Midi Quality of Life Improvements](https://foundryvtt.com/packages/midi-qol) | [tposney/midi-qol](https://gitlab.com/tposney/midi-qol) | 14.371 | 14.7.5 is the reviewed snapshot; publisher documents D&D5e 6.1+ support. |
| Effect support | [Dynamic Active Effects](https://foundryvtt.com/packages/dae) | [tposney/dae](https://gitlab.com/tposney/dae) | 14.371 | 14.6.14 is the reviewed D&D5e v6-compatible snapshot; pair with Midi-QOL for the selected advanced effect workflow. |
| Dependency / QoL | [Nik's Foundry Tweaks](https://foundryvtt.com/packages/niks-foundry-tweaks) | [nschoenwald/niks-foundry-tweaks](https://github.com/nschoenwald/niks-foundry-tweaks) | 14.371 | Required by Nik's DnD5e Tweaks; enable only useful core changes. |
| Automation companion | [Nik's DnD5e Tweaks](https://foundryvtt.com/packages/niks-dnd5e-tweaks) | [nschoenwald/niks-dnd5e-tweaks](https://github.com/nschoenwald/niks-dnd5e-tweaks) | 14.371 | Publisher explicitly states overlapping functionality defers to Midi-QOL; validate each enabled feature. |
| Turn management | [Monk's Combat Details](https://foundryvtt.com/packages/monks-combat-details) | [ironmonk108/monks-combat-details](https://github.com/ironmonk108/monks-combat-details) | 14 | Turn notifications and combat management; do not independently change attack/damage automation. |

Install the game system first, then add these modules individually in a test world. Resolve the mandatory dependencies declared by the exact installed manifests (for example [libWrapper](https://foundryvtt.com/packages/lib-wrapper) or [socketlib](https://foundryvtt.com/packages/socketlib) where actually required). Do not install every shared library by default. Some packages have additional required dependencies; the count above is the selected top-level profile, not the complete dependency closure. Keep any visual-only features disabled where possible.

## Add only if needed

| Role | Module / official package | Source repository | Core verified | Why include it |
| --- | --- | --- | --- | --- |
| Optional | [Cauldron of Plentiful Resources (Chris's Premades)](https://foundryvtt.com/packages/chris-premades) | [chrisk123999/chris-premades](https://github.com/chrisk123999/chris-premades) | 14 | Add only if ready-made spell/item automation is needed; use one provider per item. Review the dependency chain first. |
| Optional | [Item Piles](https://foundryvtt.com/packages/item-piles) | [fantasycalendar/FoundryVTT-ItemPiles](https://github.com/fantasycalendar/FoundryVTT-ItemPiles) | 14 | Merchants and loot containers, only if the campaign needs them. |
| Required with Item Piles | [Item Piles D&D5e](https://foundryvtt.com/packages/itempilesdnd5e) | [fantasycalendar/FoundryVTT-ItemPilesDND5e](https://github.com/fantasycalendar/FoundryVTT-ItemPilesDND5e) | 14 | Install the matching D&D5e adapter only when Item Piles is enabled. |

These are not part of the 8-package starting profile. If an optional module requires additional visual assets or animation libraries that you do not want to install, skip that optional module rather than bypassing its dependencies.

## Optional GM preparation tools

| Role | Module / official package | Source repository | Core verified | Why include it |
| --- | --- | --- | --- | --- |
| Preparation only | [Baileywiki Mass Edit](https://foundryvtt.com/packages/multi-token-edit) | [Aedif/multi-token-edit](https://github.com/Aedif/multi-token-edit) | 14.367 | Bulk scene editing, reusable presets and linked objects; enable in the authoring world when needed. |
| Preparation only | [Pin Cushion](https://foundryvtt.com/packages/pin-cushion) | [p4535992/foundryvtt-pin-cushion](https://github.com/p4535992/foundryvtt-pin-cushion) | 14 | Create and maintain linked journal map notes; use in the campaign only if its pin features are needed. |

These are shared tools, not required for every live session. Enable them only when their authoring or map-note workflows are useful. [Token Variant Art](https://github.com/Aedif/TokenVariants) remains the preferred long-term art-mapping tool, but is outside this minimum profile until its v14 compatibility is established. Use native image selection meanwhile.

## Premium content

None required for the automation profile. The official Player's Handbook, Dungeon Master's Guide, Monster Manual and campaigns remain in the full catalog's premium table.

## Avoid duplicate automation

Midi-QOL owns combat resolution. Do not enable a competing roll or damage engine. Coordinate Monk's automatic targeting/initiative and Nik's turn features rather than enabling overlapping switches. Keep DAE and premades on the matching D&D5e 6.x branches. Add premades only after testing a single automated item; a dependency on visual assets does not justify adding a separate animation workflow.

## Quick acceptance test

Test one attack, save, damage/healing event, concentration check, reaction, turn transition and item-resource expenditure as GM and player. Confirm each occurs once, and verify secret NPC information remains hidden.

Use a cloned world and the exact installed core, system and module versions. The Core verified column is inherited from the full catalog's publisher declarations; it is not independent runtime certification. Source links are inherited from those catalogs and have not been independently re-audited here. Record the working versions before upgrading. No module settings are prescribed or imported.
