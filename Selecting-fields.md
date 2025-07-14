Scapegoat provides a simple grammar for advanced querying.

To select only particular fields in the resultset send a `GET` request with the query parameter `select` and a comma separated list of fields required e.g. `/users?select=username,description` returns 
```
{
  "schemas": {},
  "count": 26,
  "data": [
    {
      "username": "bahadur",
      "description": "last mughal emperor"
    },
    {
      "username": "akbar",
      "description": "greatest mughal ruler"
    },
    ...
  ]
}
```

Also applies to the single resource e.g. `/users/mxzmpp68vyc1ekz193dgn38h?select=username,description`

Use of this pattern **eliminates over-fetching** data and is particularly suited for mobile app backends.




