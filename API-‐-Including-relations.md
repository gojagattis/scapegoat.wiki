Any number of relations can be included in the resulset by making a `GET` request to the resource and including the `include` query parameter with a comma-separated list of relations to include e.g. `/users?include=addresses,profile,roles`

To include a nested relation add it within `@(...)` e.g. `/users?include=roles@(permissions)` will fetch all roles and all permissions for each role of the user. Relations at any depth can be included by nesting `@(...)` e.g. `/users?include=roles@(permissions@(metadata))` but be aware that it may result in a large object graph being returned. 

One way to avoid a very large resultset is to only include the specific fields of the relation that are required e.g. `/users?include=roles@name@(permissions@resource@action)` will only select the name fields from roles and the resource and action fields from permission.

To not select any fields from a relation add `!` after it e.g. `/users?include=roles!@(permissions)` will only select the permissions for each role.