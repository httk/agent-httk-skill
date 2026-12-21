# Confined workspace daemon

Use `mount-daemon` when files are the only channel to an HPC destination. The
workspace there has an **exchange** directory, `WORKSPACE/exchange/` (a workspace extension, enabled by `httk daemon init`), the one directory the client mounts (never the workspace). Every
unrestricted confined manager of the workspace serves it: it adopts `inbox`
bundles and returns finished exchange-origin jobs to `outbox`; jobs keep
running whether or not a daemon exists. The operator also runs `httk daemon`, a foreground Slurm broker that only starts, queries and cancels
managers on signed typed requests (health, start, status, cancel). Requests
cannot carry commands, paths or Slurm arguments. This is an opt-in deployment
feature with strict Linux, Bubblewrap (no unsandboxed fallback), Slurm and site
requirements. Read
[`workspace_daemon.md`](docs/httk-workflow/details/workspace_daemon.md) (trust,
layout, quotas, parallel launches, site acceptance) and
[`remotes.md`](docs/httk-workflow/details/remotes.md) before deployment. The
file-level rules of the exchange, the daemon request/response mailbox and the
confined launch files (`launch/` requests, statuses, trusted launch records)
are specified in
[`workflow_filesystem_api.md`](docs/httk-workflow/details/workflow_filesystem_api.md)
(sections "Exchange extension", "Daemon mailbox", "Confined launches"). Local
tests do not establish HPC or site acceptance.

## Client identity

Share only your public key with the operator; the private key stays on the
client. Use the same user and `HTTK_CONFIG_HOME` for setup and signing.

```console
httk setup --name 'Your Name' --email you@example.org
httk identity key
```

`httk identity key` prints the full `<algorithm>:<base64>` public key
(`mldsa87-ed448-shake256:...` by default where supported, else `ed25519:...`);
hand over the whole string, prefix included. `httk identity list` shows
identities, `httk identity show [SHORT]` details one and its key ring, and
`httk identity default SHORT` selects one. `httk setup` is idempotent. If
`httk identity key` reports no identity or key, finish identity setup first.

The daemon accepts exactly the keys in its `authorized_keys`, and a job,
manager or command belongs to the exact key that signed it (ownership never
moves). The client signs with the identity's default key, or the key
`--operator SHORT#SELECTOR` names, and checks it against `accepted_keys` in
`daemon.json` before sending: an unaccepted key fails at once, naming the
fingerprint to ask the operator to authorize (and any ring key the daemon still
accepts). It never falls back to another ring key by itself; there is no
automatic key rotation.

Changing your key (`httk identity rekey`, or `httk identity use-key
SHORT#SELECTOR`) is a manual, rare procedure: first make sure no
daemon-controlled job or manager is still owned by the old key (let them
finish, collect or take back results); then change the key; then give the new
`httk identity key` text to every daemon operator you use, who adds it
(`httk daemon set WORKSPACE --add authorized_keys=KEY`, `httk daemon reload
WORKSPACE`) and can later remove the old one (`--remove
authorized_keys=OLD_KEY`). Anything the old key still owns needs
`--operator SHORT#sha256:FINGERPRINT` (the old key stays in the ring; `httk
identity show` lists it) while the daemon still lists it. See "Changing a
client key" in
[`workspace_daemon.md`](docs/httk-workflow/details/workspace_daemon.md).

## Destination operator

Layout: exchange `WORKSPACE/exchange/`; private files
`WORKSPACE/.httk-workspace/daemon/` (mode `0700`), hidden from confined jobs.
The broker's only writable binds are the exchange and
`WORKSPACE/.httk-workspace/daemon/broker`; its ledger is under `broker/ledger/`.
Plain unconfined workspace copies include this directory; exchange transfers
and `job eject` carry job bundles only, and a new `init` creates a new key.

Trust model: the manager is trusted and runs unconfined in its Slurm batch
job; each job attempt runs in its own Bubblewrap sandbox that can write only
that job's directory (the workspace is readable). On a workspace with the exchange
extension enabled, every manager must set `manager.confine=bwrap` (else it
refuses to start, and stops claiming when the extension appears). Approved
manager configurations are ordinary global `slurm` launchers that set
`manager.confine=bwrap` (`confine.*` keys; `slurm.*`, `manager.workers|command`,
`environment.prelude` as usual). The broker reads the host read-only (Slurm,
MUNGE, user database just work), except its writable exchange and
`WORKSPACE/.httk-workspace/daemon/broker` binds; attempts see
`confine.readonly_paths` (default: `/usr`, `/etc`, the
Python installation, where httk is imported from), so add software trees jobs
need with `launcher set --add`. Keep the *httk* installation, launcher bundles, Python
and Slurm clients outside the workspace under the existing ownership and
world-writability rules; use the workspace's own `exchange/`.

