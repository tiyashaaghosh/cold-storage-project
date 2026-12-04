# Cold Storage Energy & Temperature Trade-Off Dashboard

## Files
- `cold_storage_dashboard.html`: self-contained interactive dashboard with embedded simulated sample data.
- `cold_storage_operational_data.csv`: editable source dataset (4 rooms, 14 days, hourly records).

## Run
1. Keep the HTML and CSV files together.
2. Open `cold_storage_dashboard.html` in Chrome, Safari, or Edge.
3. The dashboard opens with simulated sample data already loaded.
4. Use **Upload CSV** to load the supplied CSV or another file with the same column structure.
5. Use the room, temperature-state, and date filters to investigate the data.
6. Use **Export cleaned CSV** to download deduplicated, standardized records.

## Data notes
- The sample is simulated for academic demonstration, not real facility telemetry.
- Missing temperature, energy, and door-duration values are intentionally included.
- A few duplicate room/timestamp records and inconsistent room labels are intentionally included for data-quality inspection.
- Room thresholds are configurable in the `LIMITS` object in the HTML file:
  - R01: -22 to -16 °C
  - R02: -24 to -18 °C
  - R03: 2 to 5 °C
  - R04: 2 to 6 °C
- Duplicate records are identified by `room_id + timestamp`; unknown room IDs and invalid timestamps are excluded from analysis.
- Missing measurements are not silently imputed.
- The dashboard's alerts are rule-based investigation flags, not causal diagnoses.

## Limitations
This is a front-end academic prototype. Data is processed in the browser and is not persisted to a server/database. The current dashboard visualizes overall temperature trend and room-wise energy totals; it can be extended with more detailed room/time comparisons and maintenance-event analysis.
