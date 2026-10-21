# Pickaxe Settings

The Pickaxe Settings menu lets each player fine-tune how their own pickaxe behaves while mining. It is opened from a button in the enchant menu, and **every setting is stored on the pickaxe itself** (its NBT) — so the choices travel with the tool, each player controls their own experience, and nothing is written to a database.

A brand-new pickaxe starts from the defaults you choose in `enchants.yml` (`pickaxe_settings.default-states`). Once a player toggles a setting, their choice is remembered on that pickaxe.

---

## Overview

| Setting | What it does | Default |
|---------|--------------|---------|
| **Last Minute Summary** | Toggles the periodic "currencies earned from mining" summary (from the Mining Stats module) for this player | On |
| **Enchant Proc Messages** | Master switch for every enchant proc message. Off silences them all, whatever the per-enchant toggles say | On |
| **Virtual Block Breaking** | When on, area-enchant procs pay out **without visually breaking blocks** (reward-only) | Off |
| **Enchant Animations** | When on, enchant animations play when an enchant is activated | On |
| **Hide Maxed Enchants** | When on, enchants the player has finished are hidden from the pickaxe menu and the rest close up the gaps | Off |
| **Enchant Sounds** | When off, enchants stay silent when they proc. They keep working and their particles still play | On |
| **Reset Mine on Pickaxe Drop** | Only with **X-PrivateMines**: when off, pressing Q with this pickaxe never resets the player's private mine | On |
| **Enchant Notifications** | A sub-menu that silences the proc message of individual enchants that send one | On (per enchant) |

---

## The settings

### Last Minute Summary
Controls whether the periodic mining summary (see the **Mining Stats** module) is shown to this player. Turning it off hides the summary for that pickaxe only; other players are unaffected.

### Enchant Proc Messages
The master switch for enchant chat spam. It sits above the per-enchant **Enchant Notifications** sub-menu:

- **On** (the default) — an enchant messages the player when it procs, provided its own entry in **Enchant Notifications** is enabled too. Both have to be on.
- **Off** — **no** enchant messages the player, whatever **Enchant Notifications** says. The enchants keep procing and keep paying out; only the chat lines stop.

That is the quick way for a player to mute mining chat in one click, instead of walking the notifications list enchant by enchant. It applies uniformly to every enchant that sends a proc message — bundled or add-on — because add-on AoE enchants resolve it through the same API check.

### Virtual Block Breaking
When on, **area / AoE enchant** procs (Explosive, Layer, Nuke, Laser Beam, and every add-on AoE enchant such as the Animated Enchants packs, Drill and Cluster Bomb) pay the player their full reward **without clearing the blocks in the world**.

- The player still receives all currency / drops for the affected blocks.
- The blocks are left standing, and the break does **not** advance the mine's reset.

This is the smoothest, lowest-overhead way to mine on packet / virtual mines. It is **off by default**, so area enchants clear blocks in the world as normal until a player opts in. The setting applies uniformly to every area enchant, bundled or add-on.

### Enchant Animations
When on, the visual animations that play when an enchant procs are shown; when off, they are suppressed while the enchant still fires and pays out normally. Turning it off is useful for players who want less on-screen clutter or a smoother client on heavy AoE mining.

It covers **every area enchant** — the bundled Explosive/Layer/Laser Beam effects and every add-on AoE enchant (the **Animated Enchants** packs, **Cluster Bomb**, **Drill**) — handled centrally, so any current or future AoE add-on obeys it automatically. **Lucky Block**'s celebration particles/sound also obey it. Proc *messages* are a separate setting (see Enchant Notifications) and are not affected. On by default.

### Hide Maxed Enchants
A late-game pickaxe menu is mostly `MAX` badges, which buries the handful of enchants the player is actually still buying. When this is on, finished enchants are dropped from the pickaxe menu and the survivors **close up the gaps** — a menu with four enchants left shows four icons in a row, not four icons scattered across two pages of empty slots.

An enchant counts as finished when there is nothing the player can do with it right now:

- it is at its `maxLevel`, **and**
- it is not ready to prestige — either prestige is disabled for it, its prestige is already maxed, or it has not yet collected the activations its next prestige needs.

So a maxed enchant stays visible exactly when its prestige is **ready to claim**, and it reappears on its own the moment the activations are there. Enchants with no level ceiling are never hidden.

Because the grid compacts, each enchant's configured `gui.slot` / `gui.page` is ignored **while the setting is on**; enchants are laid out in enchant-id order across `enchant_menu.enchant_slots`. Turning it back off restores the exact layout you configured.

The refund (disenchant) menu and the admin `/createpickaxe` menu always show every enchant, regardless of this setting. Off by default.

### Enchant Sounds
When off, enchants play no sound when they proc on this pickaxe. They still proc and pay out, and their particles and animations still play (those are controlled by **Enchant Animations**). On by default.

