# Foundry VTT v14 - Pathfinder 2e minimal module profile

Catalog snapshot: 2026-12-25. Target: [Foundry VTT 14.371](https://foundryvtt.com/releases/14.371) and [Pathfinder 2e 8.7.2](https://foundryvtt.com/packages/pf2e).

[Full system catalog](FVTT-V14-MODULES-PF2E.md) · [Full shared catalog](FVTT-V14-MODULES-SHARED.md) · [Asset guidelines](FVTT-ASSET-GUIDELINES.md) · [Repository index](../README.md)

This is a deliberately small, standalone operational selection drawn from the existing catalogs. **6 selected packages** in the starting profile, excluding the game system and any additional mandatory dependencies. It is not a tested lockfile. No purely animated or cosmetic add-ons, duplicate displays, experimental alternatives or settings exports are included in the starting selection.

Native PF2e first. Keep the system's rule elements, party, degrees of success, damage and conditions authoritative. Add a small number of established extensions; enable only non-overlapping features in Workbench and Toolbelt.

## Starting profile

| Role | Module / official package | Source repository | Core verified | Why include it |
| --- | --- | --- | --- | --- |
| Base | [Ownership Viewer](https://foundryvtt.com/packages/permission_viewer) | [mclemente/fvtt-ownership-viewer](https://github.com/mclemente/fvtt-ownership-viewer) | 14 | Inspect document ownership and player access. |
| Base | [Safety Tools](https://foundryvtt.com/packages/safety-tools) | [p4535992/foundryvtt-safety-tools](https://github.com/p4535992/foundryvtt-safety-tools) | 14 | Quick access to agreed table safety signals. |
| Base | [Sephral's Token Tooltips](https://foundryvtt.com/packages/sephrals-token-tooltips) | [Sephral/sephrals-token-tooltips](https://github.com/Sephral/sephrals-token-tooltips) | 14.371 | Consolidate passive token information and descriptive health; use the system-specific preset and validate player visibility. |
| QoL | [PF2e Workbench](https://foundryvtt.com/packages/xdy-pf2e-workbench) | [xdy/xdy-pf2e-workbench](https://github.com/xdy/xdy-pf2e-workbench) | 14.365 | Choose useful reminders and workflow helpers; leave duplicate damage/condition automation disabled. |
| QoL | [PF2e Toolbelt](https://foundryvtt.com/packages/pf2e-toolbelt) | [reonZ/pf2e-toolbelt](https://github.com/reonZ/pf2e-toolbelt) | 14.371 | Consolidate common utility functions; select only features not already handled by core or Workbench. |
| Rules visibility | [PF2e Modifiers Matter](https://foundryvtt.com/packages/pf2e-modifiers-matter) | [shemetz/pf2e-modifiers-matter](https://github.com/shemetz/pf2e-modifiers-matter) | 14 | Show relevant modifiers and why they changed the check outcome. |

Install the game system first, then add these modules individually in a test world. Resolve the mandatory dependencies declared by the exact installed manifests (for example [libWrapper](https://foundryvtt.com/packages/lib-wrapper) or [socketlib](https://foundryvtt.com/packages/socketlib) where actually required). Do not install every shared library by default. Some packages have additional required dependencies; the count above is the selected top-level profile, not the complete dependency closure. Keep any visual-only features disabled where possible.

## Add only if needed

| Role | Module / official package | Source repository | Core verified | Why include it |
| --- | --- | --- | --- | --- |
| Optional | [PF2e Dailies](https://foundryvtt.com/packages/pf2e-dailies) | [reonZ/pf2e-dailies](https://github.com/reonZ/pf2e-dailies) | 14.371 | Add when PCs need daily preparation, resource routines or supported class options. |
| Optional | [PF2e HUD](https://foundryvtt.com/packages/pf2e-hud) | [reonZ/pf2e-hud](https://github.com/reonZ/pf2e-hud) | 14.370 | Action controls only; disable overlapping passive token information. |
| Optional | [Pathmuncher](https://foundryvtt.com/packages/pathmuncher) | [MrPrimate/pathmuncher](https://github.com/MrPrimate/pathmuncher) | 14 | Import authorized Pathbuilder character data when needed; validate the imported actor. |

These are not part of the 6-package starting profile. If an optional module requires additional visual assets or animation libraries that you do not want to install, skip that optional module rather than bypassing its dependencies.

## Optional GM preparation tools

| Role | Module / official package | Source repository | Core verified | Why include it |
| --- | --- | --- | --- | --- |
| Preparation only | [Baileywiki Mass Edit](https://foundryvtt.com/packages/multi-token-edit) | [Aedif/multi-token-edit](https://github.com/Aedif/multi-token-edit) | 14.367 | Bulk scene editing, reusable presets and linked objects; enable in the authoring world when needed. |
| Preparation only | [Pin Cushion](https://foundryvtt.com/packages/pin-cushion) | [p4535992/foundryvtt-pin-cushion](https://github.com/p4535992/foundryvtt-pin-cushion) | 14 | Create and maintain linked journal map notes; use in the campaign only if its pin features are needed. |

These are shared tools, not required for every live session. Enable them only when their authoring or map-note workflows are useful. [Token Variant Art](https://github.com/Aedif/TokenVariants) remains the preferred long-term art-mapping tool, but is outside this minimum profile until its v14 compatibility is established. Use native image selection meanwhile.

## Premium content

No paid rules package is required for this baseline. Install only the licensed adventure your campaign uses; see the full premium table.

## Avoid duplicate automation

Keep PF2e native damage and rule elements in control. Select a single helper for damage rolls, persistent damage, condition changes and targeting; do not enable identical features in Workbench, Toolbelt and other automation modules. Use native loot and merchant actors unless a real additional need exists. No D&D5e automation stack.

## Quick acceptance test

Test a strike, critical success, save, persistent damage, conditions, one daily preparation if relevant, and a player-visible modifier breakdown. Check that the selected helpers never apply a roll or effect twice.

Use a cloned world and the exact installed core, system and module versions. The Core verified column is inherited from the full catalog's publisher declarations; it is not independent runtime certification. Source links are inherited from those catalogs and have not been independently re-audited here. Record the working versions before upgrading. No module settings are prescribed or imported.
