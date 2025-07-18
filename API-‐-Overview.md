Scapegoat generates a standard REST API for CRUD operations.

Each model defined in the schema gets converted into a separate route with standard `GET`, `POST`, `PUT` and `DELETE` endpoints. `GET` by itself returns a list of the latest n number of records for the corresponding resource, where n is the page size set in `common.js` e.g. `/widgets`. If a resource identifier is added to the request, a single resource with the given identifier is returned, provided the such a resource exists and the user has permission to access it e.g. `/widgets/xo4paie3irxhr3em227ivxeo`. Scapegoat recommends using CUID2 for identifiers.

When querying for multiple records, standard query parameters that can be included in the query string include `skip`, `take`, `order` and `sort`. `order` can be any scalar field from the resource being queried, the default being `created`. Values for `sort` include `asc` and `desc`(default)
