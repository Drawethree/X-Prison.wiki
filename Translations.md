# Translations

X-Prison ships with five languages for everything players read. **Every player can also
pick their own** with `/language` (see [Each player picks a language](#each-player-picks-a-language)).
The server default is set in [config.yml](config.yml):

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

## Each player picks a language

`/language` (alias `/lang`) opens a menu with every installed language and a
**Server default** entry. Players can also type `/language de` or `/language default`.

- Players who never picked a language, or who picked **Server default**, read the `language:` from
  `config.yml` - and keep following it when you change it.
- Players who picked a specific language keep it until they change it.
- The choice is stored in the database (`XPrison_PlayerLanguages`), so on MySQL it follows a player
  across your network.
- Permission: `xprison.language`, granted to everyone by default. Remove it to hide the command.
- The menu and its messages live under `language-menu:` in [config.yml](config.yml) (aliases, title,
  rows, slots, items and the three messages) and are translated like every other text.

What follows the player's choice: every chat message, title and action bar sent to them, every menu
they open, their X-Prison placeholders (e.g. on a scoreboard), the lore of the pickaxe they hold
(redrawn the moment they switch) and items created for them (bombs, booster items, withdrawn currency
notes, the first-join pickaxe). Broadcasts are sent to each player in their own language.

What stays in the server language: the console, holograms (leaderboards and mines) and the admin
tools. Items keep the language they were created in - a bomb made for a German player still reads
German after it is traded, and items made in different languages do not stack.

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
restores the original text immediately. An edit you save in-game reaches every language at once.

## Quest filters

A `TRIGGER_ENCHANT` quest `filter` matches the enchant id (e.g. `explosive`) or its plain display
name, so filters keep working in every language. Use the id to be safe.

## Corrections

The translations were written for X-Prison and checked automatically: every placeholder, colour tag
and `&` code matches the English original. If a native speaker spots a better wording, send it in -
it ships in the next update.