```console
httk launcher add --kind slurm --global small \
  manager.confine=bwrap slurm.cpus_per_task=2 slurm.mem=4G \
  slurm.time_limit=01:00:00 manager.workers=2
httk launcher set small --add confine.readonly_paths=/software
httk daemon init /proj/campaign/workspace \
  --add launchers=small \
  --add authorized_keys=ALGORITHM:CLIENT_PUBLIC_KEY
httk daemon check /proj/campaign/workspace
httk daemon run /proj/campaign/workspace
```

Repeat `--add` per item; a plain `KEY=VALUE` sets other keys (`bwrap`, `python`,
`sbatch`, `squeue`, `scancel`, `sacct`, `slurm_conf`, `max_submissions`,
`force`; `cluster`/`scontrol` at `init` only). There is no `--exchange` option.
`init` saves `WORKSPACE/.httk-workspace/daemon/configuration.json`, writes
`exchange/daemon.json` (public trust anchors and digests) and ends with the
`check`. An enrollment from the earlier layout is not migrated. Reconcile its
outstanding work first, then run `init`; clients must re-pin the new daemon key
from the new `daemon.json` handoff. Remove old state and snapshot directories
by hand (`workspace-daemons/<hash>` and `<hash>.snapshots` below the *httk* data
directory by default). An existing `WORKSPACE/.httk-workspace/daemon/` makes
`init` refuse; remove it to initialize again. A snapshot from an earlier policy
format is refused at start.
There is no migration. `show WORKSPACE [--json]` prints the enrollment and
configuration. `check` enters the real broker
sandbox and checks the scheduler clients; it does not submit work or test
compute-node execution. `run --once` does one bounded scan; `run` polls until
SIGINT/SIGTERM (use a site supervisor). The exchange writer must be the
workspace owner's account (a separate transport UID is unsupported);
restricting that account's SFTP access is a site matter. Mount without
`follow_symlinks`.

Changing the configuration: edit launchers with `httk launcher set`, or the daemon configuration with `httk daemon set WORKSPACE KEY=VALUE… [--add KEY=VALUE] [--remove KEY=VALUE]` (lists `launchers`, `authorized_keys`; `httk daemon unset WORKSPACE KEY` clears `sacct`/`slurm_conf` or resets `max_submissions`/`force`), then `httk daemon reload WORKSPACE`. There is no
approval step: every `reload`/`check`/`run` re-reads the configuration and
current launcher bundles and activates changes, rewriting `daemon.json` (clients
read it live). A running daemon notices the activation at its next poll, stops,
and `daemon run` (a supervisor around the sandboxed service) starts it again on
the new snapshot; queued and running managers are Slurm jobs in the ledger and
are followed after the restart. Restarting `run` applies an httk upgrade. Queued
and running jobs keep their frozen snapshot.

Client key changes are operator edits of `authorized_keys` (see Client
identity above): add the client's new key with `daemon set --add`, reload, and
remove the old key once nothing it owns remains. There are no key successions
and no `key_rotation` setting. The daemon's stdout shows a
`daemon_managers starting= queued= running= unknown= completed= failed=
cancelled=` line whenever the counts change. A change of the fixed connection
(workspace, cluster) needs a new enrollment.

## Client

Mount the exchange (mount point outside any local workspace), then:

```console
httk remote add --kind mount-daemon confined exchange=/mnt/cluster/exchange
httk remote check confined      # health response and daemon.json
```

Remote settings: `exchange` and `daemon_workspace_id` are required;
`daemon_enrollment_id` and `daemon_public_key` are optional, needed only for
signed requests. `remote set` pins the workspace from `exchange.json` and the
daemon identities from `daemon.json` (when present) and publishes nothing;
`check` reads `exchange.json` and, with the daemon pinned, `daemon.json` and a
signed health request.

Send a job, start a manager (each call generates its request ID), and fetch:

