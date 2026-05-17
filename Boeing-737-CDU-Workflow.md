# Boeing 737 CDU Workflow

Primary trainer flow:

```
IDENT → POS INIT → RTE → DEP/ARR → LEGS → PERF INIT → THRUST LIM → TAKEOFF REF → EXEC
```

## Step-by-Step

1. **IDENT** → LSK1 (POS INIT)
2. **POS INIT** → Enter REF AIRPORT (ICAO), GATE → LSK5 (RTE)
3. **RTE page 1** → ORIGIN (ICAO), DEST (ICAO), FLT NO, CO ROUTE → NEXT → page 2
4. **RTE page 2** → Enter ROUTE (parsed into waypoints) → LSK6 (LEGS)
5. **LEGS** → Browse waypoints, edit constraints, delete with DEL mode → DEP/ARR
6. **DEP/ARR** → DEP page: SID (LSK2), RUNWAY (LSK3) → LSK6 → ARR page: STAR (LSK2), APPR (LSK3) → LSK6 → PERF INIT
7. **PERF INIT** → CRZ ALT, COST INDEX, ZFW, RESERVES → LSK5 (THRUST LIM)
8. **THRUST LIM** → TO/TO1/TO2 modes, SEL OAT (LSK2) → LSK6 (TAKEOFF REF)
9. **TAKEOFF REF** → RUNWAY, TO MODE, V1/VR/V2 (cross-field validated), TRIM, OAT, WIND, QNH → EXEC

## Additional Pages

- **CLB, CRZ, DES**: Wind and ISA deviation entry, trainer VNAV cues
- **HOLD**: Enter fix, inbound course, leg time/distance, direction → EXEC to commit
- **FIX**: Reference fix with radial/distance overlays on ND
- **DIR INTC**: Direct-to waypoint entry
- **N1 LIMIT**: TO/TO1/TO2 mode N1 percentage display
- **PROGRESS**: Live LNAV/VNAV/performance-derived DTG for TO/NEXT/DEST

## Physical Keyboard LSK Access

| Key | Action |
|-----|--------|
| F1–F6 | Left LSK 1–6 |
| F7–F12 | Right LSK 1–6 |
| Shift+F1–F6 | Alternate right LSK 1–6 |

## Supported Foundations

Route entry, procedure selection, LEGS review, V-speed validation, thrust-limit selection, HOLD staging, FIX overlays, DIR INTC, and PROGRESS/LNAV/VNAV trainer cues. Remaining workflow work focuses on EXEC-staged LEGS edits, explicit CLR/DEL cancellation, stronger discontinuity blocking, and full frontend/backend parity for all input sequences.