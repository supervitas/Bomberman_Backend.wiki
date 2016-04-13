#REST API
Though it is only a name. It is not stateless as it uses cookies to manage sessions.

## <ip>/api/users
### GET /
`GET http://tekhno-bomberman.tk/api/users/` will render json array of all existing users.
### GET /<id>
`GET http://tekhno-bomberman.tk/api/users/10` will return json like
```json
{
    id: 8,
    login: "login_string",
    score: 9999
}
```
### PUT /
`PUT http://tekhno-bomberman.tk/api/users/` will create new user if the following json is sent among:
```json
{
    login: "login_string",
    password: "password_string"
}
```
It will return json with new user id and also will autologin user.
```json
{
    id: 12
}
```
### POST /
`POST http://tekhno-bomberman.tk/api/users/` will update current user if the authorization cookie is specified and following json is sent among:
```json
{
    login: "login_string",
    password: "password_string"
}
```
It will update `password` field and return json with current user id.
```json
{
    id: 12
}
```
### DELETE /<id>
`DELETE http://tekhno-bomberman.tk/api/users/` will permanently erase all traces of current user if the authorization cookie is specified. It will return `{}` regardless of was deletion successful or not.
