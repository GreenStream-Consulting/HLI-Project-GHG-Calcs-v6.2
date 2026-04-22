# HLI Project GHG Calcs v6.2 (Render Web App)

This is a Render-ready web app for processing HLI project data workbooks and generating a GHG-ready Excel output.

## What v6.2 changes
- Fixes the road-routing bug so valid OSRM road routes are no longer overridden by a crude great-circle multiplier.
- Expands the rail corridor graph and hub coverage for stronger national rail estimates.
- Removes inflated rail last-mile penalties when an endpoint is already at or near a hub.
- Increases the generic modeled sea fallback factor for more realistic maritime distances when `searoute` is unavailable.
- Tightens Atlantic ICW snapping for inland-water estimates to reduce false corridor matches.
- Adds a Nominatim request delay to reduce geocoding rate-limit failures.

## Current estimation hierarchy
- **Road:** OSRM route API first, then calibrated modeled fallback.
- **Rail:** expanded corridor / hub logic first, then road-proxy modeled logic, then fallback.
- **Sea:** port proxy logic and maritime route package where available, then modeled fallback.
- **Inland Water:** ICW corridor logic where applicable, then modeled fallback.

## Deploy on Render
1. Create a new GitHub repo.
2. Upload all files in this folder except `__pycache__`.
3. In Render, create a new Blueprint or Web Service from the repo.
4. Render will read `render.yaml` automatically.
5. Open the deployed URL and use the web app.

## Notes
- The template workbook is expected to contain a sheet named `Project Data and GHG Calcs`.
- The output workbook formulas continue to use default vehicle types or industry averages where needed.
- Review rows marked with fallback methods or `Check Required` before final use.


## What v6.2 changes
- Removes the `Check Required` path so every row receives a sane, defensible estimate.
- Improves location recognition for smaller cities near major hubs.
- Adds stronger sanity overrides so inflated fallback estimates are replaced before output.
- Keeps QA output simple: `Pass` or `Fallback Used`.
