# DS 2002 Midterm Project — Walmart Hurricane Demand Analysis

## How to Run
This notebook is built for Google Colab and runs entirely in the cloud. It automatically retrieves all necessary Walmart transaction CSVs and the SQLite inventory database directly from this repository, so no local data downloads are required.

1. Open the provided Google Colab notebook link.
2. Sign in to a Google account if prompted.
3. In the top menu bar, select **Runtime > Restart session and run all**.
4. Allow the notebook to execute sequentially. It will run the ETL and cleaning steps, fetch and join the Open-Meteo weather API data (with a built-in fallback), generate the visualizations for Q1–Q5, and output the final recommendation.

---

## Project Reflection

### 1. Hardest Data & Engineering Challenges
The most time-consuming part of this project was cleaning the raw data without silently distorting the totals. The product catalog and transaction logs had 45 distinct SKUs across 63 product name variants (for example, Strawberry Pop-Tarts was split across 4 different SKUs), mixed timestamp formats that required explicit `America/New_York` timezone localization to align with the Open-Meteo API, and inconsistent store IDs (`FL239`, `FL_287`). Adding explicit assertions—like verifying that total deduped units stayed identical before and after SKU consolidation—was essential to prove our cleaning didn't drop or double-count sales.

### 2. Where Our Initial Assumptions Were Wrong
Two of our initial hypotheses did not hold up once we checked the exact numbers:
* **Geography (Q4):** We expected stores closest to the storm track to surge much earlier and harder than peripheral stores. Instead, the surge was statewide and largely uniform—every region peaked on September 24–25, with most stores between +200% and +245% above baseline. Even in the same region (Central), `FL-302` surged +245.2% while `FL-239` surged +178.5%, and Tallahassee (`FL-619`, closest to landfall) came in at +243.3%, right in line with the rest of the state.
* **Board Games (Q5):** Testing the +250% board game claim directly showed a real, inventory-backed surge, but a smaller one than claimed (+198.4%, from 101.2 to 302.0 units/day). Checking the SQLite `inventory_levels` table confirmed stock genuinely depleted ahead of landfall, which pushed us toward recommending a modest buffer rather than over-allocating truck space.

### 3. Key Limitations & Caveats
* **Small sample size:** Our weather correlation (peaking at `r = 0.82` at a 2-day lag) is based on only `n = 30` days from a single hurricane, so it shows an anticipatory pattern rather than proving causation.
* **Weather proxy:** Using Orlando as a single-point weather proxy in Q3 smooths over local timing and wind-speed differences across Florida.
* **Source reconciliation:** Cross-checking POS transactions against SQLite `daily_sales_summary` revealed minor discrepancies (e.g., a 55.11 mean absolute unit difference in Entertainment), likely from unparseable timestamps or reporting cutoffs between systems.

### 4. What We Would Do Differently Next Time
* **Check for dropped entities early:** Tallahassee (`FL-619`) was initially dropped from our Q4 weather loop because its latitude and longitude were missing in `store_locations.csv`. Auditing missing keys before running API loops would have caught that immediately.
* **Verify every claim against printed output:** On our first pass, a few written takeaways drifted from our actual tables (such as overstating Toilet Paper's SKU count or claiming a sharp coastal-vs.-inland split in Q4). Next time, we would treat every number in the write-up like a test case tied directly to a printed cell output.
* **Keep the notebook submission-ready:** Removing draft/test cells and running **Restart and Run All** before every push prevents leftover scratch work from cluttering the final deliverable.
