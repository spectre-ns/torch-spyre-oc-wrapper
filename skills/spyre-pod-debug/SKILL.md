---
name: spyre-pod-debug
description: "Debug torch-spyre on the Spyre dev pod with .oc/oc_wrapper: native backtraces for a crash (SIGSEGV, SIGFPE, SIGABRT), py-spy stacks for a hang, scripted pdb breakpoints, debugpy for VS Code, C++ debug logging, and pulling debug artifacts back. Use when a pod run crashes, hangs or gives a wrong answer and you need to see inside it."
---

# Debug torch-spyre on the Spyre dev pod

Every recipe runs through `.oc/oc_wrapper` (see the `spyre-pod-run` skill for
running, the environment and failures). Narrow the run to one case with `-k`
before debugging it.

## A crash: SIGSEGV, SIGFPE, SIGABRT

```bash
.oc/oc_wrapper pytest --gdb tests/inductor/test_x.py -k case
```

The run goes under gdb in batch mode. At the fault it prints the crashing
thread's native backtrace, then every thread's, then lets the signal through so
faulthandler prints the Python traceback. Read the native frames for the
library (libsenlib, the runtime, `_C.so`) and the Python frames for the op that
reached it. A crash that kills the process is a skip in the test suite, not an
xfail.

## A hang

Start the run in the background, then, while it hangs:

```bash
.oc/oc_wrapper stack pytest      # PATTERN matches the command line, default python
```

It installs py-spy on the pod on first use and dumps every matching Python
process of yours with native frames. Take two dumps a few seconds apart: frames
that do not move are the wait. Stop the run with `.oc/oc_wrapper kill PGID`
(the group from `ps`), which sends SIGINT first so pytest exits cleanly.

## Breakpoints without a terminal

Pipe pdb commands into stdin:

```bash
printf 'b torch_spyre/_inductor/foo.py:120\nc\np x\nbt\nc\n' |
  .oc/oc_wrapper run -- python -m pdb -m pytest tests/inductor/test_x.py -k case
```

Paths are relative to the mirror, which has the checkout's layout. End the
script with `c` (or `q`) so the run does not wait for input. Use
`b file:line, condition` to stop on one case only.

## The user's debugger (VS Code)

From a terminal:

```bash
.oc/oc_wrapper pytest --debugpy tests/inductor/test_x.py -k case
```

The run starts under debugpy on the pod, waits for a client, and the wrapper
port-forwards `localhost:5678`. When it prints `debugpy is listening`, the user
attaches with the `Pod: attach` launch config. The `Pod: Debug ...` configs do
both steps from the editor. debugpy comes from the VS Code server's Python
debugger extension on the pod (under `OC_REMOTE_HOME/.vscode-server`). Stop
debug runs only with `.oc/oc_wrapper kill --debugpy`, which leaves other runs
alone.

## C++ logging and a debug build

```bash
TORCH_SPYRE_DEBUG=1 .oc/oc_wrapper pytest tests/... -k case
```

The mirror rebuilds with `-O0` and C++ debug logging, and rebuilds again when the
variable is unset. Both builds take minutes: run them in the background.

## Debug artifacts

```bash
TORCH_COMPILE_DEBUG=1 .oc/oc_wrapper pytest tests/... -k case
.oc/oc_wrapper fetch torch_compile_debug ./dbg
```

`TORCH_LOGS="+inductor"` (or `output_code`, `graph_code`) prints to the run's
output; no fetch is needed. `fetch` takes any path in the mirror, or an absolute
path on the pod.

## A wrong answer

Compare against CPU in the test first. To find the first kernel where a good run
and a bad run part (a flag, a commit, an environment variable), use the
repository's `find-numerical-divergence` skill. To compare two commits, give
each its own mirror (`OC_REMOTE_DIR`, see `spyre-pod-run`).
