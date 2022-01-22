``` yaml
MySQL: 
  Enable: false
  Hostname: localhost
  Port: 3306
  Database: server
  Username: admin
  Password: admin
  Table_prefix: ''
  Protocol: 'jdbc:mysql:'
  Parameters: sslMode=DISABLED&connectionTimeout=3000&socketTimeout=3000
```

Use this section to connect CakeTwitch to your MySQL database. In case it's disabled, CakeTwitch will use SQLite instead. Use another table prefix in case you're gonna use a database shared with other plugins. Table prefixes are required, as CakeTwitch updates every table that starts with this prefix. This means that, if CakeTwitch is using a MySQL database with more tables, it'll treat them as CakeTwitch' tables too, deleting them or modifying them.

Use the protocol to change the database connection protocol. This is used in case you use another kind of connector for CakeTwitch. If that's not the case, or you're not experienced with this kind of things, leave it as default. Modify the parameters in case you want to specify SQL connection parameters. If you're not experienced with this too, you can leave it as default.

_CakeTwitch is not prepared to use SSL, or at least it has not been tested yet._