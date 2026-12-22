# DXVK 2.6.2 + GPLAsync for aarch64-windows

Cross-builds patched DXVK DLLs for ARM64 Windows/Proton using LLVM-MinGW.

- DXVK: https://github.com/doitsujin/dxvk (tag v2.6.2)
- GPLAsync patch: https://gitlab.com/Ph42oN/dxvk-gplasync
- Toolchain: LLVM-MinGW 20261215 (aarch64-w64-mingw32, UCRT)

The workflow runs on push to `main` or manually via `workflow_dispatch`, and
uploads `dxvk-2.6.2-gplasync-aarch64-windows.tar.gz` as an artifact.
