# X-Warden

X-Warden is a premium **standalone plugin** — anti-abuse purpose-built for prison servers. It protects the three things that actually kill a prison economy — automated mining, economy exploits and duping — and gives staff enough evidence to judge each finding in under thirty seconds.

It runs on **any** server with no required dependencies. Install it alongside X-Prison and it hooks straight into the core, gaining economy auditing that nothing else on the platform can offer.

It is deliberately conservative. **Every statistical check ships on `ALERT` and nothing punishes anybody until you decide it should.**

> **Previously an addon.** X-Warden used to install into `plugins/X-Prison/addons/`. It is now an ordinary plugin. If you are upgrading, delete the old `X-Prison-Warden-*.jar` from the addons folder before starting, or both will load. Your `/xwarden` command and `xprison.warden.*` permissions keep working unchanged.

---

## Requirements

| Requirement | Notes |
|---|---|
| **Paper** | `1.21.8` — H2 is fetched through Paper's `libraries:` block |
| **Java 17+** | Required |
| **X-Prison** | *Optional* — unlocks the full economy module |
| **Vault** | *Optional* — economy data on a server without X-Prison |
| **PlaceholderAPI** | *Optional* — only for the placeholders below |

**No required dependencies.** Storage is Warden's own H2 file by default, MySQL if you prefer, or **X-Prison's own database** when the core is installed — one database to back up instead of two.

---

## What you get, and where

Warden prints which of these are active in your console at startup, so you never have to guess.

| | Standalone | With Vault | With X-Prison |
|---|:--:|:--:|:--:|
| Mining automation detection | ● | ● | ● |
| Duplicate item proof | ● | ● | ● |
| Linked account reports | ● | ● | ● |
| Transaction ledger, rollback | | ● | ● |
| Balance velocity, lifetime spike | | ● | ● |
| Income per block | | ● | ● |
| Circular payment detection | | | ● |
| Multiplier auditing | | | ● |
| Economy invariant guard | | | ● |
| Sell price sanity check | | | ● |

> The gaps are not missing features. **Vault publishes no events**, so nothing can be refused before it lands, no payout can be measured while it is being multiplied, and nothing records who paid whom. Warden declares what it can observe and switches off the rest rather than reporting on inference.

---

## Installation

1. Download `X-Warden-*.jar` from your purchase platform.
2. Place the JAR inside `plugins/` — **not** `plugins/X-Prison/addons/`.
3. Restart the server (do **not** use `/reload`).
4. Defaults are created in `plugins/X-Warden/`.
5. Edit to taste, then run `/xwarden reload`.

| File | What it is |
|---|---|
| `warden.yml` | modules, thresholds, actions, storage, webhook |
| `warden-gui.yml` | the staff menus |
| `warden-messages.yml` | every line staff or players see, including the guidance text |
| `network-salt.txt` | the salt used to hash connection addresses — never leaves your server |

---

## The four modules

A module set to `enabled: false` registers **no listeners and runs no tasks**. Running economy protection alone genuinely costs you nothing for the rest.

### Economy

Half prevention, half detection.

**Rejected at the boundary, before anything reaches a balance:** `NaN`, infinities, negative credits, absurd magnitudes. These are reported as **defects in whatever produced them**, never as accusations against the player who happened to be standing there. Turning Warden on for the first time on an established server routinely surfaces bugs nobody knew about.

**The multiplier chain.** X-Prison has no single method that resolves a total multiplier — pickaxe skins, pickaxe quality, enchant rewards and the multipliers module each change a payout at their own stage. Warden measures the payout at four points on its way through instead of trying to recompute it:

```
Multiplier chain for Steve (tokens)
 - Base amount: 4200
 - After enchant rewards: 1.5
 - After skins, quality and multipliers: 18
 - Multipliers module reports: 6
 - Unexplained residual: 3
 - Total factor: 27
 - Credited: 113400
```

> The skins, quality and multipliers stages share an event priority inside the core, so they are measured **together** and cannot be told apart from outside. Warden says so rather than pretending to a precision the platform does not offer.

This is the busiest event in the plugin, so the full audit is **sampled** — one payout in `audit.sample-rate` (default 200). `/xwarden audit` and `/xwarden watch` always measure in full.

**The ledger.** One row per real transaction — `/pay`, shop, withdraw, admin give, gambling, refunds.

