Scapegoat uses token authentication, specifically JWT. A token would normally contain the following claims:
```
{
  "sub": "cmh8nt4rdsu3b4jz7uykgh30",
  "name": "admin",
  "roles": [
    "Admin"
  ],
  "iat": 1752233659,
  "exp": 1754825659
}
```

Tokens can have a default duration or an extended duration that can be set in the `.env` file.

Obtain a token by sending user credentials as a POST request to the /login endpoint.

```
{
  "username": "test",
  "password": "secret"
}
```

Thereafter for subsequent API requests, add an `Authorization` header with value `Bearer <token>` to the request.