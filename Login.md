# Login process 

## Login to get JWT

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant H as Hasura
    participant J as Hasura JWT
    participant P as Postgress
    U->>+H: GraphQL mutation Login(Email, Password)
    H->>J: HTTP POST (Email, Password)
    
    J->>H: GraphQL Query UserByEmail(Email)
    H->>P: SQL Query select User
    P-->>H: SQL User exist
    H-->>J: GraphQL Resp User exist
    
    J->>H: GraphQL Query GetUserRoles(id)
    H->>P: SQL Query get role
    P-->>H: SQL resp user role
    H-->>J: GraphQL Resp User role

    J-->>H: HTTP Resp Token 
    H-->>U: GraphQL Resp Token
```