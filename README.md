# m8

PostgreSQL migration tool. Mate for your database.

m8 is a PostgreSQL-specific migration tool built as a single static Go binary. It organizes migrations into five directories -- **schema**, **logic**, **permissions**, **ops**, and **data** -- each with behavior matched to the type of database object it manages.

## Why m8?

Every existing migration tool requires escape hatches for real-world PostgreSQL deployments. m8 was built after evaluating pg_schema, Atlas, pgroll, Sqitch, Flyway, dbmate, and golang-migrate -- and finding that none could handle the full surface area of a PostgreSQL database using TimescaleDB, pg_cron, extensions, and CDC-replicated schemas without a sidecar system.

### How m8 compares

| Feature | m8 | pg_schema | Atlas | pgroll | Sqitch | Flyway | dbmate |
|---------|-----|-----------|-------|--------|--------|--------|--------|
| Declarative schema diffing | Yes | Yes | Yes | No | No | No | No |
| Native SQL (no DSL) | Yes | Yes | Partial (HCL) | No (JSON) | Yes | Yes | Yes |
| Extensions / TimescaleDB | Yes | No | Pro only | Escape hatch | Yes | Yes | Yes |
| Repeatable migrations | Yes | No | No | No | No | Yes | No |
| Advisory locking | Yes | No | No | No | Yes | No | No |
| Checksum tracking | Yes | No | Yes | No | Yes | Yes | No |
| Single static binary | Yes | Yes | Yes | Yes | No (Perl) | No (JVM) | Yes |
| Fully open source | Yes | Yes | Open-core | Yes | Yes | Open-core | Yes |
| PostgreSQL-only | Yes | Yes | No (16+ DBs) | Yes | No | No | No |

### What's wrong with the alternatives?

**pg_schema** cannot manage `CREATE EXTENSION`, `CREATE SCHEMA`, `CREATE ROLE`, pg_cron, or any TimescaleDB DDL. No custom SQL hooks. Would cover ~40% of the migration surface area.

**Atlas** is open-core with an accelerating paywall -- extension support is Pro-only, linting moved to paid in Oct 2025. Multi-database design means PostgreSQL-specific features aren't first-class.

**pgroll** requires all migrations in JSON/YAML DSL. The raw SQL escape hatch loses zero-downtime guarantees. Write amplification from bidirectional triggers. Overkill for databases that don't need rolling deployments.

**Sqitch** has the best design of any migration tool -- but it's written in Perl with a deep CPAN dependency tree. Homebrew installs break on Perl upgrades. No dry-run mode. No single-binary distribution.

**Flyway** requires a JVM. Undo/rollback is paywalled. Multi-database, so PostgreSQL-specific features aren't prioritized.

**dbmate** and **golang-migrate** are simple and lightweight but lack declarative diffing, repeatable migrations, advisory locking, and checksums.

### What m8 takes from each

| Source | What m8 adopted |
|--------|----------------|
| **Sqitch** | Native SQL, advisory locking, in-database state tracking |
| **Flyway** | Repeatable migrations (re-run on content change) |
| **pg-schema-diff** (Stripe) | Auto `CREATE INDEX CONCURRENTLY`, `NOT VALID` constraints, hazard warnings |
| **dbmate** | `.env` file loading, clean CLI design |
| **pgroll** | Brownfield adoption (`m8 sync`), in-database state with no external files |

## Installation

### Homebrew (macOS/Linux)

```bash
brew install ags-slc/tap/m8
```

### Go

```bash
go install github.com/ags-slc/m8@latest
```

### Binary

