# Data management, storage, and dissemination

## httk-store: stores and validation

### SQL stores

```python
from httk.store import EntryIdScheme, SqliteStore
from httk.atomistic import StructureEntry, UnitcellStructure, UnitcellStructureRecord

structure = UnitcellStructure(
    cell=[[5, 0, 0], [0, 5, 0], [0, 0, 5]],
    sites=[[0, 0, 0]], species_at_sites=["Si"],
)
store = SqliteStore(
    "results.sqlite",
    entry_records={StructureEntry: UnitcellStructureRecord},
    entry_ids=EntryIdScheme("example", "structures"),
)
sid = store.save(structure)
back = store.fetch(UnitcellStructureRecord, sid)
assert back.id == "example-structures-1"
store.close()
```

- `SqliteStore`, `DuckdbStore`, `PostgresqlStore`, and `ClickhouseStore` are the
  beginner-facing stores; each owns its connection and accepts the same store
  keywords. `SqlStore(Backend.sqlite(...))` remains the advanced two-object
  form when sharing or customizing a SQLAlchemy engine. SQLite, DuckDB,
  PostgreSQL, and ClickHouse are supported (plus a
  MongoDB backend — see `docs/httk-store/mongo.md`); bulk loads via
  `store.bulk_ingest()` (optionally `workers=N` for parallel encoding)
  (`httk-store[duckdb]` / `httk-store[postgresql]`). Domain objects stay
  ordinary frozen dataclasses; the store consumes their declared record classes.
- A first open declares its layout with `entry_records=`, `entry_families=`, or
  the SQL-only `records=` convenience. The declaration is stamped into the
  store and must be supplied consistently when reopening application-owned
  layouts; a mismatch raises `StorageLayoutUpgradeRequiredError`. Registry-backed
  declarations can be resolved automatically on reopen.
- DDL happens only on write; read paths treat missing tables as empty.
- Identity: `content_id` (content addressing) + local integer `sid`;
  duplicate saves dedup exactly, with metadata-conflict detection.
- Append-only versioning: every row carries a `logical_id` lineage.
  `store.replace(predecessor, obj)` saves a successor sharing that lineage
  (nothing is updated or deleted), `store.history()` walks a lineage
  oldest-first, and `searcher(only_latest=True)` restricts roots to the latest
  row of each. Store-managed timestamps + `searcher(as_of=T)` historic search
  are on by default.
- Public identity (supply explicit IDs or declare `entry_ids=EntryIdScheme(...)`
  when writing entry records): the
  store mints an `id` shared across a lineage plus a per-row `immutable_id`
  `<id>~<n>`. Content ids are storage identity only — this is a separate axis
  (the old "id property returns content_id" behaviour is gone).
- `IdLedger` (`httk.store.id_ledger`): the signed, append-only id ledger that
  maps a stable opaque source key to a public id forever — `assign`/`alias`/
  `lookup`, plus `bindings()` (a full snapshot enumeration, key → id/family/
  is_alias) and `IdLedger.open(..., read_only=True)` (lock-free, verification
  intact, mutators refuse) for reporting alongside a live writer. Key
  convention: an intrinsic identity key (e.g. `run:<source_id>`) plus binding
  keys aliased onto the same id when other sources dedup onto that row.
  Sign with `signers=` key refs: `["identity"]` (the default identity's default
  key), `identity:SELECTOR`, `project` (the project key found from
  `project_root=`) or a seed path; every ref must resolve (else
  `IdLedgerSignerError`) and is rechecked before each segment is signed.
  `keys=` takes already-resolved keys instead (not combinable with `signers=`).
  Never read seed files or call crypto primitives yourself — see
  `docs/httk-store/details/db-revisions.md`.
- Alternatives: `store.save(obj, alternative_of=<main id>, alternative_kind=…)`
  saves a named sibling representation (a `conventional`/`primitive` cell beside
  the main) sharing the main's `id`, with its own lineage and composite ids
  `<id>~<kind>[~<n>]`; both args are required together, one kind per group, and
  bulk ingest saves mains only.
- **Mains-only is the silent default:** `searcher()` sets `only_main_alt=True`,
  so ordinary *and* revision queries never surface saved alternatives (nor do
  their revisions enter a revision stream) — pass `only_main_alt=False` to
  include them.
