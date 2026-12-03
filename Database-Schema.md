# Database Schema

The society database is SQLite and is owned by `DBManager`. The schema is
assembled from the active scenario manifest's `db_schema` directory and the
optional `extra_schema_dir` directory. Every `.sql` file is discovered
recursively and executed in ascending numeric filename tier order. The SQL
files are the authoritative implementation; this page documents their
current contract.

The database is configured with foreign-key enforcement enabled. `valid_from`
and `valid_to` are simulation-day offsets unless otherwise noted. A `NULL`
`valid_to` means that the record is current. Boolean values are stored as
SQLite integers (`0` or `1`).

## Schema build order

| Tier | Source | Contents |
| --- | --- | --- |
| 01 | `data_modules/core/schema/01_core_metadata_and_labels.sql` | Metadata, labels, and sparse measures |
| 11 | `data_modules/core/schema/11_spatial_and_establishments.sql` | Boroughs, districts, organizations, and establishments |
| 21 | `data_modules/core/schema/21_households_and_residents.sql` | Households and residents |
| 31 | `data_modules/core/schema/31_workplaces_and_relationships.sql` | Jobs, relationships, contracts, and memberships |
| 35 | `data_modules/core/schema/35_service_routes.sql` | Persisted service routes and worker schedules |
| 41 | `data_modules/core/schema/41_events_obligations_and_mail.sql` | Events, obligations, settlements, and mail |
| 42 | `data_modules/core/schema/42_org_records.sql` | Persisted organizational paper trail, filed slips, and record-storage metadata |
| 101 | `data_modules/core/schema/101_census_views.sql` | Census views |
| 111 | `data_modules/core/schema/111_entity_overview_views.sql` | Entity overview views |
| 201 | `data_modules/core/schema/201_performance_indexes.sql` | Lookup and query indexes |

`DBManager` crawls the manifest's configured schema directories recursively,
sorts files by their leading numeric tier (then by path), and executes their
SQL. `initialize_database(true, ...)` first drops all views and non-internal
tables, then rebuilds the schema. After DDL execution, `DBManager` loads the
scenario's `db_labels` dictionary and matching active-flavour label overlays
into `system_labels`, updating titles on `(domain, code)` conflicts. Runtime
initialization does not harvest taxonomies; `TaxonomyHarvester` is used by the
offline `tools/sync_db_labels.gd` authoring utility to synchronize authored
label files. Temporal values such as `current_sim_day` and `epoch_date` are
stored in `world_metadata`.

### Deferred secondary indexes

When `[city_generation] defer_secondary_indexes` is enabled and
`pipeline_mode` is not `LEGACY_ORDER`, `DBManager` queues SQL files whose path
contains `/indexes/` or whose extracted tier is at least `200` (files without a
numeric prefix are assigned tier `9999`). Other schema files, including
lower-tier files that define their own indexes, execute during schema creation.
Disabling deferral or selecting `LEGACY_ORDER` executes the index SQL with the
rest of the schema.

