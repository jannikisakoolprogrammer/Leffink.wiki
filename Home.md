# Welcome to the Leffink wiki!

Computer starts up the Server.  Server has an IP and a PORT.

## Server
The server hosts a single game.  If a client readies up,  then the other clients have 10 seconds to enter.  If all players take away their "ready up" decision, then no game is started.
If a logged in client doesn't enter, that client then has to wait, but can chat.

## Client
A client starts up.  The client sees the following options:
- Register
- Login
- Quit

### Register
The client needs to provide two things:
- Username
- Password

The client sends those things and registers.
The server accepts the information, and checks the following:
- Is the username already taken?
- Has the username the accepted minimum length?
- Is the password strong enough?

If yes, the server creates a user-profile (Database) etc.  Encryption and salting is used here.  The client actually does the encryption.
The server sends the message "success".

The client receives the information about the successful registration.
The client can now log in by clicking on "Login".


### Login
The client provides username and password.  The server checks those things.
If they match, the client is logged in, otherwise not.

The client can enter a game now to play or to observe.

### Quit
Quits the game and closes all network connections.