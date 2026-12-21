# httk₂ module map — what lives where, with entry points

## httk-core (`httk.core`) — stdlib-only foundation

Public root names users touch most:

- `load(path, **kw)` / `save(obj, dest)` / `fetch(url)` — universal file I/O
  with transparent `.gz`/`.bz2`/`.xz` handling; dispatch by extension or exact
  basename (`POSCAR`, `OUTCAR`, `WAVECAR`, …); `raw=True` returns the neutral
  payload instead of the domain object. `fetch` requires the explicit
  `DatastreamURL` consent for network sources. The `httk convert INPUT OUTPUT
  [--format FORMAT]` CLI is the shell wrapper (load → save; formats come from
  installed modules, e.g. CIF↔POSCAR with httk-atomistic).
- Exact numerics: `FracVector`, `MutableFracVector`, `SurdVector`,
  `SurdScalar`, `httk.core.exactmath` (sqrt/cos/sin/…, exact or
  correctly-rounded Decimal), `to_numeric`/`to_numeric_scalar`, `precision`
  helpers (`decimal_precision`, `combined_precision`).
- View grammar: `unwrap`, `unview`, `coerce_view`, `coerce`.
- Records/definitions: `Reference`, `File`, `Calculation`, `Run`,
  `ProductLink`, `DataRecord`, `EntryRecord`, `DataEntryRecord`, `Property`,
  `entry_record`, `PropertyDefinition`, `EntryTypeDefinition`,
  `load_entry_type_definition`, `register_definition_prefix`; DCAT-shaped
  dataset/service metadata `Dataset`, `DatasetDistribution`, `Service` (+ the
  storable `DatasetRecord`/`ServiceRecord`); URL/IRI predicates in
  `httk.core.validation.iris`.
- Registries: `register_reader`, `register_writer`, `register_entry_provider`,
  `register_entry_family`, `register_entry_record`, `register_citation`.
- Datastreams: `TextstreamFileView`/`BytestreamFileView` etc. (open anything,
  decompress transparently), `DatastreamURL`.
- Declarative application records: subclass `DataEntryRecord`, annotate served
  scalar fields with `Property`, and apply `@entry_record("example.result")`.
  The decorator creates a frozen record with stable identity and direct
  OPTIMADE property projections; SQL stores accept these classes through
  `records=[...]` (and discover registered or decorated referenced records).
- Storage author vocabulary: `StorageInfo`, `Indexed`/`Unique`/`Skip`/
  `IdentitySkip`/`Shape`/`Related`, `stored_property`, `content_id`.
- `DatasetLoader` — lazy packaged datasets for module authors (JSON, or the
  `.sqlar` SQLite-Archive shape written by `write_dataset_sqlar`).
- Subpackages (import directly, not re-exported): `httk.core.optimade`
  (OPTIMADE documents + filter parser), `httk.core.storage`,
  `httk.core.crypto`, `httk.core.report`, `httk.core.docs` (the versioned-docs
  tooling and `httk docs` CLI), `httk.core.memguard` (Linux process-group
  memory guard: `python -m httk.core.memguard --max-rss-gb N -- command...`
  SIGKILLs the whole group over budget — sacrificing the run, never the
  machine; the standard wrapper for test/CI/build targets in the module
  Makefiles, `HTTK_TEST_MAX_RSS_GB` override).
- Project anchor: `httk project init|show|import-v1|export|check|repair|manifest|verify|template|seal|unseal|upgrade|rekey|revoke-key`
  (`export` packs a signed redistribution ZIP, `verify ZIP` checks the
  signer); `httk_project/` directory marks a project root (project key pin and
  trust policy).
- Signatures (`docs/httk-core/crypto.md`, `sealing.md`): new keys and documents
  default to the post-quantum composite `mldsa87-ed448-shake256` (ML-DSA-87 +
  Ed448) where the installed `cryptography`/OpenSSL supports it, else Ed25519
  with a WARNING. Key text is `<algorithm>:<base64>`. Older documents still
  verify and are never rebuilt: `httk project upgrade [PATH] [--check]` appends
  the current keys' signatures as *signature layers* (`httk-layered` framing; the
  original bytes stay the base). `verify` prints a stderr hint naming
  `httk project upgrade` when a document can take current signatures; exit `4`
  means `unverifiable` (an algorithm this installation cannot check).
  `httk project rekey [--revoke | --complete]` rotates the project key (former
  keys stay in `key_history`) and then upgrades; `httk project revoke-key KEY`
  revokes a former key. See `docs/httk-core/projects.md`.
