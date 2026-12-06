# Durham Locker Check

Interactive dashboard for OPERATNS 898 Team 4, "Parcel lockers in the US: greener than doorstep delivery?" (team report v20, Excel Model_v18).

It shows CO₂ per parcel for doorstep delivery vs. an Amazon locker in eight Durham cases and lets you change the inputs live (distance, car share, trips made only for the parcel, errand detour, parcels per pickup, gas vs. electric van and car, average vs. marginal van saving). The formulas and inputs are those of Model_v18.xlsx (tabs Inputs, Measured distances, Current network, New placements, Tests).

## Publish on GitHub Pages

1. Create a public repository, e.g. `durham-locker-check`.
2. Upload `index.html` and this `README.md` to the repository root (Add file > Upload files > Commit).
3. Settings > Pages > Build and deployment > Source: "Deploy from a branch", Branch: `main`, folder `/ (root)` > Save.
4. After a minute the dashboard is live at `https://<your-username>.github.io/durham-locker-check/`.

To update numbers later, edit the `CASES`, `AREAS` and constants at the top of the script in `index.html` and commit; Pages redeploys automatically.