Mining income never becomes a row of its own. At two hundred miners a row per payout window would be roughly **half a million rows a day**, nearly all of them read once by an anomaly check five minutes later and never again. So it is kept in three tiers:

| Tier | Where | Holds |
|---|---|---|
| Minute resolution | **memory only** | the last `memory-window-minutes` (default 90) — what the anomaly checks read, and what makes a recent rollback exact to the payout |
| Hourly summaries | disk | one row per player per currency per hour, written when the hour closes |
| Running totals | disk | one row per player per currency, updated in place — bounded by player count, not uptime |

Set `persist-hourly-income: false` to keep mining income in memory only. Detection is unaffected; a rollback then cannot reach back past the last restart.

**Anomaly checks**, all measured against the rest of your server over the same window rather than a fixed number, so nothing goes stale the moment somebody prestiges:

| Check | Catches | What a false positive looks like |
|---|---|---|
| `income-per-block` | each block paying far more than it pays everybody else | the only player in a high-tier mine |
| `balance-velocity` | earning far faster than anyone else right now | your best player having a good session |
| `circular-payment` | A→B→A loops — laundering or alt consolidation | friends trading, or a gang pooling money |
| `lifetime-spike` | a gain larger than the player's entire prior history | any new player, and everybody in week one |

**Rollback.** `/xwarden rollback <player> <duration>` prints exactly what it would change and changes **nothing**. `--apply` commits it. It reverses balances only — it does not undo items bought, enchants purchased or ranks gained. Mining income inside the memory window is exact to the payout; beyond it, accurate to the hour.

### Integrity

Every prison pickaxe already carries a unique identity. Warden watches for **the same identity existing in two places at once** — which has no innocent explanation, and arrives with both locations attached. It is the only check in the plugin that is proof rather than statistics.

It also tracks how many of each fingerprinted item exist, so a duplicate whose method was never caught still shows up as a count nothing accounts for; and it raises the priority of a finding that lines up with a deliberate TPS drop, because dupe attempts often ride induced lag.

`/xwarden scan` sweeps every inventory, ender chest and registered container on demand.

> **Blind spot worth knowing:** a plugin that stores items but has not registered a `ContainerSource` is invisible to the scanner. Currency notes and bombs carry no unique identity in X-Prison today, so duplicates of those cannot be detected at all.

### Automation

**Speed is not the signal. Consistency is.** Six signals, each itemised in plain language:

| Signal | What it catches |
|---|---|
| Timing variation | the strongest single signal — macros collapse toward zero |
| Timing spread | machine regularity that survives added jitter |
| Repeating pattern | a macro that randomises *inside a fixed loop* — the loop still repeats, and people do not |
| Camera movement | a clicker on a static screen; a person's camera always drifts |
| Unbroken session | mining for an hour with no chat, command, inventory or teleport |
| Movement pattern | jump loops and water buckets, by detecting the *repetition* rather than the absence of movement |

The output is a score from **0 to 100 with a breakdown**, never a yes or no, and a violation only fires when the score holds across several consecutive windows. One flat stretch is a person concentrating; a machine is still flat three windows later.

> **Read this before you promise anything to your players.** A hardware autoclicker — a weighted mouse, a soldered switch — **cannot** be told apart from a fast human on timing data alone. What does give it away is the combination of a camera that never drifts, a session that never breaks, and no incidental input at all, which is why those three carry real weight. Treat a high score as a reason to go and look, never as a verdict.

An optional **verification prompt** sends the player a code they must type back. Not answering is strong evidence and requires no accusation. **Off by default** — a player genuinely away from the keyboard fails it exactly like a macro does.

### Linked accounts

Behavioural, not just address-based, because a VPN defeats address matching on its own. Warden correlates connections, join and leave timing, the payment graph, client settings and mining fingerprints into a confidence-scored report.

Connection addresses are stored **only as a salted hash**, and the salt never leaves your server.

> **This module cannot punish anybody, and there is no setting to make it.** There is no responsible way to ban somebody for who else uses their connection, so the code to do it does not exist.

---

## Tuning

Start on `balanced` and change nothing for a week.

Every check has the same six settings:

