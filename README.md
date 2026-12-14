# HSB Reserve App v49

Changes from v48:
- Keeps the inline Call-by/FDP panel compact.
- Adds **Full BLR calculation →** beneath the inline summary.
- Opens a dedicated per-flight calculation page showing the limiting rule, exact BLR references, Scheme comparison, HSB limits and worked arithmetic.
- The full page includes Print / Share and Close controls.
- No FDP, BLR, HSB, FlightAware, cache, or persistence calculation logic has changed from v48.

Deployment: replace `src/index.js` and `src/index.mjs` in the existing Worker repository. Other files do not need replacing.
