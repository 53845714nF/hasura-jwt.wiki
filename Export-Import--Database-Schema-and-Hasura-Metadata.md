## Export Database Schema and Hasura Metadata
```bash
.\hasura.exe metadata export
.\hasura.exe migrate create "init" --from-server
.\hasura.exe seed create roles --from-table user_roles
```

## Import Database Schema and Hasura Metadata
```bash
.\hasura.exe migrate apply
.\hasura.exe metadata apply
.\hasura.exe seed apply
```
