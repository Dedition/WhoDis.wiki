# API Documentation

# API Endpoints
## users
* GET /api/users/:id - returns a user's info
* POST /api/users - creates a user

## session
* POST /api/session - log in
* DELETE /api/session - log out

## servers
* GET /api/servers - returns all servers
* GET /api/servers/:id - returns a specific server
* POST /api/servers - creates a server
* PATCH /api/servers/:id - edits a server
* DELETE /api/servers/:id - deletes a server

## server_users
* POST /api/server_users - creates a user to server relationship
* DELETE /api/server_users/:id - deletes a user to server relationship

## channels
* GET /api/channels- returns all channels
* GET /api/channels/:id - returns a specific channel
* POST /api/channels- creates a channel
* PATCH /api/channels/:id - edits a channel
* DELETE /api/channels/:id - deletes a channel

## channel_messages
* POST /api/messages - creates a message
* PATCH /api/messages/:id - edits a message
* DELETE /api/messages/:id - deletes a message

## friends
* GET /api/friends - returns all user's friends
* POST /api/friends - adds a friend
* DELETE /api/friends/:id - remove a friends