- Queries: the neutral query layer (`httk.store.query`) — expressions,
  portable queries, OPTIMADE filter *translation*
  (`httk.store.query.optimade_filters`) — plus `Searcher`/`Store` protocols
  every backend implements. Bind variables, add conditions and sorting, then
  consume the public `searcher.results(...)` result set; the old raw search
  iteration/output path is internal.
- Federation: `FederatedStore` (live fan-out over already-open stores,
  read-only union) vs `httk.store.backend.sql.stored_federation` (a persisted registry of
  (store, family, prefix) sources with audits). The stored federation serves and
  filters relationships (exposed weak links + `StrongLink` run edges both
  directions); Mongo-backed federation sources serve none (empty per-row
  relationships channel). `searcher(as_of=, only_latest=)`
  are forwarded to every child; `only_main_alt` is *not* a `FederatedStore`
  searcher parameter, so each child applies its own mains-only default. A child
  without store timestamps raises `FederatedSourceError` on `as_of` rather than
  silently serving current state.

For a small application-defined dataset, use the declarative record helper from
*httk-core* and let the SQL store discover its records:

```python
from typing import Annotated

from httk.core import DataEntryRecord, Property, entry_record
from httk.store import EntryIdScheme, SqliteStore


@entry_record("example.result")
class Result(DataEntryRecord):
    formation_energy: Annotated[
        float,
        Property(description="Formation energy per atom.", unit="eV"),
    ]


store = SqliteStore(
    "results.sqlite", records=[Result], entry_ids=EntryIdScheme("example", "1")
)
store.save(Result(formation_energy=-1.25))
store.close()
```

Supply the same `records=[Result]` when reopening. A field such as
`structure: UnitcellStructureRecord` causes registered or decorated referenced
records to be discovered recursively. Multiple decorated records in one family
are served together; overlapping property definitions must agree. Use the
explicit declaration APIs for existing plain frozen dataclasses or for store
local families, and use `DataRecord` when serving the established
`_httk_records` property-value model.

### Validation and provenance serving

- `validate_property(definition, value)` / `validate_record(entry_type,
  record)` — jsonschema (Draft 2020-12) validation built directly from
  OPTIMADE property definitions; fully offline; raises
  `PropertyValidationError`.
- In-memory `EntryProvider`s for the standard `references`/`files`/
  `calculations` entry types, plus `RunEntryProvider`/`DataRecordEntryProvider`
  serving provenance (`_httk_runs`/`_httk_records`). Run edges serve as semantic
  relationships in **both** directions — forward `_httk_has_*` on runs, derived
  reverse `_httk_is_*` on targets — from the SQL and Mongo `StoreEntryProvider`
  and the stored federation alike. `product_relationships()` emits a
  forward-only `_httk_has_product` (provider path only, no reverse).

## httk-serve: the OPTIMADE server

`httk.serve.optimade` is a **generic OPTIMADE v1.3 implementation** with no
materials knowledge: everything served comes from `EntryProvider`s.
The runnable store-serving example and cross-backend serving integration tests
live in *httk-serve*; *httk-store* owns the providers and remote client and does
not depend on its downstream server.

```python
from httk.serve.optimade import adapter_from_providers, create_asgi_app, serve
from httk.atomistic.entries import StructureEntryProvider

provider = StructureEntryProvider(structures)   # or None-entries, custom props
adapter = adapter_from_providers([provider])
serve(adapter, port=8080)                       # development server …
app = create_asgi_app(adapter)                  # … or uvicorn/hypercorn ASGI
```

To deploy an existing *httk-store* SQLite or DuckDB file without writing an
application module, `httk serve --no-site STORE` is a production ASGI runner meant as the single `ExecStart` of a `systemd` unit behind Apache or
Nginx:

```console
httk serve --no-site /srv/optimade/materials.sqlite \
    --optimade-config optimade.toml --public-url https://example.org/optimade \
    --port 8001 --workers 4          # or --uds /run/httk-optimade/optimade.sock
httk serve --check --no-site /srv/optimade/materials.sqlite   # self-test, no serving
```

- The file format is sniffed from its header; a missing file is refused, never
  created. DuckDB opens read-only (workers share it; writers are blocked while
  serving); SQLite is live and works from read-only file permissions.
