# NX Infinity 1.1.0 tester build

Download the Windows or Proton ZIP from this tag's GitHub release assets. This tag contains release instructions only.

Current work is available for testing on Windows x64 and Linux through Proton.

Includes the current launcher and NXI core, experimental Switch 2 work, cheats/mods, PokeTool, avatars and updated Proton setup.

- **Windows:** extract the entire Windows ZIP into a new folder, then open `NX Infinity.exe`.
- **Proton / SteamOS / Bazzite:** extract the Proton ZIP, then run `bash Install-NX-Infinity.sh` in Desktop Mode. The first launch downloads the Proton runtime. See `linux/README.md` inside the ZIP for Steam Game Mode setup.
- **Known issues:** Pokopia launches, but character graphics are still broken. Protection adds performance overhead. SteamOS/Bazzite gameplay and physical controller, audio and suspend/resume checks still need testers.
- **Protection:** all 28 first-party modules use strong obfuscation and encrypted method sections, checked with ILSpy. Debug symbols and internal maps/reports are stripped. This is not NativeAOT or a promise that reverse engineering is impossible.
- **Checks:** final Windows game test presented 2,867 frames with no application or Vulkan errors and a clean shutdown. Worker protocol matched the original. Protected runtime fixtures and 56 Linux installer/package tests passed. These checks do not qualify every feature or game.

The bundled TOTK timing module is omitted. Required third-party notices are retained; FFmpeg and OpenAL sources are attached separately. No games, keys, firmware or saves are included. This prerelease does not replace the stable auto-update release.

Send testers the Windows or Proton ZIP. The third-party source ZIP contains dependency sources only. Checksums are in `SHA256SUMS.txt` and the matching `.sha256` files.
