# Foundry VTT v14 - Black Flag / Tales of the Valiant minimal module profile

Catalog snapshot: 2026-12-25. Target: [Foundry VTT 14.371](https://foundryvtt.com/releases/14.371) and [Black Flag / Tales of the Valiant 3.0.079](https://foundryvtt.com/packages/black-flag).

[Full system catalog](FVTT-V14-MODULES-BLACK-FLAG.md) · [Full shared catalog](FVTT-V14-MODULES-SHARED.md) · [Asset guidelines](FVTT-ASSET-GUIDELINES.md) · [Repository index](../README.md)

This is a deliberately small, standalone operational selection drawn from the existing catalogs. **3 selected packages** in the starting profile, excluding the game system and any additional mandatory dependencies. It is not a tested lockfile. No purely animated or cosmetic add-ons, duplicate displays, experimental alternatives or settings exports are included in the starting selection.

Native Black Flag first. Keep its own activity, roll, damage, Luck and resource workflows authoritative. The system ID is black-flag, not dnd5e.

## Starting profile

| Role | Module / official package | Source repository | Core verified | Why include it |
| --- | --- | --- | --- | --- |
| Base | [Ownership Viewer](https://foundryvtt.com/packages/permission_viewer) | [mclemente/fvtt-ownership-viewer](https://github.com/mclemente/fvtt-ownership-viewer) | 14 | Inspect document ownership and player access. |
| Base | [Safety Tools](https://foundryvtt.com/packages/safety-tools) | [p4535992/foundryvtt-safety-tools](https://github.com/p4535992/foundryvtt-safety-tools) | 14 | Quick access to agreed table safety signals. |
| Party management | [Black Flag Token Bar](https://foundryvtt.com/packages/black-flag-token-bar) | [ghost00-Ricgames/black-flag-token-bar](https://github.com/ghost00-Ricgames/black-flag-token-bar) | 14.370 (manifest) | Release 1.2.2 requires system 3.0.079+; native roll requests and condition controls. Source contains v14.371 API checks, but the manifest remains verified on 14.370. |

Install the game system first, then add these modules individually in a test world. Resolve the mandatory dependencies declared by the exact installed manifests (for example [libWrapper](https://foundryvtt.com/packages/lib-wrapper) or [socketlib](https://foundryvtt.com/packages/socketlib) where actually required). Do not install every shared library by default. Some packages have additional required dependencies; the count above is the selected top-level profile, not the complete dependency closure. Keep any visual-only features disabled where possible.

## Add only if needed

| Role | Module / official package | Source repository | Core verified | Why include it |
| --- | --- | --- | --- | --- |
| Optional rules tool | [Black Flag Doom Panel](https://foundryvtt.com/packages/black-flag-doom-panel) | [ghost00-Ricgames/black-flag-doom-panel](https://github.com/ghost00-Ricgames/black-flag-doom-panel) | 14 (manifest) | Release 2.1.0; enable only when using the applicable Doom rules. Check the rules and GM authority in a test world. |
| Conditional | [Sephral's Token Tooltips](https://foundryvtt.com/packages/sephrals-token-tooltips) | [Sephral/sephrals-token-tooltips](https://github.com/Sephral/sephrals-token-tooltips) | 14.371 | No dedicated Black Flag preset was established; validate generic/custom fields and player visibility. |
| Optional | [Item Piles](https://foundryvtt.com/packages/item-piles) | [fantasycalendar/FoundryVTT-ItemPiles](https://github.com/fantasycalendar/FoundryVTT-ItemPiles) | 14 | Merchants and loot containers, only if the campaign needs them. |
| Required with Item Piles | [Item Piles: Black Flag / Tales of the Valiant](https://foundryvtt.com/packages/item-piles-black-flag) | [jonmichaels/item-piles-black-flag](https://github.com/jonmichaels/item-piles-black-flag) | 14 | Use one Black Flag integration only; adapter verified on 3.0.075, so test the 3.0.079 combination. |

These are not part of the 3-package starting profile. If an optional module requires additional visual assets or animation libraries that you do not want to install, skip that optional module rather than bypassing its dependencies.

## Optional GM preparation tools

| Role | Module / official package | Source repository | Core verified | Why include it |
| --- | --- | --- | --- | --- |
| Preparation only | [Baileywiki Mass Edit](https://foundryvtt.com/packages/multi-token-edit) | [Aedif/multi-token-edit](https://github.com/Aedif/multi-token-edit) | 14.367 | Bulk scene editing, reusable presets and linked objects; enable in the authoring world when needed. |
| Preparation only | [Pin Cushion](https://foundryvtt.com/packages/pin-cushion) | [p4535992/foundryvtt-pin-cushion](https://github.com/p4535992/foundryvtt-pin-cushion) | 14 | Create and maintain linked journal map notes; use in the campaign only if its pin features are needed. |

These are shared tools, not required for every live session. Enable them only when their authoring or map-note workflows are useful. [Token Variant Art](https://github.com/Aedif/TokenVariants) remains the preferred long-term art-mapping tool, but is outside this minimum profile until its v14 compatibility is established. Use native image selection meanwhile.

## Premium content

The [Player's Guide](https://foundryvtt.com/packages/kp-tov-players-guide) and [Monster Vault](https://foundryvtt.com/packages/kp-tov-monster-vault) are optional licensed content. See the full premium table, including packages still awaiting V14 confirmation.

## Avoid duplicate automation

Do not add Midi-QOL, DAE or D&D5e premades to Black Flag. Prefer Black Flag Token Bar over a second party bar. The experimental HUD and damage-menu add-ons stay outside the minimum profile. Avoid two Item Piles adapters or two Doom systems.

## Quick acceptance test

Test native attacks, damage, saves, conditions and Luck; confirm Token Bar requests respect ownership and blind death saves. If Doom is enabled, verify starting Doom, spending, recovery and independent combats.

Use a cloned world and the exact installed core, system and module versions. The Core verified column is inherited from the full catalog's publisher declarations; it is not independent runtime certification. Source links are inherited from those catalogs and have not been independently re-audited here. Record the working versions before upgrading. No module settings are prescribed or imported.
