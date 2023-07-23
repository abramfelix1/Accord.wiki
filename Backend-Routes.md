## AUTHENTICATION
---

### GET THE CURRENT USER
* Method: "GET"
* URL: "/current"

### LOGIN A USER
* Method: "POST"
* URL: "/current"

### SIGNUP A USER
* Method: "POST"
* URL: "/users"

### LOG OUT A USER
* Method: ”DELETE”
* URL: “/current”

## SERVERS
---

Returns all servers

### GET ALL SERVERS
Method: “GET”
URL: “/servers”

### GET DETAILS OF A SERVER SPECIFIED  BY ITS ID

Returns the details of a server by its ID

* Method: “GET”
* URL: “/servers/<int: id>”

### CREATE A SERVER

Creates and returns a new server

* Method: “POST”
* URL: “/servers”

### EDIT A SERVER

Updates and returns an existing server

* Method: “PUT”
* URL: “/servers/<int: id>”

### DELETE A SERVER

Deletes an existing server

* Method: “DELETE”
* URL: “/servers/<int: id>”

## CHANNELS
---

### GET ALL SERVER CHANNELS

Returns all server’s channels

* Method: “GET”
* URL: “/server-channels”

### GET A SERVER CHANNEL DETAILS BY ITS ID

Returns the details of a channel by its ID

* Method: “GET”
* URL: “/server-channels/<int: id>”

### CREATE A SERVER CHANNEL

Creates and returns a new server channel

* Method: “POST”
* URL: “/server-channels”

### EDIT A SERVER CHANNEL

Updates and returns an existing server channel

* Method: “PUT”
* URL: “/server-channels/<int: id>”

### DELETE A SERVER CHANNEL

Deletes an existing server channel

* Method: “DELETE”
* URL: “/server-channels/<int: id>”

LIVE CHAT (Chat Rooms)
---

### GET A LIVE CHAT BY CHANNEL ID

Returns a live chat by channel Id

* Method: “GET”
* URL: “/live-chats”


### CREATE A LIVE CHAT

Creates and returns a live chat

* Method: “POST”
* URL: “/live-chats”

## DIRECT MESSAGES
---

### GET All DIRECT MESSAGES

Returns direct messages

* Method: “GET”
* URL: “/direct-messages”

### GET A DIRECT MESSAGE BY ITS ID

Returns the details of a message by its ID

* Method: “GET”
* URL: “/direct-messages/<int: id>”

### CREATE A DIRECT MESSAGE

Creates and returns a direct message

* Method: “POST”
* URL: “/direct-messages”


### DELETE A DIRECT MESSAGE

Deletes an existing direct message

* Method: “DELETE”
* URL: “/direct-messages/<int:id>”
