# Kshetra data pack (built Dec 1, 2026)

Rebuild: `sh build/run_all.sh` (01_real.py, 01b_names.py, 02_synthetic.py; seed 42, reproducible).
Window shown in the dashboard: Apr 2019 to Mar 2023. Apr 2018 to Mar 2019 is kept only as the base for same-period-last-year.
Values in ₹ lakh unless the column says `_rs`. Months are `YYYY-MM`.

| File | What | Real or synthetic |
| --- | --- | --- |
| stores.csv | 25 DMart stores = 25 catchments: lat/lng, tier, ring radius, population, households, GT outlets on Google, affluence, SO/SSM/BAE (fictional names), DMart opening month, area, catchment label | Real (Hosur and Shoolagiri population/GT outlets estimated) |
| skus.csv | Fictional SKU code, name, brand, category, pack, channels | Real SKUs renamed + 12 GT-only small packs |
| mt_dmart.csv | DMart store x SKU x month value and units | Real, values untouched |
| cat_share.csv | Our sales vs category sales by store x category x month | Real |
| mt_other.csv | More, Star Bazaar, Reliance Smart, Vishal Mega Mart, Metro in selected catchments | Synthetic, follows real DMart like-for-like shape |
| accounts.csv | Other MT store list with location and opening month | Synthetic |
| gt_outlets.csv | 3,855 GT outlets we serve: name, location, class, beat, day, DSR | Synthetic |
| gt_outlet_month.csv | GT outlet x month value in ₹ | Synthetic |
| gt_sku_month.csv | GT catchment x SKU x month value and units | Synthetic |
| field_team_gt.csv | 29 distributor salesmen and their SSM/SO | Synthetic |
| ecom.csv | Swiggy Instamart (Aug 2020), Zepto (Nov 2021), Blinkit (Jan 2022) by catchment x SKU x month | Synthetic |
| dark_stores.csv | Quick commerce store points per app per catchment | Synthetic |

Not shipped: ../private/sku_map_real.csv (real article to fictional code). Lighting categories dropped.
Dashboard rule: YoY for a store, account or platform in its first 12 months shows "New", not a %.
