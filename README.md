# HSB Reserve App v52

Changes from v51:
- HSB start and finish selectors now use whole-hour values only.
- Any previously saved 15-minute HSB value is normalised to the corresponding whole hour when loaded.
- All FDP, BLR, Scheme/OM A, FlightAware and Global Ops explanation logic is unchanged.

Deployment: replace `src/index.js` and `src/index.mjs` in the existing Worker repository. Other files do not need replacing.
