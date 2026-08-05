> **This page has moved.** Its content now lives in the [Tonto repository](https://github.com/dylan-jayatilaka/tonto) under `docs/`, versioned with the code. This copy is no longer maintained — see the [wiki home](Home) for where everything went.

---

### Executables (built into your build directory)

| Path | Program |
|------|---------|
| `build/tonto` | the main program |
| `build/hart`  | standalone Hirshfeld atom refinement (`hart -help`; copy it anywhere) |

There are other small test/run programs built alongside them.

### Source layout

| Folder | Contents |
|--------|----------|
| `foofiles/` | the source modules, written in **Foo** (`*.foo`) — maintained by hand |
| `runfiles/` | the run programs (`run_molecule.foo` = `tonto`, `run_har.foo` = `hart`, …) |
| `build/`    | translator output (`*.F90` / `*.int` / `*.use`) + object code + executables |
| `tests/`    | test jobs (one folder per job, grouped into suites: short, rgbi, long, cx) |
| `basis_sets/` | basis-set data |

The `.foo` modules translate rather directly to the `.F90` files of the same name in `build/`.
**Never edit the generated Fortran** — edit the `.foo` source and rebuild.