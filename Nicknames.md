# Nicknames

The Nicknames module stores a display nickname for each player. It is a lightweight persistence layer used by other modules and addons (e.g. the Dashboard) to show a human-readable name rather than the raw UUID or Minecraft username.

---

## Overview

| Feature | Details |
|---------|---------|
| Storage | Database |
| Purpose | Provide display names to other modules and addons |
| Standalone commands | None (managed by other systems) |

---

## Notes

The Nicknames module does not expose player-facing commands of its own. Nicknames are set and read programmatically by the plugin's API or by addons such as the [Dashboard](https://github.com/Drawethree/X-Prison/wiki/Dashboard).

---

## Related Pages

- [Developer API](https://github.com/Drawethree/X-Prison/wiki/Developer-API)
- [Dashboard](https://github.com/Drawethree/X-Prison/wiki/Dashboard)
