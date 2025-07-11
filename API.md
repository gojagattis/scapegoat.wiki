Scapegoat generates a standard REST API for CRUD operations.

To begin, obtain a token by sending user credentials as a `POST` request to the `/login` endpoint.
```
{
  "username": "test",
  "password": "secret"
}
```

Each model defined in the schema gets converted into a separate route with standard `GET`, `POST`, `PUT` and `DELETE` endpoints. `GET` by itself returns a list of the latest n number of records for the corresponding resource, where n is the page size set in `common.js` e.g. `/widgets`. If a resource identifier is added to the request, a single resource with the given identifier is returned, provided the such a resource exists and the user has permission to access it e.g. `/widgets/xo4paie3irxhr3em227ivxeo`.

Scapegoat recommends using CUID2 for identifiers.

