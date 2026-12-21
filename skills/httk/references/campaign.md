# Running a computational campaign with httk₂

The complete path: create a project, set up workspaces (local and remote),
instantiate a workflow over inputs and parameters, send jobs to an HPC system,
monitor, fetch results home, collect, and analyse. `httk workspace …` and
`httk job …` (which owns `job move`) are top-level command groups; `httk push`, `httk pull`,
`httk run` and `httk monitor` are top-level verbs, and workflow installation stays under `httk workflow …`. The full command tree is in the docs snapshot
(`docs/httk-workflow/workflow_cli.md`); managers in `taskmanager.md`.

## 1. Project and local workspace

```console
$ httk project init --name screening .        # creates the httk_project/ anchor
$ httk workspace init --name default workspace
```

A *project* is the directory a campaign lives in (identity, settings, the
campaign map). A *workspace* is the state of the work: installed workflows and
job directories that move between `jobs/<state>/` trees.
Workspace names are machine-owned and resolve through the registry — `default`
here, `kappa:runs` on the remote below.

## 2. Instantiate jobs (inputs × parameters)

One job from one structure:

```console
$ httk job new 'git+https://github.com/httk/workflows-vasp#vasp-relax' --install \
      --input structure=POSCAR --parameter kpoint_density=30.0 --tag silicon
silicon--0c4f…	/…/workspace/jobs/ready/silicon--0c4f…~p500~…
```

- A job runs only a workflow **installed in its workspace**. The `SOURCE`
  argument names an installed workflow by id or short name; with `--install`, a git URI
  (e.g. the `vasp.relax`/`vasp.static`/`vasp.relax-static` packages of
  `workflows-vasp`, `atomate2.*` of `workflows-vasp-atomate2`, or
  `vasp.relax-<lang>` of `workflows-vasp-other-languages`),
  a package directory or a known name is installed first,
  after which its short name also resolves; `httk workflow install --workspace
  WS SOURCE` installs without creating a job (see `references/workflows.md`).
  A runner file (`job new ./my_runner.py`) is installed ad hoc. The job
  **pins the installed workflow** (full commit for git) — upgrading httk or the
  repository under a queued campaign cannot change what jobs execute. Inspect
  any workflow first with `httk workflow show TARGET`.
- `job new` prints the job key and its current directory. A job directory
  moves with its state (`jobs/ready/`, `jobs/owned/…`, `jobs/succeeded/`), so
  name a job by its key, UUID or a unique prefix, not by its path.
- `--input role=path` stages a **declared input**; `--parameter k=v` sets an
  opaque **parameter** knob. (These are distinct by design.)
- Fan out over a directory: `--input-from structure structures/` makes one
  job per readable structure file, tagged after the file. `--placement
  project/<batch>` organizes the state tree (bounded fan-out; a manager or
  collect can target one subtree; `push`, `pull` and `job move` accept
  `--placement PREFIX` too). Tags are unique per placement: `job new
  --duplicate-tag {refuse,skip,allow}` (default `refuse`).
- `new_job`/`new_jobs`/`scaffold_job` (and `JobItem` per-item overrides in a
  `new_jobs` campaign) accept `provenance=`: one declared-side `provenance`
  document (`httk.workflow.provenance`), sections `inputs`/`artifacts`/`outputs`
  each mapping an edge label to a `{"type": ..., "id": ...}` target. It is
  merged into `declarations["provenance"]` at scaffold time — section-wise
  with any workflow-declared provenance (a label declared by both raises
  `ValueError`; if the workflow declares none, the caller's document is used
  outright) — is digest-covered like the rest of `job.json`, and flows
  untouched into the collected `Run`'s edges. Primary use: the entity claim,
  an `inputs` edge labelled `entity` naming the entity by its stable ledger
  key, so a run is born claimed:
  `provenance={"inputs": {"entity": {"type": "amdb_material", "id": "magndata:1.108"}}}`.
  In `new_jobs`, a per-item `provenance` in `JobItem` replaces the shared
  default entirely rather than merging with it.

At real scale, stream from Python — nothing is materialized:

