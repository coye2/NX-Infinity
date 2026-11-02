# NX Infinity startup hotfix .2

Binary downloads are attached to this tag's GitHub release. This tag contains release instructions only.

**Hotfix .2 replaces the broken .1 tester build.**

- Fixed normal startup looking in the temporary .NET extraction cache instead of beside the executable. NXI Core is now discovered without special launch arguments.
- Fixed the protected Switch 1 JIT crashing on duplicate CPU delegate-table keys. Required lookup names remain stable; implementations remain encrypted.
- Corrected release metadata so the frontend's strict installation verification accepts the package.
- Rebuilt the core with a thread-safe GPU cleanup queue, fixing a reproduced stop/shutdown race.

Download the entire Windows or Proton ZIP and extract it into a **new folder**. Replace the complete application package, including its `cores` folder. Do not replace only the EXE. Existing settings and saves stay in their user-data location.

Validation includes final-ZIP extraction to a new path with spaces/Unicode, starting from outside the application folder, **without `--install-root`**. Core discovery, worker verification, game frames and clean shutdown are checked. The CPU delegate table matches all 166 original entries; the GPU cleanup stress check executes all 32,000 callbacks once. All 28 protected modules pass the static decompiler check.

Proton archive installation/reinstallation is tested under Ubuntu WSL; SteamOS/Bazzite gameplay remains unqualified. Pokopia character graphics remain broken, and protection adds overhead. The bundled TOTK timing module is excluded. No games, keys, firmware or saves are included. Required dependency notices/sources are attached. This remains an experimental prerelease.
