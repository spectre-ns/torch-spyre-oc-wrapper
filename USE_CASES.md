# Use cases

Worked examples of `.oc/oc_wrapper`, run from the root of a torch-spyre checkout.
Each one says what to run and what to look for.

## 1. Check the setup

```bash
.oc/oc_wrapper status
```

Expect the proxy up, your `oc` user, the pod `Running`, and an `imports:` line
naming the mirror (`OC_REMOTE_DIR`), not the pod's own checkout. "mirror: not
synced yet" or "_C.so: not built yet" go away after the first `build`.

## 2. Run tests after a Python change

```bash
.oc/oc_wrapper pytest tests/inductor/test_inductor_ops.py -k "add" -q
```

The working tree is synced, the C++ check finds nothing newer than `_C.so`, and
pytest runs in the mirror. Add `--no-build` (`pytest --no-build tests/...`) to
skip even the check.

## 3. Change C++ and run

Edit under `torch_spyre/csrc`, then run anything: the mirror rebuilds first,
incrementally. For a clean build:

```bash
.oc/oc_wrapper build --rebuild
```

A failed build stops the run and prints the end of the log. For all of it:

```bash
.oc/oc_wrapper fetch build/oc-build.log .
```

## 4. Run a probe script that is not in the checkout

```bash
.oc/oc_wrapper script /tmp/scratch/probe.py --size 4096
```

The file is uploaded to `<mirror>/.oc-scratch/` and run there with the mirror on
`PYTHONPATH`, so it imports your local torch-spyre. A `.sh` file runs with bash.

## 5. Change the environment of a run

```bash
SENCORES=1 LX_PLANNING=1 .oc/oc_wrapper pytest tests/inductor/test_x.py -q
.oc/oc_wrapper pytest --env MY_FLAG=1 --env OTHER=2 tests/inductor/test_x.py -q
```

Variables matching `OC_ENV_PASS` in `config` pass through as they are; any
other variable needs `--env`.

## 6. Collect compile debug artifacts

```bash
TORCH_COMPILE_DEBUG=1 .oc/oc_wrapper pytest tests/inductor/test_x.py -k case
.oc/oc_wrapper fetch torch_compile_debug ./dbg
```

## 7. A test crashes the process

```bash
.oc/oc_wrapper pytest --gdb tests/inductor/test_x.py -k case
```

You get native backtraces (crashing thread, then all threads), then the Python
traceback from faulthandler.

## 8. A run hangs

Start it in one terminal (or in the background), then from another:

```bash
.oc/oc_wrapper stack pytest
.oc/oc_wrapper ps
.oc/oc_wrapper kill <PGID>
```

`stack` dumps the Python and native stacks of your matching processes; `kill`
stops one run's process group, SIGINT first.

## 9. Stop at a breakpoint from a script or an agent

```bash
printf 'b torch_spyre/_inductor/foo.py:120\nc\np x\nbt\nc\n' |
  .oc/oc_wrapper run -- python -m pdb -m pytest tests/inductor/test_x.py -k case
```

## 10. Debug in VS Code

Install the configs (see the README), open a test file, and start
`Pod: Debug Pytest (current file)`, or `Pod: Debug Pytest (current file, -k)`
to give a `-k` expression. The task syncs, starts the run under debugpy on the
pod, and the config attaches once debugpy listens. Breakpoints set locally are
hit on the pod through `pathMappings`.

For a run started in a terminal:

```bash
.oc/oc_wrapper pytest --debugpy tests/inductor/test_x.py -k case
```

then attach with `Pod: attach`. For a run you repeat with the same test and
environment, copy the `pod: pytest named example` task and its launch config.
Disconnect lets the run finish; Alt-click (Stop) or the task
`pod: stop debug run` ends it.

## 11. Compare two commits side by side

Give each commit its own worktree and its own mirror on the pod, so each keeps
its own `_C.so`:

```bash
git worktree add ../ts-base <commit>
cp -r .oc ../ts-base/.oc
cd ../ts-base
OC_REMOTE_DIR=/home/<user>/ts-base .oc/oc_wrapper build
OC_REMOTE_DIR=/home/<user>/ts-base .oc/oc_wrapper pytest tests/... -k case
```

Run the same command in both checkouts and compare. The VS Code configs map only
the default mirror (`remoteRoot` in `launch.json`).

## 12. Run with packages the shared venv lacks

Make an overlay venv on the pod whose `.pth` file adds the shared venv's
site-packages, install the extra packages into it with a constraints file that
pins torch, then point the wrapper at it:

```bash
OC_PYTHON=/home/<user>/my-venv/bin/python .oc/oc_wrapper script probe.py
```

Do not create it with `--system-site-packages` (that inherits the base Python,
not the shared venv), and do not install without the torch pin: some packages
pull in a CUDA build of torch.

## 13. Read the pod's own checkout

```bash
git fetch pod
git log --oneline pod/<branch>
```

The remote is read-only: pushes are refused.

## 14. The card is busy

"Failed to open the IBM Spyre VFIO device ... busy" means another process holds
the card. `.oc/oc_wrapper ps` lists yours. Wait for it, or stop it with
`kill <PGID>` if it is yours; leave other people's runs alone.
