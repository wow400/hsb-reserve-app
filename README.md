# HSB Reserve App v43

Cloudflare Worker app. Upload both `src/index.js` and `src/index.mjs` to the repository `src` folder.

## v43 changes
- Fixes stale A380 report times caused by a hard-coded old schedule table.
- Report is now always calculated from the current pasted FICO planned departure time (PTD) minus 90 minutes.
- `2hrs b4 Report`, BLR/Scheme crew limits, FDP detail and `Call by` all therefore follow the current FICO schedule.
- FlightAware estimated/revised departure times remain live-status information only and do not move the rostered report.
- All v42 Select-all and v41 live-refresh feedback behaviour remains unchanged.
