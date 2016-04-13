
# Attaining connection
In order to connect to Bomberman-server via webswocket connect to `GET ws://tekhno-bomberman.tk/game` with correct authentication cookie. You can check whether you are authenticated by accessing `GET http://tekhno-bomberman.tk/api/session`.

# Message structure
JSON messages with following structure are sent via websocket:
```json
{
    type: "<message_type>",
    [additional fields]
}
```
## message_type
- `object_spawned`[↓](#object_spawned) -- sent by server to client. Used to notify client if a new entity on map had been spawned (either during gameplay: things like bombs and bombs' rays or during world creation when bombermen, undestructible and destructible walls are stationed).
- `object_destroyed`[↓](#object_destroyed) -- sent by server to client.  Used to notify client if an existing entity had been destroyed (e.g. bomberman has died, bonus has been picked up or wall has been destroyed).
- `object_changed`[↓](#object_changed) -- sent by server to client or by client to server. Used to notify another side if bomberman has moved. (Or its parameters has been changed -- not used)
- `user_state_changed`[↓](#user_state_changed) -- sent by server to client or by client to server. Used to notify another side if user has joined, has pressed "ready" button, has decided to quit the game, etc.
- `chat_message`[↓](#chat_message) -- sent by server to client or by client to server. Used to notify another side if a new room chat message is sent. **Not used!**
- `game_over`[↓](#game_over) -- sent by server when only one bomberman is still alive. Or zero bombermen.
- `world_created`[↓](#world_created) -- sent by server when all clients have pressed "ready" button.

##object_spawned
`id` -- unique object identifier.
`object_type` -- type of instantiated object. Can be `undestructible_wall`, `destructible_wall`, `bomberman`, `bonus_decrease_bomb_explosion_delay`, `bonus_decrease_bomb_spawn_delay`, `bonus_increase_bomb_range`.
`x` and `y` are coordinates in range `[0..width]` and `[0..height]`. `width` and `height` are usually 32 by 32, but can be different. Refer to `world_created` event.
```json
{
    type: "<message_type>",
    id: <integer>,
    object_type: "<object_type>",
    x: <integer>,
    y: <integer>
}
```