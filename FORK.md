# This fork

Hardened for use in MAGDA with agents driving it over MCP.

- Never clears a plugin's demo flag: your FL licence applies as normal.
- Fixes a heap overflow on blocks over 8192 frames and a use-after-free when the editor closes.
- Does not search every drive for an FL install, and ignores network sample paths in project files.
- Lists only a plugin's real parameters, with value text for any value.
- Reports latency and effect tails.

Windows build: `cmake -P scripts/init.cmake`, then
`cmake -B build-win -G Ninja -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTING=OFF` and
`cmake --build build-win --target FloopHole`.

Tracks https://github.com/FloopHole-Team/FloopHole (remote `upstream`).