```python
from pathlib import Path
from httk.workflow import Workspace
from httk.workflow.scaffold import new_jobs, structure_tag

ws = Workspace.default()
items = ({"inputs": {"structure": p}, "tag": structure_tag(p)}
         for p in Path("structures").glob("POSCAR.*"))
for job in new_jobs(ws, "git+https://github.com/httk/workflows-vasp#vasp-relax",
                     items, parameters={"kpoint_density": 30.0}, install=True):
    print(job.job_key)
```

## 3. Workspace settings (travel with the jobs)

```console
$ httk workspace set -w default vasp.command=vasp_std
```

`vasp.command` names only the program; the launch prefix supplies the parallel start (`srun`, with `manager.launch_mpi` choosing its MPI plugin and `manager.launch_arguments` adding fixed options, or the launcher's `manager.launch_template`).

Scalar settings are exported into each attempt's environment
(`vasp.command` → `HTTK_VASP_COMMAND`); a real environment variable is a
deployment override and wins. Scheduler settings (e.g. `slurm.partition`)
belong to the workspace that runs the jobs. Workflows can *declare* the
settings they consume (`[workflow.environment.*]` — typed, with defaults);
declared entries are resolution-gated at attempt start and overridable per job
with `job new --environment NAME=VALUE`.

Except for `workspace forget` and `workspace delete`, workspace arguments are
optional: the CLI walks up from the current directory to find
`.httk-workspace/`, then uses the project default and registry default. The workspace anchor is
`.httk-workspace/`; a workspace is a directory of its own (`workspace init` refuses a non-empty
directory); installed workflows live in `workflows/`, and a job directory is
`jobs/<state>/<placement>/<job_key>~p<NNN>~<token>` (flat below
`jobs/owned/<owner-id>/` while an owner holds it; empty placement by default,
`jobs/ready/batch/…` for `--placement batch`; spawned children nest by default
under `<parent placement>/<parent key>.children`, and workspace setting
`children.placement=flat` keeps them at the parent's placement). It contains `job.json`,
`files/`, `run/`, `logs/stdio.out`, `logs/runlog.jsonl`, and
`.httk-job/state.json`; `data/` exists only when the job committed data (the
VASP workflows with `--parameter publish_data=true`). Runners execute in the
job's `run/` directory in place, and `logs/stdio.out` records attempt start/end
marker lines. The manager provides the attempt context as the JSON-valued
`HTTK_WORKFLOW_CONTEXT` environment variable.

## 4. A remote (HPC) workspace

When the target machine is a cluster, configure its workspace launcher before
running jobs. The remote is only needed to reach that machine; it does not
select or submit a scheduler job:

```console
$ httk launcher add --kind slurm --global cluster
$ httk workspace init --name runs /scratch/rar/httk/runs
$ httk workspace set -w runs manager.launch=cluster slurm.partition=batch
```

`workspace set -w WS K=V…` takes several pairs in one write and
`workspace unset -w WS K…` removes keys (one forwarded command for a remote
workspace; `policy.*` and `prelude.<id>` keys work remotely too, and
`workspace show -w WS [KEY…]` lists them); arbitrary sbatch options go in
`slurm.sbatch_options` (a string of long options). GPUs come from whichever
form the job requested (`slurm.gres=gpu:N`, `--gpus`, `--gpus-per-node`,
`--gpus-per-task`).

```console
$ httk remote add --kind ssh kappa \
      host=kappa.example.org username=rar check_connectivity=yes
$ httk remote check kappa                    # verifies httk answers there
$ httk workspace init kappa:/scratch/rar/httk/runs
$ httk workspace set -w kappa:runs manager.launch=cluster \
      slurm.partition=batch vasp.command=vasp_std
```

A *remote* is one reachable machine (named like `git remote`). The owning
machine chooses the workspace path; it registers under its basename, so it is
addressed as `kappa:runs` from then on. Templates include `ssh` and `local`
command transports, `mount` with a separate executor, and `mount-daemon` for
signed typed requests and job eject/adopt through a confined destination
broker's exchange directory. Ordinary remote
execution uses the destination workspace launcher; `mount-daemon` starts only
operator-approved configurations. For password/2FA hosts set the remote's
`interactive_auth=yes`: httk reuses your own ssh `ControlPath` when
`~/.ssh/config` defines one (needs a running master or `ControlMaster auto`),
and only otherwise keeps its own 10-minute shared connection. See
[`workspace-daemon.md`](workspace-daemon.md) for daemon setup, key handling,
and exchange-directory job flow. `remote show` never prints credential values.

httk₂ is never installed on the remote for you — set up *httk-workflow* there
yourself (a venv, `pipx install httk-workflow`, a module) so it answers from a
*non-interactive* shell; `remote check` only verifies that and reports the
version it found. Software the runners need at execution time (`module load
VASP`, a `source activate`) belongs in a **prelude**, not in `vasp.command`:
`environment.prelude` applies workspace-wide, `workspace set -w WS 'prelude.ID=…'` is per workflow (`prelude.ID=@FILE` reads a file; both run under `set -e`); see
`taskmanager.md`. A remote's `cli_prelude` adapter setting is different: it runs
before each httk command the CLI runs on the remote, not at job start; it
must not read stdin or print to stdout.

**Pitfall:** the adapters read JSON over the remote's stdout. A login banner or
shell greeting printed on stdout on the remote breaks transfers and remote
commands — put greetings on stderr or behind a non-interactive-shell test.

## 5. Send, run, monitor

```console
$ httk workflow install --workspace kappa:runs 'git+https://github.com/httk/workflows-vasp#vasp-relax'
$ httk push default kappa:runs            # all `ready` jobs
$ httk run --workspace kappa:runs --workers 8
$ httk workspace status kappa:runs
```

A transfer to an ordinary (ssh/local) destination carries the workflows the
moved jobs need and installs them there under the same ids (`--no-workflows`
opts out). Through the workspace daemon it does not: the operator installs
workflows there, and a job whose workflow is missing waits (the transfer warns).

### Task sizing and worker resources

Declare requirements in a workflow package manifest, or dynamically for the
next activation:

```toml
[workflow.resources]
procs = 4
mem = 16000            # MB

[workflow.steps.relax]
resources = { procs = 32, mem = 120000 }

[workflow.steps.analyse]
resources = { procs = 1, mem = 2000, matlab_license_slots = 1 }
```

Start managers with capacities:

```console
httk run --workers 4 \
  --worker-resource procs 32 --worker-resource mem 128000 \
  --worker-resource matlab_license_slots 2
```

Requirements are `NAME =` a non-negative integer, and may be per job
(`[workflow.resources]`), per step (`[workflow.steps.NAME] resources = {...}`,
where `NAME` is in `runner.steps`), or dynamic for the next activation via
`advance`/`gather`:

```python
a.advance("analyse", resources={"procs": 1, "mem": 2000, "matlab_license_slots": 1})
```

The Bash bridge accepts repeatable `--resource NAME=INT` on `advance`/`gather`.
`procs`/`mem` are special: when omitted, they receive fair share
`capacity // --workers`, so only jobs declaring both pack denser than
one-per-worker. A job needing a resource the manager lacks or has at 0 is never
claimed there; the idle summary reports it under resources. With the example
manager, `relax` runs alone and up to two `analyse` jobs run concurrently.
Inside SLURM, the manager derives `procs` (= `SLURM_NTASKS`), `gpus`, `nodes`,
and `mem` unless given; the local adapter injects host `procs`/`mem`.
`--worker-resource gpus 0` on a GPU node means its attempts see no GPUs (the
CUDA/ROCR variables are set empty; Level Zero cannot hide them), also inside a
Slurm GPU job, whose steps then ask for `--gres=none`.
`--count N` starts N managers (auto-detected capacities split, explicit pairs
per manager); each manager owns its allotment.

- `push [SRC] DST` (all `ready` jobs; omitted SRC = enclosing/project/
  per-user default workspace) and `pull SRC [DST]` (all `succeeded` jobs)
  are the everyday verbs; whole trees move, and `--job`/`--state`/`--step`
  narrow the selection. `job move [--job JOB] [--state S] [--step STEP]
  [--tree] SRC DST` is the general form for moving jobs either direction. It **holds** each job on SRC (in
  `.httk-workspace/transfers/outgoing/<transfer id>/`, out of both state
  trees), **copies** the bundle to DST, **adopts** it there into the state and
  priority it left, and only then **releases** the hold. Delivery is at least
  once: rerunning the command, or `job move --resume [SRC] [DST]`, finishes
  an interrupted transfer; `httk workspace status [WS]` and `job why JOB` show
  holds; `job move --release T [--keep] [--destination-id ID]` discards a hold whose
  jobs DST already has (`--keep` leaves away copies).
  `push` (and `job move --keep`) keeps an inert `away` copy of each moved
  job in SRC unless `--no-keep`; `pull` replaces away copies when the job
  returns, and `job recover JOB… | --all` returns a lost job's copy to the state
  it left, to push again. Every transfer to or from a remote runs over one
  transfer session per remote end (one ssh connection and one remote `httk`
  start, whatever it ships, builds, retries or pages), so both machines must run
  the same *httk* version: otherwise it stops before holding anything ("the httk
  on REMOTE is too old (or too new) for this transfer"). A custom remote adapter
  must implement `session` for transfers (six base operations plus `session`).
  A remote SRC needs canonical job UUIDs. `--tree` moves a job with its
  descendants (all paused or terminal); a job whose descendants are present is
  otherwise refused, and `job detach CHILD` makes a child independent. SRC/DST
  try a registered workspace name first, then fall back to a workspace
  directory, so unregistered workspaces work too (`./NAME` addresses a
  directory that a registered name shadows). `job eject [--tree] [--wait]
  [--hold] JOB DEST` / `job adopt [--move] BUNDLE` move a job out to a plain
  bundle directory and into any workspace, bypassing registration entirely:
  `--wait` pauses a running job first, a cross-filesystem eject copies under a
  hidden partial name and renames when complete, and `adopt --move` removes a
  bundle it had to copy. An interrupted eject or adopt is rolled forward or
  back by recovery (no `--resume`).
- `run --workspace kappa:runs` invokes a detached manager on the owning machine;
  that manager uses the target workspace's `manager.launch` setting
  (`httk run` locally serves until idle,
  `--keep-running` keeps serving). Use `httk run [--count N] [--launcher NAME]
  [--inline] [--detach]` as appropriate. Managers drive jobs through their steps
  (`prepare` → `run` → `publish` for the VASP runners) with the reviewed
  remedy ladder retrying known VASP failure modes. For `EDDAV`/`EDDDAV` ZHEGV
  failures on CPU MPI, the bounded ladder sets `NPAR=1`, then adds two bands
  (from VASP's default band count when `NBANDS` is absent), then gives up; it
  does not reduce the allocation. Preparation derives neither `MAGMOM` nor
  `NBANDS`: VASP's defaults apply (1 μB per ion, VASP's band count) unless a
  POSCAR comment `[MAGMOM=...]` or `incar_tags` sets them. The launch wrapper
  writes VASP's default `NBANDS` rounded to the band-group count when a launch
  has more than one band group (`vasp.nbands_rounding=off` opts out); an
  `incar_tags` value of JSON null (Bash `httk_vasp_unset_tag`) removes a
  template's tag so VASP's default applies. GPU launches (GPUs from the Slurm
  binding or the job's `gpus` resource; wrapper `--gpus N`, `0` forces CPU) get
  `NCORE = 1` and `KPAR` at most the irreducible k-points, and warn unless one
  rank runs per GPU; a `gpu_share` job is planned as a one-rank GPU run.
- Before submitting a manager, `httk job precheck --workspace WS` reports readiness
  read-only: declared-environment resolution, the workflow and its calls
  installed and built, per-job claimability against live managers, missing
  required inputs.
- Monitor: `workspace status kappa:runs` (job counts by state, the seal, the
  owners), `workspace owners WS` (alias `managers`: managers, CLI processes and
  daemons with their liveness), `job list [--workspace WS]`, `job show
  --workspace WS JOB`, `job why --workspace WS JOB` (explains a job that is
  *not* progressing, including held jobs), `job log --workspace WS JOB`. While
  authoring a runner, `job debug --workspace WS JOB` drives one job in the
  foreground printing transitions.
- Control: `job cancel|pause|resume|restart JOB…` (`--reason TEXT` optional),
  `job set JOB… priority=N step=STEP workflow=NAME@REF budget.*=N` (`workflow=`
  with `--state ready`: same declared workflow, another installed version; not
  via the daemon), and `job detach|eject|delete|seal|unseal`; the CLI applies
  each at once to a job no owner holds, and an owned job gets it once at its
  owner's next boundary (printed `queued`; `--wait` for `pause`). `job
  delete|seal|unseal|detach` apply at once to an unowned job,
  print `queued` (exit 0) for an owned one, `refused` (exit 1) otherwise.
  - Revive a failed job (it stays in `jobs/failed/…`; `job why` names the
    remedy). Edit anything but `job.json` first, in the file the step reads
    (a step that regenerates a file overwrites a hand edit). `resume` on a
    `dependency_failure` parent returns it to waiting on its children (no
    attempt, no budget); on any other failed or paused job it reruns the step
    as a new attempt. `restart` always reruns the step as a new attempt; on a
    parent the rerun reuses existing children by label, so `restart` refuses
    (non-zero, nothing posted) while the parent has a failed or cancelled
    child: `resume --tree` it or `httk job delete` the child (`--force`
    restarts anyway). Revivals restore the declared retry allowance
    automatically (`--keep-budget` opts out). `job set JOB step=STEP` activates at a
    named step. Cancelled jobs cannot be revived.
  - Fix-the-child flow: `job why PARENT`; fix the child; `job resume
    --reason TEXT CHILD` (no `--force` while the parent still waits on it);
    watch `job show`/`job log`; `job resume --reason TEXT PARENT`.
    `job resume --tree --reason TEXT PARENT` resumes failed
    descendants deepest first, then the parent (also over ssh remotes; not
    through a workspace daemon).
  - Go beyond the declared retry limits (a plain revival already restores them): `job set JOB
    budget.max_attempts_per_activation=N|unlimited
    budget.max_total_attempts=N|unlimited
    budget.max_activations=N|unlimited --reason TEXT` (at least one key). The
    override lives in `state.json`; `job.json` is untouched and `job
    why`/`job show` print `used/limit (declared N)`. Typical: the declared
    limit itself is too low -> `job set JOB budget.max_attempts_per_activation=10` ->
    `restart` (a revival never lowers a higher limit). See
    `docs/httk-workflow/restarting_jobs.md`.
- Recovery: a job changes hands only when its owner is **proven dead** — there
  are no leases and no time-based takeover. The proof is the owner's process
  gone on its recorded host, or its allocation provably ended, AND every
  recorded launch ended (process group gone, or the scheduler or site
  allocation probe confirms the allocation ended). The next manager tick or
  `workspace gc` (on the host, for a killed CLI owner) then returns each job,
  unchanged, to the state it was claimed from; an attempt running without a
  published outcome fails with `owner_lost` under the retry policy, and a
  published outcome is committed, not rerun. When no probe can decide (a host
  that is gone), the operator runs `httk workspace attest-dead OWNER WS
  --reason TEXT` after confirming the owner and every launch it started are
  gone: it refuses a provably live owner, needs `--force` for an undecidable
  one, and attesting a still-running owner can apply a request twice and run
  work twice.

### Scheduling algorithms

A manager's *scheduling algorithm* decides which eligible ready jobs start.
`greedy` (default) starts the jobs that fit, in priority order, so a large job
can starve behind a stream of small ones. `aging` lowers a job's effective
priority by one per waited `interval` (default 10 min) and, once a job has
waited `reserve_after` (default 1 h), starts the longest-waiting overdue job
before any other (no backfill):

```console
httk workspace set -w WS manager.scheduling=aging
httk workspace set -w WS manager.scheduling.aging.reserve_after=4:00:00
httk run -w WS --scheduling aging --scheduling-option interval=30:00
```

`--scheduling`/`--scheduling-option` pin the managers they start; a launcher's
pins win over both. Installed packages add algorithms through the
`httk.registry.scheduling` tier; see
`references/docs/httk-workflow/details/taskmanager.md` (Scheduling) and
`details/scheduling_algorithm_authoring.md`.

### Sharing GPUs, locality and launch arguments

A step that needs only part of a GPU declares `gpu_share`, a percentage of one
GPU (1–100; never together with a positive `gpus` or `nodes`, and never a
`--worker-resource` capacity). A manager with `manager.gpu_sharing=mps` (read
once at start) runs several shares per GPU through NVIDIA MPS, one control
daemon per shared GPU, run as the user (no admin rights, no compute-mode
change); each share's processes see its GPU's UUID and are capped by
`CUDA_MPS_ACTIVE_THREAD_PERCENTAGE` (compute only; memory is not divided):

```toml
[workflow.steps.relax]
resources = { gpu_share = 25, procs = 1, mem = 16000 }
```

```console
httk workspace set -w WS manager.gpu_sharing=mps
httk workspace set -w WS manager.bind_cpus=true    # also places by NUMA locality
CUDA_VISIBLE_DEVICES=0,1,2,3 httk run -w WS --allocation host --workers 16
```

Only the manager's own node shares, only unconfined attempts
(`manager.confine=none`, so not through the workspace daemon), and a GPU is
used whole or shared, never both. In a Slurm allocation a share runs in the
batch step without an `srun` prefix. The manager log's `sharing GPUs ...` line
(or a warning naming why not) confirms it; GPU health (`unavailable`,
`quarantined`) and other refusals appear under `ready_blocked["gpu_sharing"]`
and in the log, not in `httk job why`; a run-until-idle manager left with jobs
blocked by GPU health exits with status 2. *httk-workflow-vasp* plans a share
as a one-rank GPU run. Declare `procs` and `mem` per job for dense packing.

With `manager.bind_cpus` on at start and several NUMA domains (e.g. Grace
Hopper superchips), the manager places by locality on its own node: CPU slots
cut along domains, a GPU attempt's slots in its GPUs' domains, CPU-only work
kept away from free GPUs. It is a preference that never changes which jobs
start; `binding.json` gains `cpu_domains`/`gpu_domains`, and the log says
`placing by locality on HOST: ...` or `not placing by locality on HOST: REASON`.
Size jobs to fit a domain. Memory is not bound (use `--mem-bind=local` or a
scheduling algorithm's `numactl` wrapper for strict binding).

`manager.launch_arguments` adds fixed words to the launch prefix: after the
built-in `srun` step's arguments, or at the `{launch_arguments}` word of a
`manager.launch_template` (a template without that word refuses a non-empty
value); the scheduling algorithm's words follow. Do not add a distribution,
`--nodes` or `--nodelist` (the hostfile places the ranks):

```console
httk workspace set -w WS manager.launch_arguments='--cpu-bind=cores --mem-bind=local'
```

GPU sharing and locality have been tested only against stand-ins and emulated
topologies and still need acceptance on real hardware. See
`references/docs/httk-workflow/details/taskmanager.md` (Sharing GPUs, Placing
by locality, its superchip recipe, and Placement and binding).

## 6. Fetch results home and collect

```console
$ httk pull kappa:runs                # all `succeeded` jobs
$ httk collect
```

`pull` brings every succeeded root home with its finished descendants (to
fetch particular jobs use `job move --job JOB_UUID … kappa:runs default`;
a remote SRC requires canonical UUIDs). It
holds the jobs on the remote, copies and adopts them locally, and only then
releases the remote hold. Transfers take no file locks. Fetched jobs are then
ordinary local jobs. `collect` prints one summary per
finished job; options: `--raw` (mechanical `JobRecord`s),
`--degraded` (show only jobs that degraded), `--allow-job-collector` (trust
job-pinned collect hooks), `--into STORE` (store collected entries straight
into an httk-store store — degraded jobs are skipped and the exit code says so).
With `--into`, a job the store already holds is skipped unless it finished
again since: a changed result becomes a revision, while an identical result
with new times is a storage error unless `--skip-identical` keeps the stored
run (`--recollect` collects stored jobs again, e.g. after installing a
collector).

`httk postprocess SCRIPT [JOB…]` (`-w WS`; default: every succeeded job) runs a
workflow's curated post-collection script (e.g. `relaxation-report`/
`relaxation-plot` of the `workflows-vasp` relaxations, `report`/`plots` of
every atomate2 package) into `<workspace>/postprocess/<job key>/SCRIPT/`, never
into the payload, so sealed jobs can be postprocessed. A second run is refused
rather than overwriting the declared outputs; `--force` replaces them. The
script comes from the registered workflow by short name, or from the job's own
verified tree only with `--allow-job-collector`.
A script that declares `outputs` (file patterns) in its manifest can be stored
as provenance runs: `httk collect --postprocess SCRIPT --into STORE --id-base
BASE` (repeatable `--postprocess`) collects the jobs, then runs each script only
where the store lacks its output or the job's run changed
(`--rerun-postprocess` reruns everywhere) and stores one run per job and
script (input edge to the job's run, files as outputs). A store without a
`files` family needs `--upgrade` the first time. Browse the result with
`httk serve STORE --run TAG`: run inside the workspace (or with `-w WS`), it
also serves the workspace's files and prints the URL of each selected job's
stored run.

In Python, `collect()` yields `CollectedJob`s with typed `outputs` per declared
role, the provenance `Run` record, `products` links, and degradation reasons
for jobs whose collect hook was unreachable — a partially collectable sweep
never dies:

```python
from httk.workflow import Workspace
from httk.workflow.collecting import collect

for cj in collect(Workspace.default()):
    print(cj.workflow_id, cj.outputs.get("relaxed_structure"), cj.unfulfilled)
```

## Removing and cleaning jobs

`httk job delete JOB…` removes terminal or paused jobs (`--yes` skips only
the confirmation); cancel a running or ready job first with `job
cancel`, and release a succeeded job with `httk job unseal` before deleting it.
Never `rm -r` a job directory: a manager may hold it at that moment.
`workspace gc [--dry-run] [--category C]` frees what the retention policy
(`workspace set -w WS policy.retention…`, `workspace show`) allows and recovers dead owners;
`workspace check` checks the job tree (`workspace repair [--yes]` repairs it), and MUST run only
while nothing else (manager, CLI operation, daemon, transfer) uses the
workspace: findings from a busy workspace may be transient. `repair` is
refused until every owner is proven dead and recovered (stop the managers, run
`workspace gc`), asks "Make sure no other operations are ongoing in this
workspace. Continue? [y/N]" (`--yes` skips it, required without a terminal),
quarantines unparsable entries and removes stale or recreates missing exchange
index entries (`stale_exchange_index`, `unindexed_exchange_job`); every other
finding is left to the operator. Each manager writes
`logs/managers/<manager-id>.log` in its workspace; postprocess output defaults
to `postprocess/<placement>/<job_key>/<script>/`.

## 7. Scale out: campaigns (many workspaces)

When one workspace should not hold the whole run, define a partition map over
registered workspaces (stored in the project):

```console
$ httk campaign init --partition north=screening-a \
      --partition south=screening-b --assignment hash
$ httk job new 'git+https://github.com/httk/workflows-vasp#vasp-relax' --campaign --install \
      --input structure=structures/Si.vasp --tag silicon
$ httk collect --campaign --state succeeded
```

Start one manager for each selected partition with `httk run --campaign`; each partition uses its workspace's launcher.

Roots are assigned to partitions by policy (`hash` — deterministic by key,
`round-robin`, `explicit`); spawned children always inherit their parent's
workspace. The workflow must be installed in the partition's workspace
(`job new --campaign --install` installs it there). `collect --campaign` streams
partition after partition. Partitions
pointing at remote workspaces are submitted to locally and moved with
`job move`. Use `--placement` recipes (hash-prefix, batch buckets, per-family
subtrees) to bound directory fan-out inside each workspace.

## 8. Analyse and store

```python
from httk.analyse.matsci import PhaseDiagram
# feed compositions + per-job total energies from collect() outputs
pd = PhaseDiagram.from_structures(structures, energies)
pd.plot()
```

Persist collected entries with `collect --into mystore.sqlite` (or DuckDB), or
programmatically via httk-store (`SqliteStore` or another concrete store) — see
`data-serving.md` — and
serve them over OPTIMADE with httk-serve.

## Custom workflows

- **Single-file runner**: author with the `Runner`/`Attempt` SDK
  (`docs/httk-workflow/runtime_helpers.md`) or plain Bash
  (`sdks/bash_api.md`); `job new ./my_runner.py` installs it ad
  hoc and pins it like a packaged one.
- **Workflow package directory**: a directory with `httk_workflow.toml`
  declaring `[workflow] name` (plus optional `requires`, minimum distribution
  versions recorded at installation and checked at claim time by the claiming
  manager), runner entry/steps, inputs (staged; `required` by default when
  typed), parameters (knobs), `[workflow.environment.*]` (typed
  workspace-setting consumption), outputs (with `product_of` provenance),
  optional `[workflow.instantiate]`/`[workflow.collect]` hooks (Python or any
  `+x` executable speaking the JSON envelope), and `[workflow.postprocess.NAME]`
  curated scripts — the whole directory is installed into the workspace's
  `workflows/` store (`httk workflow install --workspace WS DIR`, or
  `job new DIR --install`) and pinned by its tree digest
  (`docs/httk-workflow/workflow_packages.md`).
- **Compiled workflows** declare `[workflow.build]` (a one-liner `command`,
  optional `platform` probe, `artifacts` globs): the installed tree digest
  covers SOURCES only. `workflow install` builds for the installing machine's
  platform, and the user runs `httk workflow build --workspace WS NAME` once on
  each other platform (per platform class on heterogeneous clusters) to build
  and register the binaries — managers never compile; a job whose workflow is
  not built for a manager's platform stays `ready` and unclaimed there, and
  `job why`/`precheck` name the build to run. Installing on a remote
  (`--workspace kappa:runs`) builds there.
- **Composing workflows**: a package declares what it calls in
  `[workflow.calls]` (`relax = "vasp.relax"`, or a git URI pinned to a full
  commit); installing the package installs its calls too, and a manager claims
  a job only when the whole call graph is installed. A step calls by alias —
  `a.call("relax", label="relax", files={"POSCAR": path})` then
  `a.gather("after_relax")`, reading the child's `a.children["relax"].data` /
  `.workdir` in the gathered step (Bash: `httk_workflow_call LABEL ALIAS
  --file NAME=PATH`). An undeclared or uninstalled workflow is refused at the
  call, and an ad hoc runner file declares no calls.
  File plumbing between calls is explicit; declarations are provenance, not
  wiring (`docs/httk-workflow/details/composing_workflows.md`). `scaffold_job()` is
  `new_job()` stopped short of submission (a payload directory for `spawn`).
- **Runners in other languages**: the SDK exists in Python, Bash, C, Fortran,
  Perl, Ada, C++, Java, and Rust (`docs/httk-workflow/sdks/`) — the native
  SDKs are bridge clients with identical semantics. Interpreted runners
  transfer as-is; compiled single-file runners are architecture-bound (use the
  package + `[workflow.build]` form for portability).
- **Existing workflow languages**: a manifest (or bare document with
  `--language cwl|pwd|jobflow|httk-v1`) runs CWL, Python Workflow Definition,
  jobflow/atomate2 (`maker = "atomate2…:RelaxMaker"`, with real DAG
  parallelism as child jobs), or converted httk v1 template packages without
  rewriting (`docs/httk-workflow/workflow_compat.md`).
- **Finished v1 trees**: `httk v1 collect --workflow-dir PKG ROOT...`
  harvests already-computed v1 runs (`docs/httk-workflow/details/v1_compatibility.md`);
  this is the only v1 surface to recommend.
