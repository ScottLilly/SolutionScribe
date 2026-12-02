# tools

Scripts and utilities that are not part of the build and do not ship. Icon and asset generators,
benchmark harnesses, one-off data refreshes.

Anything in here that is run more than once gets a line below saying what it does and how to run
it.

| Tool | What it does |
|---|---|
| | |
| `check.ps1` | Builds the solution, runs its tests and prints one PASS or FAIL line, with detail only for what failed; exits 1 on fail. `-Format` adds `dotnet format --verify-no-changes`, `-Ascii` a scan for banned dash, quote and ellipsis characters, `-ShipShape` the ShipShapeCode CLI (skipped if not built). `powershell -NoProfile -ExecutionPolicy Bypass -File tools\check.ps1 [-Format] [-Ascii] [-ShipShape]` |
