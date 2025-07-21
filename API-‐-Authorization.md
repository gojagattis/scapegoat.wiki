Scapegoat implements Role-Based Access Control(RBAC) to restrict access to the API endpoints. CRUD access is mapped to HTTP verbs:

| CRUD     | HTTP    |
| -------- | ------- |
| Create   | POST    |
| View     | GET     |
| Update   | PUT     |
| Delete   | DELETE  |

Roles and permissions are managed via the `/roles` and `/permissions` endpoints respectively. While a role can be any unique name, each permission specifies the name of the role, the name of the resource, the action and ownership and a comma-separated list of attributes (fields) of that that resource to be allowed or denied:

| Role     | Resource | Action     | Attributes  |
| -------- | -------- | ---------- | ----------- |
| User     | profiles | update:own | *,!password |

The above permission states that for the `User` role and the `proifles` resource (endpoint), the holder of this permission can only `update their own` profile (ownership or possession) and can `view all attributes except password`. We shall look at action and attributes in detail

### Action and Ownership
There are four possible actions for each resource `create`, `read`, `update` and `delete`.

Every resource defined in Scapegoat adheres to the concept of ownership or possession. There are two possible values `own` and `any` and they are appended to the action with a semi-colon. `own` means that the particular permission is application only for resources _owned_ by the user. Resource ownership is determined in the following order:
1. If the resource has a field mapped to the `users` table (by any name) in a -to-one relationship i.e. not a list of users, then this user field is used to determine resource ownership.
2. If the above is not defined then the `creator` field is used for determining resource ownership.

`any` implies that the user has permission over any instance of the resource irrespective of who the owner is. `any` is usually granted to admin roles.

### Attributes
Access to attributes of a resource are granted or denied using Glob notation. `*` means access to all fields. Instead of * you can also specify a list of specific attributes to return like firstName, lastName, dateOfBirth etc. Attributes are currently only used to filter out fields returned or removed in a resultset. To remove a field prepend it with `!` e.g. `!password` will remove the password field the resultset.