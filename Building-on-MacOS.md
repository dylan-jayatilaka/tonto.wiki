> **This page has moved.** Its content now lives in the [Tonto repository](https://github.com/dylan-jayatilaka/tonto) under `docs/`, versioned with the code. This copy is no longer maintained — see the [wiki home](Home) for where everything went.

---

MacOS needs the same toolchain as Linux, installed with [Homebrew](https://brew.sh)
instead of `apt`. Once the tools below are installed, the **clone, build and test
steps are identical to Linux — follow the [main README](https://github.com/dylan-jayatilaka/tonto#readme).**

## Prerequisites

First install Apple's command-line tools (`git`, `make`, a C compiler) via:
```
xcode-select --install
```

Then install the rest with Homebrew:
```
brew install gcc cmake openjdk python3 gnuplot
```

- `gcc` provides **`gfortran`**, the recommended Fortran compiler.
- `openjdk` provides **`java`/`javac`**, required by the ANTLR4 `foo`→Fortran
  translator. If the build can't find `javac`, add Homebrew's openjdk to your PATH
  as it instructs — e.g. on Apple Silicon:
  `echo 'export PATH="/opt/homebrew/opt/openjdk/bin:$PATH"' >> ~/.zshrc`
- **No BLAS/LAPACK to install** — macOS provides them via `Accelerate.framework`.
- Optional parallel (MPI) build: `brew install open-mpi`.

## Build and test

The same as on Linux, so follow the
[main README](https://github.com/dylan-jayatilaka/tonto#readme): clone with
`--recursive`, configure the `release` build, `make`, then `make report`.

macOS sometimes shows tiny last-digit differences in a few tests; the loose test
criterion (see the README) counts these as passes, so they are nothing to worry about.
