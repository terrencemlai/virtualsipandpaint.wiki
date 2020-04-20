Users
- id
- username
- email
- password
- session_token

Rooms
- id
- host_id
- room_token
- htmlURI (this is the string version of the HTML canvas element)


Room Membership
- (id)
- room_token
- guest_id (randomly generated, but stored in frontend state under Session slice)
- guest_username
- user_id (not required, if user is also logged in)


Saved Artworks (user would have to be logged in)
- id
- user_id
- htmlURI (this is the string version of the HTML canvas element)

_Routes_

* * /rooms/:id
* * /users/:id/savedartworks
* * /users/:id/savedartworks/:id (this might be a modal)
* * /users/login
* * /users/register