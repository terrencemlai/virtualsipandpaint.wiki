Users
- id
- username
- email
- password
- session_token

Rooms
- id
- host_id
- room_token (this gets shared to other collaborators as query string or for them to input)
- htmlURI (this is the string version of the HTML canvas element)


Room Membership (allows for guests to enter rooms without an account)
- (id)
- room_token (likely stored in frontend Session slice of state)
- guest_username (required; if the user is logged in, it will default to their account's username)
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