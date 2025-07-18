Scapegoat implements Role-Based Access Control(RBAC) to restrict access to the API endpoints. CRUD access is mapped to HTTP verbs:

| CRUD     | HTTP    |
| -------- | ------- |
| Create   | POST    |
| View     | GET     |
| Update   | PUT     |
| Delete   | DELETE  |

Roles and permissions are managed via the `/roles` and `/permissions` endpoints respectively.