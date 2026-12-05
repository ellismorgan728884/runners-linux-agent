# Ellis's two dual-fleet Linux machines

This standalone repository contributes **two GitHub-hosted Linux machines**.
Each runs **two native Runners agents**: one for Billy Bishop and one for Maestro.
It is an independent copy with its own history, secrets, workflows, and schedules.

| Agent | Control plane | Router ports | Data directory |
| --- | --- | --- | --- |
| Billy Bishop | https://runners.billybishop4-workers.xyz | 19080-19082 | `$RUNNER_TEMP/runners-dual-fleet/billy` |
| Maestro | https://maestro.hetp.dev | 19280-19282 | `$RUNNER_TEMP/runners-dual-fleet/hetp` |

Both use the `github-linux-ellis` fleet tag. Each fleet shows two servers, one
per worker. Each worker's two fleet registrations share that worker's physical
VM, CPU, memory, disk, and Docker daemon.
The native agents derive separate container and volume namespaces from their
control-plane origins. Each agent receives only its own join credential.

## Schedule and lifetime

| Worker | Workflow | Hourly trigger, UTC | Concurrency group |
| --- | --- | --- | --- |
| 1 | agents.yml | :33 | dual-fleet-single-machine |
| 2 | agents-2.yml | :53 | dual-fleet-machine-2 |

Worker 1's existing workflow is unchanged. Each workflow uses its own
repository-scoped concurrency group with cancellation off, permitting one
running machine and one waiting replacement per worker. New triggers replace
the older pending request without cancelling the active machine. Worker labels
distinguish the two VMs; within a worker, both fleet labels have the same run ID.

The job has a **six-hour (360-minute)** limit. Both agents begin shutting down
at **358 minutes**, leaving the final two minutes for draining and cleanup. A
shorter initial lease can stagger the second worker's departure from the first.
Each agent advertises its remaining lifetime through `LIFETIME_MIN`. When stopping,
each supervisor requests `/api/drain` from its own control plane before terminating
its native agent. Both fleet supervisors are signalled before either is awaited.
If either supervisor fails, the whole VM job stops so its replacement can take over.

Schedules are best effort and may be delayed or dropped. GitHub disables scheduled
workflows in public repositories after 60 days without repository activity.
Runtime state is ephemeral; durable application data belongs in external storage.

## Setup

Add two encrypted repository Actions secrets:

- `BILLY_JOIN_TOKEN` — Billy Bishop fleet join credential.
- `HETP_JOIN_TOKEN` — hetp.dev fleet join credential.

The control-plane URLs are fixed in `scripts/run_dual.py`. Nothing is committed
with the credentials. Both native bundles are downloaded from their respective
control planes and checked against those planes' SHA-256 digests. Checkout does
not persist credentials, and native agent environments exclude GitHub job tokens.

Select the relevant worker under **Actions > Run workflow** for an immediate run.
The optional `runtime_minutes` input accepts 30-358 minutes. Disable that workflow
and cancel its active job to stop that contributed machine.

## Monitor and troubleshoot

Run the read-only health check from this checkout:

```sh
python3 scripts/fleet_status.py
```

Add `--json` for structured output, or `--slot 2 --run-id <workflow-run-id>` to
verify a specific worker. The default check requires two ready agents in each
fleet, with matching workflow run IDs within each worker. See the [operating guide](docs/operations.md) for
status meanings, replacement behavior, and stopping the pool.

## Validation

```sh
python3 -m unittest discover -s tests -v
```

The single-agent bootstrap and its original tests were adapted from the existing
`elizabethbennet453857/runners-linux-agent` pool. The dual-agent supervisor adds
port separation, per-fleet credentials, and coordinated shutdown on one VM.
