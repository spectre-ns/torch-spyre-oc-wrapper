# torch-spyre oc wrapper

Edit a torch-spyre checkout on a machine with no Spyre card, and run it on a
Spyre dev pod through `oc`. The local working tree is the source of truth.

Each run rsyncs the working tree (minus `.git` and git-ignored files) into a
mirror directory on the pod and rebuilds the mirror's own `torch_spyre/_C.so`
when a C++ source or `setup.py` changed. It then runs the command in the mirror,
with the mirror first on `PYTHONPATH` so it is imported ahead of the pod's
editable install. The pod's own checkout is never modified.

## What is here

| Path | What it is |
|---|---|
| `oc_wrapper` | The wrapper |
| `config` | Pod, namespace, tunnel and paths |
| `INSTRUCTIONS.md` | Instructions for a coding agent working in the checkout |
| `USE_CASES.md` | Worked examples, from a first `status` to comparing two commits |
| `skills/spyre-pod-run/` | Claude Code skill: run tests, scripts and builds on the pod |
| `skills/spyre-pod-debug/` | Claude Code skill: crashes, hangs, breakpoints, debugpy |
| `vscode/` | `launch.json`, `tasks.json` and `settings.json` for debugging on the pod |

## Install

Clone this repository as `.oc` at the root of a torch-spyre checkout, and keep it
out of that checkout's git:

```bash
cd ~/source/torch-spyre
git clone git@github.com:spectre-ns/torch-spyre-oc-wrapper.git .oc
echo '/.oc/' >> .git/info/exclude
```

The wrapper takes the checkout to be the parent of its own directory, so it must
live at `<checkout>/.oc`, not behind a symlink.

Edit `config` for your pod, namespace, jumphost and pod paths. Each value can
also be overridden by an environment variable of the same name.

Requirements: `oc` logged in to the cluster, `rsync` locally and on the pod, and
an `ssh` host alias for the jumphost.

### Agent instructions

Load `INSTRUCTIONS.md` from the checkout's `CLAUDE.local.md` (not checked in), so
it stays in step with this repository:

```bash
echo '@.oc/INSTRUCTIONS.md' >> CLAUDE.local.md
```

Or copy it there. Agents other than Claude Code can be pointed at it directly.

### Skills

Link the skills into your personal Claude Code skills, so they load in any
session started from the checkout:

```bash
mkdir -p ~/.claude/skills
ln -s "$PWD/.oc/skills/spyre-pod-run" "$PWD/.oc/skills/spyre-pod-debug" ~/.claude/skills/
```

### VS Code

```bash
mkdir -p .vscode
cp .oc/vscode/*.json .vscode/
echo '/.vscode/' >> .git/info/exclude
```

`launch.json` maps the checkout to the pod mirror through `pathMappings`
(`remoteRoot`); change it there if your `OC_REMOTE_DIR` differs. The configs:

- `Pod: Debug Pytest (current file)`, `Pod: Debug Pytest (current file, -k)`,
  `Pod: Debug script (current file)`: sync, start the run under debugpy on the
  pod, and attach.
- `Pod: attach`: attach to a run started with `--debugpy` from a terminal.
- `Pod: named example`: a template for a fixed test and environment; copy it
  with its task in `tasks.json`.

Debugging needs the VS Code server's Python debugger extension on the pod
(under `OC_REMOTE_HOME/.vscode-server`), where the wrapper finds debugpy.
`settings.json` turns off local test discovery, since tests run on the pod.

## Commands

```bash
.oc/oc_wrapper status                                 # tunnel, login, pod, import path
.oc/oc_wrapper pytest tests/tensor/ -q -x             # sync + pytest
.oc/oc_wrapper pytest tests/inductor/test_inductor_ops.py -k "add" -q
.oc/oc_wrapper script /path/to/probe.py args          # local file, any location
.oc/oc_wrapper run -- python -m some.module           # any command in the mirror
.oc/oc_wrapper build                                  # build C++ without running
.oc/oc_wrapper fetch torch_compile_debug ./dbg        # copy results back
.oc/oc_wrapper help                                   # every command and option
```

`run`, `pytest` and `script` take `--no-sync`, `--no-build`, `--rebuild`,
`--env K=V`, `--gdb` and `--debugpy` before the command.

## How it works

- **Tunnel.** The cluster API is reached through a SOCKS tunnel on
  `localhost:$OC_SOCKS_PORT` via `$OC_JUMPHOST`. The wrapper sets the proxy and
  starts the tunnel when it is down. Plain `oc` commands need
  `HTTPS_PROXY=socks5://127.0.0.1:1080`.
- **C++ build.** Before each command the mirror's `_C.so` is rebuilt when it is
  missing, older than a file under `torch_spyre/csrc` or `setup.py`, or built
  with another `TORCH_SPYRE_DEBUG`. It is the build step of
  `torch-spyre-build/scripts/build-torch-spyre.sh` (ccache, ninja, incremental)
  without its `uv sync`, so the shared venv is untouched. The log is
  `build/oc-build.log` in the mirror. A full build takes minutes.
- **Login shell.** Builds run under `bash -lc`: `RUNTIME_INSTALL_DIR`,
  `SENLIB_INSTALL_DIR` and `DEEPTOOLS_INSTALL_DIR` come from
  `/etc/profile.d/ibm-aiu-setup.sh`, and without them `setup.py` drops the Spyre
  include paths.
- **Environment.** Local variables matching `OC_ENV_PASS` in `config`
  (`TORCH_SPYRE_*`, `TORCH_LOGS`, `SENCORES`, `LX_PLANNING`, ...) pass through
  to the pod; add others with `--env K=V`. `PYTHONFAULTHANDLER=1` is set on
  every run.
- **Runs.** Runs are foreground. Interrupting one kills its process group on the
  pod. Only one process at a time can hold the card: "Failed to open the IBM
  Spyre VFIO device ... busy" means another run holds it (see `ps`).

## Debugging

- **Crash (SIGSEGV, SIGFPE, SIGABRT):** `.oc/oc_wrapper pytest --gdb tests/... -k case`
  prints native backtraces for every thread, then the Python traceback.
- **Hang:** start the run in the background, then `.oc/oc_wrapper stack pytest`
  (py-spy dump with native frames).
- **Breakpoints, non-interactive:** pipe pdb commands into stdin:
  `printf 'b torch_spyre/_inductor/foo.py:120\nc\np x\nbt\nc\n' | .oc/oc_wrapper run -- python -m pdb -m pytest tests/... -k case`
- **VS Code:** `.oc/oc_wrapper pytest --debugpy tests/... -k case` starts the run
  under debugpy on the pod and forwards `localhost:$OC_DEBUG_PORT`; attach with
  `Pod: attach` from `vscode/launch.json`.

More recipes are in `USE_CASES.md` and the two skills.

## The pod checkout as a git remote

The wrapper also serves as a git remote helper that reads the pod's checkout
(`$OC_REMOTE_REPO`) over `oc exec`:

```bash
git remote add pod "ext::$PWD/.oc/oc_wrapper __git %S"
git config remote.pod.pushurl no-push://pod-is-read-only
git fetch pod        # its branches appear as pod/*
```