- A store saved with application record classes (`records=[Result]`) needs
  them named: `--record-class result_record:Result` (repeatable), imported with the
  working directory first on the import path (set `WorkingDirectory=` in the
  unit). Distribution-registered records (`httk collect --into`) need none.
- `--optimade-config` TOML keys are `OptimadeConfig` fields (`[provider]` with
  name/description/prefix, `license`, `page_limit_max`, `cors_origins`, ...);
  unknown keys and malformed values are refused.
- Before binding, it requests `/info`, `/links` and every entry endpoint
  in-process and exits 2 on failure. Each worker handles one request at a time,
  so `--workers` sets concurrency; use `Restart=always` in the unit.
- Prefer `--public-url` behind a proxy; `--root-path` serves a prefix-stripping
  sub-path proxy. Server URLs (PostgreSQL/ClickHouse/Mongo) are not accepted;
  compose those with `create_asgi_app` in your own module.
- Full guide: [deployment](docs/httk-serve/optimade/deployment.md).

- Providers describe themselves with `EntryTypeDefinition`s; custom prefixed
  properties (`_myprefix_*`) are validated against extended definitions;
  register your prefix with `httk.core.register_definition_prefix`.
- Filtering, pagination, relationships (`include=`), versioned/unversioned
  base URLs, and `meta.warnings` (from the httk report channel) are handled by
  the engine. Mount-aware links; CORS strictly opt-in via
  `OptimadeConfig(cors_origins=(...))`.
- Default responses (no `response_fields`) omit unknown-valued (null)
  properties unless the definition marks them response-level `must`/`always`
  — spec-conformant; an explicit `response_fields` always serves the requested
  set with nulls kept.
- `adapter_from_stores(..., default_includes={served_type: (entry types...)})`
  sets each served type's default `include` for single-entry responses
  (`references` is always unioned in); an explicit `include=` (even empty)
  overrides it, and a list response is unaffected.
- `_httk_relationships.<key>.id` is a filter-grammar extension (not a property —
  no `/info` entry, not sortable) for filtering by any served relationship key,
  the semantic provenance keys included. `HAS` family only (`HAS`/`HAS ALL`/
  `HAS ANY`/`HAS ONLY`); an unknown own-prefix key is a `400`.
- `--validate`-style checking: run `httk.store.validate_record` over records
  before serving (see the `example_website_httk` repo's `serve_optimade.py`
  for a complete worked service: CSVs + CONTCAR.bz2 → exact structures → 180
  served entries with custom properties and linked references).
- Store-backed applications can pass a store directly to
  `adapter_from_store(store)`/`create_asgi_app(store)`, which discovers its
  declared OPTIMADE families when the adapter is built and queries the live
  store for each request. The lower-level `StoreEntryProvider` path (registered
  as `store-db-store`) remains useful when composing providers explicitly. Each
  record also exposes its lineage as the integer
  property `_httk_logical_id`, filterable like any field. It serves mains only
  (alternatives never appear) and, by default, the latest row of each lineage
  (`only_latest=True`); `only_latest=False` requires an `id_of` override to keep
  served ids unique across revisions. `StrongLink` reverse edges are matched by
  raw id, so a provider with a custom `id_of` mapping gets empty reverse blocks.
- Store-backed adapters also expose revision and alternative sub-endpoints:
  `/<entry>/<id>/_httk_revs[/<n>]` and `/_httk_<entry>~revs[/<immutable_id>]`
  list revisions (resource `id` is the immutable id `<id>~<n>`, `_httk_id` the
  shared lineage id); `/<entry>/<id>/_httk_alts[/<kind>]` and
  `/_httk_<entry>~alts[/<id>~<kind>]` list named alternatives at their latest
  revision per kind (composite `id` `<id>~<kind>`, plus filterable/sortable
  `_httk_id` and `_httk_kind`). Both families are store-backed only.
