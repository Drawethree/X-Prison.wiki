# How to migrate mines from other plugins
Supported plugins: **JetsPrisonMines, MineResetLite**
* Each migration is done via command **/mines migrate [plugin]**
* During migration process, you can see if migration was completed, failed or skipped.
* Please not not all settings can be migrated - UPC can migrate only things that can be accessed by APIs.

# JetsPrisonMines
* /mines migrate JetsPrisonMines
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
* /mines migrate MineResetLite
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



