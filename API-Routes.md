This server has private and public routes, while public ones can be accessed by everyone, a valid JWT Token is needed for the private ones.

### Public Routes
* POST /api/register --> This route is responsible to register a user with his Username, password, Diffie-Hellman public information, DH signed public information and RSA public key (_There is a security flaw in this implementation_).
* POST /api/signin --> This route allows a user to sign in with his username and password, if correct, he gets a JWT token with 24h time until expiration.


***


### Private Routes
* GET /allmessages --> This route retrieves all messages from the database.
* POST /messages --> This route creates a new message.
* GET /message/:messageId --> Reads a message of a given ID
* PUT /message/:messageId --> Updates a message of a given ID
* DELETE /message/:messageId --> Deletes a message of a given ID
* GET /messages/:receiver --> Retrieves all messages where the given username is the receiver
* GET /messages/new/:receiver --> Retrieves all messages where the given username is the receiver and the status of the message is new
* GET /messages/sent/:sender --> Retrieves all messages where the given username is the sender
* GET /api/users/:username --> Retrieves information of a given username