- `OptimadeStore` (imported from `httk.store.optimade` — it is a *httk-store*
  capability, not a serving one) is the read-only *client*: point it at any
  OPTIMADE API and query it through the same neutral Store/Searcher protocols;
  it negotiates unversioned `/versions` URLs, uses a 120-second request timeout
  by default (`timeout=None` disables it), and records tolerated service
  deviations in `store.deviations`; combine remote and local stores with
  `FederatedStore`. Provider-prefixed properties
  (`_prefix_name`) resolve in filter/sort expressions and as scalar output
  projections, including on a generic (unregistered) entry type; an absent
  attribute projects as `None`. A pandas-style bracket layer rides on top:
  `store.slicer("<entry type>")` gives masks (`mats[mats["_x"] > 0.5]`),
  `len()` counts server-side, and selections project columns
  (`hits[["id", "_x"]]` yields named rows); it deliberately offers no
  sorting -- use the searcher for that.
- If several remote endpoints bind to the same backend class, bind a query to
  the exact descriptor returned by `store.entry_type("structures")` (or the
  relevant endpoint name) instead of relying on backend-class lookup; this
  keeps the query attached to the intended endpoint.
- Relationships use one `links` namespace, shared by the local stores and the
  remote client. `v.links.<name>.<field> ...` is a depth-1 relationship filter
  predicate; `v.links.<name>` is a set-valued `results()` output (each matched
  row yields a tuple of related records); and every returned record exposes
  `record.links.<name>` to walk one hop further. The remote client auto-adds the
  `include=` its link outputs need, resolves them from the response, and fetches
  by id only when a provider did not include them — there is no separate
  `include()`/`related()` call. Store-side link outputs cover weak links and
  `StrongLink` provenance; the remote client's `links` also spans reference-field and `StrongLink`
  relationships (`StrongLink` wire keys resolve as outputs but are not
  field-chainable in filters).

### Combined server (browse + OPTIMADE + files)

