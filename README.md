# nyn_versions

Public version catalog for **Noyono Scripts** (`nyn_*`).

`nyn_lib` reads `versions.json` on server start and compares it to the `version` in each resource `fxmanifest.lua`.

Source repositories can stay private. This repo is public on purpose — it only contains version numbers.

Updated automatically by `./scripts/release.sh` in each `nyn_*` resource.
