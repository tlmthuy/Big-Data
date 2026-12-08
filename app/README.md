# Session-Based Recommendation Demo

React + Vite demo for session-based next-item recommendation.

**Hosted demo:** https://demo-big-data.onrender.com/

**Status:** final demo, synced on 28/11/2026. The app replays saved outputs from
the official TV2 release `tv2-20261124`. It does **not** run live inference.

## What the demo shows

The app has three views. Each view has its own URL hash, so links and the
back button work.

| View | Hash | Content |
| --- | --- | --- |
| Recommendations | `#recommendation` | Real E1 test predictions for **Popularity, GRU and XLNet** (10% subset, test partition 7). Shows 30 of the 1,337 test sessions. |
| Dataset | `#dataset` | Population, cleaning, subsets, 5V, splits, pipeline and caveats. |
| Experiments | `#experiments/e1` … `#experiments/e5` | Official E1–E5 results from release `tv2-20261124`. |

Presenter mode: use the toggle in the header, or open `?present=1`.

### How the 30 sessions are chosen

Sessions are ordered by the SHA-256 of `"1:<user_session>"` (seed 1), and the
first 30 are kept. The same 30 sessions are used for all three models. The rule
uses only the session ID, so the selection does not depend on whether a model
hits or misses.

## Display protocol

- The history is the session **prefix** after the target is removed.
- The actual next item is always shown in a separate card, even when it is
  outside the Top-20. The page states "Hit — ranked N of 20" or a miss.
- Changing model keeps the selected session, subset, split and candidate
  catalog unchanged (63,398 items, same catalog SHA-256 for all three runs).
- Product IDs are shown as original IDs. Product cards show brand, category
  and price from `product-info.json`. Product names are not available.
- Items that already appear in the history are **not** removed from the
  recommendations, because a returning item can be a valid target (`A → B → A`).
- Per-item scores were not exported, so there is no Score column.
- The E1 strip below the list shows the official full-test result
  (1,337 sessions). It is not recomputed on the 30-session sample.

## Data files (`public/`)

| File | Content |
| --- | --- |
| `demo-data.json` | Real E1 predictions: 3 runs (`e1-popularity-010`, `e1-gru-010`, `e1-xlnet-010`), 30 sessions each, with run IDs and checksums. |
| `official-results.json` | E1–E5 results from release `tv2-20261124`, confirmed by TV2. |
| `dataset-overview.json` | Dataset and subset statistics for the Dataset view. |
| `product-info.json` | Brand, category and price for the products shown. |
| `sample-predictions.csv` | The same predictions in CSV form. |

Every number on screen comes from these files. The app does not compute
metrics itself.

## Run locally

```bash
cd app
npm install
npm run dev        # start Vite and open the printed URL
npm run build      # production build
npm test           # unit tests
npm run test:e2e   # browser checks (Playwright)
```

## Rebuilding the data

The scripts in `scripts/` read the team repo and a local `../tv4-real-bundle/`
folder, then write the JSON files in `public/`.

- `../tv4-real-bundle/` holds the delivered real E1 predictions and catalog.
  It stays **outside Git** and must never be committed.
- `export_demo_data.py` verifies each run's catalog by SHA-256 and maps
  prefix, target and Top-20 to original product IDs. It keeps the ranking
  order exactly as delivered.
- Never replace real predictions with toy data.

See [docs/DEMO_DAY.md](docs/DEMO_DAY.md) and [docs/SYNC.md](docs/SYNC.md) for
the full steps.

## Toy samples

The files in [samples/](samples/README.md) are **toy format examples**, not
benchmark results. They are kept only to document the output format.

## Related documents

- [docs/DEMO_DAY.md](docs/DEMO_DAY.md): checklist and live walkthrough
- [docs/DEMO_SCRIPT.md](docs/DEMO_SCRIPT.md): presentation script
- [output_contract.md](output_contract.md) and [docs/data_contract.md](docs/data_contract.md): data formats
- [TODO.md](TODO.md): open items
