# Operating the two dual-fleet machines

## Check both workers and their fleet registrations

From the repository directory, run:

```sh
python3 scripts/fleet_status.py
python3 scripts/fleet_status.py --json
```

The check reads the two public status endpoints. It needs no join secret or
GitHub token and does not change either fleet. Exit code `0` means each fleet
has exactly two live, ready `github-linux-ellis` agents. Within each worker,
the two fleet labels must identify the same GitHub workflow run. Each worker
has its own run ID. Exit code `1` means the check found a problem.
Invalid command-line arguments use exit code `2`.

To confirm a particular workflow run, copy the number from its Actions URL:

```sh
python3 scripts/fleet_status.py --slot 2 --run-id 46904003650
```

Use the current run ID each time. The number above is an example, not a fixed
server identity. Fleet server numbers can change when the VM is replaced.

## Understand a replacement

Each of the two workflows owns one VM. Two native agents share each VM and register it
independently with Billy Bishop and Maestro. The machine's capacity is shared;
two server registrations do not double its CPU, memory, or storage.

The job limit is 360 minutes and the normal agent lease is 358 minutes. Both
agents advertise their remaining lifetime. At shutdown their supervisors ask
their own control planes to drain before terminating the native processes.

An hourly trigger maintains a waiting replacement; it does not interrupt the
current job. Each worker's repository concurrency group permits one active job and one
pending job. A newer trigger can replace an older pending request. Schedules
are best effort, so allow time for queueing and VM startup during a transition.

## Diagnose the status output

| Status | Meaning | Check next |
| --- | --- | --- |
| `ready` | One live agent is ready in this fleet. | Compare the run IDs in both rows. |
| `not_ready` | The agent has connected and is warming up. | Read the active job log and the fleet's server page. |
| `missing` | No live Ellis agent is visible for this worker. | Check whether its workflow is running or waiting. |
| `multiple` | More than one live registration exists for this worker. | Check whether a handover is in progress; rerun after it settles. |
| `draining` | The current registration is retiring or draining. | Confirm a replacement is pending or starting. |
| `unavailable` | The endpoint could not be read or its response was invalid. | Check the control-plane URL and the reported HTTP status. |

Within one worker, two `ready` rows with different run IDs fail the overall check because the
fleets are following different workflow runs. A ready row whose run ID cannot
be identified also fails, rather than assuming it matches.

## Inspect and stop the pool

- [Workflow history](https://github.com/ellismorgan728884/runners-linux-agent/actions/workflows/agents.yml)
- [Worker 2 workflow history](https://github.com/ellismorgan728884/runners-linux-agent/actions/workflows/agents-2.yml)
- [Billy Bishop servers](https://runners.billybishop4-workers.xyz/#/machines)
- [Hetp servers](https://maestro.hetp.dev/#/machines)

Look for the `github-linux-ellis` tag and the active workflow run ID. Use the
workflow's **Run workflow** button to request a replacement if none is waiting.
The concurrency group keeps that request pending while the current VM runs.

To stop the pool, disable both workflows first and then cancel their pending and
active runs. Allow both control planes to detect departure and move workloads.
A manual cancellation can have less cleanup time than a normal lease ending.

## Local checks

```sh
python3 -m unittest discover -s tests -v
```

The tests use sample credentials and mocked processes; they do not start agents
or change the live fleets. The status command is a separate read-only tool and
is not part of the worker's startup or scheduling path.
