# pgPointCloud Cookbook — verify PostGIS point-cloud extensions in PostgreSQL

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Computing — Geospatial Engineering & Scientific Computing</strong><br>
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)


## Purpose and scope

A **pgPointCloud cookbook** for point-cloud patches in Postgres, PDAL ingest. Patterns are drawn from the ZQM fleet's pgpointcloud 1.2.5 installs (shipped with the PostGIS bundle). Honest caveat: the SQL constructor PC_MakePoint is broken in this build — the patterns use PDAL ingest, not SQL-constructed points. It is intended for Engineers who store LiDAR in Postgres and query it as patches. Validate each pattern against your own data, software versions, and operating environment before adopting it.

Engineers who store LiDAR in Postgres and query it as patches.

## Status

**Status:** Active, public — first executable verification pattern written. CI validates SQL/documentation contracts and the safe `verify.sh` runner; live extension availability must still be verified against the target database.

**What this repository is:** pgPointCloud patterns — see the table below.

**What it contributes:** Part of the ZQM Computing geospatial portfolio. The umbrella index for the series is [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks).

**Standing:** This repository is maintained independently. Automated checks cover only the paths and environments configured in its workflows; they do not establish production readiness or operational certification.

## Installation

See [docs/installation.md](docs/installation.md) for software setup, platform prerequisites, and verification boundaries.

## Prerequisites

- pgpointcloud 1.2.5 (PostGIS bundle)
- PDAL for ingest (see pdal-cookbook)
- Postgres with PostGIS

## Quickstart

Pattern 01 is a database-side extension verification check. It requires an existing PostgreSQL server with PostGIS and pgPointCloud installed; it does not install or modify extensions. Set connection details through libpq environment variables and a protected password file, then run:

```bash
export PGHOST=127.0.0.1
export PGPORT=5432
export PGDATABASE=your_disposable_database
export PGUSER=your_readonly_role
export PGPASSFILE=/path/to/protected/pgpass
bash examples/01-extension-setup/verify.sh
```

Expected result: the SQL reports exact installed versions or exits nonzero if either extension is unavailable. The runner disables psql startup files and enables stop-on-error; it does not install extensions or print passwords. CI validates shell/SQL/documentation contracts only, so this command must be run against the target database to establish actual availability. Remove no database objects; the check is read-only. Patterns 02–04 remain planned.

## Examples / Patterns

### Patterns

| # | Example | Status | What it demonstrates |
|---|---------|--------|---------------------|
| 01 | [01-extension-setup](examples/01-extension-setup/README.md) | Written; live DB check required | Verify PostGIS and pgPointCloud are installed and report their exact versions |
| 02 | `02-pdal-ingest` | Planned | Ingesting LAS files into patch tables with PDAL |
| 03 | `03-patch-queries` | Planned | Patch statistics, filtering, and intersection queries |
| 04 | `04-full-workflow` | Planned | End-to-end: file → patches → query |

Only `examples/01-extension-setup/` currently exists as an executable pattern. Patterns 02–04 are roadmap entries, not implemented directories; they will be promoted only after their files and validation evidence are added.

### Repository layout

```text
pgpointcloud-cookbook/
├── examples/01-extension-setup/  # SQL verification + safe psql runner
├── tests/             # static SQL/documentation contracts
├── .github/workflows/ # CI
├── README.md
└── LICENSE
```

## Validation

### Validation

The workflow checks Bash syntax, compiles tests, and runs SQL/documentation contract tests. It does not connect to a live PostgreSQL server or prove PostGIS/pgPointCloud extension availability. Pattern 01's `verify.sh` is the operator-side live check; it requires PGHOST, PGDATABASE, and PGUSER and reports installed extension versions. The known pgPointCloud 1.2.5 `PC_MakePoint` constructor defect remains an explicit constraint; do not replace the documented PDAL-ingest direction with SQL point construction.

### Additional validation notes

The workflow checks Bash syntax, compiles tests, and runs SQL/documentation contract tests. It does not connect to a live PostgreSQL server or prove PostGIS/pgPointCloud extension availability. Pattern 01's `verify.sh` is the operator-side live check; it requires PGHOST, PGDATABASE, and PGUSER and reports installed extension versions. The known pgPointCloud 1.2.5 `PC_MakePoint` constructor defect remains an explicit constraint; do not replace the documented PDAL-ingest direction with SQL point construction.

## Coordinate reference systems and spatial semantics

### Coordinate reference systems and spatial semantics

pgPointCloud stores point-cloud data and does not automatically make source coordinate semantics correct. Preserve the LAS/LAZ source CRS, axis order, horizontal units, vertical datum/units, scale/offset, and point classification through PDAL ingest. Confirm the stored patch metadata and database SRID before spatial queries. The extension verification pattern does not ingest or transform points and establishes no dataset CRS.

### Additional coordinate-semantics notes

pgPointCloud stores point-cloud data and does not automatically make source coordinate semantics correct. Preserve the LAS/LAZ source CRS, axis order, horizontal units, vertical datum/units, scale/offset, and point classification through PDAL ingest. Confirm the stored patch metadata and database SRID before spatial queries. The extension verification pattern does not ingest or transform points and establishes no dataset CRS.

## Data provenance and licensing

### Data provenance and licensing

