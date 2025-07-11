Scapegoat generates a standard REST API for CRUD operations.

To begin, obtain a token by sending user credentials as a `POST` request to the `/login` endpoint.
```
{
  "username": "test",
  "password": "secret"
}
```

Each model defined in the schema gets converted into a separate route with standard `GET`, `POST, `PUT` and `DELETE` endpoints. 