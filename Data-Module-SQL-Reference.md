# Data Module SQL Reference

SQL under `data_modules/` is executable schema source, not a set of
independent migrations. `DBManager` recursively loads `.sql` files registered
through `db_schema` and optional `extra_schema_dir`, sorts by numeric filename
tier and then path, and executes them in that order. SQLite foreign-key
enforcement is enabled.

The current core schema files are:

| Tier | File | Main elements |
|---|---|---|
| 01 | `core/schema/01_core_metadata_and_labels.sql` | `world_metadata`, `system_labels`, sparse `adhoc_measure_definitions` and `entity_adhoc_measures` |
| 11 | `core/schema/11_spatial_and_establishments.sql` | Boroughs, districts, organizations, establishments, and related spatial data |
| 21 | `core/schema/21_households_and_residents.sql` | Households and resident records |
| 31 | `core/schema/31_workplaces_and_relationships.sql` | Job slots, contracts, relationships, and organization memberships |
| 35 | `core/schema/35_service_routes.sql` | Service route schedules |
| 41 | `core/schema/41_events_obligations_and_mail.sql` | Calendar events, obligations, settlements, and postal mail |
| 42 | `core/schema/42_org_records.sql` | Organization records, filed slips, and record-storage metadata |
| 101 | `core/schema/101_census_views.sql` | Census views |
| 111 | `core/schema/111_entity_overview_views.sql` | Entity overview views |
| 201 | `core/schema/201_performance_indexes.sql` | Lookup and query indexes |

The `crime` flavour registers `crime/schema/` as an `extra_schema_dir`; keep
flavour-owned SQL in that directory and register the path in its manifest.
Files without a numeric prefix sort after numeric tiers. When deferred
secondary indexes are enabled, tier 200 and above (and paths under an
`indexes` directory) may be applied in later generation waves; see
[[Database-Schema]] for the wave contract and complete table/column reference.

## Authoring constraints

* SQL is executed by the schema loader. Statements must be valid SQLite DDL
  and safe to execute in the configured order.
* Keep dependencies in earlier tiers than the tables/views/indexes that use
  them. Do not assume filesystem enumeration order.
* Use the schema files as the source of truth. Update
  [[Database-Schema]] when a table, column, constraint, relationship, or index
  changes.
* A fresh schema rebuild drops all user tables and views before applying DDL.
  Treat schema edits as database-shape changes and verify a new-game creation
  and save/load path.

## Related references

* [[Database-Schema]] - current schema relationships and definitions
* [[Data-Module-JSON-Reference]] - `db_labels` input shape and module rules
* [[Business-Rules-Configuration]] - schema configuration and index settings