Pattern 01 reads PostgreSQL extension metadata and uses no point-cloud fixture. Planned ingest/query patterns must identify the source file/provider, acquisition date, license, checksum, CRS/vertical datum, classification, and processing lineage. Do not treat extension presence as evidence that any LiDAR dataset has been loaded. Repository code is MIT-licensed; PostgreSQL, PostGIS, pgPointCloud, PDAL, codecs, and datasets retain their own terms.

### Additional provenance and licensing notes

Pattern 01 reads PostgreSQL extension metadata and uses no point-cloud fixture. Planned ingest/query patterns must identify the source file/provider, acquisition date, license, checksum, CRS/vertical datum, classification, and processing lineage. Do not treat extension presence as evidence that any LiDAR dataset has been loaded. Repository code is MIT-licensed; PostgreSQL, PostGIS, pgPointCloud, PDAL, codecs, and datasets retain their own terms.

## Performance and operational limits

### Performance and operational limits

No patch ingest, query, compression, index, storage, or point-count benchmark is implemented. The extension check proves only extension presence/version on the target database. The README explicitly documents the constructor defect in the fleet build. Do not infer ingest capability or query performance until PDAL-driven patch creation and representative patch queries are tested on the exact extension/database versions.

### Additional performance limits

No patch ingest, query, compression, index, storage, or point-count benchmark is implemented. The extension check proves only extension presence/version on the target database. The README explicitly documents the constructor defect in the fleet build. Do not infer ingest capability or query performance until PDAL-driven patch creation and representative patch queries are tested on the exact extension/database versions.

## Security

### Security

Use a least-privilege database role for verification and separate administrative approval for extension installation/upgrades. Supply credentials through `PGPASSFILE` or managed secret injection; never place passwords in command-line arguments, committed files, or logs. Restrict database network access and review point-cloud coordinates for sensitive infrastructure or personal-location data. The runner uses `psql --no-psqlrc -X` and `ON_ERROR_STOP`; this improves deterministic execution but is not a substitute for database authorization.

### Additional security notes

Use a least-privilege database role for verification and separate administrative approval for extension installation/upgrades. Supply credentials through `PGPASSFILE` or managed secret injection; never place passwords in command-line arguments, committed files, or logs. Restrict database network access and review point-cloud coordinates for sensitive infrastructure or personal-location data. The runner uses `psql --no-psqlrc -X` and `ON_ERROR_STOP`; this improves deterministic execution but is not a substitute for database authorization.

## Relationships

### Relationships

- **Ingest dependency:** [PDAL cookbook](https://github.com/ZQM-Computing/pdal-cookbook) documents point-cloud pipelines; PDAL ingest is the intended route around the known SQL constructor defect.
- **Spatial database foundation:** [PostGIS cookbook](https://github.com/ZQM-Computing/postgis-cookbook) documents PostgreSQL/PostGIS patterns.
- **Visualization/inspection:** [CloudCompare cookbook](https://github.com/ZQM-Computing/cloudcompare-cookbook) documents an adjacent point-cloud toolchain; no automatic data flow is established.
- **Documentation relationship:** [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) indexes the series.

### More from this series

- [pdal-cookbook](https://github.com/ZQM-Computing/pdal-cookbook) — Point-cloud pipelines, translation, and pgPointCloud ingest
- [postgis-cookbook](https://github.com/ZQM-Computing/postgis-cookbook) — Spatial indexing, joins & KNN, SRID management, vector tiles
- [cloudcompare-cookbook](https://github.com/ZQM-Computing/cloudcompare-cookbook) — Point-cloud visualization, registration, and comparison

### Additional repository relationships

- **Ingest dependency:** [PDAL cookbook](https://github.com/ZQM-Computing/pdal-cookbook) documents point-cloud pipelines; PDAL ingest is the intended route around the known SQL constructor defect.
- **Spatial database foundation:** [PostGIS cookbook](https://github.com/ZQM-Computing/postgis-cookbook) documents PostgreSQL/PostGIS patterns.
- **Visualization/inspection:** [CloudCompare cookbook](https://github.com/ZQM-Computing/cloudcompare-cookbook) documents an adjacent point-cloud toolchain; no automatic data flow is established.
- **Documentation relationship:** [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) indexes the series.

## Maintenance

### Maintenance

Maintained independently by ZQM Computing. The documented fleet target is pgPointCloud 1.2.5 shipped with the PostGIS bundle. Recheck the installed PostgreSQL/PostGIS bundle and extension versions on the target server. Keep the `PC_MakePoint` defect documented until independently resolved and tested; patterns 02–04 are roadmap items.

### Roadmap

- Implement the planned PDAL-driven ingest pattern with a small, redistributable test fixture.
- Add patch-query examples validated against an installed pgPointCloud database.
- Keep SQL point construction out of the examples until the known PC_MakePoint defect is independently resolved.

### Additional maintenance notes

Maintained independently by ZQM Computing. The documented fleet target is pgPointCloud 1.2.5 shipped with the PostGIS bundle. Recheck the installed PostgreSQL/PostGIS bundle and extension versions on the target server. Keep the `PC_MakePoint` defect documented until independently resolved and tested; patterns 02–04 are roadmap items.

## Contributing

A contributing guide lands with the first pattern pass. Report security issues to <zqmcomputing@gmail.com> — please do not open a public issue for those.

## License

### License

MIT — see [LICENSE](LICENSE). PostgreSQL, PostGIS, pgPointCloud, PDAL, and datasets retain their own terms.

### Additional license notes

MIT — see [LICENSE](LICENSE). PostgreSQL, PostGIS, pgPointCloud, PDAL, and datasets retain their own terms.
