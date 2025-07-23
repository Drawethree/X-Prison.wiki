```yaml
mining-summary:
  enabled: true  # Enables or disables the mining summary feature
  duration: 60  # Duration in seconds after which the summary is shown (e.g., every 60 seconds)
  message:  # The message layout shown to the player after mining
    - " "
    - "&e&m--------------------------------------------------"
    - "&6⛏️ &e&lYour Mining Summary"
    - "&e➤ &7Blocks Mined: &f%blocks_mined%"
    - " "
    - "&6&l⬥ Currencies Earned:"
    - "%currencies%"
    - " "
    - "&6&l⬥ Enchant Procs:"
    - "%enchants%"
    - "&e&m--------------------------------------------------"
    - " "
  currency-format: "&a  ➤ &f%currency%: &e%amount%"  # Format for individual currency entries in %currencies%
  enchant-format: "&b  • &f%enchant% &7x&e%count%"  # Format for each enchantment entry in %enchants%

```