```yaml
#Database type. You can either use SQLite or MySQL. When selecting MySQL please do not forget to set your credentials.
database_type: SQLite
#MySQL Credentials
mysql:
  host: localhost
  port: 3306
  database: dbName
  username: dbUser
  password: dbPass
#Plugin modules. You can easily enable/disable each module.
modules:
  tokens: true
  gems: true
  ranks: true
  multipliers: true
  enchants: true
  autosell: true
  autominer: true
```