# Local setup: edit here, run on the Spyre pod through `oc`

This machine has no Spyre card and no torch-spyre runtime. Edit, search, lint and
commit here; run every test, script, build check or debug session on the dev pod
with `.oc/oc_wrapper`. Never run `pytest` or torch-spyre code locally. Static
tools that do not import torch-spyre (pre-commit, ruff, mypy, git) run here.

The skills `spyre-pod-run` and `spyre-pod-debug` (in `.oc/skills/`) hold the
recipes; `.oc/USE_CASES.md` has worked examples.

## How it works

- `.oc/oc_wrapper` rsyncs this working tree (minus `.git` and git-ignored files)
  to the mirror `OC_REMOTE_DIR` on pod `OC_POD` (both in `.oc/config`), then runs
  the command there with the mirror first on `PYTHONPATH`. Untracked files that
  git does not ignore are synced too.
- C++ is built in the mirror, never here: before each command the wrapper
  rebuilds the mirror's own `torch_spyre/_C.so` when a file under
  `torch_spyre/csrc` or `setup.py` is newer than it, or `TORCH_SPYRE_DEBUG`
  changed. It is the build step of `torch-spyre-build/scripts/build-torch-spyre.sh`
  (ccache, ninja, incremental) without its `uv sync`, so the shared venv is
  untouched. The full log is `build/oc-build.log` in the mirror
  (`.oc/oc_wrapper fetch build/oc-build.log`); a failed build stops the run with
  the compiler error. `--no-build` skips the check, `--rebuild` forces it, and
  `.oc/oc_wrapper build` builds without running anything. A full build takes
  minutes: run it in the background.
- Pod builds need a login shell (`bash -lc`): `RUNTIME_INSTALL_DIR`,
  `SENLIB_INSTALL_DIR` and `DEEPTOOLS_INSTALL_DIR` come from
  `/etc/profile.d/ibm-aiu-setup.sh`, and without them `setup.py` drops the Spyre
  include paths. Under `oc exec`, `HOME` is `/home/senuser`, not the user's home.
- The pod checkout (`OC_REMOTE_REPO`) is the user's. Do not change it except by
  request.
- `oc` reaches the cluster only through the SOCKS tunnel on `localhost:1080`
  via `OC_JUMPHOST`; the wrapper sets the proxy and restarts the tunnel if
  needed. Plain `oc` commands need `HTTPS_PROXY=socks5://127.0.0.1:1080`.
- The `pod` git remote reads the pod checkout over `oc exec` (`git fetch pod`);
  its branches appear as `pod/*`.

## Running

```bash
.oc/oc_wrapper status                                 # tunnel, login, pod, import path
.oc/oc_wrapper pytest tests/tensor/ -q -x             # sync + pytest
.oc/oc_wrapper pytest tests/inductor/test_inductor_ops.py -k "add" -q
.oc/oc_wrapper script /path/to/probe.py args          # local file, any location
.oc/oc_wrapper run -- python -m some.module           # any command in the mirror
.oc/oc_wrapper fetch torch_compile_debug ./dbg        # copy results back
```

- Wrapper options go after the command, before its arguments:
  `.oc/oc_wrapper run --no-build -- make check-all-configs`, not
  `.oc/oc_wrapper --no-build run ...`.
- Local env vars like `TORCH_SPYRE_*`, `TORCH_LOGS`, `SENCORES`, `LX_PLANNING`,
  `LAYOUT_SOLVER` pass through (`OC_ENV_PASS` in `.oc/config`); add others
  with `--env K=V`.
- Runs are foreground. Interrupting one (Ctrl-C, a Bash tool timeout) kills
  its process group on the pod. For anything that may exceed the 10-minute
  Bash limit, run it with `run_in_background` instead of a short timeout.
- One process at a time can hold the card. "Failed to open the IBM Spyre VFIO
  device ... busy" means another run holds it: check `.oc/oc_wrapper ps` and
  do not kill processes you did not start without asking.
- "You must be logged in to the server" or "the server has asked for the client
  to provide credentials" means the `oc` login expired. The wrapper cannot log
  in: ask the user to log in again (they can type `! oc login ...` in the
  prompt), then retry.

## Debugging

- **Crash (SIGSEGV/SIGFPE/SIGABRT):** `.oc/oc_wrapper pytest --gdb tests/... -k case`
  prints native backtraces for every thread, then the Python traceback via
  faulthandler. `PYTHONFAULTHANDLER=1` is set on every run.
- **Hang:** start the run in the background, then `.oc/oc_wrapper stack pytest`
  (py-spy dump with native frames of matching processes).
- **Breakpoints, non-interactive:** pipe pdb commands into stdin:
  `printf 'b torch_spyre/_inductor/foo.py:120\nc\np x\nbt\nc\n' | .oc/oc_wrapper run -- python -m pdb -m pytest tests/... -k case`
- **The user's debugger:** VS Code launch configs `Pod: Debug Pytest (current file)`,
  `Pod: Debug script (current file)` and `Pod: attach` start the run under
  debugpy on the pod and attach to `localhost:5678` through `oc port-forward`.
  From a terminal: `.oc/oc_wrapper pytest --debugpy tests/... -k case`, then
  attach with `Pod: attach`.
- C++ debug logging: run with `TORCH_SPYRE_DEBUG=1`; the mirror rebuilds with
  `-O0` (and rebuilds again when the variable is unset).
