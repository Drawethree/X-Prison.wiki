# How to migrate mines from other plugins
Supported plugins: **JetsPrisonMines, MineResetLite, CataMines**
* Each migration is done via in-game command **/mines migrate**, which opens Migration GUI.
* Migration GUI shows a list of possible migrations, depending which of the plugins you have installed on your server.
* During migration process, you can see if migration was completed or skipped, if mine was already existing.
* Please note, not all settings can be migrated - UPC can migrate only things that can be accessed by APIs provided by the plugins above.

# JetsPrisonMines
### Migrates
* Region
* Teleport Location
* Mine blocks
* Reset percentage
* Reset type
* Reset broadcast
* Mine Effects
### Does not Migrate
* Holograms

# MineResetLite
### Migrates
* Region
* Teleport Location
* Mine blocks
### Does not Migrate (MRL does not have these features)
* Holograms
* Reset percentage (50% as default)
* Reset type (Gradual as default)
* Reset broadcast (true as default)
* Mine Effects (none as default)

# CataMines
### Migrates
* Region
* Teleport Location
* Mine blocks
### Does not Migrate (MRL does not have these features)
* Holograms
* Reset percentage (50% as default)
* Reset type (Gradual as default)
* Reset broadcast (true as default)
* Mine Effects (none as default)