Download from [GitHub Releases](https://github.com/ags-slc/m8/releases).

#### Verify the download

Releases are signed with cosign keyless signing. The signature covers
`checksums.txt`, so verify the bundle, then check your archive against it:

```bash
cosign verify-blob \
  --bundle checksums.txt.sigstore.json \
  --certificate-identity-regexp 'https://github.com/ags-slc/m8/.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  checksums.txt

shasum -a 256 --ignore-missing -c checksums.txt   # sha256sum -c on Linux
```

Verifying the bundle alone only authenticates a checksums file you never
compared against, so both steps are needed. Verification requires **cosign >=
v2.4.2**: the signature is a single `.sigstore.json` bundle, not a `.pem`/`.sig`
pair. `v0.1.0` is unsigned.

## Quick Start

```bash
# Bootstrap from an existing database
m8 dump --database mydb --user postgres

# Show what would be applied
m8 plan --database mydb --user postgres

# Apply pending migrations
m8 apply --database mydb --user postgres

# Show migration status
m8 status --database mydb --user postgres

# One-time convergence for brownfield adoption
m8 sync --database mydb --user postgres

# Scaffold a new migration file
m8 new schema public/users
m8 new logic proc_refresh_invoices
m8 new permissions grants_readonly
m8 new reference carrier
m8 new ops "create extensions"
m8 new data "backfill destination country"
```

## Migration Layout

Organize SQL files in six directories:

```
migrations/
├── schema/                                    # Desired state (auto-diffed)
│   ├── public/                                # ← PostgreSQL schema name
│   │   ├── users.sql
│   │   └── orders.sql
│   └── materialized/
│       ├── rpt_invoice_detail.sql
│       └── rpt_order_detail.sql
├── logic/                                     # Re-applied on change
│   ├── proc_refresh_invoice_detail.sql
│   ├── proc_refresh_invoice_summary.sql
│   └── view_payout_summary.sql
├── permissions/                               # Re-applied on change
│   ├── grants_materialized.sql
│   └── default_privileges.sql
├── reference/                                 # Declared rows, diffed every apply
│   └── carrier.sql
├── ops/                                       # One-time, sequential -- runs FIRST
│   ├── 20260411_001__create_extensions.sql
│   └── 20260411_002__create_hypertables.sql
└── data/                                      # One-time, sequential -- runs LAST
    └── 20260412_001__backfill_country.sql
```

### Migration Types

| Type | Folder | Behavior | Use for |
|------|--------|----------|---------|
| **Schema** | `schema/{pg_schema}/` | Desired state diffed against live DB per PG schema | Tables, indexes, constraints |
| **Logic** | `logic/` | Re-run whenever file content changes | Procedures, functions, views, triggers, pg_cron |
| **Permissions** | `permissions/` | Re-run whenever file content changes | Grants, revokes, roles, default privileges |
| **Reference** | `reference/` | Declared rows diffed against the live table on **every** apply | Lookup and seed tables whose rows must equal exact values |
| **Ops** | `ops/` | Run once in timestamp order, **before** schema/ | Extensions, hypertables, session/database settings |
| **Data** | `data/` | Run once in timestamp order, **after** everything | Backfills, one-time seeds and DML, comments on new objects |

**Apply order:** Ops → Schema → pg_partman → Logic → Permissions → Reference → Data

The pg_partman step reconciles tables declared with [`-- m8:partman`](#pg_partman); it runs after schema/ so the parent table exists, and is a no-op when nothing declares one.

### ops/ or data/?

Both run once, in timestamp order, and are checksummed; they differ only in
*when*. The question to ask is what the file needs to already exist.

`ops/` runs before the schema diff, so it is for the things a schema needs in
order to be created at all -- extensions, database settings, a hypertable
conversion, anything that must precede a table.

`data/` runs after `schema/`, `logic/` and `permissions/` have converged, so it
is for the things that need the release to have happened -- backfilling a column
`schema/` just added, `CALL`ing a procedure `logic/` just created, seeding a
table, commenting a view.

Putting the second kind in `ops/` does not fail loudly. The file runs before its
target exists, finds nothing, and -- because these files are usually written to
guard themselves -- no-ops. m8 then records it applied, permanently, since `ops/`
is one-time and checksummed. What the file carried is simply lost, and the only
remedies are splitting the change across two releases or having someone run the
file by hand afterwards. That is the case `data/` exists to remove.

A `data/` migration whose procedure `COMMIT`s per batch needs
`-- m8:no-transaction`, like any other migration that manages its own
transactions.

### Reference Data

Some tables hold rows the application depends on being exactly so: carriers,
mappings, codes. A one-time `data/` seed needs a new migration every time those
rows change, and a hand-written `MERGE` re-run on every deploy rewrites every
row unless it is guarded just right. A `reference/` file declares the rows
instead, and m8 makes the table match on every apply:

```sql
-- reference/vendor_mapping.sql
-- m8:reference public.vendor_mapping key=match_type,keyword prune touch=updated_at
SELECT * FROM (VALUES
    ('vm_1', 'VENDOR_CONTAINS', 'landmark', 'LANDMARK'),
    ('vm_2', 'VENDOR_CONTAINS', 'funko',    'DHL_ECOM')
) AS v(id, match_type, keyword, carrier);
```

The file is one `SELECT` or `VALUES` query; its column aliases name the columns
it declares. On every apply m8 loads it into a temporary table typed like the
target, compares by key, and writes only the difference:

- **Missing rows are inserted, changed rows updated.** A row that already
  matches is not written or locked at all -- no trigger fires, no WAL, no CDC
  event -- so a converged file costs one read and `m8 plan` reports nothing.
- **A hand edit is drift.** It shows up in `m8 plan` and the next apply puts it
  back; nothing waits for the file to change.
- **`prune` deletes rows the file does not list.** Without it they are kept.
- **Columns the query does not name are never written** -- inserts take their
  defaults -- except the `touch=` columns, which are set to `now()` on every row
  m8 inserts or changes.

| Option | Default | Meaning |
|--------|---------|---------|
| `key=a,b` | the primary key | Columns rows are matched on. A unique, non-partial index must cover exactly these columns. |
| `prune` | off | Delete live rows whose key the file does not list. |
| `touch=c,d` | none | Columns set to `now()` on rows m8 inserts or updates. |

`m8 plan` prints each change, capped at 20 lines per kind per file:

```
  ~ reference/vendor_mapping.sql (reference vendor_mapping: 1 insert, 1 update, 1 delete)
      + ('VENDOR_CONTAINS', 'royal mail') id='vm_4' carrier='ROYAL_MAIL'
      ~ ('VENDOR_CONTAINS', 'funko') carrier: 'HAND_EDIT' → 'DHL_ECOM'
      - ('VENDOR_CONTAINS', 'app')
```

Values are cast to the column's type and then assigned, as an `INSERT` would:
a string too long for a `varchar(n)` or `char(n)` is refused rather than
truncated, and a `numeric(p,s)` rounds the way the table does, so the file
converges instead of showing a change on every plan.

m8 refuses, naming the file, rather than guess when:
- the key has no backing unique index, or a key is `NULL` or declared twice;
- a column does not exist, is generated, or is `GENERATED ALWAYS AS IDENTITY`;
- two files declare one table;
- the query reads a table a `reference/` file declares -- every query is loaded
  before anything is written, so it would see that table's rows from before
  the apply. Write the values themselves rather than joining to get them;
- `prune` would delete through a foreign key that is `ON DELETE CASCADE`,
  `SET NULL` or `SET DEFAULT`, which would change rows in a table the file does
  not declare.

`json` columns are compared as `jsonb`, so whitespace and key order are not
changes; `xml` and the geometric types are compared as text. When a file
declares a `serial` or identity column, apply moves its sequence past the
highest value in the table -- never backwards -- so an application insert
that takes the default does not collide with a declared row.

All `reference/` files apply in one transaction, ordered by the foreign keys
between their tables -- parents first for inserts and updates, children first
for deletes -- and otherwise by file name. Deletes run before inserts and
updates, which re-keying a row needs; if that violates a constraint, m8 rolls
back to a savepoint and runs them after, which moving child rows off a pruned
parent needs. Directives are parsed before `ops/` runs, so a typo stops the
release before anything is applied.

`m8 plan` runs the queries in a read-only transaction, so one that calls
`nextval()` fails rather than moving a sequence. When this release's `schema/`
changes a table -- a statement naming it as `"schema"."table"` -- plan cannot
diff it against the table apply will write to, and reports it as diffed at
apply; any other problem -- a misspelt column -- fails
plan as it would fail apply. `m8 sync` converges `reference/`; `m8 baseline`
skips it, since there is no history to adopt; `m8 status` lists it, but only
plan can say whether it has drifted. Plan and apply wait at most
`--lock-timeout` (default 3s) for a lock.

### Schema Migrations

The `schema/` folder mirrors your PostgreSQL schemas. Each subfolder targets a specific PG schema. Non-public schemas are created automatically (`CREATE SCHEMA IF NOT EXISTS`) -- no ops/ migration needed.

```sql
-- schema/public/users.sql
CREATE TABLE users (
    id         BIGSERIAL PRIMARY KEY,
    email      TEXT NOT NULL,
    name       TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_users_email ON users (email);
```

Add a column? Just edit the file:

```sql
-- schema/public/users.sql (updated)
CREATE TABLE users (
    id         BIGSERIAL PRIMARY KEY,
    email      TEXT NOT NULL,
    name       TEXT,
    phone      TEXT,                               -- added
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_users_email ON users (email);
CREATE INDEX idx_users_phone ON users (phone);     -- added
```

m8 computes the minimal ALTER statements automatically using [pg-schema-diff](https://github.com/stripe/pg-schema-diff):

```
$ m8 plan
Plan: 1 migration(s) to apply.

  ~ schema/public/users.sql (schema)
    ALTER TABLE "public"."users" ADD COLUMN "phone" text
    CREATE INDEX CONCURRENTLY idx_users_phone ON public.users USING btree (phone)
    ⚠ INDEX_BUILD
```

### Safe by Default

m8 only manages objects you declare. Tables, procedures, and grants that exist in the database but aren't in your migration files are never touched -- never dropped, never altered.

Use `--strict` to opt in to exact-match mode, where schema diffs include DROP statements for undeclared objects.

### Partitioned Tables

Declare a partitioned table's shape -- columns, indexes, `PARTITION BY` -- and
leave its children to whatever creates them: pg_partman, an application job, a
script. On every run m8 reads the live children of each declared partitioned
table and describes them in the desired state exactly as they are -- bound,
extra `NOT NULL`s, constraints (their own `CHECK`s included) and indexes under
their live names, replica identity, row-level-security flags and policies -- so
the diff has nothing to do for them. A child's grants are left alone: the schema diff does
not manage privileges on partitions, since PostgreSQL does not carry a parent's
`GRANT` to them and whatever creates the children owns theirs (pg_partman's
`inherit_privileges`, for one). That also keeps role names out of the desired
schema, so a separate shadow instance needs none of the target's roles. The
children are never written to a file: a list captured once is wrong the first
time the partition manager adds a month.

Because the children stay visible to the diff, a change to the parent is planned
against all of them. An index added to the parent is built without blocking
writes -- an empty index on the parent, a concurrent build on each child, then
`ATTACH`:

```
  ~ schema/public/audit_log.sql (schema)
    CREATE INDEX audit_log_request_id_idx ON ONLY public.audit_log USING btree (request_id)
    CREATE INDEX CONCURRENTLY audit_log_p20260901_request_id_idx ON public.audit_log_p20260901 USING btree (request_id)
    ⚠ INDEX_BUILD
    ALTER INDEX "public"."audit_log_request_id_idx" ATTACH PARTITION "public"."audit_log_p20260901_request_id_idx"
    ...
```

Refused, with the table named, rather than planned:

- a table that is partitioned in the database but declared without
  `PARTITION BY` -- as declared, the diff would drop and recreate it;
- an undeclared child that is itself partitioned -- pg-schema-diff cannot diff a
  partitioned partition;
- an undeclared child with a row-level-security policy for a role that a separate
  shadow instance lacks. Create the role there (`CREATE ROLE ... NOLOGIN`).

Children that are declared in the files are managed like any other table.

#### pg_partman

`-- m8:partman` declares a table's pg_partman configuration -- its
`partman.part_config` row -- alongside its shape:

```sql
-- schema/public/audit_log.sql
-- m8:partman audit_log control=created_at partition_interval='1 month' premake=4 infinite_time_partitions=true retention=none
CREATE TABLE audit_log (
    id         text NOT NULL,
    created_at timestamptz NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);
```

A table pg_partman does not manage yet is registered with `create_parent`; one it
does has its `part_config` row updated to match. Keys are `part_config` column
names, plus `control` and `partition_interval` (required) and create_parent's
`default_table` and `start_partition`, which apply only when the table is
registered. A key left out is not managed.

| Keys | On a registered table |
|------|-----------------------|
| `control`, `partition_interval`, `partition_type`, `epoch`, `date_trunc_interval` | Fixed: they lay out the partition boundaries, so a change is refused before anything in the run is applied |
| `premake`, `constraint_cols` (`a,b`), `optimize_constraint`, `ignore_default_data`, `retention` (`none` for no retention), `retention_schema`, `retention_keep_table`, `retention_keep_index`, `infinite_time_partitions`, `inherit_privileges`, `automatic_maintenance`, `jobmon` | Updated in place |

Settings create_parent takes are passed to it, so the children its first call
makes are already laid out by them. Intervals compare as the server renders
them, so `'1 month'` matches the `1 mon` that `part_config` stores, while
`'30 days'` does not. pg_partman 5.0 or later is required; the keys are the
columns every 5.x has. `template_table` is not declarable -- it names a table
create_parent otherwise makes itself -- so `m8 dump` writes a comment beside
the directive when a table uses a custom one, and dumps a partitioned table
without a directive, with a comment saying why, on a database whose pg_partman
is older than 5.0. The directive is parsed before any phase runs, so a typo
stops the release before `ops/` has applied anything.

A pending pg_partman change makes `m8 plan` exit 2, like any other pending
migration; a refused declaration makes it fail.

pg_partman itself is installed by an `ops/` migration (`CREATE EXTENSION
pg_partman SCHEMA partman`), which runs before schema/.

Registering a table does not schedule its maintenance: something must call
`partman.run_maintenance()` -- pg_cron, the pg_partman background worker, or an
application job -- or the table keeps its first `premake` intervals of children
and every later row lands in the default partition. `m8 status` reports each
declared table's last maintenance run, and flags one that has never run.

## Bootstrapping an Existing Database

Use `m8 dump` to export an existing database into the m8 folder layout:

```bash
m8 dump --database mydb --user postgres
```

This generates:
- `schema/{pg_schema}/*.sql` -- one CREATE TABLE per table, with indexes and constraints
- `logic/*.sql` -- one file per function, procedure, and view (CREATE OR REPLACE)
- `permissions/grants_{schema}.sql` -- per schema, in this order: `GRANT ... ON
  SCHEMA`, the `REVOKE ... FROM PUBLIC` statements that undo PostgreSQL's
  defaults, then relation, column, sequence, and routine grants

Then run `m8 plan` to verify the dump produces a clean diff (no pending changes).

To limit to specific schemas:

```bash
m8 dump --database mydb --user postgres --schema public --schema materialized
```

### What the dump captures

Identifiers are always quoted, so mixed case, spaces, and reserved words
(`order`, `select`) survive the round trip. Unquoted, a foreign-key target does
not error -- it resolves to a different table.

A schema or table whose name is not usable as a single path component makes
`m8 dump` refuse the run rather than write the file somewhere else -- rename the
object, or pass `--stdout`, which prints the DDL instead of writing anything.
Function and view names are instead sanitized into filenames and
hash-disambiguated on collision, so a `logic/` file's name may differ from the
catalog name while the quoted identifier inside it does not.

Privileges are read from the catalog (`relacl`, `attacl`, `nspacl`, `proacl`),
not from `information_schema`, whose views are filtered to grants the *dumping*
role can see. The capture covers schema `USAGE`/`CREATE`, relation and
column-level grants, sequences, routine `EXECUTE`, `WITH GRANT OPTION`, and the
`REVOKE ... FROM PUBLIC` statements a rebuilt database would otherwise hand back
-- a `SECURITY DEFINER` function is `EXECUTE`-able by `PUBLIC` the moment it is
recreated, so losing the revoke is a privilege escalation, not just a gap.

A partitioned table is dumped with its `PARTITION BY` and its indexes declared
on the whole table; its children are not dumped (see
[Partitioned Tables](#partitioned-tables)). A table pg_partman manages gets an
`-- m8:partman` line carrying its complete live configuration.

**Not captured:** materialized views. They have no `CREATE OR REPLACE` form, so
they cannot be re-applied idempotently the way a `logic/` file must be. `m8 dump`
names them and refuses rather than leaving them out silently; pass
`--allow-unsupported` to skip them deliberately.

Also not captured: **triggers, row-level security (the flag and its policies),
and replica identity**, plus roles themselves, event triggers, and
`ALTER DEFAULT PRIVILEGES`.

> **Triggers, RLS, and replica identity, and `--strict`.** pg-schema-diff *does*
> introspect these, so on a database bootstrapped by `m8 dump` the desired state
> never mentions them and the raw diff proposes removing them. In default
> (non-strict) mode m8 drops those statements: if nothing in a `schema/` folder
> declares a trigger, no generated statement may drop one — and likewise for
> policies, RLS, and replica identity. A folder that *does* declare triggers gets
> the normal treatment for that class, because then a trigger the files omit
> really is one the desired state says should not exist.
>
> **`--strict` has no such protection, by design** — it means "these files are the
> whole truth". Do not run `--strict` against a database whose triggers, RLS
> policies, or `REPLICA IDENTITY FULL` (logical replication / CDC) are not
> declared in the migration files: it will remove them.

## Commands

| Command | Description |
|---------|-------------|
| `m8 apply` | Apply pending migrations (ops → schema → pg_partman → logic → permissions → reference → data) |
| `m8 plan` | Show what would be applied without making changes (exit code 2 if pending) |
| `m8 status` | Show applied, pending, changed, and drifted migrations, and pg_partman maintenance |
| `m8 sync` | One-time convergence for brownfield adoption (`ops/` and `data/` are baselined, not run) |
| `m8 baseline` | Mark migrations as applied without running them |
| `m8 dump` | Export database objects to migration files |
| `m8 new` | Scaffold a new migration file in the correct folder |
| `m8 version` | Print version information |

## SQL Directives

Control migration behavior with special comments:

```sql
-- m8:no-transaction
CREATE INDEX CONCURRENTLY idx_users_email ON users (email);
```

```sql
-- m8:lock-timeout 5s
ALTER TABLE large_table ADD COLUMN new_col TEXT;
```

m8 also auto-detects `CREATE INDEX CONCURRENTLY` and runs those migrations outside a transaction automatically.

`-- m8:partman <table> key=value ...` in a schema/ file declares the table's
pg_partman configuration -- see [pg_partman](#pg_partman).

### Timeouts on generated schema statements

pg-schema-diff attaches a `lock_timeout` and a `statement_timeout` to every
statement it generates, derived from that statement's hazards: 3 seconds for
ordinary DDL, 20 minutes for a concurrent index build or a table drop. m8
applies both, session-level, around each statement and resets them afterwards.
(Session-level, not `SET LOCAL`: the plan contains `CREATE INDEX CONCURRENTLY`,
which cannot run inside a transaction, and `SET LOCAL` outside one does
nothing.)

A `lock_timeout` means a schema statement that cannot get its `ACCESS EXCLUSIVE`
lock **fails fast instead of queueing behind a long transaction** — which on a
busy primary is what stops one DDL statement from blocking every reader behind
it. If a legitimate statement needs longer than the derived value, raise it:

```bash
m8 apply --statement-timeout 5m --lock-timeout 10s
```

```yaml
statement_timeout: 5m
lock_timeout: 10s
```

Either override replaces the derived value for **every** generated statement,
including the 20-minute index-build allowance, so prefer the flag for a one-off.

## Configuration

### .m8.yaml

Create a `.m8.yaml` in your project root to persist connection settings:

```yaml
database: mydb
host: localhost
port: 5432
user: postgres
sslmode: prefer
migrations_dir: migrations
```

Safety settings for a production target (see
[Refusing to degrade](#refusing-to-degrade-require_shadow---fail-on-unvalidated)):

```yaml
require_shadow: true
fail_on_unvalidated: true
```

Or use a connection URL:

```yaml
database_url: postgres://user:pass@localhost:5432/mydb?sslmode=prefer
```

**Priority order:** CLI flags > environment variables > `.m8.yaml` > defaults

The boolean safety settings are the exception: `strict`, `fail_on_unvalidated`
and `require_shadow` are OR-ed across sources, so a lower-priority source can
turn one on and a higher-priority one cannot turn it back off. `--strict=false`
does not clear `strict: true` in `.m8.yaml`, and `require_shadow` forces
`fail_on_unvalidated` on unconditionally. Clear the setting at its source.

### Environment Variables

m8 supports standard PostgreSQL environment variables and `.env` files:

| Variable | Flag | Config key | Default |
|----------|------|------------|---------|
| `PGHOST` | `--host` | `host` | localhost |
| `PGPORT` | `--port` | `port` | 5432 |
| `PGDATABASE` | `--database` | `database` | -- |
| `PGUSER` | `--user` | `user` | -- |
| `PGPASSWORD` | `--password` | `password` | -- |
| `PGSSLMODE` | `--sslmode` | `sslmode` | prefer |
| `DATABASE_URL` | `--database-url` | `database_url` | -- |
| `SHADOW_DATABASE_URL` | `--shadow-url` | `shadow_url` | -- |
| `M8_REQUIRE_SHADOW` | -- | `require_shadow` | false |
| `M8_FAIL_ON_UNVALIDATED` | `--fail-on-unvalidated` | `fail_on_unvalidated` | false |

A `.m8.yaml` that exists but cannot be parsed is a **fatal error**, not a
warning: falling back to an empty config would turn every safety setting in the
file off at exactly the moment the file is wrong. A *missing* `.m8.yaml` is
still fine. Boolean environment overrides must parse — `M8_REQUIRE_SHADOW=ture`
is an error rather than a silent `false`.

### Shadow Instance for Schema Diffing

To compute schema diffs, pg-schema-diff creates and drops temporary databases
(named `pgschemadiff_tmp_*`) to parse your desired DDL and validate the generated
plan. By default these are created **on the target instance** — including for
`m8 plan`, which is therefore *not* side-effect-free.

Against a production primary this churns `CREATE`/`DROP DATABASE` on the live
cluster, which can be disruptive (and on some PostgreSQL versions can leave
invalid databases behind if a drop is interrupted). Point m8 at a separate,
non-production instance to host these temp databases:

```yaml
database_url: postgres://user:pass@prod-host:5432/mydb
shadow_url:   postgres://user:pass@shadow-host:5432/postgres   # isolated instance
```

**The shadow must be able to faithfully build your schema.** Temp databases are
created from `template0`, so the shadow instance needs:

- `CREATE DATABASE` privilege for the connecting role.
- The **same major PostgreSQL version** as the target (plan validation runs your
  DDL there; version-specific syntax/behavior must match).
- **The same extensions available** and the same `shared_preload_libraries` as
  the target, if your schema references extension-provided types/functions
  (TimescaleDB, PostGIS, `pg_cron`, etc.). The cleanest way to guarantee this is
  to point the shadow at a restore/clone of the target rather than an empty
  instance.
- **PostgreSQL 13 or later**, since cleanup issues `DROP DATABASE ... WITH
  (FORCE)`. On older versions the sweeps log a warning and do nothing; diffing
  itself still works.

Both the temp databases pg-schema-diff creates and m8's own cleanup statements
are anchored to the database named in `shadow_url`, so the shadow host does not
need a separate `postgres` database — some managed providers don't offer one, or
don't let your role connect to it. (pg-schema-diff defaults that anchor to
`postgres`; m8 overrides it.)

If the shadow is **explicitly configured** but the differ can't initialize
(unreachable, bad credentials, missing privilege), m8 fails loudly rather than
silently skipping schema migrations. With no shadow configured it warns and
falls back to the target; either way the engine refuses to apply when schema
migrations exist but cannot be diffed.

### Refusing to degrade (`require_shadow`, `--fail-on-unvalidated`)

Two settings turn m8's degrades into refusals. Set both in any repository whose
target is a production primary:

```yaml
require_shadow: true        # or M8_REQUIRE_SHADOW=true
fail_on_unvalidated: true   # implied by require_shadow
```

`require_shadow` refuses to run at all when no shadow instance is configured,
*before* opening a session on the target, rather than falling back to
`CREATE`/`DROP DATABASE` churn on the live cluster.

`fail_on_unvalidated` (`--fail-on-unvalidated`, implied by `require_shadow`)
covers the other degrade. pg-schema-diff validates a plan by rebuilding the
current schema in a throwaway database and replaying the generated statements
against it. Because m8 scopes each diff to one PostgreSQL schema, that rebuild
cannot resolve an object whose definition reaches outside it — a view over
another schema's tables, for instance.

**m8 first tries to recover.** It asks the catalog which schemas the target's
objects actually reach into, imports those into the throwaway database, and runs
the validation again. When that works the plan is genuinely validated, and the
output says what had to be imported to get there:

```
  ~ schema/materialized/rpt_invoice_detail.sql (schema)
    ℹ validated against a rebuild that imported: app_admin
    ALTER TABLE "materialized"."rpt_invoice_detail" ADD COLUMN "destination_country_code" text
```

Importing is best effort *within* the import too. A dependency schema routinely
holds objects of its own that reach into a third schema, and those simply cannot
be created in the rebuild — so they are **skipped**, and the plan output says how
many and of what kind:

```
      imported app_admin into the rebuild; 1 object(s) in it could not be
      created and were skipped: 1 CREATE VIEW (first: CREATE VIEW
      "app_admin"."usage_summary" AS ... (ERROR: relation
      "billing.usage_record" does not exist))
```

Skipping is safe because the seed is scaffolding, not the thing under test: what
must hold is that the target schema rebuilds and the plan converges against it.
If a skipped object was one the target actually needed, the rebuild fails and the
plan degrades as before. A skipped object cannot make a bad plan look good.

The import carries **shape only**. Privileges are dropped from it: a throwaway
database holds none of the roles, so every `GRANT` would fail and be skipped, and
no generated statement's success depends on a grant existing. Harvesting them
was both pure waste and actively misleading — they outnumbered everything else,
so the one object that genuinely could not be built was buried behind them.

The recovery as a whole is best effort by construction: it can turn a refused
plan into a validated one, never the reverse. It gives up — leaving exactly the
`PLAN_NOT_VALIDATED` degrade that came before it, and saying why — when

- the dependency is **too large** to import cheaply — over 200 relations, or a
  harvest of over 2000 statements. The relation count is a cheap pre-filter; the
  statement count is what is actually paid, once per temp database, and the two
  are not proportional (indexes and constraints multiply per relation). A
  dependency that big is a sign the schema boundary is wrong, not that the cap is
  too low;
- the object's **only** reach into another schema is a **function call**, which
  the catalog records against `pg_proc` and this does not chase. (When the object
  also reads a relation there, the schema is discovered and the import brings its
  routines along.)

Why it matters: without the recovery, the *first* real schema change to a schema
containing such a view is refused outright, and the only way forward is turning
the check off for everything.

Only that one phase degrades. "The generated DDL does not execute" and "the plan
does not converge to the desired state" always abort, in `plan` and `apply`
alike.

`PLAN_NOT_VALIDATED` is printed by both `plan` and `apply`. On its own it
affects no exit code, so a CI gate cannot see it; `--fail-on-unvalidated` turns
it into a non-zero exit from `plan` and a refusal to run the statements in
`apply`.

**Cleanup.** At startup (for `plan`/`apply`/`sync` only) m8 drops any *invalid*
orphaned `pgschemadiff_tmp_*` databases (the residue of an interrupted drop) on
whichever instance hosts temp databases. When a dedicated shadow is configured,
it additionally reclaims *valid* temp databases older than one hour that have no
active connections — abandoned leftovers from a killed process.

As a command exits — including after a Ctrl-C — m8 reclaims the temp databases
*it* created, by name, on a context detached from the cancelled one. That covers
both kinds of residue an interrupted run leaves: a drop interrupted mid-flight,
which leaves the database invalid, and one that was never sent at all, which
leaves it valid and which no age-based sweep would touch for an hour. Going by
name means this can never reach a database another m8 process owns, so it is
safe when several runs share one shadow. Read-only commands (`status`,
`baseline`) never touch temp databases.

## License

Apache License 2.0 -- see [LICENSE](LICENSE).
