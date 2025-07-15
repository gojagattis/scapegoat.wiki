To obtain a resultset of filtered records, make a `GET` query to the resource and add a `where` query parameter to the request in the format of field, operator, value e.g. `/users?where=active,equals,true` will return only active users.

The list of supported operators is the same as Prisma i.e. `equals`, `not`, `in`, `notIn`, `lt`, `lte`, `gt`, `gte`, `contains`, `startsWith` and `endsWith`. These operators can further be combined with `OR`, `AND` and `NOT` to produce complex filters.

`/users?where=@(OR@name,contains,john@name,contains,ann)` returns a list of users who's names contain `john` **_or_** `ann`. 

`/users?where=@(AND@active,equals,true@username,contains,ann)` returns a list of users who are active **_and_** who's name contains `ann`.

`/users?where=@(NOT@active,equals,true@username,contains,ann)` returns a list of users who are **_not_** active and who's name **_does not_** contain `ann`

`OR`, `AND` and `NOT` can also be combined into a single query e.g `/users?where=@(NOT@username,contains,ann)@(AND@active,equals,false)` returns records where the username **_does not_** contain `ann` **_and_** are not active

Filtering can be combined with selecting only particular fields in the resultset **_and_** including relation e.g `/users?where=@(NOT@username,contains,am)@(AND@active,equals,false)&select=username,active,roles@name` in addition to the above filtering will only include username and active fields in the resultset as well as the name of the roles relation:

```
{
  "schemas": {},
  "count": 3,
  "data": [
    {
      "username": "berry",
      "active": false,
      "roles": []
    },
    {
      "username": "popo",
      "active": false,
      "roles": [
        {
          "name": "Contractor"
        }
      ]
    },
    {
      "username": "bimsi",
      "active": false,
      "roles": [
        {
          "name": "User"
        }
      ]
    }
  ]
}
```