The reworked generator applies queued indexes through the configured
`stage_order`. The household/resident wave applies indexes for `households` and
`residents`; the establishments/slots wave covers `districts`, `boroughs`,
`establishments`, and `workplace_job_slots`. The final `INDEX_WAVE_REMAINING`
stage applies every still-queued index and runs SQLite `ANALYZE`. The generator
must reach that final wave to finish installing deferred indexes. The default
stage sequence and its ordering constraints are documented in
[[Business-Rules-Configuration#city_generation]].

## Entity relationship summary

```text
boroughs 1 --- * districts 1 --- * establishments
                                      |
                                      + --- * households 1 --- * residents
                                      |                         |
                                      |                         + --- * social_relationships
                                      |                         + --- * livelihood_contracts
                                      |                         + --- * organization_members
                                      |                         + --- * workplace_job_slots (active worker)
                                      |
                                      + --- * workplace_job_slots
                                      + --- * postal_mail (destination)

organizations 1 --- * establishments (owner)
organizations 1 --- * livelihood_contracts (employer)
organizations 1 --- * organization_members
organizations 1 --- * org_mandates
organizations 1 --- * org_mandates (issuer or target)
organizations 1 --- * org_records
establishments 1 --- * org_records (storage location, nullable)
standing_orders 1 --- * org_records (nullable)
residents 1 --- * org_records (author, nullable)

residents 1 --- * standing_orders
residents 1 --- * org_mandates (manager or reporting superior)

calendar_events 1 --- * obligations 1 --- * pending_settlements
obligations 1 --- * postal_mail
pending_settlements 1 --- * postal_mail

system_labels 1 --- * label-backed columns
adhoc_measure_definitions 1 --- * entity_adhoc_measures
```

## Tables

### Metadata and labels

#### `world_metadata`

| Column | Type | Constraints |
| --- | --- | --- |
| `key` | TEXT | Primary key |
| `value` | TEXT | NOT NULL |

Stores seed, calendar, epoch, demographic-threshold, and other engine metadata
as string key/value pairs.

#### `system_labels`

| Column | Type | Constraints |
| --- | --- | --- |
| `label_id` | INTEGER | Primary key, autoincrement |
| `domain` | TEXT | NOT NULL |
| `code` | TEXT | NOT NULL |
| `title` | TEXT | NOT NULL |
| `description` | TEXT | NOT NULL, default `''` |

`(domain, code)` is unique. Label IDs are referenced by demographic,
relationship, establishment, employment, and change-reason columns.

#### `adhoc_measure_definitions`

| Column | Type | Constraints |
| --- | --- | --- |
| `measure_id` | INTEGER | Primary key, autoincrement |
| `domain` | TEXT | NOT NULL |
| `code` | TEXT | NOT NULL, unique |
| `title` | TEXT | NOT NULL |
| `data_type` | TEXT | NOT NULL, default `'FLOAT'` |

#### `entity_adhoc_measures`

| Column | Type | Constraints |
| --- | --- | --- |
| `entity_type` | TEXT | NOT NULL; part of primary key |
| `entity_id` | TEXT | NOT NULL; part of primary key |
| `measure_id` | INTEGER | NOT NULL; FK to `adhoc_measure_definitions.measure_id` |
| `num_value` | REAL | Default `0.0` |
| `text_value` | TEXT | Default `''` |
| `valid_from` | INTEGER | NOT NULL |
| `valid_to` | INTEGER | Nullable |

The composite primary key is `(entity_type, entity_id, measure_id)`.

### Spatial and civic entities

#### `boroughs`

| Column | Type | Constraints |
| --- | --- | --- |
| `borough_id` | TEXT | Primary key |
| `display_name` | TEXT | NOT NULL |
| `controlling_party_id` | INTEGER | Nullable |
| `police_division_code` | TEXT | Nullable |
| `base_council_tax_rate` | REAL | Nullable |
| `valid_from` | INTEGER | NOT NULL |
| `valid_to` | INTEGER | Nullable |
| `change_reason_id` | INTEGER | NOT NULL; label reference |

#### `districts`

| Column | Type | Constraints |
| --- | --- | --- |
| `district_id` | TEXT | Primary key |
| `borough_id` | TEXT | Nullable; references `boroughs.borough_id` logically |
| `display_name` | TEXT | Nullable |
| `district_type` | TEXT | NOT NULL |
| `grid_x` / `grid_z` | INTEGER | NOT NULL |
| `grid_width` / `grid_height` | INTEGER | Default `1` |
| `target_building_count` | INTEGER | Default `0` |
| `expected_pop_min` / `expected_pop_max` | INTEGER | Default `0` |
| `base_unemployment_rate` | REAL | Default `0.0`; stored as a fraction (0–1) |
| `base_disposable_income` | REAL | Default `0.0` |
| `base_zone_health` | REAL | Default `50.0` |
| `base_police_heat` | REAL | Default `20.0` (0–100 severity points) |
| `is_home_turf` | INTEGER | Default `0` |
| `valid_from` | INTEGER | NOT NULL |
| `valid_to` | INTEGER | Nullable |
| `change_reason_id` | INTEGER | NOT NULL; label reference |

#### `organizations`

| Column | Type | Constraints |
| --- | --- | --- |
| `org_id` | TEXT | Primary key |
| `parent_org_id` | TEXT | Nullable; parent organization, set NULL on delete |
| `autonomy_mode` | TEXT | NOT NULL, default `DIRECT`; may be `ARMS_LENGTH` |
| `display_name` | TEXT | NOT NULL |
| `org_type` | TEXT | NOT NULL |
| `legal_status` | TEXT | NOT NULL, default `'FORMAL'` |
| `institution_rail_class` | TEXT | NOT NULL, default `'STANDARD'` |
| `hq_establishment_id` | INTEGER | Nullable |
| `valid_from` | INTEGER | NOT NULL |
| `valid_to` | INTEGER | Nullable |
| `change_reason_id` | INTEGER | Nullable; label reference |

#### `establishments`

| Column | Type | Constraints |
| --- | --- | --- |
| `establishment_id` | INTEGER | Primary key, autoincrement |
| `district_id` | TEXT | NOT NULL; FK to `districts.district_id` |
| `building_index` | INTEGER | Default `0` |
| `unit_door_number` | TEXT | Nullable |
| `owner_org_id` | TEXT | Nullable; FK to `organizations.org_id`, set NULL on delete |
| `name` | TEXT | NOT NULL |
| `category_id` | INTEGER | NOT NULL; label reference |
| `capacity` | INTEGER | NOT NULL |
| `is_vacant` | INTEGER | Default `0` |
| `valid_from` | INTEGER | NOT NULL |
| `valid_to` | INTEGER | Nullable |
| `change_reason_id` | INTEGER | Nullable; label reference |

### Households and residents

#### `households`

| Column | Type | Constraints |
| --- | --- | --- |
| `household_id` | INTEGER | Primary key, autoincrement |
| `establishment_id` | INTEGER | NOT NULL; FK to `establishments.establishment_id` |
| `head_resident_id` | INTEGER | Nullable; resident reference |
| `residence_type_id` | INTEGER | NOT NULL; label reference |
| `wealth_bracket_id` | INTEGER | NOT NULL, default `1`; label reference |
| `ethnicity_id` | INTEGER | NOT NULL; label reference |
| `religion_id` | INTEGER | NOT NULL; label reference |
| `valid_from` | INTEGER | NOT NULL |
| `valid_to` | INTEGER | Nullable |
| `change_reason_id` | INTEGER | Nullable; label reference |

#### `residents`

| Column | Type | Constraints |
| --- | --- | --- |
| `resident_id` | INTEGER | Primary key, autoincrement |
| `household_id` | INTEGER | NOT NULL; FK to `households.household_id` |
| `first_name` | TEXT | NOT NULL |
| `birth_surname` / `current_surname` | TEXT | NOT NULL |
| `dob` / `dod` | INTEGER | `dob` NOT NULL; `dod` nullable |
| `death_reason_id` | INTEGER | Nullable; label reference |
| `gender_id` | INTEGER | NOT NULL; label reference |
| `education_level_id` | INTEGER | NOT NULL; label reference |
| `ethnicity_id` / `religion_id` | INTEGER | NOT NULL; label references |
| `church_id` | INTEGER | Nullable; establishment reference, set NULL on delete |
| `local_pub_id` | INTEGER | Nullable; establishment reference, set NULL on delete |
| `openness` / `conscientiousness` | REAL | NOT NULL, default `0.5` |
| `extraversion` / `agreeableness` / `neuroticism` | REAL | NOT NULL, default `0.5` |
| `iq_score` | REAL | NOT NULL, default `100.0` |
| `mental_agility` | REAL | NOT NULL, default `0.5` |
| `machiavellianism` | REAL | NOT NULL, default `0.35` |
| `empathy_affective` | REAL | NOT NULL, default `0.5` |
| `power_entitlement` | REAL | NOT NULL, default `0.35` |
| `is_active_agent` | INTEGER | Default `0` |
| `valid_from` | INTEGER | NOT NULL |
| `valid_to` | INTEGER | Nullable |
| `change_reason_id` | INTEGER | Nullable; label reference |

#### `resident_behavioral_tags`

| Column | Type | Constraints |
| --- | --- | --- |
| `tag_id` | INTEGER | Primary key, autoincrement |
| `resident_id` | INTEGER | NOT NULL; FK to `residents.resident_id`, cascade delete |
| `tag_label_id` | INTEGER | NOT NULL; label reference |
| `severity` | REAL | NOT NULL, default `0.5` |
| `is_diagnosed` | INTEGER | NOT NULL, default `0` |
| `valid_from` | INTEGER | NOT NULL |
| `valid_to` | INTEGER | Nullable |
| `change_reason_id` | INTEGER | Nullable; label reference |

Behavioral-tag rows are sparse: residents normally have no row for a profile
that did not apply during generation.

Behavioural tags are resolved against `system_labels` using the
`BEHAVIORAL_TAG` domain. The core label registry now includes neurodivergent,
clinical, youth, addiction, covert-leverage, and idiosyncratic-economic tags
from the active personality rules. Player-facing names are paired with
`UI_BEHAVIORAL_TAG_*` localization keys in `ui_strings.csv`, while the database
keeps canonical uppercase codes and descriptions. The two sources must remain
complete: every personality-rule tag needs a DB label and a UI localization key.

### Work, relationships, and organizations

#### `workplace_job_slots`

| Column | Type | Constraints |
| --- | --- | --- |
| `slot_id` | INTEGER | Primary key, autoincrement |
| `establishment_id` | INTEGER | NOT NULL; FK, cascade delete |
| `sector_category_id` | INTEGER | Nullable; label reference |
| `role_title_id` | INTEGER | NOT NULL; label reference |
| `contract_class_id` | INTEGER | Nullable; label reference |
| `min_education_level_id` | INTEGER | NOT NULL; label reference |
| `contract_type_id` | INTEGER | Nullable; label reference |
| `schedule_window_id` | INTEGER | NOT NULL; label reference |
| `weekly_hours` | REAL | NOT NULL, default `37.5` |
| `hourly_rate` | REAL | NOT NULL, default `3.50` |
| `is_field_worker` / `is_filled` | INTEGER | NOT NULL, default `0` |
| `active_resident_id` | INTEGER | Nullable; FK to residents, set NULL on delete |
| `valid_from` | INTEGER | NOT NULL |
| `valid_to` | INTEGER | Nullable |
| `change_reason_id` | INTEGER | NOT NULL; label reference |

#### `social_relationships`

| Column | Type | Constraints |
| --- | --- | --- |
| `relationship_id` | INTEGER | Primary key, autoincrement |
| `from_resident_id` / `to_resident_id` | INTEGER | NOT NULL; resident FKs, cascade delete |
| `relationship_type_id` | INTEGER | NOT NULL; label reference |
| `context_establishment_id` | INTEGER | Nullable; establishment reference |
| `affinity_score` | REAL | Default `0.5` |
| `valid_from` | INTEGER | NOT NULL |
| `valid_to` | INTEGER | Nullable |
| `change_reason_id` | INTEGER | Nullable; label reference |

Unique key: `(from_resident_id, to_resident_id, relationship_type_id,
context_establishment_id)`.

#### `livelihood_contracts`

| Column | Type | Constraints |
| --- | --- | --- |
| `contract_id` | INTEGER | Primary key, autoincrement |
| `resident_id` | INTEGER | NOT NULL; FK, cascade delete |
| `employer_org_id` | TEXT | Nullable; organization FK, set NULL on delete |
| `employer_establishment_id` | INTEGER | Nullable; establishment FK, set NULL on delete |
| `contract_class_id` / `role_title_id` | INTEGER | NOT NULL; label references |
| `contract_type_id` / `schedule_window_id` | INTEGER | NOT NULL; label references |
| `weekly_hours` | REAL | NOT NULL, default `40.0` |
| `compensation_rate` | REAL | NOT NULL, default `0.0` |
| `valid_from` | INTEGER | NOT NULL |
| `valid_to` | INTEGER | Nullable |
| `change_reason_id` | INTEGER | Nullable; label reference |

#### `organization_members`

| Column | Type | Constraints |
| --- | --- | --- |
| `membership_id` | INTEGER | Primary key, autoincrement |
| `org_id` | TEXT | NOT NULL; FK, cascade delete |
| `resident_id` | INTEGER | NOT NULL; FK, cascade delete |
| `role_code` | TEXT | NOT NULL |
| `authority_mask` | INTEGER | NOT NULL, default `1` |
| `valid_from` | INTEGER | NOT NULL |
| `valid_to` | INTEGER | Nullable |
| `change_reason_id` | INTEGER | Nullable; label reference |

Unique key: `(org_id, resident_id, role_code, valid_from)`.

#### `standing_orders`

| Column | Type | Constraints |
| --- | --- | --- |
| `standing_order_id` | INTEGER | Primary key, autoincrement |
| `assigned_resident_id` | INTEGER | NOT NULL; FK to residents, cascade delete |
| `issuer_resident_id` | INTEGER | Nullable; FK to residents, set NULL on delete |
| `org_id` | TEXT | Nullable; FK to organizations, set NULL on delete |
| `title` | TEXT | NOT NULL |
| `cadence_rule` | TEXT | NOT NULL, default `DAILY` |
| `cadence_params_json` | TEXT | NOT NULL, default `'{}'` |
| `steps_json` | TEXT | NOT NULL, default `'[]'` |
| `estimated_hours` | REAL | NOT NULL, default `2.0` |
| `priority` | INTEGER | NOT NULL, default `50` |
| `is_active` | INTEGER | NOT NULL, default `1` |
| `valid_from` | INTEGER | NOT NULL |
| `valid_to` | INTEGER | Nullable |
| `change_reason_id` | INTEGER | NOT NULL; label reference |

The table stores ordered directive-template payloads as JSON rather than a
separate `standing_order_steps` table. Runtime cadence support is
`DAILY`, `WEEKDAYS`, `SPECIFIC_DAYS`, and `ON_STOCK_BELOW_THRESHOLD`.

Pause state is not stored as a standing-order row. A one-day pause is stamped
in `world_state["operations"]["paused_standing_orders_day"][resident_id]`.

#### `org_mandates`

| Column | Type | Constraints |
| --- | --- | --- |
| `mandate_id` | INTEGER | Primary key, autoincrement |
| `org_id` | TEXT | NOT NULL; FK to organizations, cascade delete |
| `issuer_org_id` | TEXT | Nullable; FK to organizations, set NULL on delete |
| `target_org_id` | TEXT | Nullable; FK to organizations, cascade delete |
| `manager_resident_id` | INTEGER | Nullable; FK to residents, cascade delete |
| `reports_to_resident_id` | INTEGER | Nullable; FK to residents, set NULL on delete |
| `title` | TEXT | NOT NULL |
| `mandate_mode` | TEXT | NOT NULL, default `CASHFLOW` |
| `scope_filter_json` | TEXT | NOT NULL, default `'{}'` |
| `planning_horizon` | TEXT | NOT NULL, default `WEEK` |
| `commitment_lock_until_day` | INTEGER | NOT NULL, default `0` |
| `heat_ceiling` | REAL | NOT NULL, default `0.65` |
| `target_metric_json` | TEXT | NOT NULL, default `'{}'` |
| `float_obligation_id` | INTEGER | Nullable |
| `remittance_obligation_id` | INTEGER | Nullable |
| `assistance_request_expires_day` | INTEGER | NOT NULL, default `-1` |
| `is_active` | INTEGER | NOT NULL, default `1` |
| `valid_from` | INTEGER | NOT NULL |
| `valid_to` | INTEGER | Nullable |
| `change_reason_id` | INTEGER | NOT NULL; label reference |

`scope_filter_json` normalizes to four axes: `spatial`, `premises`,
`commodities`, and `verbs`; `*` is the wildcard on an axis. Planning horizons
are `DAY`, `WEEK`, `MONTH`, or `QUARTER`. The two obligation-link fields attach
operating-float and remittance contracts to the mandate when they exist.
`assistance_request_expires_day` opens a temporary authorized intervention
window for the affected mandate.

#### `org_records`

| Column | Type | Constraints |
| --- | --- | --- |
| `record_id` | INTEGER | Primary key, autoincrement |
| `org_id` | TEXT | NOT NULL; FK to organizations, cascade delete |
| `storage_establishment_id` | INTEGER | Nullable; FK to establishments, set NULL on delete |
| `standing_order_id` | INTEGER | Nullable; FK to standing_orders, set NULL on delete |
| `status` | TEXT | NOT NULL, default `PENDING` |
| `filing_domain` | TEXT | NOT NULL, default `DIARY` |
| `scope_type` | TEXT | Nullable |
| `scope_id` | TEXT | Nullable |
| `sim_day` | INTEGER | NOT NULL |
| `week_tick` | INTEGER | NOT NULL, default `1` |
| `verb` | TEXT | NOT NULL, default `''` |
| `action_label` | TEXT | NOT NULL, default `''` |
| `author_resident_id` | INTEGER | Nullable; FK to residents, set NULL on delete |
| `author_name` | TEXT | NOT NULL, default `''` |
| `target_node_id` | TEXT | NOT NULL, default `''` |
| `display_text` | TEXT | NOT NULL |
| `stationery_profile` | TEXT | NOT NULL, default `''` |
| `storage_medium` | TEXT | NOT NULL, default `PAPER` |
| `volume_units` | REAL | NOT NULL, default `1.0` |
| `evidence_weight` | REAL | NOT NULL, default `0.0` |
| `payload_json` | TEXT | NOT NULL, default `'{}'` |
| `created_day` | INTEGER | NOT NULL |
| `filed_day` | INTEGER | Nullable |
| `disposed_day` | INTEGER | Nullable |
| `disposal_method` | TEXT | Nullable |

`org_records` stores an organization's pending feedback cards and filed
inscriptions. Active display queries use `FILED` and `ARCHIVED`; pending inbox
cards use `PENDING`. Disposal is soft-state: the current command maps `BINNED`
to `DISCARDED`, while the ledger also supports `DESTROYED` and `SEIZED`
statuses. `payload_json` retains the normalized slip payload; storage and
evidence columns support record-management operations.

#### `resident_health_conditions`

| Column | Type | Constraints |
| --- | --- | --- |
| `condition_id` | INTEGER | Primary key, autoincrement |
| `resident_id` | INTEGER | NOT NULL; FK to residents, cascade delete |
| `condition_label_id` | INTEGER | NOT NULL; FK to system labels |
| `severity` | REAL | NOT NULL, default `0.5` |
| `is_contagious` | INTEGER | NOT NULL, default `0` |
| `is_chronic` | INTEGER | NOT NULL, default `0` |
| `is_diagnosed` | INTEGER | NOT NULL, default `0` |
| `is_treated` | INTEGER | NOT NULL, default `0` |
| `contracted_day` | INTEGER | NOT NULL |
| `expected_recovery_day` | INTEGER | Nullable for chronic or unresolved conditions |
| `valid_from` | INTEGER | NOT NULL |
| `valid_to` | INTEGER | Nullable; set on recovery, death, or other closure |
| `change_reason_id` | INTEGER | Nullable; FK to system labels |

Life-cycle illness scheduling inserts active rows in this table. Due non-chronic
conditions are closed by `LifeCycleProcessor._resolve_due_recoveries()`, while
death resolution closes all of a deceased resident's active health rows.
The `[memory_priorities]` policy controls whether the runtime mirrors these
rows into `world_state["resident_health_conditions"]`; SQLite is still the
source of truth.

### Events, finance, and mail

#### `calendar_events`

| Column | Type | Constraints |
| --- | --- | --- |
| `event_id` | INTEGER | Primary key, autoincrement |
| `event_type` / `title_token` | TEXT | NOT NULL |
| `organizer_scope` / `organizer_id` | TEXT | Nullable |
| `location_scope` / `location_id` | TEXT | NOT NULL |
| `start_day` / `end_day` | INTEGER | NOT NULL |
| `recurrence_days` | INTEGER | NOT NULL, default `0` |
| `visibility_scope` | TEXT | NOT NULL, default `'PUBLIC'` |
| `impacts_json` | TEXT | NOT NULL, default `'[]'` |
| `status` | TEXT | NOT NULL, default `'SCHEDULED'` |
| `created_day` | INTEGER | NOT NULL |

#### `obligations`

| Column | Type | Constraints |
| --- | --- | --- |
| `obligation_id` | INTEGER | Primary key, autoincrement |
| `debtor_scope` / `debtor_id` | TEXT | NOT NULL |
| `creditor_scope` / `creditor_id` | TEXT | NOT NULL |
| `obligation_type` | TEXT | NOT NULL |
| `linked_event_id` | INTEGER | Nullable; FK to events, set NULL on delete |
| `balance` / `principal` | REAL | NOT NULL, default `0.0` |
| `interest_rate` / `periodic_amount` | REAL | NOT NULL, default `0.0` |
| `recurrence_days` | INTEGER | NOT NULL, default `0` |
| `next_accrual_day` / `due_day` | INTEGER | NOT NULL, default `-1` |
| `accepted_rails_json` | TEXT | NOT NULL, default `'[]'` |
| `status` | TEXT | NOT NULL, default `'ACTIVE'` |
| `created_day` / `updated_day` | INTEGER | NOT NULL |

#### `pending_settlements`

| Column | Type | Constraints |
| --- | --- | --- |
| `settlement_id` | INTEGER | Primary key, autoincrement |
| `obligation_id` | INTEGER | NOT NULL; FK, cascade delete |
| `payer_scope` / `payer_id` | TEXT | NOT NULL |
| `payee_scope` / `payee_id` | TEXT | NOT NULL |
| `drawer_bank_org_id` | TEXT | Nullable |
| `rail_code` | TEXT | NOT NULL |
| `amount` | REAL | NOT NULL |
| `initiated_day` / `presented_day` / `settles_on_day` | INTEGER | NOT NULL |
| `status` | TEXT | NOT NULL, default `'PENDING_CLEARANCE'` |

#### `postal_mail`

| Column | Type | Constraints |
| --- | --- | --- |
| `mail_id` | INTEGER | Primary key, autoincrement |
| `sender_scope` / `sender_id` | TEXT | NOT NULL |
| `recipient_scope` / `recipient_id` | TEXT | NOT NULL |
| `destination_estab_id` | INTEGER | NOT NULL; FK, cascade delete |
| `mail_class` / `delivery_round` / `item_type` | TEXT | NOT NULL |
| `linked_obligation_id` | INTEGER | Nullable; FK, set NULL on delete |
| `linked_settlement_id` | INTEGER | Nullable; FK, set NULL on delete |
| `enclosed_cash` / `postage_due` | REAL | NOT NULL, default `0.0` |
| `subject_token` / `body_token` | TEXT | NOT NULL |
| `payload_json` | TEXT | NOT NULL, default `'{}'` |
| `posted_day` / `delivery_day` | INTEGER | NOT NULL |
| `status` | TEXT | NOT NULL, default `'IN_TRANSIT'` |
| `opened_day` | INTEGER | Nullable |

## Views

Views are read models. They do not replace the base tables and should not be
written to directly.

| View | Output |
| --- | --- |
| `v_district_census` | District/borough identity, resident and household totals, active/age-cohort counts, housing occupancy, commercial/industrial/civic counts, labor categories, long-term sickness count, and disposable income |
| `v_borough_census` | Borough identity, district totals, resident/household totals, age cohorts, housing totals, commercial/industrial totals, and labor categories |
| `v_residents_overview` | Resident identity, home geography, formatted birth/death dates, life status, label titles, social anchors, OCEAN traits, and active-agent flag |
| `v_households_overview` | Household identity, home geography, residence/wealth labels, head's pub/church anchors, and dominant ethnicity/religion |
| `v_active_contracts` | Active living residents' employer, role, contract, schedule, compensation, and start date |
| `v_establishments_overview` | Establishment identity, geography, owner, vacancy, category, capacity, and active contract count |
| `v_composite_bonds` | Resident pair, shared active relationship count, summed affinity, and relationship-title summary |
| `v_workplace_jobs` | Job slot, establishment/owner/geography, sector, role, contract, education, schedule, pay, vacancy, and active worker |

The census views derive current-day age from `world_metadata` keys
`current_sim_day`, `min_working_age`, `pension_age_female`, and
`pension_age_male`. Entity overview views format dates from `epoch_date`.

## Indexes

The following indexes are created with `IF NOT EXISTS`:

| Index | Key |
| --- | --- |
| `idx_labels_lookup` | `system_labels(domain, code)` |
| `idx_adhoc_entity` | `entity_adhoc_measures(entity_type, entity_id)` |
| `idx_adhoc_measure` | `entity_adhoc_measures(measure_id)` |
| `idx_res_living` | `residents(dod)` where `dod IS NULL` |
| `idx_res_household` | `residents(household_id)` |
| `idx_res_pub` | `residents(local_pub_id)` |
| `idx_res_church` | `residents(church_id)` |
| `idx_res_surname` | `residents(current_surname)` |
| `idx_hh_head` | `households(head_resident_id)` |
| `idx_households_estab` | `households(establishment_id)` |
| `idx_est_district` | `establishments(district_id)` |
| `idx_est_category` | `establishments(category_id)` |
| `idx_est_vacant` | `establishments(is_vacant)` where `is_vacant = 1` |
| `idx_est_owner_org` | `establishments(owner_org_id)` |
| `idx_dis_borough` | `districts(borough_id)` |
| `idx_rel_pair` | `social_relationships(from_resident_id, to_resident_id)` |
| `idx_rel_to` | `social_relationships(to_resident_id)` |
| `idx_contracts_resident` | `livelihood_contracts(resident_id)` |
| `idx_contracts_employer_org` | `livelihood_contracts(employer_org_id)` |
| `idx_contracts_employer_estab` | `livelihood_contracts(employer_establishment_id)` |
| `idx_org_members_org` | `organization_members(org_id, valid_to)` |
| `idx_org_members_res` | `organization_members(resident_id, valid_to)` |
| `idx_standing_orders_resident` | `standing_orders(assigned_resident_id, is_active, valid_to)` |
| `idx_standing_orders_org` | `standing_orders(org_id, is_active, valid_to)` |
| `idx_org_mandates_org` | `org_mandates(org_id, is_active, valid_to)` |
| `idx_org_mandates_target_org` | `org_mandates(target_org_id, is_active, valid_to)` |
| `idx_org_mandates_manager` | `org_mandates(manager_resident_id, is_active, valid_to)` |
| `idx_org_records_domain_scope` | `org_records(org_id, status, filing_domain, scope_id)` |
| `idx_org_records_day` | `org_records(org_id, status, sim_day)` |
| `idx_org_records_author` | `org_records(org_id, status, author_resident_id)` |
| `idx_org_records_storage` | `org_records(storage_establishment_id, status)` |
| `idx_org_records_standing_order` | `org_records(standing_order_id, sim_day)` |
| `idx_calendar_events_window` | `calendar_events(status, start_day, end_day)` |
| `idx_calendar_events_loc` | `calendar_events(location_scope, location_id)` |
| `idx_obligations_debtor` | `obligations(debtor_scope, debtor_id, status)` |
| `idx_obligations_creditor` | `obligations(creditor_scope, creditor_id, status)` |
| `idx_obligations_due` | `obligations(status, due_day)` |
| `idx_obligations_accrual` | `obligations(status, next_accrual_day)` |
| `idx_obligations_event` | `obligations(linked_event_id)` |
| `idx_settlements_day` | `pending_settlements(status, settles_on_day)` |
| `idx_settlements_obl` | `pending_settlements(obligation_id, status)` |
| `idx_postal_delivery` | `postal_mail(delivery_day, status)` |
| `idx_postal_dest` | `postal_mail(destination_estab_id, status)` |
| `idx_slots_vacancy` | `workplace_job_slots(is_filled, min_education_level_id)` |
| `idx_slots_estab` | `workplace_job_slots(establishment_id)` |
| `idx_slots_cat` | `workplace_job_slots(sector_category_id)` |

## Ownership and usage

`DBManager` owns connection setup, schema execution, metadata, labels, and
transaction batches. Society-generation systems write the normalized records;
`SocietyQueries` and the owning systems read them. `world_state` may contain
prepared projections and active-crew convenience records, but SQLite remains
the authoritative store for generated society identity and census data.

When adding a table or column:

1. Add the DDL to the appropriate numeric tier under the active schema module.
2. Add foreign keys and indexes where the relationship is part of the domain
   contract.
3. Update this page and any affected query/view documentation.
4. Add or update a focused headless test that initializes an in-memory
   database and exercises the new contract.
