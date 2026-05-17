# Known Limitations

RFMC is not certified training software and is not approved for real-world aviation operations.

## Key Limitations

1. **Visual accuracy**: Visual snapshots prove render stability, not hardware pixel accuracy. Hardware fidelity is not claimed until rights-cleared references are measured.

2. **PMDG/MSFS live validation**: Requires Windows + MSFS + PMDG. Not proven by automated tests on macOS/CI. Tracked separately in `docs/MSFS_LIVE_VALIDATION.md`.

3. **FBW A320 adapter**: Aircraft state polling is scaffolded. MCDU display readback and key I/O are mock-only. The UI states this explicitly in connection diagnostics.

4. **Airbus display-only pages**: PERF APPR, FUEL PRED, SEC F-PLN, RAD NAV, and DATA INDEX render but several fields are static or non-interactive.

5. **Navigation database accuracy**: Uses an expanded mock nav dataset. Does not implement Navigraph/Aerosoft ingestion, ARINC 424 path/terminator logic, AIRAC cycle validity, or real global procedure expansion.

6. **CONTROL mode state**: Frontend mutates local Zustand state immediately for responsiveness, then sends `fmc.input` to server. Server computes display and sends it back. This is an intentional thin-client design, not a bug.

7. **Test coverage limits**: CI covers main preflight flow and key regressions. Missing: live MSFS integration tests, deep visual pixel baselines against real hardware, full ARINC/navdata behavior, and exhaustive Airbus page coverage.

8. **npm audit**: 2 moderate vulnerabilities in esbuild/vite dev dependencies. Fixing requires `--force` breaking change to Vite 8.x. Deferred.

## Not Limitations

These are intentional design decisions:
- CONTROL mode display authority is the server, not the frontend.
- V-speed validation reports specific ordering constraint failures (V1 < VR, VR < V2).
- Airbus scope is explicitly secondary and documented as such.

See `docs/KNOWN_LIMITATIONS.md` for the full detailed list.