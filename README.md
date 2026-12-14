# HSB Reserve App v53

Changes from v51:
- HSB start and finish selectors now use whole-hour values only.
- Any previously saved 15-minute HSB value is normalised to the corresponding whole hour when loaded.
- All FDP, BLR, Scheme/OM A, FlightAware and Global Ops explanation logic is unchanged.

Deployment: replace `src/index.js` and `src/index.mjs` in the existing Worker repository. Other files do not need replacing.


## v53
- HSB start and finish selectors remain hourly only.
- Changing HSB start automatically sets HSB finish to start + 8 hours.
- HSB finish remains independently editable afterwards.
