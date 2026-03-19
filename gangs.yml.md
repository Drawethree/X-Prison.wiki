```yaml
# Maximum amount of players in a gang
max-gang-members: 5
# Frequency of updating /gang top
gang-top-update: 1
# Maximum allowed length of gang name
max-gang-name-length: 10
# Should gang names contain colors?
color-codes-in-gang-name: true
# EventPriority for listening for gang chat (Do not touch if you do now know)
gang-chat-priority: LOW
# Can players in the same gang hit each other ?
gang-friendly-fire: false
# PAPI/MVdW Placeholders replacements
placeholders:
  gang-without: '<red>No'
  gang-in-gang: '<yellow>%gang%'
messages:
  no-permission: '<gradient:#ff0000:#ff5555><bold>GANGS</bold></gradient> <dark_gray>»</dark_gray> <yellow>You do not have permission!'
  gang-already-exists: '<gradient:#ff0000:#ff5555><bold>GANGS</bold></gradient> <dark_gray>»</dark_gray> <yellow>Gang with that name or similar name already exists!'
  gang-not-exists: '<gradient:#ff0000:#ff5555><bold>GANGS</bold></gradient> <dark_gray>»</dark_gray> <yellow>Gang with that name does not exist!'
  gang-created: '<gradient:#ff0000:#ff5555><bold>GANGS</bold></gradient> <dark_gray>»</dark_gray> <white>You have created gang <yellow>%name%<white>!'
  not-in-gang: '<gradient:#ff0000:#ff5555><bold>GANGS</bold></gradient> <dark_gray>»</dark_gray> <yellow>You are not in gang!'
  gang-not-owner: '<gradient:#ff0000:#ff5555><bold>GANGS</bold></gradient> <dark_gray>»</dark_gray> <yellow>Only gang leader is allowed to do that!'
  gang-cant-invite: '<gradient:#ff0000:#ff5555><bold>GANGS</bold></gradient> <dark_gray>»</dark_gray> <yellow>That player is already in some gang!'
  gang-invite-success: '<gradient:#ff0000:#ff5555><bold>GANGS</bold></gradient> <dark_gray>»</dark_gray> <white>You have successfully invited player %player% to join your gang!'
  gang-invite-pending: '<gradient:#ff0000:#ff5555><bold>GANGS</bold></gradient> <dark_gray>»</dark_gray> <yellow>That player has already some gang invite pending!'
  gang-invite-received: '<gradient:#ff0000:#ff5555><bold>GANGS</bold></gradient> <dark_gray>»</dark_gray> <white>You have been invited to join %gang% <white>gang! Type <yellow>/gang accept <white>to join within next <yellow>5 minutes<white>.'
  gang-player-left: '<gradient:#ff0000:#ff5555><bold>GANGS</bold></gradient> <dark_gray>»</dark_gray> <yellow>Player %player% has left your gang.'
  gang-player-joined: '<gradient:#ff0000:#ff5555><bold>GANGS</bold></gradient> <dark_gray>»</dark_gray> <white>Player %player% has joined your gang.'
  gang-joined: '<gradient:#ff0000:#ff5555><bold>GANGS</bold></gradient> <dark_gray>»</dark_gray> <white>You have joined Gang %gang%'
  gang-left: '<gradient:#ff0000:#ff5555><bold>GANGS</bold></gradient> <dark_gray>»</dark_gray> <yellow>You have left Gang %gang%'
  gang-cant-create: '<gradient:#ff0000:#ff5555><bold>GANGS</bold></gradient> <dark_gray>»</dark_gray> <yellow>Please leave your current gang in order to create a new one.'
  gang-cant-join: '<gradient:#ff0000:#ff5555><bold>GANGS</bold></gradient> <dark_gray>»</dark_gray> <yellow>Please leave your current gang in order to join a new one.'
  gang-please-disband: '<gradient:#ff0000:#ff5555><bold>GANGS</bold></gradient> <dark_gray>»</dark_gray> <yellow>Please disband your gang via /gang disband in order to leave.'
  gang-player-not-in-gang: '<gradient:#ff0000:#ff5555><bold>GANGS</bold></gradient> <dark_gray>»</dark_gray> <yellow>That player is not in gang!'
  gang-disbanded: '<gradient:#ff0000:#ff5555><bold>GANGS</bold></gradient> <dark_gray>»</dark_gray> <yellow>Your gang has been disbanded!'
  player-not-online: '<gradient:#ff0000:#ff5555><bold>GANGS</bold></gradient> <dark_gray>»</dark_gray> <yellow>That player is not online!'
  gang-no-invite-pending: '<gradient:#ff0000:#ff5555><bold>GANGS</bold></gradient> <dark_gray>»</dark_gray> <yellow>You have no pending gang invites!'
  gang-multiple-invites-pending: '<gradient:#ff0000:#ff5555><bold>GANGS</bold></gradient> <dark_gray>»</dark_gray> <yellow>You have no multiple gang invites! Please use /gang accept <gang_name> to accept one of them.'
  gang-create-broadcast: '<gradient:#ff0000:#ff5555><bold>GANGS</bold></gradient> <dark_gray>»</dark_gray> <white>%player% has created a gang %gang%'
  gang-disband-broadcast: '<gradient:#ff0000:#ff5555><bold>GANGS</bold></gradient> <dark_gray>»</dark_gray> <yellow>%gang% has been disbanded'
  gang-invalid-name: '<gradient:#ff0000:#ff5555><bold>GANGS</bold></gradient> <dark_gray>»</dark_gray> <yellow>Please provide a valid gang name.'
  invalid-value: '<gradient:#ff0000:#ff5555><bold>GANGS</bold></gradient> <dark_gray>»</dark_gray> <yellow>Please provide positive value.'
  gang-value-add: '<gradient:#ff0000:#ff5555><bold>GANGS</bold></gradient> <dark_gray>»</dark_gray> <white>You have added %value% to %gang%.'
  gang-value-remove: '<gradient:#ff0000:#ff5555><bold>GANGS</bold></gradient> <dark_gray>»</dark_gray> <white>You have removed %value% from %gang%.'
  gang-player-kicked: '<gradient:#ff0000:#ff5555><bold>GANGS</bold></gradient> <dark_gray>»</dark_gray> <gray>Player %player% was kicked from gang!'
  gang-kicked: '<gradient:#ff0000:#ff5555><bold>GANGS</bold></gradient> <dark_gray>»</dark_gray> <yellow>You have been removed from gang %gang%!'
  gang-full: '<gradient:#ff0000:#ff5555><bold>GANGS</bold></gradient> <dark_gray>»</dark_gray> <yellow>Your gang is full!'
  gang-chat-off: '<gradient:#ff0000:#ff5555><bold>GANGS</bold></gradient> <dark_gray>»</dark_gray> <gray>You have toggled gang chat <yellow>OFF'
  gang-chat-on: '<gradient:#ff0000:#ff5555><bold>GANGS</bold></gradient> <dark_gray>»</dark_gray> <gray>You have toggled gang chat <white>ON'
  gang-chat-format: '<gradient:#ff0000:#ff5555><bold>[GC]</bold></gradient> <white>%player% <dark_gray>»</dark_gray> <white>%message%'
  gang-top-updating: '<gradient:#ff0000:#ff5555><bold>GANGS</bold></gradient> <dark_gray>»</dark_gray> <yellow>Please wait, gang top is updating!'
  gang-name-long: '<gradient:#ff0000:#ff5555><bold>GANGS</bold></gradient> <dark_gray>»</dark_gray> <yellow>Gang name must contain max 10 characters.'
  gang-name-colors: '<gradient:#ff0000:#ff5555><bold>GANGS</bold></gradient> <dark_gray>»</dark_gray> <yellow>Gang name must not contain colors.'
  gang-rename: '<gradient:#ff0000:#ff5555><bold>GANGS</bold></gradient> <dark_gray>»</dark_gray> <white>Your Gang was renamed to %gang%.'
  gang-force-rename: '<gradient:#ff0000:#ff5555><bold>GANGS</bold></gradient> <dark_gray>»</dark_gray> <white>You have renamed %player%''s gang to %gang%'
  gang-name-restricted: '<gradient:#ff0000:#ff5555><bold>GANGS</bold></gradient> <dark_gray>»</dark_gray> <yellow>That name contains restricted words!'
gang-help-menu:
  - '<yellow><strikethrough>-------<white><strikethrough>-------<yellow><strikethrough>--------<white><strikethrough>--------<yellow><strikethrough>--------<white><strikethrough>-------<yellow><strikethrough>-------'
  - '<yellow><bold>GANG HELP MENU'
  - '<yellow><strikethrough>-------<white><strikethrough>-------<yellow><strikethrough>--------<white><strikethrough>--------<yellow><strikethrough>--------<white><strikethrough>-------<yellow><strikethrough>-------'
  - '<yellow>/gang create [name]'
  - '<yellow>/gang invite [player]'
  - '<yellow>/gang kick [player]'
  - '<yellow>/gang info [player]'
  - '<yellow>/gang rename [new_gang_name]'
  - '<yellow>/gang chat'
  - '<yellow>/gang top'
  - '<yellow>/gang accept'
  - '<yellow>/gang leave'
  - '<yellow>/gang disband'
  - '<yellow><strikethrough>-------<white><strikethrough>-------<yellow><strikethrough>--------<white><strikethrough>--------<yellow><strikethrough>--------<white><strikethrough>-------<yellow><strikethrough>-------'
gang-admin-help-menu:
  - '<yellow><strikethrough>-------<white><strikethrough>-------<yellow><strikethrough>--------<white><strikethrough>--------<yellow><strikethrough>--------<white><strikethrough>-------<yellow><strikethrough>-------'
  - '<yellow><bold>GANG ADMIN HELP MENU'
  - '<yellow><strikethrough>-------<white><strikethrough>-------<yellow><strikethrough>--------<white><strikethrough>--------<yellow><strikethrough>--------<white><strikethrough>-------<yellow><strikethrough>-------'
  - '<yellow>/gang value add [gang] [value]'
  - '<yellow>/gang value remove [gang] [value]'
  - '<yellow>/gang admin add [player] [gang]'
  - '<yellow>/gang admin remove [player] [gang]'
  - '<yellow>/gang admin rename [player] [new_gang_name]'
  - '<yellow>/gang admin disband [gang]'
  - '<yellow><strikethrough>-------<white><strikethrough>-------<yellow><strikethrough>--------<white><strikethrough>--------<yellow><strikethrough>--------<white><strikethrough>-------<yellow><strikethrough>-------'
gang-info-format:
  - '<dark_gray><strikethrough>-------------------------------'
  - '<yellow>● <yellow>%gang% <white>Gang'
  - '<yellow>● <white>Owner <dark_gray>» <yellow>%gang_owner%'
  - '<yellow>● <white>Members <dark_gray>» <yellow>%gang_members%'
  - '<yellow>● <white>Value <dark_gray>» <yellow>%gang_value%'
  - '<yellow>● <white>Top Placement <dark_gray>» <yellow>%gang_top%'
  - '<dark_gray><strikethrough>-------------------------------'
gang-top-format:
  - '<yellow><strikethrough>-------<white><strikethrough>-------<yellow><strikethrough>--------<white><strikethrough>--------<yellow><strikethrough>--------<white><strikethrough>-------<yellow><strikethrough>-------'
  - '<yellow><bold>Gang Toplist'
  - '<yellow><strikethrough>'
  - '{FOR_EACH_GANG} <yellow>● <white>%position%. <yellow>%gang% <dark_gray>» <white>%value% <yellow>Values'
  - '<yellow><strikethrough>-------<white><strikethrough>-------<yellow><strikethrough>--------<white><strikethrough>--------<yellow><strikethrough>--------<white><strikethrough>-------<yellow><strikethrough>-------'
gang-disband-gui-title: "Disband your gang?"
# What words should not a gang name contain
restricted-names:
  - shit
# Command aliases for /gangs command
gangs-command-aliases:
  - gang
  - gangs
```