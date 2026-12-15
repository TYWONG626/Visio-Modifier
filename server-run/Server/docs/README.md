# Documentation folder

Everything here is for **reviewers and operators** who need to understand buckets, Visio extraction, and migration rules — not day-to-day run commands (those are in the tool root [README.md](../README.md)).

## What to read first

| If you want… | Open |
|--------------|------|
| Full pipeline logic (glossary, steps 01–05, Cisco→Huawei gates) | [Visio_document.md](./Visio_document.md) |
| How to run steps, data prep, CLI flags | [../README.md](../README.md) |
| One diagram for “how does 03 pick a bucket?” | [Visio_document.md §5](./Visio_document.md) + `logic_charts/03_alignment_to_story_combined.png` |

**Suggested path (~45 min):** [Visio_document.md](./Visio_document.md) sections 1 → 2 → your step (3, 4, or 5) → §9 chart index.

## Folder layout

```
docs/
  README.md              ← this file
  Visio_document.md      ← main technical guide
  logic_charts/
    *.mmd                ← Mermaid source (edit these)
    *.png                ← white-background figures (linked from the guide)
    render_logic_charts.py
```

There is **one** copy of each chart PNG: inside `logic_charts/`. The old duplicate folder `Fast_docs_white_png/` was removed.

### Special chart: `03_bucket_all_cases.png`

Generated from `03_bucket_all_cases.mmd`. It follows `apply_story` in `lib/story_03.py`.

## Regenerate flowcharts

From the tool root (network required — uses [kroki.io](https://kroki.io)):

```powershell
cd C:\path\to\the-folder-with-run_full_pipeline.py
python docs\logic_charts\render_logic_charts.py
```

Each `logic_charts/*.mmd` is rendered to a matching `.png` in the same folder.

## Code map (quick)

| Step | Main code |
|------|-----------|
| 01 | `scripts/01_build_ap_source_catalog.py`, `scripts/common.py` |
| 02a | `lib/visio_extract_core.py` |
| 02b | `lib/visio_vendor_core.py` |
| 03 | `lib/compare_core.py`, `lib/align_worklist.py`, `lib/story_03.py` |
| 04 | `lib/visio_fix_03.py`, `lib/apply_visio_core.py` |
| 05 | `scripts/05_visio_followup_report.py` |

Recent 02a/03 extras documented in [Visio_document.md](./Visio_document.md): `ap_icon`, `visio_layout`, connector evidence on 02a Links; layout review bucket in 03; single `visio_ip` on compare output.

## Flowchart coverage (honest checklist)

| Area | Charts | Gaps |
|------|--------|------|
| Steps 01, 02b, 04, 05 | Yes | Step **04** reads the 03 workbook, copies shape ids from the 02a Links sheet, and does not pair again. Step **05** uses the 02a inventory and the 04 edit log when that inventory is on disk, and reads the drawings only when the 02a file is missing. Collection-day colors stay prose in §5.0 |
| 02a port, icon, same-page IP, Links export, site-only IP passes | `02a_visio_link` | The chart is one page. The site-only passes are the `SITE` node; the full list is Visio_document §4.1.1 |
| 02a connector evidence | `02a_visio_link` (`CONN` node) | “Arrow may upgrade weak port” detail is in §4.1 text only |
| 03 pairing | `03_pairing` | Rank order is LLDP, then up, then drawing vendor, then lifecycle-clean, then name score |
| 03 `alignment_bucket` | `03_alignment_bucket`, `_paired`, `_unpaired` | A missing icon is a suffix on `bucket`. It is not an alignment class. `VISIO_GLUE_REVIEW` is the soft branch only |
| 03 story / human `bucket` | `03_story_bucket`, `03_alignment_to_story_combined` | Migration wins in Part A — see `03_cisco_huawei_migration` |
| All bucket labels at once | `03_bucket_all_cases` | Generated from `03_bucket_all_cases.mmd` in the same order as `apply_story` |
| 03 compare columns | — | Dropping extra Visio IP columns → **prose only**, no chart |

**PNG sync:** After any `.mmd` edit, run `python docs/logic_charts/render_logic_charts.py`.