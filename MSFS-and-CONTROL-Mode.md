# MSFS and CONTROL Mode

RFMC has two operating modes:

## Standalone Mode (Default)

- No server required
- State lives entirely in the frontend Zustand store
- All CDU/MCDU input processed by the frontend FMC logic
- Available offline via PWA

## CONTROL Mode

CONTROL mode uses the backend FMC engine as the display authority:

1. Start the bridge server: `npm run server` (WebSocket on :8080)
2. Open the app and connect via the connection diagnostics panel
3. CDU keypresses are sent as `fmc.input` over WebSocket
4. Server computes display state and broadcasts `fmc.display` back
5. Frontend renders the server-authoritative display

### Connection State Machine

- Server sends a heartbeat every 5 seconds
- Frontend tracks latency and session uptime in diagnostics
- `connectionStatus` is stored in Zustand (single source of truth)
- Reconnection is handled automatically

## MSFS / PMDG Integration

The PMDG 737 adapter connects to MSFS via SimConnect:

- SimConnect connection and aircraft state polling are implemented
- PMDG key-event mapping is implemented
- **Live round-trip validation** (keypress → PMDG CDU → display readback) requires Windows + MSFS + PMDG and is not proven by automated tests

Tracked in `docs/MSFS_LIVE_VALIDATION.md`.

## FBW A320 Adapter

- Aircraft state polling is scaffolded
- MCDU display readback and key I/O are mock-only
- The connection diagnostics UI explicitly states this limitation

## MockSimConnectAdapter

A CI-safe `MockSimConnectAdapter` allows CONTROL-mode integration tests without requiring MSFS. Used in automated test coverage for WebSocket mock-adapter tests.