```console
httk job eject JOB /mnt/cluster/exchange/inbox          # hidden partial copy, renamed into inbox/ when complete
httk remote check confined                               # daemon.json: configurations + published resources
httk run -w confined:runs --configuration small
httk manager status confined                             # passive: status.json, managers.json
httk manager status confined --handle MANAGER_HANDLE     # signed, fresh ID
httk manager cancel confined --handle MANAGER_HANDLE
httk job adopt --move /mnt/cluster/exchange/outbox/CLIENT_JOB_KEY   # copied, verified, source removed
```

`run --time-limit DURATION` changes only this manager's Slurm `--time`, up to
the launcher's `slurm.time_limit_max` (default: its `slurm.time_limit`, so only
shorter); longer is refused as `time_limit_exceeded`. The response and the
`managers.json` row carry the effective `time_limit`. Nodes and ranks always
come from the approved launcher.

`daemon.json` (format 4; clients also read 3) lists the `signature_algorithms`
the daemon verifies, the `accepted_keys` (`sha256:` fingerprints of
`authorized_keys`; a format 3 document has none, and the daemon decides) and
each approved configuration as `{digest, settings}`; `settings` publishes only `manager.workers`, `slurm.partition`,
`slurm.nodes`, `slurm.ntasks`, `slurm.ntasks_per_node`, `slurm.cpus_per_task`,
`slurm.mem`, `slurm.gres`, `slurm.time_limit` and `slurm.time_limit_max`
(durations canonical `[D-]HH:MM:SS`, max resolved to its default). Prelude,
launch template/MPI, command, confinement, account, reservation and export stay
private; approval refuses a published value with control characters or over
256 characters.

An inbox job must be fresh (never run, state `ready`) with no parent; a failed
delivery returns it to the state it left. Any unrestricted confined manager (no
`--placement` or pool restriction) adopts `inbox` bundles, giving the
jobs fresh UUIDs and keeping the client job UUID as the exchange name. The
job's workflow must be installed in the destination workspace (an operator
task: `httk workflow install --workspace WS …`); until then the adopted job
waits. Once an exchange-origin root and every job of its tree are finished
(succeeded/failed/cancelled), a manager returns the tree to
`outbox/<tag>--<client job UUID>` (`CLIENT_JOB_KEY`, the client's own job key and
its `inbox/` name); without `--move`, `job adopt` leaves the
outbox copy, and the next return of that job waits until it is gone. Refused bundles land in
`outbox/rejected/<unique>/{<name>, reason.json}`, with the reason in
`reason.json` (`status.json` lists only job states). Failed jobs are never retried automatically: adopt, fix, eject
again. `managers.json` lists each manager's scheduler state, exit code and
times; a finished manager's Slurm output is at `launchers/<handle>.log`
(`httk manager log REMOTE --handle H`). To take back a bundle
nobody has adopted, `httk remote take-back REMOTE NAME
[DESTINATION]` (client-only: rename to a dot name, copy out, remove; if the
name is gone a manager took it, so cancel the job).

A timed-out call may still be queued and applied later. To keep waiting, rerun
with `--request-id ID` (printed on stderr) and identical fields; the daemon never
submits a duplicate. Rerunning `run` without it may start a second manager. `uncertain` means the operator must reconcile with
Slurm; do not retry it with a new ID. Keep client and server clocks
synchronized (130 minutes skew allowed). A cancel acknowledgement is not proof
that the manager stopped. `status.json` and `managers.json` are informational
only. The client removes a response once it has verified it; the daemon removes
unconsumed responses after the request lifetime plus the skew allowance
(3600 + 7800 s).

Ledger history: the daemon retires settled requests and ended manager starts
(their `managers.json` rows too) after the workspace retention setting
`retention.daemon_history_days` (default 30; `null` or `"keep"` never), read
when the daemon starts, so restart it after `httk workspace set -w WS policy.retention.daemon_history_days=14`. It never retires a request before
its signed lifetime plus the skew allowance, nor anything that can still
matter; a start answered `uncertain` without a Slurm job ID stays for good.
The record limit (4096) and `max_submissions` (default 128) bound this
retained history, not lifetime totals, so retirement frees quota; exhaustion
answers a retryable `busy` (same request ID): wait, lower the history, or raise
`max_submissions` with `daemon set`. A retired request is forgotten:
`status --handle`/`cancel` on its handle answer `refused` with
`unknown_manager`, a status observation of a retired job command reports
`unknown_command`, and a replay is admitted afresh, where its own expiry
refuses it.

