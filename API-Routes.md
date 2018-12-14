This server has private and public routes, while public ones can be accessed by everyone, a valid JWT Token is needed for the private ones.

### Public Routes
* /api/register --> This route is responsible to register a user with his Username, password, Diffie-Hellman public information, DH signed public information and RSA public key (_There is a security flaw in this implementation_)
* /api/signin --> This route allows a user to sign in with his username and password, if correct, he gets a JWT token with 24h time until expiration.

### Private Routes