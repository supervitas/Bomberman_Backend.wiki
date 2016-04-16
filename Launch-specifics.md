## .jar parameters
While launching jarred file you can specify custom directory and name of `server.properties` settings file:
`Bomberman-server.jar [<server_properties>]`

- `[<server_properties>]` is an optional parameter. Should always be at the first place. Should be a correct relative or absolute path to custom settings file. Default – `server.properties`.

## .properties fields
- `ip = 0.0.0.0` -- specifies ip address server will try to launch on and listen to.
- `port = 80` -- specifies port server will launch on and listen to.
- `db_type = production` -- specifies database type. `hash` will create HashMap that will last only until server is closed. `debug` will drop old MySQL "_debug" schema and create new one. `production` will use already existing MySQL scehema and append new values.
- `db_domain = localhost` -- specifies domain on which MySQL server is running. This is `localhost` in 99% cases.
- `db_port = 3306` -- specifies MySQL server port @ db_domain.
- `db_name = bomberman_db` -- specifies name of production schema.
- `db_user = bomberman_db_user` -- specifies login of production MySQL user.
- `db_password = bomberman_db_password`  -- specifies password of production MySQL user.
- `db_creation_method = update` -- specifies Hibernate "hibernate.hbm2ddl.auto" property. Usually you don't need to change this. `update` means that new data will be appended to tables instead of dropping them.
- `db_name_debug = bomberman_db_debug` -- specifies name of debug schema.
- `db_user_debug = bomberman_db_user_debug` -- specifies login of debug MySQL user.
- `db_password_debug = bomberman_db_password_debug`  - specifies password of debug MySQL user.
- `db_creation_method_debug = create-drop` -- specifies Hibernate "hibernate.hbm2ddl.auto" property. Usually you don't need to change this. `create-drop` means that tables will be cleansed before new data will be written to tables.
- `db_root_password = root` -- specify this setting only in case you are launching server first time and don't want to create debug or production schemas on your own.
- `ws_timeout = 60000` -- sets some "timeout" property of websocket to 60 seconds. 