- Operator identities (per-user, `HTTK_CONFIG_HOME`): `httk setup` creates the
  default; `httk identity add|list|show|key|default|remove` manages identities.
  Each identity holds a *key ring* with one default key:
  `httk identity rekey [SHORT] [--algorithm A]` adds a fresh key and makes it the
  default (old keys stay, trusted and selectable), `use-key SHORT#SELECTOR`
  moves the default, `add-key SHORT FILE` imports a `.seed`/`.pub` (carry a ring
  to another machine), `remove-key SHORT#SELECTOR` deletes a non-default key.
  Selectors: `SHORT`, `SHORT#ALGORITHM`, `SHORT#sha256:HEX`.
  `httk identity key [SELECTOR] [--all]` prints the `<algorithm>:...` public
  key (the default identity's default key when omitted) — what a workspace
  daemon operator authorizes. See `docs/httk-core/identity.md`.

## httk-atomistic (`httk.atomistic`) — crystal structures

- Root exports (~165 names; the most used): `UnitcellStructure`, `UnitcellStructureView`,
  `ASUStructure`, `ASUStructureView`, `Cell`, `CellView`, `CellParams`,
  `Sites`, `Species`, `Spacegroup`, `SettingTransform`, `recognize_asu`,
  `same_crystal`, `build_supercell`, `conventional_cell`, `primitive_cell`
  (both carry Cartesian/collinear site moments through; magnetic supercells and
  crystal-axis moments are refused), `band_path` (exact HPKOT band-structure
  k-path; idempotent: an input already in its standard primitive cell is kept;
  `docs/httk-atomistic/band-paths.md`),
  composition tools,
  `structure_tolerance`, trajectory family (`Trajectory`, `JsonlTrajectory`,
  …), `PlaneWaveFunctions` (WAVECAR wavefunctions, numpy), and conditionally
  `ASEAtomsView` / `PymatgenStructureView`.
- Loading is native-representation: `load("x.cif")` → `ASUStructure` (the
  file's declared symmetry), `load("POSCAR")` → `UnitcellStructure`,
  `load("OUTCAR"|"XDATCAR")` → `VASPTrajectory`. Expand/convert with view
  constructors.
- Integrations (`httk.atomistic.integrations.{ase,pymatgen,vasp}`): bridges
  follow *reject-don't-drop* — state a representation cannot encode raises.
  `VASPStructure("POSCAR")` is a lazy backend whose save round-trip is
  byte-exact via the raw channel. Neither ase nor pymatgen is a dependency.
- Symmetry tools in `httk.atomistic.symmetry` (spacegroups: all 527 tabulated
  settings vendored; xyz/xyzt symop parsing). spglib is optional (only needed
  to *recognize* symmetry, never to expand it).
- OPTIMADE serving layer in `httk.atomistic.entries`:
  `StructureEntryProvider` serves `structures` with auto-derived composition
  fields plus custom prefixed properties; `TrajectoryEntryProvider` serves
  `trajectories`.
- Extras: `httk-atomistic[numpy]` for the numeric layer, `[default]` for
  spglib.

### File formats (part of httk-atomistic)

File I/O lives in httk-atomistic since the separate file-formats distribution
was merged in and retired (August 18 2026). Registered into
`httk.core.load`/`save` via
`httk.registry.io.atomistic`; direct APIs also public:

- CIF/mCIF (`httk.atomistic.io.cif`): `read_cif`, exact dual-channel payloads
  (opt-in `_httk_*_exact` companion tags, `save(..., exact_companions=True)`,
  preserve exactness through write/read; off by default);
  magnetic mCIF parsed to neutral payloads.
- VASP (`httk.atomistic.integrations.vasp.io`): POSCAR read/write
  (string-preserving, byte-exact `raw` round-trip), `OutcarFile` (lazy,
  streaming `frames()`, stress conventions via `stress_gpa_voigt()`),
  `XdatcarFile`, `read_oszicar`, `read_potcar_summary` (never retains POTCAR
  text — license), `VASPOutputs` (lazy directory composite), `WavecarFile`
  (lazy per-band coefficients; refuses compressed files),
  `write_vasp_volumetric` (VESTA-readable grids). OUTCAR/XDATCAR accept
  compressed input (streaming).
- Trajectory holding format (`httk.atomistic.io.optimade_jsonl`):
  `httk-trajectory-jsonl` (OPTIMADE partial-data-compatible JSON Lines;
  streaming writer, lazy reader).
- numpy only via the optional `httk-atomistic[numpy]` extra (WAVECAR).

## httk-workflow (`httk.workflow`) — campaigns and execution

See `campaign.md` for the end-to-end playbook. Summary of the model:

- **Project** (`httk project init`) anchors everything; **workspaces** hold
  installed workflows and jobs (machine-owned names; `NAME` local,
  `REMOTE:NAME` remote). A job directory moves between `jobs/<state>/` trees by
  atomic renames; an owner (manager or CLI process) holds a job, and a job
  changes hands only when its owner is proven dead or attested dead
  (`workspace owners`, `workspace attest-dead`) — no leases, no takeover.
- Per-job and per-step resource requirements are enforced by resource-aware
  managers configured with `--worker-resource`.
- **Workflows**: no VASP workflows are packaged in this module — the
  `vasp.relax`/`vasp.static`/`vasp.relax-static` packages (and the property
  workflows up to `vasp.full-characterization`) live in the
  `workflows-vasp` repository (referenced by git URI and installed into each
  workspace that runs them; see `references/workflows.md`); the VASP Python
  primitives (inputs, remedies, collection) and Bash VASP API those runners
  build on are `httk.codes.vasp` from *httk-workflow-vasp*, built on the public
  toolkit `httk.workflow.codes`. The same `httk.codes.<code>` pattern holds for
  all eight codes (abinit, cp2k, gromacs, lammps, orca, phonopy, qe, vasp):
  `pip install httk-workflow-<code>` or `pip install "httk2[<code>]"` (cp2k and orca are
  not on PyPI yet: install them from their GitHub repositories). A single runner file
  (`job new ./my_runner.py`), or a **workflow package directory** with
  `httk_workflow.toml` (declared inputs/outputs/parameters/environment,
  instantiate/collect hooks as Python or any executable, any-language
  runner, `[workflow.build]` for compiled workflows — sources-only digests,
  binaries built and registered per platform via `httk workflow build`) —
  installed into the workspace (`httk workflow install --workspace WS`, or
  `job new --install`) and pinned per job. A job runs only a workflow
  installed in its workspace.
- Lifecycle: **instantiate → run → collect**, with `postprocess` the
  workflow-owned substep of collect. *Inputs* are declared staged objects;
  *parameters* are opaque knobs (`--parameter k=v`, `Attempt.parameter()`).
- SDK: `Runner`/`Attempt` for authoring runners (`docs snapshot:
  runtime_helpers.md`; Bash, C, Fortran, Rust, Perl, Ada, C++, and Java in
  `docs/httk-workflow/sdks/*_api.md` — bridge
  clients with identical semantics); `Attempt.call()` runs another workflow
  as a child job (`composing_workflows.md`); `Workspace`, `new_jobs()` streaming job
  creation; `scaffold_job()` builds a payload without submitting; `collect()` yields `CollectedJob` (outputs, provenance `Run`,
  products); `job_records()` the mechanical readout.
- **Workflow compat formats** (`workflow_compat.md`): CWL, Python Workflow
  Definition, jobflow/atomate2 Makers (DAG-parallel as child jobs), and
  converted httk v1 template packages run via a manifest `format =` key or
  `job new --language LANG` on a bare document. Finished v1 trees are harvested
  with `httk v1 collect` (the only supported v1 surface).
- Provenance: `run_record(job_record)` → `httk.core.Run`; collect assembles
  provenance in the framework. A `Run`'s input/artifact/output edges are
  servable as semantic OPTIMADE relationships in both directions (see
  `data-serving.md`).
- Sealing (`docs/httk-workflow/details/sealing.md`): signed manifests over a job's,
  workspace's, or project's contents, detecting later tampering —
  `httk job seal|unseal|verify`, `httk workspace seal|unseal|verify`, `httk project
  seal|unseal|verify` (core-owned). A job seal lives
  inside the job directory at `<payload>/.httk-job/seal.json`, so it travels
  wherever the job directory goes (transfer, or `job eject`/`job adopt`).
  After `httk identity rekey` or `httk project rekey`, run `httk project upgrade`
  so the new key countersigns existing seals and release records as layers
  (see "Signature layers and `httk project upgrade`" in that file).
- `push [SRC] DST` (all `ready` jobs) and `pull SRC [DST]` (all
  `succeeded` jobs) are the everyday transfer verbs; `job move [--job JOB]
  [--state S] [--step STEP] [--tree] SRC DST` is the general form between
  workspaces (hold, copy, adopt, release; `--resume`, `--release`, `--hold`;
  held transfers show in `workspace status`).
  `job eject [--tree] [--wait] [--hold] JOB DEST` / `job adopt [--move] BUNDLE`
  move a job (with `--tree`, its descendants, all paused or terminal) out of a
  workspace to a plain bundle directory, and into any workspace, without either
  side needing to be registered. Transfers to an ordinary (ssh/local)
  destination carry the needed workflows and install them there under the same
  ids (`--no-workflows` opts out; never via the workspace daemon). `push`
  keeps an inert `away` copy in the source unless `--no-keep` (`job move
  --keep` likewise); `pull` replaces it, `job recover` restores a lost job.
  Every transfer to or from a remote runs over one transfer session per remote
  end (one ssh connection, one remote `httk` start), so both ends need the same
  httk version; custom remote adapters must implement `session`;
  `job move --release T --keep` aids recovery.
  `push`, `pull` and `job move` accept `--placement`.

## httk-analyse (`httk.analyse`) — analysis

- `from httk.analyse.generic import LowerConvexHull` — immutable float64
  lower convex hull: `hull_indices`, `value_above_hull`, supported segments,
  and convex decompositions. The default `solver="auto"` uses HiGHS when
  installed and otherwise the built-in simplex solver; `[default]` installs
  HiGHS. Choose `solver="simplex"` to request the built-in solver explicitly.
- `from httk.analyse.matsci import PhaseDiagram` — normalizes formulas or
  `StructureLike`s + total energies to atomic fractions and per-atom
  energies, delegates to `LowerConvexHull`, owns Matplotlib plotting (binary
  and higher-component).
- `httk.analyse.matsci` also covers equations of state, energetics,
  elasticity, MD structure and dynamics, thermal response, phonons,
  electronic properties, defects and MLIP validation (float64 results; inputs
  preserved). Results are bound to property definitions vendored under
  `httk.registry.schemas.analyse` (`httk.analyse.definitions` holds their
  IRIs), and `httk.analyse.records` turns them into typed, storable and
  filterable data records.
- Depends on numpy + matplotlib by design. Import from the submodules; the
  root exports only submodules (`generic`, `matsci`, `records`,
  `definitions`, `summary`, `plotting`, `integrations`, `crysviz`).

## httk-serve (`httk.serve`) — dissemination

See `data-serving.md`. In one line each: `httk.serve.web` (Jinja2 sites,
widgets, static publishing, Starlette ASGI runtime — used by httk.org);
`httk.serve.optimade` (a generic OPTIMADE v1.3 protocol server fed by
`EntryProvider`s); `httk.serve.http` (contract-driven JSON APIs, anonymous
bearer sessions, webhooks, one untrusted-input boundary); `httk.serve.dsp`
(DSP/DCAT-AP catalogues with a protected data plane; authenticated providers
share state across uvicorn workers through a `DspStateManager`). The read-only *client* of remote OPTIMADE APIs,
`OptimadeStore`, lives in `httk.store.optimade` (see `data-serving.md`).

## Starting new things

- **New httk-style module** → instantiate `httk-module-template` (Makefile
  gates, PEP 639 packaging, docs with vendored inventories, registry
  self-registration stub, DatasetLoader + reporting examples).
- **New website** → copy the `example_website_httk` repository (an
  httk-serve site with table widgets, an OPTIMADE service over CSV+CONTCAR
  data, custom `_anyt_`-style property definitions — rename the prefix).
