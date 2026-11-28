# Changelog - VanillaHUDPlus [DG Fork]

## [3.4.21] - 2026-11-28
### Corrigido
- **Restoration HUD `hostages_panel` reaparecendo (`lua/Scripts.lua`):** Re-instalados os hooks em `HUDAssaultCorner` via `HUDManager:_setup_player_info_hud_pd2` (evitando sobrescrita pelo BeardLib `<hook>` do Restoration Mod) e adicionados os hooks em `_show_hostages` e `_set_hostage_offseted` (singular), ocultando tambem os filhos `num_hostages` e `hostages_icon` sempre que o `HUDList` do VanillaHUD Plus estiver exibindo os refens.
- **Trava de interacao cancelando ao soltar `F` (`lua/Interaction.lua`):** Adicionado `ensure_interact_hook()` em `PlayerStandard:enter` e `PlayerStandard:_update_interaction_timers` para re-aplicar o wrapper de `PlayerStandard:_check_action_interact` caso outro mod (como o `sc/units/player/playerstandard.lua` do Restoration Mod via BeardLib) sobrescreva a funcao apos o carregamento inicial, restaurando o bloqueio ao soltar `F` quando `_interaction_locked` estiver ativo.

## [3.4.20] - 2026-11-27
### Corrigido
- **Prioridade sobre Restoration HUD Alpha (`lua/Scripts.lua`):** Garantido que `hostages_panel` (badge gigante de refens do Restoration Mod) permaneca oculto (`set_alpha(0)` + `set_visible(false)`) nao apenas no `HUDAssaultCorner:init`, mas tambem em `set_control_info`, `_set_hostages_offseted`, `sync_set_assault_mode`, `show_point_of_no_return_timer`, `hide_point_of_no_return_timer`, `_start_assault` e `_end_assault` quando o `HUDList` do VanillaHUD Plus estiver ativo.
- Adicionado sufixo `[DG Fork]` e configurado auto-updater SuperBLT (`dgmods-pd2/VanillaHUDPlus`).
