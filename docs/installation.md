# Installation and runtime prerequisites

## Required database environment

The README describes these dependencies:

- PostgreSQL with PostGIS.
- pgPointCloud extension 1.2.5 from the compatible PostGIS bundle/distribution.
- PDAL for future LAS/LAZ ingestion patterns; see the separate PDAL cookbook.
- `psql` client for the read-only extension verification script.
- A disposable database or an existing authorized read-only target.

This cookbook does not install or upgrade PostgreSQL extensions. Provision a PostgreSQL/PostGIS/pgPointCloud combination using the database vendor/distribution's documented package set and verify that pgPointCloud 1.2.5 is built for the exact PostgreSQL major version. Do not copy extension binaries between PostgreSQL major versions or install them over a managed database host without an approved maintenance plan.

## Read-only verification

Use libpq environment variables and a protected password file:

```bash
export PGHOST=127.0.0.1
export PGPORT=5432
export PGDATABASE=your_disposable_database
export PGUSER=your_readonly_role
export PGPASSFILE=/path/to/protected/pgpass
bash examples/01-extension-setup/verify.sh
```

The script reports installed extension versions and does not create, alter, or drop database objects. Protect the password file with owner-only permissions and never commit it. CI checks the script contract but does not prove that extensions are installed on a target server.

**Status: required database/extension prerequisites and read-only verification documented; no database installation or extension mutation performed.**
