# Changelog - VanillaHUDPlus [DG Fork]

## [3.4.20] - 2026-11-27
### Corrigido
- **Prioridade sobre Restoration HUD Alpha (`lua/Scripts.lua`):** Garantido que `hostages_panel` (badge gigante de refens do Restoration Mod) permaneca oculto (`set_alpha(0)` + `set_visible(false)`) nao apenas no `HUDAssaultCorner:init`, mas tambem em `set_control_info`, `_set_hostages_offseted`, `sync_set_assault_mode`, `show_point_of_no_return_timer`, `hide_point_of_no_return_timer`, `_start_assault` e `_end_assault` quando o `HUDList` do VanillaHUD Plus estiver ativo.
- Adicionado sufixo `[DG Fork]` e configurado auto-updater SuperBLT (`dgmods-pd2/VanillaHUDPlus`).
