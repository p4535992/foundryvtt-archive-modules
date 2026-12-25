# Foundry VTT v14 - Warhammer Fantasy Roleplay 4e minimal module profile

Catalog snapshot: 2026-12-25. Target: [Foundry VTT 14.371](https://foundryvtt.com/releases/14.371) and [Warhammer Fantasy Roleplay 4e 10.2.1](https://foundryvtt.com/packages/wfrp4e).

[Full system catalog](FVTT-V14-MODULES-WFRP4E.md) · [Full shared catalog](FVTT-V14-MODULES-SHARED.md) · [Asset guidelines](FVTT-ASSET-GUIDELINES.md) · [Repository index](../README.md)

This is a deliberately small, standalone operational selection drawn from the existing catalogs. **2 selected packages** in the starting profile, excluding the game system and any additional mandatory dependencies. It is not a tested lockfile. No purely animated or cosmetic add-ons, duplicate displays, experimental alternatives or settings exports are included in the starting selection.

Native WFRP4e first. Its own opposed tests, Success Levels, wounds, criticals, careers and Advancement/Advantage rules are the reason to keep the runtime stack particularly small. The system ID is wfrp4e; use the 4th Edition rules, not another Warhammer ruleset.

## Starting profile

| Role | Module / official package | Source repository | Core verified | Why include it |
| --- | --- | --- | --- | --- |
| Base | [Ownership Viewer](https://foundryvtt.com/packages/permission_viewer) | [mclemente/fvtt-ownership-viewer](https://github.com/mclemente/fvtt-ownership-viewer) | 14 | Inspect document ownership and player access. |
| Base | [Safety Tools](https://foundryvtt.com/packages/safety-tools) | [p4535992/foundryvtt-safety-tools](https://github.com/p4535992/foundryvtt-safety-tools) | 14 | Quick access to agreed table safety signals. |

Install the game system first, then add these modules individually in a test world. Resolve the mandatory dependencies declared by the exact installed manifests (for example [libWrapper](https://foundryvtt.com/packages/lib-wrapper) or [socketlib](https://foundryvtt.com/packages/socketlib) where actually required). Do not install every shared library by default. Some packages have additional required dependencies; the count above is the selected top-level profile, not the complete dependency closure. Keep any visual-only features disabled where possible.

## Add only if needed

| Role | Module / official package | Source repository | Core verified | Why include it |
| --- | --- | --- | --- | --- |
| Preferred optional HUD | [Warhammer Battle HUD](https://foundryvtt.com/packages/warhammer-battle-hud) | [TomWa-Foundry-VTT-Workshop/warhammer-battle-hud](https://github.com/TomWa-Foundry-VTT-Workshop/warhammer-battle-hud) | 14 | Choose only if a separate action interface helps; repository includes tests, not run here. Verify 4e opposed tests and Advantage. |
| Optional GM tool | [Enemy Forge (WFRP4e NPC Templates)](https://foundryvtt.com/packages/wfrp4e-npc-templates) | [TomWa-Foundry-VTT-Workshop/wfrp4e-npc-templates](https://github.com/TomWa-Foundry-VTT-Workshop/wfrp4e-npc-templates) | 14 | Enemy Forge for NPC creation; licensed core content is needed for full skill, talent and item data. |
| Conditional | [Sephral's Token Tooltips](https://foundryvtt.com/packages/sephrals-token-tooltips) | [Sephral/sephrals-token-tooltips](https://github.com/Sephral/sephrals-token-tooltips) | 14.371 | Generic/custom fields only; validate WFRP wounds, defenses and visibility before enabling. |
| Optional | [Item Piles](https://foundryvtt.com/packages/item-piles) | [fantasycalendar/FoundryVTT-ItemPiles](https://github.com/fantasycalendar/FoundryVTT-ItemPiles) | 14 | Merchants and loot containers, only if the campaign needs them. |
| Required with Item Piles | [Item Piles - Warhammer adapter](https://foundryvtt.com/packages/item-piles-warhammer) | [TomWa-Foundry-VTT-Workshop/item-piles-warhammer](https://github.com/TomWa-Foundry-VTT-Workshop/item-piles-warhammer) | 14 | Use only with Item Piles if native money and inventory are insufficient; verify currency conversions. |

These are not part of the 2-package starting profile. If an optional module requires additional visual assets or animation libraries that you do not want to install, skip that optional module rather than bypassing its dependencies.

## Optional GM preparation tools

| Role | Module / official package | Source repository | Core verified | Why include it |
| --- | --- | --- | --- | --- |
| Preparation only | [Baileywiki Mass Edit](https://foundryvtt.com/packages/multi-token-edit) | [Aedif/multi-token-edit](https://github.com/Aedif/multi-token-edit) | 14.367 | Bulk scene editing, reusable presets and linked objects; enable in the authoring world when needed. |
| Preparation only | [Pin Cushion](https://foundryvtt.com/packages/pin-cushion) | [p4535992/foundryvtt-pin-cushion](https://github.com/p4535992/foundryvtt-pin-cushion) | 14 | Create and maintain linked journal map notes; use in the campaign only if its pin features are needed. |

These are shared tools, not required for every live session. Enable them only when their authoring or map-note workflows are useful. [Token Variant Art](https://github.com/Aedif/TokenVariants) remains the preferred long-term art-mapping tool, but is outside this minimum profile until its v14 compatibility is established. Use native image selection meanwhile.

## Premium content

The [licensed WFRP4e Core Module](https://foundryvtt.com/packages/wfrp4e-core) is the first content purchase to consider, not a technical requirement for the free system. Add only the campaign and optional rulebooks you actually use; see the full premium table.

## Avoid duplicate automation

Keep native opposed tests, damage, criticals, and Advantage authoritative. Use one HUD, not both Warhammer Battle HUD and another action HUD. Do not introduce D&D5e or PF2e rule-automation libraries. Prefer native inventory and conditions to new scripts.

## Quick acceptance test

Test opposed attack and defense, Success Levels, armour, wounds, critical injuries, conditions and the chosen Advantage rule. Check HUD actions against native rolls if enabled, and test player permissions.

Use a cloned world and the exact installed core, system and module versions. The Core verified column is inherited from the full catalog's publisher declarations; it is not independent runtime certification. Source links are inherited from those catalogs and have not been independently re-audited here. Record the working versions before upgrading. No module settings are prescribed or imported.
