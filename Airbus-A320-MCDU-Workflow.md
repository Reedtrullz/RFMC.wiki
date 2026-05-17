# Airbus A320 MCDU Workflow

Airbus A320 MCDU support is secondary scope behind Boeing 737. Pages are scoped per `docs/SCOPE.md`.

## Primary Trainer Flow

```
INIT A → INIT B → F-PLN → DEP/ARR → PERF TAKEOFF → EXEC
```

## Page Coverage

| Page | Status |
|------|--------|
| INIT A/B | Functional: FROM/TO, CRZ FL, ALTN, FLT NBR, BLOCK |
| F-PLN | Display + basic route entry |
| DEP/ARR | SID, RUNWAY, STAR, APPR selection |
| PERF TAKEOFF | FLAPS, FLEX, V-speeds, CG entry |
| PROG | LNAV/performance-derived origin/dest, DTG, EFOB |
| FUEL PRED | Route-based extra fuel, min dest fuel, altn fuel |
| PERF APPR | Display-only trainer placeholder |
| RAD NAV | Display-only trainer placeholder |
| SEC F-PLN | Display-only trainer placeholder |
| DATA INDEX | Display-only trainer placeholder |
| MCDU MENU | Navigation to aircraft pages |

## Scope Boundaries

- Airbus uses managed/selected terminology and FCU presentation.
- Display-only pages (PERF APPR, FUEL PRED, SEC F-PLN, RAD NAV, DATA INDEX) render but several fields are static or non-interactive.
- Boeing label leakage must be avoided; Airbus pages use Airbus-specific language.
- Airbus secondary pages become functional only when their data entry and backend behavior are fully implemented.

See `docs/SCOPE.md` for the complete Airbus page status table.