

## ER-Diagram of the Database

```mermaid
erDiagram
    USER ||--|{ ASSIGNED_USER_ROLES : has
    USER {
        uuid id
        string name
        string email
        string password
    }
    ASSIGNED_USER_ROLES }|--|| USER_ROLE : has
    ASSIGNED_USER_ROLES {
        uuid user_id
        string user_role_name
    }
    USER_ROLE {
        string name
    }
```


Use `gen_random_uuid()` function un uuid. Create a the role `user` in user_role.
More information at: [Hasura Migrations](https://github.com/53845714nF/hasura-jwt/blob/main/hasura/migrations/default/1707348091521_init/up.sql)