Parallel launches: code commands name only the program (`vasp.command =
"vasp_std"`); the attempt's launch prefix `HTTK_WORKFLOW_LAUNCH`
(`manager.launch_template` or the built-in Slurm prefix) supplies the parallel
start. Under confinement it is a launch client that asks the trusted manager to
start the ranks; use `$HTTK_WORKFLOW_LAUNCH ./program input.dat`. The ranks of
one launch on one node share one sandbox: a private `/dev/shm`, process IDs and
System V shared memory (OpenMP runtimes and VASP need this), never shared with
other launches or jobs. Each
launch style needs its own site acceptance (multi-node communication, shared
memory, isolation, spawn, cancellation). No process of a launch runs before its
record is durable (a gate holds it until then). If the manager dies, its jobs
are recovered only once the death proof shows every recorded launch ended
(process group gone on this host, or Slurm or the site allocation probe
confirms the allocation ended); no clock rule applies. A non-Slurm multi-node
launch technology must provide an `exec:PATH` allocation probe that records an
`identity` and answers `PATH ended` (see
[`launcher_authoring.md`](docs/httk-workflow/details/launcher_authoring.md));
otherwise such jobs wait until the operator, having made sure the owner and
its launches are gone, runs `httk workspace attest-dead OWNER WS --force --reason TEXT`
(`--force` because no probe can decide; attesting a still-running owner can
run work twice).
`confine.shm_root` (default `/dev/shm`) must be a node-local tmpfs: it is
checked at the start-time confinement probe (claims are held back) and at
every launch.

The built-in Slurm prefix is `env SLURM_HOSTFILE=<nodefile> srun [--mpi=M]
--ntasks=T --distribution=arbitrary --exact --cpus-per-task=C ...` (no
`--nodes`/`--nodelist`; a custom `manager.launch_template` using
`--distribution=arbitrary` must not pass them either). `manager.launch_mpi=<plugin>`
adds `--mpi=<plugin>` (ignored with a template) and `manager.launch_arguments`
adds fixed words after the step's arguments; Intel MPI needs `pmi2`:
`httk launcher set small manager.launch_mpi=pmi2`, then `httk daemon reload WS` (a running `daemon run` restarts on it).

GPUs: a confined rank sees the GPUs it would see unconfined. It keeps the GPU
visibility variables its launcher set for it (`CUDA_VISIBLE_DEVICES`,
`ROCR_VISIBLE_DEVICES`, `HIP_VISIBLE_DEVICES`, `ZE_AFFINITY_MASK`,
`GPU_DEVICE_ORDINAL`), so `srun`'s per-rank masks survive; the attempt's own
values never reach the ranks. Consequently `confine.environment.<NAME>` refuses
these names, and a runner that narrows GPUs by exporting one before
`$HTTK_WORKFLOW_LAUNCH` loses it (accepted limitation): narrow in the launched
argv instead, `$HTTK_WORKFLOW_LAUNCH env CUDA_VISIBLE_DEVICES=0 ./program`. An
attempt given zero GPUs on a GPU node (for example a worker started with
`--worker-resource gpus 0`) has the node's GPUs hidden (Level Zero excepted)
and its Slurm steps ask for `--gres=none`. A `manager.launch_template` that
forwards to other or several nodes must set or clear GPU visibility on each
target itself, as `srun` does per task. These variables are not an access
boundary; `confine.devices` and the scheduler's device cgroups are. See "Rank
sandboxes" in
[`workspace_daemon.md`](docs/httk-workflow/details/workspace_daemon.md#rank-sandboxes).

`manager.confine.block_mpi_spawn` (under `manager.confine=bwrap`) is `on`
(default), `auto` or `off`. With `on`, the rank helper keeps Slurm's `PMI_FD`,
relays PMI-1 through a filter that refuses `MPI_Comm_spawn` and fails closed
on anything else, and drops `PMI_PORT`; `auto` is `on` when `PMI_FD` is set,
else `off`; `off` passes Slurm's PMI through, so spawn escapes the sandbox. It
does not cover a non-Slurm PMIx server (e.g. an Open MPI `mpirun` template).
See the full reference, [PMI-2
launches](docs/httk-workflow/details/workspace_daemon.md#pmi-2-launches-intel-mpi).
