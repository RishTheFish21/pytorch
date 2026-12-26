# ptcloud

ptcloud builds, tests, and runs PyTorch in a remote execution environment ([Modal](https://modal.com)). Reasons for using ptcloud:

- Access various GPU types and quantities (e.g. B300s, H100s, L4s)
- Run a large number of tests or commands in parallel
- Support large-scale parallel GPU access for agentic work

## Setup

```
pip install 'modal>=1.7.1'
modal token new
```

## Usage

Both `run` and `test` automatically sync your local changes (uncommitted and untracked files included) and build PyTorch incrementally, skipping rebuilds for Python-only edits. Submodule edits aren't sent, and `.ci/docker` edits don't affect the base image.

Pass `--gpu` to pick a GPU (e.g. `L4`, `H100`, or `H100:2` for multiple GPUs), or omit it to run on CPUs only. Your shell's environment is not forwarded: pass build variables with `--build-env NAME=VALUE` and test container variables with `test -e NAME=VALUE` (or `run env NAME=VALUE ...`). See `--help` for other options.

### Running arbitrary commands: `ptcloud run`

Use `run` to execute any command in a remote sandbox:

```
python -m tools.ptcloud --gpu H100 run python repro.py
```

The sandbox stays warm for up to 5 minutes after a command finishes so follow-up runs start faster. Idle time is billed too; `run --list-warm` lists your warm sandboxes and what each has cost so far.

### Running a large number of tests: `ptcloud test`

Use `test` to run a directory, a file, or a single test through `run_test.py` (as CI does), sharded across multiple containers in parallel:

```
python -m tools.ptcloud --gpu L4 test test/test_ops.py
python -m tools.ptcloud --gpu L4 test test/test_nn.py -- -k linear
python -m tools.ptcloud --gpu L4 test test/test_nn.py::TestNN::test_linear_broadcasting
```

On a GPU, `test` mirrors CUDA CI's device selection: it leaves out the CPU variants of device tests and, when given a directory, `GENERIC` test classes. Omit `--gpu` to run those on CPU instead. Tests that CI has disabled still run. See `test --help` for more options.

### Choosing between `run` and `test`

You can also run tests directly with `run pytest`:

```
python -m tools.ptcloud --gpu L4 run pytest test/test_nn.py -k "linear and cuda"
```

| | `run` | `test` |
| --- | --- | --- |
| **Arbitrary commands** | ✅ Any command (including non-`run_test.py` tests) | ❌ `run_test.py` tests only |
| **Fast iteration** | ✅ ~10s after a Python edit (warm sandbox) | ⚠️ ~30s after a Python edit |
| **Large test runs (>2 min)** | ❌ Single container | ✅ Parallel across containers |
| **Idle billing** | ⚠️ Bills up to 5 min while warm | ✅ None |
| **Device filtering** | ⚠️ Manual (filter for `cuda` on a GPU) | ✅ Automatic (matches CUDA CI) |

### Reporting spend by user: `ptcloud stats`

Report workspace Modal spend by user in USD as JSON across `build`, `run`, `test`, and other Modal apps (defaulting to the start of the current year through today):

```
python -m tools.ptcloud stats
python -m tools.ptcloud stats --start-date 2026-12-01 --end-date 2026-12-27
```

## Developing ptcloud

- Log with `log` from `logger.py`. Use `print` only for output that belongs on stdout.
- Don't raise an error for the user to read: call `log.error`, then `sys.exit`. Code that runs in a container may raise.
- Before and after a change to how tests are scheduled, run `python -m tools.ptcloud stress` and compare the times. It costs about $0.90. Don't edit ptcloud while it runs.
