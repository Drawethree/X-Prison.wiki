```yaml
mining-summary:
  enabled: true
  duration: 60
  message:
    - " "
    - "<yellow><strikethrough>--------------------------------------------------"
    - "<gold>⛏️ <yellow><bold>Your Mining Summary"
    - "<yellow>➤ <gray>Blocks Mined: <white>%blocks_mined%"
    - " "
    - "<gold><bold>⬥ Currencies Earned:"
    - "%currencies%"
    - " "
    - "<gold><bold>⬥ Enchant Procs:"
    - "%enchants%"
    - "<yellow><strikethrough>--------------------------------------------------"
    - " "
  currency-format: "<green>  ➤ <white>%currency%: <yellow>%amount%"
  enchant-format: "<aqua>  • <white>%enchant% <gray>x<yellow>%count%"

```