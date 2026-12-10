---
name: spyre-pod-run
description: "Run torch-spyre tests, scripts, C++ builds or any command on the Spyre dev pod from a local checkout with .oc/oc_wrapper. Use whenever torch-spyre code must execute and the machine has no Spyre card, or when an oc_wrapper run fails (login expired, tunnel down, card busy, build error)."
---

# Run torch-spyre on the Spyre dev pod

The local checkout is the source of truth. `.oc/oc_wrapper` syncs it into a mirror
on the pod, rebuilds the mirror's `_C.so` when C++ changed, and runs the command
there. Never run `pytest` or torch-spyre code locally; lint and git run locally.

## Before the first run

```bash
.oc/oc_wrapper status
```

It checks the tunnel, the `oc` login (`oc whoami`), the pod's phase, the mirror's
`_C.so` and build flags, and which `torch_spyre` the mirror imports (it must be
the mirror's own path). Fix whatever it reports first (see Failures below).

## Commands

| Goal | Command |
|---|---|
| Tests | `.oc/oc_wrapper pytest tests/inductor/test_x.py -k case -q` |
| A local script, any path | `.oc/oc_wrapper script /path/probe.py args` |
| Any command in the mirror | `.oc/oc_wrapper run -- python -m module args` |
| Build C++ only | `.oc/oc_wrapper build` (`--rebuild` forces it) |
| Copy results back | `.oc/oc_wrapper fetch REMOTE_PATH [LOCAL_DIR]` |
| Your processes on the pod | `.oc/oc_wrapper ps` |
| Stop your runs | `.oc/oc_wrapper kill [PGID]` |
| A command without syncing | `.oc/oc_wrapper exec CMD...` (absolute paths) |

- Options come after the command, before its arguments:
  `--no-sync`, `--no-build`, `--rebuild`, `--env K=V`, `--gdb`, `--debugpy`.
  `.oc/oc_wrapper run --no-build -- cmd`, never `.oc/oc_wrapper --no-build run`.
- `python` and `python3` as the first word become the pod's venv Python
  (`OC_PYTHON`).
- `script` uploads a file from outside the checkout (a scratchpad) to
  `<mirror>/.oc-scratch/` and runs it with Python, or with bash for `.sh`.
- `fetch` paths are relative to the mirror unless absolute.

## Environment

- Local variables matching `OC_ENV_PASS` in `.oc/config` pass through:
  `TORCH_SPYRE_*`, `TORCHINDUCTOR_*`, `TORCH_LOGS`, `TORCH_COMPILE_DEBUG`,
  `SENCORES`, `LX_PLANNING`, `HBM_POOL_PLANNING`, `LAYOUT_SOLVER`, `SPYRE_*`,
  `EAGER_MODE`, `PYTEST_ADDOPTS`, `DT_*`, `FLEX_*`. Set them before the command:
  `SENCORES=1 .oc/oc_wrapper pytest ...`.
- Anything else: `--env K=V`, repeatable.
- Every run has `PYTHONFAULTHANDLER=1` and `PYTHONUNBUFFERED=1`.

## Long runs

- Runs are foreground, and interrupting one (Ctrl-C, a tool timeout) kills its
  process group on the pod. A run that may outlast the 10-minute Bash limit, a
  full C++ build included, goes in the background (`run_in_background`), never
  under a short timeout.
- Builds take a lock in the mirror, so two runs never build at once.

## The card

One process at a time can hold the card. "Failed to open the IBM Spyre VFIO
device ... busy" means another run holds it. Check `.oc/oc_wrapper ps`. Stop
only runs you started (`kill PGID`); ask before stopping anything else, the
user's own sessions included.

## Failures

| Message | Meaning | Action |
|---|---|---|
| `You must be logged in to the server`, `provide credentials` | The `oc` login expired | Ask the user to log in (`! oc login ...`); retry |
| `could not start the tunnel` | SSH to the jumphost failed | Ask the user to run `ssh -D 1080 -N -f jumphost` |
| `C++ build failed (exit N)` | The mirror's build broke | Read the tail it prints; `fetch build/oc-build.log` for all of it |
| `Failed to open the IBM Spyre VFIO device ... busy` | The card is in use | `ps`; wait, or stop your own run |
| `unknown command: --x` | An option before the command | Put it after the command |
| `imports:` not the mirror's path (from `status`) | The mirror is shadowed | Check `PYTHONPATH`; re-run `sync` |

## Other builds and Pythons

- **Another commit, side by side.** Make a local worktree at that commit, clone
  or copy `.oc/` into it, and give it its own mirror:
  `OC_REMOTE_DIR=/home/<user>/ts-<name> .oc/oc_wrapper build`. Each mirror
  keeps its own `_C.so`.
- **Another Python.** `OC_PYTHON=/path/to/venv/bin/python` runs against a venv
  of your own, for packages the shared venv lacks. Make it a plain venv whose
  `.pth` adds the shared venv's site-packages, and install into it with a
  constraints file that pins torch, or the install replaces torch.

## The pod's own checkout

`git fetch pod` reads it over `oc exec` (read-only); its branches appear as
`pod/*`. Never change it unless the user asks.