It covers the bundled enchants that play a proc sound: **Explosive**, **Layer**, **Prism Break** and **Laser Beam**. Laser Beam's sound is normally heard by nearby players too; with the setting off it is not played for anyone. The per-enchant `"sounds"` option in the enchant JSONs still applies on top, so an enchant you muted there stays muted for everyone.

The add-on enchants follow it too, from these versions: **Animated Enchants** 1.5.0, **Animated Enchants 2** 1.5.0, **Animated Enchants 3** 1.4.0, **Cluster Bomb** 1.6, **Drill** 1.5, **Lucky Block** 1.6, **Ascendant** 1.2.0 and **Vanguard** 1.2.0. Older versions of those add-ons keep playing their sounds. Cluster Bomb and Drill sounds are normally heard by nearby players; with the setting off they are not played for anyone. Lucky Block's sounds also need **Enchant Animations** on, as before. Other add-ons can read the setting through `XPrisonEnchantsAPI#isEnchantSoundEnabled(player, pickaxe)` (API 1.10).

### Reset Mine on Pickaxe Drop
Only shown when **X-PrivateMines** (2026.4.0.5 or newer) is installed. X-PrivateMines can reset a player's mine when they press the drop key (Q) with a pickaxe inside their own mine (`mine-reset-hotkey` in its `config.yml`, off by default). This setting lets each player opt out for that pickaxe:

- **On** (the default): the hotkey works as X-PrivateMines is configured.
- **Off**: pressing Q never resets the mine with this pickaxe, and the drop behaves normally.

It is an extra opt-out only. X-PrivateMines' `mine-reset-hotkey.enabled` switch must still be on for anyone, and its sneak requirement, `xprivatemines.command.reset` permission and cooldown still apply. Plugins can read it through `XPrisonEnchantsAPI#isMineResetHotkeyEnabled(player, pickaxe)`.

### Enchant Notifications
Some enchants send the player a message when they proc — for example **Blessing** and **Charity** (when their `messagesEnabled` is on), **Double Blocks** (Block Booster), and any area enchant configured with a `message`. The Enchant Notifications sub-menu lists exactly those enchants and lets the player silence each one individually.

Silencing an enchant here only turns off its **message** — the enchant still procs and still pays out. Enchants that never send a proc message do not appear in this menu.

The menu also has a **one-click switch for the whole list** (`enchant_notifications.toggle_all_item`, slot 46 by default). It follows the current state of the list: while at least one notification is still on it shows `enabled_state` and silences everything; once they are all off it shows `disabled_state` and turns them back on. Its name and lore support `%enabled%`, `%disabled%` and `%total%` for live counts. Every flag is written to the pickaxe in a single pass, so it stays one instant click regardless of how many notifying enchants you have.

---

## Permissions

| Permission | Description |
|-----------|-------------|
| `xprison.enchants.settings` | Open the Pickaxe Settings menu |

The node is **default-allow**: players may open the menu unless it is explicitly set to `false`.

---

## Configuration

Everything lives in `enchants.yml`:

- `enchant_menu.settings_item` — the button that opens the menu from the pickaxe menu (slot 5 by default; set `enabled: false` to remove it).
- `pickaxe_settings` — the menu itself: title, size, decorations, the toggle items (`summary_toggle`, `proc_messages_toggle`, `virtual_break_toggle`, `animations_toggle`, `hide_maxed_toggle`, `sounds_toggle` and `mine_reset_hotkey_toggle`; the last one is only drawn when X-PrivateMines is installed) and the notifications button. Each toggle has an `enabled_state` and a `disabled_state` (material / name / lore / custom_model_data).
- `enchant_notifications` — the per-enchant notification sub-menu: title, size, the `slots` the enchants are placed in, the `enabled_state` / `disabled_state` templates (use `%enchant%` in their name/lore), and `toggle_all_item` (its own `enabled_state` / `disabled_state`, with `%enabled%` / `%disabled%` / `%total%`). If there are more notifying enchants than `slots`, the menu pages automatically — configure the navigation buttons with `previous_page` and `next_page` (both support `%page%` and `%total_pages%`). They only show up when there is more than one page.
- `pickaxe_settings.default-states` — the starting state for a pickaxe the player has never touched:

```yaml
pickaxe_settings:
  default-states:
    summary: true
    proc-messages: true
    virtual-break: false
    enchant-notifications: true
    enchant-animations: true
    hide-maxed: false
    enchant-sounds: true
    mine-reset-hotkey: true
```

See the full [enchants.yml](https://github.com/Drawethree/X-Prison/wiki/enchants.yml) reference for every field.

---

## Notes

- Because the settings live on the pickaxe, a player who gets a new pickaxe starts again from the configured defaults. Pair with the **Soulbind** enchant if players should keep their tool (and its settings).
- **Last Minute Summary** requires the **Mining Stats** module to be enabled to have any effect.
- **Virtual Block Breaking** is a per-pickaxe form of the per-enchant `removeBlocks` option: where `removeBlocks: false` makes a single enchant reward-only for everyone, this setting lets an individual player make *all* of their area enchants reward-only.
