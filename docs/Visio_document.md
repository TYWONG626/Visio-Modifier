# AP catalog vs Visio

Last updated: 2026-12-18

Compare Cisco DNAC, Huawei NCE, and LLDP with Visio drawings on one server PC, then write the text you select. Phase 1 (01–03) reports differences only. Phase 2 (04–05) edits drawings.

Clients call `http://<pc-name>:8000/route/...`. Use the `Other PCs` URL printed when uvicorn starts. `GET /docs` redirects to `/route/docs`. Do not put the Wi-Fi address in the URL. Both PCs must be on the same network. Drawing styles outside the current site set can mismatch — see [Limits](#limits).

**Not in scope:** general Visio editing; LLDP JSON conversion on the server; drawing edits in phase 1; a guarantee on a brand-new drawing style.

## Resources

| Method | Path | Use |
|--------|------|-----|
| GET | `/route` | Health check. No API key. |
| POST | `/route/run-to-compare` | Start phase 1. Returns `job_id`. |
| GET | `/route/jobs` | List jobs on this server process. |
| GET | `/route/jobs/{job_id}` | Status: `queued`, `running`, `done`, `failed`. |
| GET | `/route/jobs/{job_id}/progress` | Latest step and `done` / `total`. |
| GET | `/route/jobs/{job_id}/log` | Text log. Default last 80 lines. |
| GET | `/route/jobs/{job_id}/download` | Zip. Only when `status` is `done`. |
| POST | `/route/apply-edits` | Start phase 2 from a finished compare job. |
| DELETE | `/route/jobs/{job_id}` | Drop the job. See [Keep and delete](#keep-and-delete). |

![Two-phase call sequence](logic_charts/02_api_calls.png)

Docs page: **Authorize** → **Try it out** → **Execute**. Copy `job_id` from the 202 body. Follow `poll` / `download` / `next` in that body. When phase 1 is `done`, open the 03 workbook before `apply-edits`.

| Code | Meaning |
|------|---------|
| 202 | Job accepted. Body has `job_id`, `poll`, `download`, and often `next`. |
| 200 | Status, progress, log, list, or delete. |
| 400 | Bad `categories`, or `keep_for` / `keep_unit` do not match. |
| 401 | Missing or wrong `X-API-Key`. |
| 404 | Unknown `job_id`. |
| 409 | Download before `done`, or apply against a compare job that is missing, still running, or not phase `compare`. |
| 500 | Server was started with no `API_KEY`. |

### Auth

| Item | Value |
|------|--------|
| Header | `X-API-Key: <token>` |
| Create token | `python -c "import secrets; print(secrets.token_urlsafe(32))"` on the server |
| Set on server | `$env:API_KEY="…"` before uvicorn |
| Docs UI | **Authorize** once; the key is sent on later Try it out calls |
| 401 | Key missing or wrong |
| 500 | uvicorn started with no `API_KEY` |

`GET /route` does not need the header. Every other path does.

## Inputs

| Source | Download | Recognized name |
|--------|----------|-----------------|
| DNAC | Device export, CSV or Excel | Starts with `Devices`, or contains `dnac` |
| NCE | AP export, CSV or Excel | Contains `deviceinfo` |
| LLDP | Job JSON | Contains `lldp` or `job` |
| Visio | Site drawings | Zip named `visio.zip`, files inside are `.vsdx` |

Put those four in `server-run\client\inputs` (or `inputs\inbox`). `prepare_inputs.py` converts the LLDP JSON to Excel, glues switch ports onto the NCE export, and writes `inputs\by_date\YYYY-MM-DD\DNAC|NCE|LLDP\`. Upload the dated Excel files, not the raw JSON.

If the zip contains more than one folder named `Visio D-M-YYYY`, only the newest date is read. A zip that is one bundle, or a flat set of site folders, is read as that set. Folder or file names `old`, `archive`, `backup`, `decom`, or `discom` are skipped.

| Client step | Command or action |
|-------------|-------------------|
| 1. Drop the four sources | Files under `client\inputs` |
| 2. Convert `.vsd` | `python convert_vsd_to_vsdx.py --folder "…" --overwrite` from `server-run\server` |
| 3. Date and glue exports | `python prepare_inputs.py` from `server-run\client` |
| 4. Open the API page | `http://<pc-name>:8000/route/docs` → Authorize → upload |

## Outputs

Phase 1 returns five files and does not change a drawing.

| File | What you use it for |
|------|---------------------|
| `01_AP_Source_Catalog.xlsx` | One row per AP from DNAC, NCE, and LLDP |
| `02a_Visio_Inventory.xlsx` | Name, port, and IP read from Visio |
| `02b_Visio_AP_Vendor.xlsx` | Cisco or Huawei taken from the drawing |
| `03_Catalog_vs_Visio_Compare.xlsx` | The review file. Read this before phase 2 |
| `source_manifest.json` | Which file and which day each source used |

Phase 2 adds `04_Visio_Update_Actions.xlsx` and `05_Visio_Followup_Report.xlsx`, plus only the `.vsdx` files step 04 changed. Unchanged drawings stay in your original zip. The server keeps `Name__OLD_<stamp>.vsdx` beside each edit; that backup is not in the zip.

**Phase 1 zip**

```text
pipeline_results_<job_id>.zip
└── Results/
    ├── 01_AP_Source_Catalog.xlsx
    ├── 02a_Visio_Inventory.xlsx
    ├── 02b_Visio_AP_Vendor.xlsx
    ├── 03_Catalog_vs_Visio_Compare.xlsx
    └── source_manifest.json
```

**Phase 2 zip**

```text
pipeline_results_<job_id>.zip
├── Results/
│   ├── (phase 1 files, still present)
│   ├── 04_Visio_Update_Actions.xlsx
│   └── 05_Visio_Followup_Report.xlsx
└── drawings/
    └── <site>/…/*.vsdx    ← edited files only
```

### 03 review checklist

| Column / field | Good look | When to hold apply |
|----------------|-----------|--------------------|
| AP name (catalog vs Visio) | Same AP, or only `_` / `-` path-separator difference | Names clearly different devices |
| Visio IP | Matches the label next to that AP on the page | IP belongs to a neighbor AP |
| Visio port | Matches the interface under that AP | Port glued across a long arrow to another AP |
| Story / bucket | Matches what you see on the drawing | “Finished” or aligned while the page is wrong |
| Site folder | Campus you meant to edit | Wrong campus mixed into the pair |

If one campus looks wrong, use `site` or `exclude` on apply-edits, or fix the drawing and run compare again.

![What you send and what comes back](logic_charts/00_inputs_outputs.png)

## Server PC

One computer hosts the API. In `server-run\server`:

```powershell
pip install -r requirements.txt
python -c "import secrets; print(secrets.token_urlsafe(32))"
$env:API_KEY="paste-the-string-here"
python -m uvicorn api.main:app --host 0.0.0.0 --port 8000
```

Leave the window open. This PC: [http://127.0.0.1:8000/route/docs](http://127.0.0.1:8000/route/docs). Other PCs: the `Other PCs` URL from that window. Restarting uvicorn clears the in-memory job list; old `job_id` values return 404.

![Two PCs](logic_charts/01_setup.png)

## Client PC

1. Copy the DNAC export, NCE export, LLDP JSON, and drawings into `server-run\client\inputs`.
2. Convert `.vsd` to `.vsdx` before you zip. From `server-run\server` (Aspose license next to the script, or Visio installed):

```powershell
python convert_vsd_to_vsdx.py --folder "path\to\the drawings" --overwrite
```

A `.vsd` can still be read. The blank-icon check is unreliable on `.vsd`. After conversion, zip the `.vsdx` tree as `visio.zip`.

3. In `server-run\client`:

```powershell
python prepare_inputs.py
```

A second run the same day replaces that day's file. If you drop only one source, the other two stay on their older days. Mixed days are normal.

4. Open the `Other PCs` URL, authorize, and upload `visio.zip` plus the three dated Excel files from `inputs\by_date`.

Optional script (server already running; do not print the key into a shared log):

```powershell
pip install requests
python call_api.py --address http://<pc-name>:8000 --key YOUR_KEY
```

## POST /route/run-to-compare

Starts steps 01–03. Multipart form.

| Field | Required | Value |
|-------|----------|--------|
| `visio` | Yes | Zip of `.vsdx` |
| `dnac` | Yes | DNAC CSV or Excel |
| `nce` | Yes | NCE CSV or Excel. Prefer the glued file from `prepare_inputs.py` |
| `lldp` | Yes | LLDP neighbors Excel, not the JSON |
| `soft` | No | Blank or `true` (default). `false` turns soft pairing off |
| `allow_mixed` | No | Blank or `true` (default). `false` requires DNAC, NCE, and LLDP on the same day |
| `keep_for` | No | Whole number. Blank keeps server files until DELETE |
| `keep_unit` | With `keep_for` | `days` or `hours`. Not minutes |

**202** — follow `poll`, then `download`. `next` points at apply-edits after you review 03.

```json
{
  "job_id": "abc123def456",
  "phase": "compare",
  "status": "queued",
  "message": "Phase 1 (01→03) started. …",
  "poll": "/route/jobs/abc123def456",
  "download": "/route/jobs/abc123def456/download",
  "next": "POST /route/apply-edits  ({\"compare_job_id\": \"abc123def456\", ...})"
}
```

`curl.exe` example (Windows; replace paths and key):

```powershell
curl.exe -X POST "http://<pc-name>:8000/route/run-to-compare" `
  -H "X-API-Key: YOUR_KEY" `
  -F "visio=@visio.zip" `
  -F "dnac=@Devices-12-03-2026.csv" `
  -F "nce=@NCE_AP_with_LLDP.xlsx" `
  -F "lldp=@LLDP_job_217.xlsx"
```

## Watch a job

### GET /route/jobs/{job_id}

**200** when the compare job has finished:

```json
{
  "job_id": "abc123def456",
  "phase": "compare",
  "parent_job_id": null,
  "status": "done",
  "error": "",
  "result_zip": "pipeline_results.zip",
  "log_lines": 420,
  "progress": "03 exclusive 1:1 assignment",
  "progress_event": {
    "step": "03",
    "message": "scoring",
    "done": 1800,
    "total": 1800
  }
}
```

### GET /route/jobs/{job_id}/progress

Short poll. `progress_event` is `null` until the first `PROGRESS` line.

```json
{
  "job_id": "abc123def456",
  "phase": "compare",
  "status": "running",
  "progress_event": {
    "step": "02a",
    "message": "02a reading Visio drawings",
    "done": 40,
    "total": 120
  },
  "last_log": "02a reading 120 drawing(s) with 8 worker(s)"
}
```

`last_log` can still name one AP while accuracy, sheets, or Excel save continue. `status` stays `running` until the process exits. Download only after `done`. Large sets spend a long time on 02a, 03, and 04; a quiet log is usually still working.

### GET /route/jobs/{job_id}/log

Plain text. `tail` defaults to 80; `tail=0` returns the full log.

```text
01 catalog built — 2100 rows
02a reading 120 drawing(s) with 8 worker(s)
03 matching catalog to Visio
03 exclusive 1:1 assignment
```

### GET /route/jobs/{job_id}/download

Returns `pipeline_results_{job_id}.zip`. **409** while status is not `done`.

### GET /route/jobs

Lists every job still held by this process (same fields as the status summary).

## POST /route/apply-edits

Starts steps 04–05 on the compare job's files.

| Field | Required | Value |
|-------|----------|--------|
| `compare_job_id` | Yes | `job_id` from phase 1 |
| `categories` | No | Blank or `all`: name, IP, port, and path separators. Or `ap_name`, `ap_ip`, `ap_port`, `path_separators` |
| `site` | No | Repeat to limit site folders. Empty = every site |
| `exclude` | No | Repeat to skip site folders |
| `soft` | No | Same as phase 1. Blank keeps soft apply on |
| `allow_mixed` | No | Same as phase 1 |
| `keep_for`, `keep_unit` | No | Same rule as phase 1 |

**202**

```json
{
  "job_id": "fed987cba654",
  "phase": "apply",
  "parent_job_id": "abc123def456",
  "status": "queued",
  "poll": "/route/jobs/fed987cba654",
  "download": "/route/jobs/fed987cba654/download"
}
```

Poll and download the **new** `job_id`. **409** if `compare_job_id` is unknown, still running, failed, or not a compare job.

```powershell
curl.exe -X POST "http://<pc-name>:8000/route/apply-edits" `
  -H "X-API-Key: YOUR_KEY" `
  -F "compare_job_id=abc123def456" `
  -F "categories=ap_ip,ap_port" `
  -F "site=CLPE-OCG"
```

Use `site` when only one campus looks correct in 03. Use `exclude` when one campus still needs a person.

## Steps

| Step | Does | Main output | What you do |
|------|------|-------------|-------------|
| 01 | Merge DNAC, NCE, LLDP into one catalog | `01_AP_Source_Catalog.xlsx` | Confirm export days in `source_manifest.json` if mixed |
| 02a | Read Visio name, interface port, IP | `02a_Visio_Inventory.xlsx` | Spot-check a few APs against the page |
| 02b | Cisco or Huawei from the drawing legend | `02b_Visio_AP_Vendor.xlsx` | Needed for migration-style stories in 03 |
| 03 | Pair catalog rows to Visio rows | `03_Catalog_vs_Visio_Compare.xlsx` | Full review before phase 2 |
| 04 | Copy drawings, write chosen categories | Edited `.vsdx` + `04_Visio_Update_Actions.xlsx` | Limit with `site` / `exclude` / `categories` |
| 05 | Finished, or still needs a person | `05_Visio_Followup_Report.xlsx` | Treat “finished” as post-edit status, not proof of a perfect read |

01–03 = compare. 04–05 = apply after that review.

![Steps](logic_charts/03_steps.png)

## Keep and delete

Blank `keep_for` keeps temp files until you delete them. `DELETE /route/jobs/{compare_job_id}` removes those files. Deleting only the apply `job_id` forgets that job and leaves the files (the compare job owns the folder). A running job is not removed by the keep-for clock.

**200:** `{ "deleted": "abc123def456" }`

## Common failures

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Browser cannot open `/route/docs` | Wrong host, or different network | Use the `Other PCs` PC name; same network as the server |
| 401 on every call | Key not set, or Authorize not used | Set `$env:API_KEY` on the server; paste the same key in Authorize |
| 500 on first protected call | uvicorn started with empty `API_KEY` | Export the key, restart uvicorn |
| 409 on download | Job still `running` or `failed` | Poll until `done`; read `/log` if failed |
| 409 on apply-edits | Compare job missing, not `done`, or not phase `compare` | Finish phase 1 first; use that `job_id` as `compare_job_id` |
| Empty or wrong LLDP ports | Raw JSON uploaded on the docs page | Run `prepare_inputs.py`; upload the neighbors Excel |
| Many “missing AP icon” on pages that have icons | Drawings still `.vsd` | Convert with `convert_vsd_to_vsdx.py`, re-zip, re-run compare |
| Wrong IP/port on a new campus | Drawing style not like the current set | Spot-check 03; `exclude` that site or redraw closer stacks |
| 404 on an old `job_id` | uvicorn restarted | Jobs are in-memory only; start a new compare |

## Limits

Wrong Visio reads can put the wrong IP or port on an AP. Phase 2 will write that text if you apply without checking 03.

### Network and files

| Limit | What happens |
|-------|----------------|
| Different network or wrong URL | Client cannot reach `/route/docs` |
| Raw LLDP JSON on the docs page | Neighbors sheet wrong or empty |
| Several `Visio D-M-YYYY` folders in one zip | Only the newest date is read |
| Paths named old, archive, backup, decom, discom | Skipped on purpose |
| Restart uvicorn | Old `job_id` → 404 |

### File format

| Limit | What happens |
|-------|----------------|
| `.vsd` left as `.vsd` | Text readable; blank-icon check often wrong |
| No Aspose license / incomplete convert | Drawing can look empty |
| Converted `.vsdx` | Expected input for accurate icon and text reads |

### Drawing style

The reader expects AP name, IP, and switch port close together: one vertical stack, one box, or one column under the AP. Short connectors near that stack match the current set.

| Situation | Risk |
|-----------|------|
| Entire new site Visio whose style is not like any campus in the current set | Wrong attach, or unpaired AP |
| Name on the left side of the page; IP and port on the right; only long arrows between them | Port or IP glues to a different AP |
| Labels in a table, legend, or far callout | Ignored, or paired to the nearest wrong shape |
| Several APs in one box; leftover ports ordered only by position | Order can disagree with a human read |
| “decom” / “old” as freehand page text only | AP still read; retirement uses folder, file, and page-tab names |

![When a drawing may mismatch](logic_charts/04_drawing_limits.png)

On a new or messy site: download phase 1, open `03_Catalog_vs_Visio_Compare.xlsx`, spot-check that site. If pairs look wrong, use `site` / `exclude`, or fix the layout and compare again. A “finished” line in step 05 is not proof that every new-style page was read correctly.

### Pairing and apply

| Limit | What happens |
|-------|----------------|
| Catalog and Visio disagree | 03 reports it; you choose what phase 2 writes |
| Soft on (default) | Extra candidates can pass — read the story column |
| Soft off | Fewer pairs; some true matches may drop |
| Blank `categories` | Writes name, IP, port, and path separators for allowed sites |
| Path separators only (`_` vs `-`) | Same AP name when the rest matches |
| Site alias in this build | ST1 ↔ SWS only (score 0.99). No other automatic site aliases |
