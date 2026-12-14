# HSB Reserve App v51

Changes from v50:
- Reworks the per-flight explanation page around a ready-to-read **What to say to Global Ops** script.
- The script identifies the actual limiting rule rather than assuming BLR is always the reason.
- BLR cases use industrial/Bidline wording; Scheme/OM A cases use Scheme FDP wording.
- Adds a short, auditable maths proof beneath the script.
- Keeps the compact inline FDP summary and all existing flight/HSB calculations unchanged.

Deployment: replace `src/index.js` and `src/index.mjs` in the existing Worker repository. Other files do not need replacing.
