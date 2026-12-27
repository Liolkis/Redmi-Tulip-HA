# Build provenance and draft review

## Reference toolchain

- pmbootstrap 3.13.1; the checked-out pmbootstrap HEAD read during preparation was `1766d7e3661764f159cc9d9dc01f9ea8747582e0`.
- pmaports checkout HEAD read during preparation: `9fdaf1a49587971957722829c0386a71909c6b66`. These HEADs were observed at review time; the exact initially installed package repository snapshot is not independently recovered.
- Linux source archive tag v7.2.15-sdm660, SHA-256 `a47b8a86790682be8fc253b673b7f5015fa096e1d5ff61cf38031bfddfaf9d3c`.
- Saved config identifies Ubuntu Clang 21.1.8 (6ubuntu1), PAHOLE_VERSION=131, localversion `-sdm660-tulip-otg1`, module Zstandard compression.
- Review workstation tools: Clang 21.1.8, pahole 1.31, DTC 1.7.2, Zstandard 1.5.7, mkbootimg 34.0.5. The tools may differ on other systems.
- Reference historical HA Container 2026.12.3, ARM64 digest is in installation.md.

## What was checked in this draft

- Applied the kernel patch to a clean copy of all four upstream source files with git apply --check and git apply, then compared resulting source against the saved modified source with the two intended disabled-node changes. All four comparisons passed.
- POSIX shell syntax checks (`sh -n`) passed for both startup scripts. The original host guard was copied byte-for-byte; the configurable HA script and its unit are new adaptations.
- Local document links resolve to files. Names, log content, known private addresses, local paths, MAC/serial patterns and potential credentials were scanned. No detected private user data; no private binaries, original log/screenshots, SSH keys, HA/ZHA database or recovery archives included.
- The draft itself has not been installed or rebuilt on hardware. Syntax and patch checks are not a successful phone deployment. A fresh kernel build with matching initramfs plus controlled boot verification remains an important reproducibility gate for a broadly recommended release.

## Review before public publication

- Owner approves the English and Lithuanian entry points and scope.
- Human review of source/config and complete files for accidental private or installation-specific material.
- Selected MIT for independent scripts and CC BY 4.0 for documentation; review license scope and attribution of upstream changes, and retain original kernel licensing.
- Decide whether to label repository experimental, which is recommended, and accept the remaining limitations. Do not promise unattended safety or a one-click install.
- Create a private GitHub repository first if desired, review exactly the files to commit; publish only after explicit owner approval. Do not include an unrelated private recovery folder or Git history. Configure GitHub noreply address if the owner wants privacy in commit metadata. Use GitHub's secret scanning/push protection as an additional check; it is not the only check.
