# Durham Locker Check

Live dashboard for the OPERATNS 898 Team 4 role play "Green Light for Green Lockers?" (parcel lockers vs. doorstep delivery in Durham).

It shows CO₂ per parcel for doorstep delivery vs. an Amazon locker in eight Durham cases and lets you change the inputs live (distance, car share, trips made only for the parcel, errand detour, parcels per pickup, gas vs. electric van and car, average vs. marginal van saving). The formulas and inputs are those of Model_v18.xlsx (tabs Inputs, Measured distances, Current network, New placements, Tests).

## Publish on GitHub Pages

1. Create a public repository, e.g. `durham-locker-check`.
2. Upload `index.html` and this `README.md` to the repository root (Add file > Upload files > Commit).
3. Settings > Pages > Build and deployment > Source: "Deploy from a branch", Branch: `main`, folder `/ (root)` > Save.
4. After a minute the dashboard is live at `https://<your-username>.github.io/durham-locker-check/`.

To update numbers later, edit the `CASES`, `AREAS` and constants at the top of the script in `index.html` and commit; Pages redeploys automatically.

## One-click moments for the role play ("Green Light for Green Lockers?")

- Scene 5: `#scene-5` (south Durham, gas van; class car share via show of hands)
- Scene 6: `#scene-6` (electric van)
- Scene 7: `#scene-7` (workplace pilot, Duke garage)
- Scene 8 site results: `#site-dorms`, `#site-gas`, `#site-garages`

Append the anchor to the site URL to open a preset directly.
