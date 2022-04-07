If your postgres test database is named _test_, you can do the following
```bash
pg_dump _test_ --no-owner --no-privileges -F c  > cypress/postgres_1MB_testdata_denormalized.sql
```
