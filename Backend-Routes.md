## AUTHENTICATION

### GET THE CURRENT USER
* Method: "GET"
* URL: "api/auth"

### LOGIN A USER
* Method: "POST"
* URL: "api/auth/login"

### SIGNUP A USER
* Method: "POST"
* URL: "api/auth/signup"

### LOG OUT A USER
* Method: ”DELETE”
* URL: “api/auth/logout”

## SERVERS


### GET ALL SERVERS

Returns all servers

* Method: “GET”
* URL: “api/servers”

### GET ALL SERVERS OF A USER

Returns all servers by user ID

* Method: “GET”
* URL: “api/users/servers”

### GET DETAILS OF A SERVER SPECIFIED BY ITS ID

Returns the details of a server by its ID

* Method: “GET”
* URL: “api/servers/<int:id>”

### CREATE A SERVER

Creates and returns a new server

* Method: “POST”
* URL: “api/servers”

### EDIT A SERVER

Updates and returns an existing server

* Method: “PUT”
* URL: “api/servers/<int:id>”

### DELETE A SERVER

Deletes an existing server

* Method: “DELETE”
* URL: “api/servers/<int:id>”

## CHANNELS


### GET ALL SERVER CHANNELS BY SERVER ID

Returns all server’s channels

* Method: “GET”
* URL: “api/server/<int:id>/channels”

### GET A SERVER CHANNEL DETAILS BY ITS ID

Returns the details of a channel by its ID

* Method: “GET”
* URL: “api/channels/<int:id>”

### CREATE A SERVER CHANNEL

Creates and returns a new server channel

* Method: “POST”
* URL: “api/server/<int:id>/channels”

### EDIT A SERVER CHANNEL

Updates and returns an existing server channel

* Method: “PUT”
* URL: “api/channels/<int:id>”

### DELETE A SERVER CHANNEL

Deletes an existing server channel

* Method: “DELETE”
* URL: “api/channels/<int:id>”

## LIVE CHAT (Chat Rooms)


### GET A LIVE CHAT BY CHANNEL ID

Returns a live chat by channel Id

* Method: “GET”
* URL: “api/channels/<int:id>/messages”


### CREATE A LIVE CHAT

Creates and returns a live chat

* Method: “POST”
* URL: “api/channels/<int:id>/messages”

## DIRECT MESSAGES


### GET All DIRECT MESSAGES

Returns direct messages

* Method: “GET”
* URL: “api/channels/<channelID>/messages”

### GET A DIRECT MESSAGE BY ITS ID

Returns the details of a message by its ID

* Method: “GET”
* URL: “api/messages/<int: id>”

### CREATE A DIRECT MESSAGE

Creates and returns a direct message

* Method: “POST”
* URL: “api/channels/<int:id>/messages”


### DELETE A DIRECT MESSAGE

Deletes an existing direct message

* Method: “DELETE”
* URL: “api/messages/<int:id>”
