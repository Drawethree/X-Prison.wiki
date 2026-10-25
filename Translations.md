# Translations

X-Prison ships with five languages for everything players read. Pick one in [config.yml](config.yml):

```yaml
language: de
```

| Code | Language |
|------|----------|
| `en` | English (default) |
| `de` | Deutsch |
| `es` | Español |
| `fr` | Français |
| `pt_br` | Português (Brasil) |

Then run `/xprison reload` (or restart). The console logs `Language: Deutsch (de)`. An unknown code
logs a warning, lists the available ones and falls back to English. `pt-BR` and `PT_BR` work too.

## What gets translated

- Every chat message, title and action-bar text in the module configs.
- Every player menu: enchants, disenchant, pickaxe settings and notifications, pickaxe slot, quality,
  skins, ranks, prestiges, rebirths, quests, Battle Pass, daily rewards, milestones, boosters,
  leaderboards, gangs, AutoMiner and the `/toggles` menu - titles, item names and lore.
- The names, descriptions and proc messages of every built-in enchant.
- The default quests, Battle Pass tiers, daily rewards and milestones that ship with the plugin.

Admin tools stay in English: the `/xprison` menus, the setup wizard, `/xprison` subcommands and other
admin-only command output. Addons keep their own messages.

## Your own text always wins

A line is translated **only while it is still the default English text**. Change a message in
`ranks.yml` and that line keeps your wording in every language, while the untouched lines around it
are translated. That makes switching safe on a customised server - and it also means a heavily
customised setup (like a sold setup pack) stays mostly in its own language.

To change a translated line, write it in the config file in the language you want. It is then your
text and is never replaced.

## Your files are never changed

Translations are applied in memory when a file is loaded. On disk your configs stay in English, even
when the plugin saves a file (for example after an in-game edit). Switching back to `language: en`
restores the original text immediately.

## Quest filters

A `TRIGGER_ENCHANT` quest `filter` matches the enchant id (e.g. `explosive`) or its plain display
name, so filters keep working in every language. Use the id to be safe.

## Corrections

The translations were written for X-Prison and checked automatically: every placeholder, colour tag
and `&` code matches the English original. If a native speaker spots a better wording, send it in -
it ships in the next update.
