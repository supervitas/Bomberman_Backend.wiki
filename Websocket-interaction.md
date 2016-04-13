
# Attaining connection
In order to connect to Bomberman-server via webswocket connect to `GET ws://<ip>/game` with correct authentication cookie. You can check whether you are authenticated by accessing `GET http://<ip>/api/session`.

# Message structure
JSON messages with following structure are sent via websocket:
```json
{
    type: "<message_type>",
    [additional fields]
}
```
## message_type
- `object_spawned` -- sent by server to client. Used to notify client if a new entity on map had been spawned (either during gameplay: things like bombs and bombs' rays or during world creation when bombermen, undestructible and destructible walls are stationed).
- `object_destroyed` -- sent by server to client.  Used to notify client if an existing entity had been destroyed (e.g. bomberman has died, bonus has been picked up or wall has been destroyed).
- `object_changed` -- sent by server to client or by client to server. Used to notify another side if bomberman has moved. (Or its parameters has been changed -- not used)