## Basic Query Roles
1. Using PSQL commands
    ```bash
    sudo -u postgres psql
    postgres=# \du
    postgres=# \drg
    ```
1. Query roles information from `pg_roles`
    ```sql
    SELECT
        rolname AS role_name,
        rolsuper AS is_superuser,
        rolinherit AS inherit_privileges,
        rolcreaterole AS create_role,
        rolcreatedb AS create_database,
        rolcanlogin AS can_login,
        rolreplication AS replication,
        rolbypassrls AS bypass_rls,
        rolvaliduntil AS valid_until
    FROM pg_roles
    ORDER BY rolname;
    ```
1. Query permission form `information_schema`
    ```sql
    SELECT
        table_schema,
        table_name,
        privilege_type
    FROM information_schema.role_table_grants
    WHERE grantee = 'app_user'
    ORDER BY table_schema, table_name;
    ```

