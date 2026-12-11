# Gravy

A build toolchain for the Grayscale programming language.

## Getting Started

### 1. Build Gravy

```sh
gray build main.gray
# or
gray build main.gray -q all
```

### 2. Run it

Run a single file:

```sh
./main <command> <file.gray>
```

Run everything listed in the manifest (`programs.manifest.gravy`):

```sh
./main run --manifest -s   # sequentially
./main run --manifest -c   # concurrently
```

**Commands:** `run`, `build`, `watch`

## Manifest

Gravy reads `programs.manifest.gravy` from the project root:

```
COMMAND: run
RUN_TYPE: CONCURRENT
PROGRAMS: ./tests/foo.gray, ./tests/bar.grayscale, ./tests/baz.gray
```

> **Note:** The `-s`/`-c` flags are validated but not yet applied; for now the `RUN_TYPE` in the manifest decides how programs run.

## Test Files

The `tests/` directory has three sample programs that the default manifest runs:

- `tests/foo.gray`
- `tests/bar.grayscale`
- `tests/baz.gray`

Each one prints where it ran from (`here()`) and the current time (`time.now()`). Comparing the timestamps shows whether the programs ran one after another or at the same time.

## Notes

- To confirm that programs actually ran (or ran concurrently), add timing output to the programs themselves or to Gravy's manifest source, e.g. `time.now()`.
