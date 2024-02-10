# Sign up process 

## Sign up with email verification

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant H as Hasura
    participant J as Hasura JWT
    participant P as Postgress
    participant M as SMTP server
    U->>+H: GraphQL mutation Signup(Name, Email, Password)
    H->>J: HTTP POST (Name, Email, Password)
    J->>H: GraphQL Query UserByEmail(Email)
    H->>P: SQL Query select User
    P-->>H: SQL User dose not exist
    H-->>J: HTTP Resp User dose not exist
    J->>M: Send verification email
    J-->>H: HTTP Resp Status
    H-->>U: GraphQL Resp Status 
    M->>U: Verivication email
    U->>J: Click Verificaton link
    J-->>U: Successful verification
    J->>H: GraphQL CreateUserMutation(Name, Email,PasswordHash)
    H->>P: SQL Create User
    P->>P: SQL Fuction create_assigned_user_role(user.id, 'user')
    P-->>H: SQL Successful User created
    H-->>J: HTTP Resp Successful User created 
```

## Sign up without email verification

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant H as Hasura
    participant J as Hasura JWT
    participant P as Postgress
    U->>+H: GraphQL mutation Signup(Name, Email, Password)
    H->>J: HTTP POST (Name, Email, Password)
    J->>H: GraphQL Query UserByEmail(Email)
    H->>P: SQL Query select User
    P-->>H: SQL User dose not exist
    H-->>J: HTTP Resp User dose not exist
    J->>H: GraphQL CreateUserMutation(Name, Email,PasswordHash)
    H->>P: SQL Create User
    P->>P: SQL Fuction create_assigned_user_role(user.id, 'user')
    P-->>H: SQL Successful User created
    H-->>J: HTTP Resp Successful User created 
    J-->>H: HTTP Resp Status
    H-->>U: GraphQL Resp Status
  ```  