`httk serve STORE --data-path NAME=WORKSPACE [--port N]` serves
one SQLite/DuckDB store as a site at `/` (default: catalog, browser and entry
pages with provenance), OPTIMADE at `/optimade/` and registered file bytes at
`/data/`; `--check` self-tests without serving. Stored file urls are
`data/<workspace name>/...`: `--data-path` is either repeatable `NAME=PATH`
(workspace NAME's files are under PATH) or one plain `PATH` holding the
workspaces by name. Only registered files are served. `--data-url URL` instead
points file urls at an external file server (absolute, or root-relative; the
rest is percent-encoded); exclusive with `--data-path`. `--site DIR` replaces
the default site (`--list-widgets` lists its widgets; `--site-config NAME` picks a configuration). The default site is built from three widgets: `optimade_catalog`,
`optimade_browser`, `optimade_entry`. No authentication.

Run inside a workspace, with `-w WS`, or with `--run SELECTOR` (job tag, key or
UUID; repeatable), `httk serve STORE` also serves that workspace's files, job
inputs and postprocess outputs without `--data-path`, and `--run` prints the
URL of each selected job's stored run. Without `--public-url`, the `Host`
header must name `localhost`, a loopback address, the bound address or a host
given with `--allowed-host HOST[:PORT]` (fixed-text `400` otherwise).

`httk serve --no-site STORE` takes the same `--data-path`/`--data-url`;
with `--data-path` it also serves the bytes at `/data/` beside the API. The
served file urls follow the request origin, or `--public-url` behind a proxy.

## httk-serve: HTTP APIs, sessions and DSP catalogues

`httk.serve.http` builds contract-driven JSON APIs (`create_openapi_app`,
which installs the shared `RequestBoundary`: bounded bodies, strict JSON,
fixed-text errors that never echo request text), static files, outbound
webhooks with an explicit callback-address policy, and stateless anonymous
bearer sessions (`AnonymousSessions`, `create_anonymous_session_app`).
`httk.serve.dsp` serves a store as a DSP/DCAT-AP minimal public catalogue, with
consumer-bound negotiations and transfers, a per-transfer bearer data plane for
protected datasets, catalogue paging and bounded callbacks. Snapshot docs:
`references/docs/httk-serve/http/` (`sessions.md`, `webhooks.md`,
`untrusted_input.md`) and `references/docs/httk-serve/dsp.md`.

Deploying a DSP provider (`dsp.md`, "Deploying"): all negotiation/transfer
state sits behind a `DspStateHandler` (`DspProvider(state=...)`). A provider
with an authenticator defaults to `MultiprocessMemoryStateHandler`, state held
by one `DspStateManager` process that every uvicorn worker shares (uvicorn
≥0.50; Gunicorn unsupported). Run the server inside the manager and build each
worker's app in a factory; create an agreement store in the parent first:

```python
SqlStore(Backend.sqlite("agreements.sqlite"), entry_records={DspAgreementEntry: DspAgreementRecord})
with DspStateManager():
    uvicorn.run("my.app:create_app", factory=True, workers=4)
# create_app(): key = MultiprocessMemoryStateHandler.from_environment().shared_secret("anonymous-sessions")
#   sessions = AnonymousSessions(key=key)
#   DspProvider(config, store=store, authenticator=sessions, agreement_store=SqlStore(...same file...))
```

- The `create_dsp_app` lifespan connects the handler, so it must run: keep
  uvicorn's lifespan on and compose with `compose_asgi_apps`, not a
  Starlette/FastAPI `Mount`.
- Startup guards stop the whole server on a setup that cannot work (no
  manager, unreadable shared secret, `SingleProcessMemoryStateHandler` inside
  a manager, an `AnonymousSessions` drawing its own key, a manager already
  serving another `service_id`: one authenticated provider per server and
  manager). After a failed startup, multi-worker uvicorn exits 0 (a single
  process 3). A dying manager also stops the server, with status 0, so have
  the service manager restart on every exit (systemd `Restart=always`).
- The shared session key lives only as long as the manager; to keep sessions
  across restarts, pass your own key (≥32 bytes) to `AnonymousSessions` in
  every worker.
- `agreement_store=` (an *httk-store* store of the `DspAgreementEntry`
  family) keeps finalized agreements of parties that never expire across
  restarts; anonymous-session agreements are never stored. Without it, a full
  restart invalidates every agreement.
- One process, or a provider driven as a library without the app lifespan:
  pass `state=SingleProcessMemoryStateHandler()` (and close it yourself).
- A consumer message arriving while a provider callback for its process is in
  flight waits up to `pending_callback_wait_seconds` (2 s) and is then
  answered `429 service-unavailable` with `Retry-After: 1`; retry it.
- Callback limits are per worker (effective bound × workers); process limits
  are shared.

## httk-serve: websites

`httk.serve.web` (`from httk.serve.web import publish, serve,
create_asgi_app`) is the site engine behind httk.org:

- Jinja2 templating with RST/Markdown renderers; static publishing
  (`publish`) or a live Starlette app (`serve`).
- **Widgets**: reusable trusted components invoked as one literal-only content
  line — `{{ widget("httk.serve.table", provider="site.results") }}`. The
  table widget pages through a site-provided backend (opaque cursors, signed
  expiring state tokens; set `HTTK_SERVE_WEB_TABLE_TOKEN_SECRET` in
  multi-worker deployments). `httk.serve.optimade_table` is a browser-side
  widget that queries any OPTIMADE API directly: its filter/sort pills are
  individually removable (×); a `summary` field's `clears: [url params]` makes
  removing its pill also clear those host-form params; sort is tri-state —
  absent means the authored default, an explicit empty `sort=` means store
  order, and the authored default itself renders as a removable pill.
- **To start a new site**: copy the `example_website_httk` repository — it
  contains a working site + data model (httk-store `SqlStore`-backed with
  in-memory fallback), the search table wired to the widget, per-material
  detail pages, plot-file records, custom OPTIMADE property definitions in
  YAML (rendered to JSON), and an optional combined mount of the site plus
  the OPTIMADE app.

## Dissemination via files

- `httk.core.save(obj, "structure.cif")` — standard CIF columns only by
  default (exact rationals as decimals; a cell with no exact CIF form is
  rounded unless `approximate=False`); `exact_companions=True` adds the
  non-standard `_httk_*_exact` companions, which carry exact values and win on
  re-read. POSCAR round-trips byte-exactly via the raw channel when the source
  was a POSCAR.
- Trajectories: `save(traj, "run.traj.jsonl")` streams to the
  `httk-trajectory-jsonl` holding format (frames are never stored in
  databases — records hold summaries + a source locator).
- Compressed destinations (`.cif.bz2`, …) compress transparently.
