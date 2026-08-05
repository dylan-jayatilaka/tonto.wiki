> **This page has moved.** Its content now lives in the [Tonto repository](https://github.com/dylan-jayatilaka/tonto) under `docs/`, versioned with the code. This copy is no longer maintained — see the [wiki home](Home) for where everything went.

---

The recommended, best-tested way to build Tonto on Windows is **WSL2** (Windows
Subsystem for Linux): you get a real Ubuntu environment and then follow the Linux
instructions unchanged. Native Windows builds (MinGW/MSYS2, cross-compilation) are
**not currently tested** with the ANTLR4 `foo`→Fortran translator.

## Recommended: WSL2 (Ubuntu)

1. Open **PowerShell as Administrator** and install WSL with Ubuntu:
   ```
   wsl --install
   ```
   Reboot if prompted, then launch **Ubuntu** from the Start menu and set a
   username/password. (See Microsoft's [WSL install guide](https://learn.microsoft.com/windows/wsl/install).)

2. In the Ubuntu shell, **follow the [main README](https://github.com/dylan-jayatilaka/tonto#readme)**
   exactly as for Linux: the single `apt` line installs everything (gfortran, the JDK
   for the translator, BLAS/LAPACK, python3); then clone `--recursive`, build the
   `release` version, and run `make report`.

**Tip:** keep the repository inside the Linux filesystem (e.g. `~/tonto`), **not**
under `/mnt/c/...`, for much faster builds. You can edit the files from Windows using
VS Code's WSL remote, or via the `\\wsl$\` network path.