| Setting | Meaning |
|---|---|
| `enabled` | whether the check runs at all |
| `sensitivity` | **below 1.0 is stricter, above 1.0 is more forgiving.** Change this before anything else |
| `min-samples` | how much data the check needs before it is allowed an opinion — below it, the check is *silent*, not lenient |
| `action` | `LOG`, `ALERT`, `COMMAND`, `KICK` or `BAN` |
| `vl-threshold` | how much violation level must build before the action fires |
| `vl-decay` | how much violation level drains away per minute |

A single flag adds `confidence / 100` to the violation level. A check with `vl-threshold: 5` therefore needs roughly five confident flags, and with `vl-decay: 1.0` a player who stops for five minutes is back to zero.

**Three presets ship:**

| Preset | For |
|---|---|
| `lenient` | small servers, or an owner who would rather miss a cheater than annoy a player |
| `balanced` | the default — conservative, and never punishes on its own |
| `strict` | tighter thresholds, once balanced has been quiet on your own server |

Switch with `/xwarden preset <name>`. Anything you set in `warden.yml` overrides the preset.

---

## Commands

| Command | Permission | What it does |
|---|---|---|
| `/xwarden` | `xwarden.admin` | the hub menu |
| `/xwarden flags [module]` | `xwarden.admin` | everything flagged, worst first |
| `/xwarden report <player>` | `xwarden.admin` | one screen: score, money, items, links, ledger |
| `/xwarden watch <player>` | `xwarden.watch` | audit every payout of theirs in full |
| `/xwarden audit <player>` | `xwarden.audit` | where their last payout came from, stage by stage |
| `/xwarden scan` | `xwarden.scan` | sweep every inventory for duplicates now |
| `/xwarden rollback <player> <time> [--apply]` | `xwarden.rollback` | balance reversal, dry-run by default |
| `/xwarden links [player]` | `xwarden.links` | accounts that look related |
| `/xwarden vl <player> [reset]` | `xwarden.admin` | violation levels |
| `/xwarden preset <name>` | `xwarden.admin` | switch preset and reload |
| `/xwarden reload` | `xwarden.admin` | reload the configuration |
| `/xwarden verify <code>` | *(none)* | answer a verification prompt |

### Permissions

| Node | Grants |
|---|---|
| `xwarden.admin` | every staff command and menu |
| `warden.alerts` | receive flag alerts in chat |
| `xwarden.bypass` | exempt from **every** check |
| `warden.bypass.<module>` | exempt from one module |

> Give `xwarden.bypass` to your staff and build accounts. A bypassed player is never reported.

---

## Placeholders

Requires PlaceholderAPI.

| Placeholder | Value |
|---|---|
| `%xwarden_automation_score%` | `0` – `100`, or `0` when not measured |
| `%xwarden_flags_total%` | flags ever raised against the player |
| `%xwarden_flags_<module>%` | flags from one module |
| `%xwarden_vl_<module>%` | current violation level for one module |
| `%xwarden_watched%` | `true` / `false` |
| `%xwarden_preset%` | the active preset |

---

## Performance

The block-break path is the hottest code in X-Prison, and Warden is built not to touch it:

- Detection is **O(1) per event** into **fixed-size buffers that never grow**.
- **Nothing allocates** on the block-break path.
- Every analysis runs **off the main thread**; every write is batched and asynchronous.
- Mining income never becomes a row per payout.
- The full multiplier audit is **sampled**.

> Enabling `economy.ceiling.multiple` deliberately **turns audit sampling off**, because a cap has to see every payout to enforce it. Expect the cost of `sample-rate: 1`. It ships disabled.

---

## For developers

`XWardenAPI` lets your own plugin report into the same pipeline and read back what Warden knows. Compile against Warden at `provided` scope and guard for its absence:

```java
XWardenAPI.find().ifPresent(warden -> warden.report(
        player.getUniqueId(), "economy", "mygame:impossible-win", 80,
        Map.of("Wagered", "1000", "Returned", "9999999")));
```

If your plugin stores items on a player's behalf, register a `ContainerSource` — without one, an item hidden in your storage can never be reported as a duplicate:

```java
warden.registerContainerSource(new ContainerSource() {
    public String id() { return "MyVaults"; }
    public List<HeldItem> snapshot() { return materialisedCopyOfEverythingStored(); }
});
```

`snapshot()` is called from an asynchronous task, so it must return an already-materialised list and must not touch Bukkit state.

`reportBug(source, detail)` is for defects rather than players — it reaches staff as a bug notice and never touches anybody's violation level.
