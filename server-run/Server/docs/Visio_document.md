# Pipeline design — read guide for reviewers

This guide explains **how this pipeline decides truth from Cisco DNA Center, Huawei NCE, LLDP, and Visio**, and **how each row gets its `bucket`** (“what to do first”). It matches the code in `scripts/` and `lib/` at the tool root (the folder with `run_full_pipeline.py`).

**Doc index:** [README.md](./README.md) — what lives in this folder and suggested reading order.

**Who should read this:** network engineers, migration project owners, and anyone checking whether the **Cisco-to-Huawei** rules in step 03 are reasonable.

**How to read it (about 45 minutes):**

1. [Glossary](#1-glossary) — spell out every product term once.  
2. [Big picture](#2-big-picture) — four data sources and five steps.  
3. [Step 01](#3-step-01--build-the-catalog) — trust rules (most important for “why does DNAC say down but the row says up?”).  
4. [Step 02](#4-step-02--read-the-drawing) — Visio link and vendor on the drawing.  
5. [Step 03](#5-step-03--compare-alignment_bucket-and-bucket) — pairing, migration, `alignment_bucket`, then `bucket`.  
6. [Steps 04–05](#6-step-04--brief) — short.  
7. [How to judge Cisco-to-Huawei rules](#8-how-to-judge-the-cisco-to-huawei-rules-at-a-site).

**All flowchart images use a white background** and live in [`logic_charts/`](./logic_charts/).

---

## 1. Glossary

Use this table when you see a word in Excel or in this guide.

| Term | Meaning in this pipeline |
|------|---------------------------|
| **Access point (AP)** | Wireless radio. One physical AP. |
| **Cisco DNA Center** | Cisco controller export. In Excel columns this is often written **DNAC**. |
| **Huawei iMaster NCE** | Huawei controller export. In columns: **NCE**. |
| **Link Layer Discovery Protocol (LLDP)** | Protocol the **access switch** uses to see neighbors. The LLDP export is “what the switch heard on the wire.” |
| **Cisco Discovery Protocol (CDP) neighbor** | Text in the Cisco DNA Center export: **which switch and which port** Cisco thinks the AP uses. Stored as uplink / neighbor fields. NCE does not provide an equivalent port. |
| **IPv4 address** | The internet address of the AP (for example `10.247.0.7`). |
| **Media Access Control address (MAC address)** | Hardware address of the radio. The **LLDP chassis MAC** is what the switch saw from the AP. |
| **Visio** | The site LAN drawing (`.vsdx`). Each AP is usually a **shape** with a text label. |
| **Catalog row** | One line in `01_AP_Source_Catalog.xlsx` after Cisco, Huawei, and LLDP exports are merged. |
| **Trusted name / trusted IPv4 / trusted port** | The single value step 01 recommends for compare and Visio edits. Raw per-source columns are still kept. |
| **AP model number** | Vendor product code on a drawing legend (for example `AIR-AP2802I-S-K9` or `AirEngine 8771`). The code uses this to guess Cisco vs Huawei on the drawing. |
| **Controller status** | One reachability line chosen for the row (`controller_status` column). It is **not** always “majority vote.” |
| **reach_split** | Note when at least one source is **up** and another is **down** (for example `LLDP up vs DNAC down`). |
| **alignment_bucket** | Technical class from compare (for example `ALIGNED`, `REACH_SPLIT_REVIEW`). |
| **bucket** | Human label in the blue “what to do first” band (for example `Review [status split — up/down contradicts]`). |
| **Glue (on the drawing)** | Visio AP name, interface port, and IPv4 are tied by a **strong** link (dotted box, same label, and similar). Weak links need a person. |
| **Lifecycle tag** | Text from Cisco DNA Center such as **Under Maintenance** or **decommission**. Shown in `controller_tags` / `DNAC_tags`. |
| **compare_flags** | Pipeline-only flags (`status split`, `shared IP`, `not on Visio`). Not the same as controller tags. |
| **Firm migration** | **Migration (old AP)** / **Migration (new AP)** — confirm on site, then decom/rename on drawing. |
| **Potential migration** | Same twin labels with “Potential” — person must confirm before Visio/decom. |
| **migration_confidence** | `firm` or `potential` on migration rows in **All APs**. |
| **catalog_delta** | Field-level diff vs prior catalog run (not the action label). |
| **`bucket`** | Human “what to do first” label; may differ from `alignment_bucket`. |

After this section, the guide uses **DNAC** and **NCE** only where they match Excel column names.

---

## 2. Big picture

One AP can exist in **four places** at the same time. The pipeline does **not** assume they always agree.

![Four data sources](./logic_charts/00_four_data_sources.png)

| Step | Script | Main output | What it decides |
|------|--------|-------------|-----------------|
| **01** | `01_build_ap_source_catalog.py` | `01_AP_Source_Catalog.xlsx` | Merge exports into catalog rows; pick trusted fields |
| **02a** | `02a_extract_visio_inventory.py` | `02a_Visio_Inventory.xlsx` | Read Visio: AP name, port, IPv4 per shape |
| **02b** | `02b_classify_visio_ap_vendor.py` | `02b_Visio_AP_Vendor.xlsx` | Cisco vs Huawei hint from drawing legend |
| **03** | `03_compare_catalog_to_visio.py` | `03_Catalog_vs_Visio_Compare.xlsx` | Pair catalog to Visio; **`alignment_bucket`**; **`bucket`** |
| **04** | `04_update_visio_drawings.py` | Edited copy under `work/CDN/` | Reads the 03 workbook. Does not pair again. Changes **text** when allowed |
| **05** | `05_visio_followup_report.py` | Follow-up workbook | Uses 03, the 02a inventory, and the 04 edit log. Does not read the drawings again |

![Pipeline steps](./logic_charts/01_pipeline_overview.png)

**Step 01 does not** decide migration or “add to Visio.” **Step 03 does.**

---

## 3. Step 01 — build the catalog

### 3.1 What step 01 produces

Each catalog row can have:

| Always kept (audit) | Trusted (used for compare) |
|---------------------|----------------------------|
| `DNAC_ip`, `NCE_ip`, `LLDP_ip` | `ip` / `trusted_ip` |
| `DNAC_mac`, `NCE_mac`, `LLDP_mac` | `mac` |
| Per-source reachability columns | `controller_status` + `controller_status_source` |
| `DNAC_tags` (lifecycle tags) | `uplink` switch + port from `pick_live_uplink` |

Two different AP names (Cisco hostname in DNAC and Huawei hostname in NCE) can stay **two catalog rows** if the names are not the same string. Step 03 migration logic can still **pair** them when place and reachability rules match.

### 3.2 AP vendor and switch vendor (topology)

The code classifies **how the AP vendor relates to the switch vendor** on the trusted neighbor. This drives reachability and address rules.

| AP vendor | Switch vendor (from neighbor hostname) | Internal label |
|-----------|------------------------------------------|----------------|
| Cisco | Cisco | `same_cisco` |
| Huawei | Huawei | `same_huawei` |
| Cisco | Huawei | `cross_cisco_ap_huawei_sw` |
| Huawei | Cisco | `cross_huawei_ap_cisco_sw` |
| Any other pair of known vendors | The other known vendor | `cross_other` |
| A vendor is missing | | `unknown` |

AP vendor comes from the export, else from hostname or **AP model number** tokens (`AIR-AP`, `AirEngine`, and similar). Switch vendor comes from neighbor hostname (`C9300`, `C2960`, `S5735`, and similar).

![Topology](./logic_charts/01_topology.png)

During a cutover, **cross-vendor** is common: Cisco DNA Center still lists an old record while the Huawei switch answers LLDP for the live radio.

### 3.3 Turning export words into up / down / unknown

Each source uses a free-text reachability field. The code normalizes it:

| Becomes **up** | Becomes **down** | **unknown** |
|----------------|------------------|-------------|
| Reachable, Up, Online, Normal, Managed, Connected | Unreachable, Down, Offline, Dead, Non-registered, Unmanaged, not reachable | blank, N/A, unrecognized text |

![Reach state](./logic_charts/01_classify_reach_state.png)

### 3.4 Picking `controller_status` (main trust chart)

This is the **full decision tree** for one row. After this, step 03 may still set **`reach_split`** when sources disagree.

![Pick reachability — reader chart](./logic_charts/01_pick_reachability_reader.png)

**Plain-language order:**

1. **Cross-vendor and AP appears in LLDP** → trust **LLDP** for alive/dead on the wire. Empty LLDP text is treated as **Up** when the AP is listed.  
2. **Both DNAC and NCE on the row, only one side has a lifecycle tag** → ignore the tagged side for this pick.  
3. **Single controller, same Cisco or same Huawei family** → prefer that family’s controller (DNAC for Cisco, NCE for Huawei).  
4. **Otherwise, among controllers** → **any up beats any down**; tie-break favors vendor match, then DNAC, then NCE.  
5. **No controller status** → LLDP last resort (on same-vendor, LLDP does not always count as “valid” for adding to Visio).

**Examples reviewers care about:**

| Cisco DNA Center | Huawei NCE | LLDP | Topology | Chosen line |
|------------------|------------|------|----------|-------------|
| Unreachable | (missing) | Up | Cross | **Up (LLDP)** |
| Unreachable | Up | Up | Both controllers | **Up (NCE)** — status-first |
| Unreachable + Under Maintenance tag | Up, clean | — | Both | Drop tainted Cisco side → **NCE** |
| Unreachable | (missing) | (missing) | Cisco/Cisco | **Unreachable (DNAC)** |

**Display name:** If LLDP’s AP name differs from the controller hostname on a cross-vendor row, the catalog **display name** can follow LLDP.

### 3.5 `reach_split` (separate from `controller_status`)

Even when `controller_status` picks one winner, the row can still record disagreement:

![reach_split](./logic_charts/01_reach_split.png)

That note drives **`Review [status split — up/down contradicts]`** in step 03 so the row is not labelled **Dead AP** while LLDP still shows the AP on the wire.

### 3.6 MAC address — which controller owns the physical radio?

The switch’s **LLDP chassis MAC** is compared to Cisco and Huawei controller MAC fields.

| Result | Meaning |
|--------|---------|
| Wire MAC equals all controller MACs | Agreement |
| Wire MAC equals only NCE | **DNAC record is old hardware** |
| Wire MAC equals only DNAC | **NCE record is old hardware** |
| Wire MAC matches neither | **Do not auto-trust** — possible different AP on the port |

The losing side’s IPv4 remains in `DNAC_ip` / `NCE_ip` for audit but is dropped from **trusted** IPv4 input.

![MAC arbitration](./logic_charts/01_mac_arbitration.png)

### 3.7 Trusted IPv4 and trusted MAC

Down sources’ addresses are cleared when any **up** source has an address, so a stale unreachable IPv4 does not mask a live one.

| Topology | Trusted IPv4 rule |
|----------|-------------------|
| Same Cisco | DNAC if present, else LLDP. Never NCE. |
| Same Huawei | NCE if present, else LLDP. Never DNAC. |
| Cross-vendor | **LLDP only** |
| Unknown switch vendor | Use address only if every source that has one **agrees** |

![Trusted IP and MAC](./logic_charts/01_trusted_ip_mac.png)

### 3.8 Trusted uplink — CDP neighbor vs LLDP neighbor

- **Cisco DNA Center** supplies **CDP neighbor** text (switch + port). Bad neighbors are rejected (AP’s own `GigabitEthernet0`, or a hostname that looks like another AP).  
- **Huawei NCE** has **no switch port**. On a Huawei cutover, port must come from **LLDP** or stay blank.  
- When **NCE is up** and **DNAC is down**, the pipeline does **not** copy the down CDP port; it uses **LLDP** or leaves port empty.

![Uplink](./logic_charts/01_uplink.png)

---

## 4. Step 02 — read the drawing

### 4.1 Step 02a — Visio inventory

These rules run on every drawing. They do not look up a site name. A new Visio file is read the same way.

**Port link**, strongest to weakest:

1. Same dashed box — one AP, one port
2. Four-line dashed frame
3. AP text already contains the port
4. Connector arrow or line
5. Order inside a box when the leftover AP count equals the leftover port count (weak — shown for humans, not auto-edit)
6. Nearest shape (detect-only)

A unique connector **arrow** may replace a nearest-location or loose port. Dashed-box, frame, and same-label ports are not overwritten. A disagreement stays in `port_connector_vs_paired`.

**AP icon**, one picture to one name:

| Situation | Result |
|-----------|--------|
| The AP name is written on an icon-sized symbol | That symbol is the icon (`own_icon` yes, `ap_icon` yes). It is not given to the name above it. |
| One AP inside a dotted box, and the picture is in the stack under the name or on the same text line | That picture belongs to that AP. |
| Several APs in one box, or no box | The picture belongs to the name directly above it. A name just under the same picture wins only when it is clearly closer. If no icon on the sheet has a name above it, that above-edge is skipped. |
| Leftovers | The same pairing runs once more. |
| Wide label | The picture still belongs to the name when its x is inside the text, or it sits on the same line just outside the text box. |
| Two labels within 0.02 inch | They share one icon result. |
| Pasted copy | Inside one dotted box, same-size copies with no UniqueID, shifted by one fixed offset from UniqueID originals, are not icons. A sheet where no picture has a UniqueID is left as drawn. |
| Very wide, short picture | Banner, not an AP icon. |
| No picture in the stack, and the name is not on a symbol | `ap_icon` no, `visio_layout` `bad — missing AP icon`. |

A normal icon is about 0.22–1.15 inches. A tall device master can still count as a symbol. The top-right information-box sample is the template. A sample with no AP name beside it is not an AP.

**IPv4**, same file and same page only:

- An address is kept when a shape on that page writes it, including a line that lists several addresses. The same numbers typed on another page do not remove it, and they do not fill a page that does not write them.
- The same address typed on two sheets stays as two records.
- A blank AP can take an address in its own column on that sheet when it is the closest name above that text and no other AP on that sheet already holds it.
- After the address column is final, readiness is scored again. Four checks: text, valid name, on-sheet IP, port. 4/4 is exact, 3/4 is high, 1–2 is ignore. A borrowed address cannot leave the label `text+name+ip`.

**Links sheet.** A row is written when it has a port, a soft port, readiness high, or `ap_icon` yes. A sensed name and icon stay on Links with a blank IP when that sheet writes no address. A row with no icon and a 1–2 score is left off Links, so step 03 never sees it.

Connector columns on the row: `port_connector_id`, `port_connector_kind` (`arrow` or `line`), `port_connector_port`, `port_connector_vs_paired` (`same`, `different`, `connector only`, `no connector`).

![Visio link](./logic_charts/02a_visio_link.png)

#### 4.1.1 Passes that run only for a named site

These do not run on a new drawing unless the AP name or the file path matches.

| Site | What only that site does |
|------|--------------------------|
| CTN | Wider column under the name (0.72 inch by 2.05 inches, including outside the box). Off-client addresses are kept and flagged. A multi-subnet box needs 7 voters. Crowded pages fill a lone address only in a one-AP box, give the address to the closer shape id, replace a far holder, and drop weak or duplicate addresses. Names with `Oper_`, `P&D_`, `AssRm_`, or `RF_Canteen` lose a dotted-box address (`AP19` with `P&D` is kept). The address under the name wins over the dotted box. A port written on the AP text wins. Wireless pages lock gym / canteen / listed hostnames to `10.244.196`, `10.244.197`, and `10.244.192`, and can remove `10.240`, `10.247`, `10.248`, and `172`. |
| Every site except CTN | A crowded page can still fill a blank AP from the column under the name. CTN skips that fill. |
| PHS-CSC and BPS PSDC | A dotted-box address can be replaced by a nearer address in the stack. A one-AP box is locked as firm only when the address is close to the name. |
| PHS-CSC `GF/C1-R1` | `10.248.21.121`–`.123` go to the show-room names. AP4, AP5, and AP6 are all given an address or all left blank. |

Output **`02a_Visio_Inventory.xlsx`** is the before-state for the rest of the run. Step 05 does not replace it.

While that workbook is being written, the log names each IP-assign pass (`02a IP assign: …`). Glue, fill-missing, and label-IP also print every 50 APs, so a long pass is still moving.

### 4.2 Step 02b — vendor on the drawing

The tool reads AP text, page legend, and **AP model numbers** (for example AirEngine or AIR-AP patterns). That becomes a **hint** for step 03: when two catalog rows score equally, prefer the row whose vendor matches the drawing.

![Visio vendor — reader chart](./logic_charts/02b_visio_vendor_reader.png)

Step 02b does **not** set `bucket` or migration.

---

## 5. Step 03 — compare, `alignment_bucket`, and `bucket`

Output: **`03_Catalog_vs_Visio_Compare.xlsx`**.

### 5.0 Summary — controller export collection day

On sheet **Summary**, the line **Controller export collection day** is always shown:

| Fill | Meaning |
|------|---------|
| **Green** | DNAC, NCE, and LLDP files used in step **01** share the **same** export collection day (from `source_manifest.json`). |
| **Red** | Collection days **differ**. The cell stays red when `--allow-mixed-exports` is on; the sentence then says mixed ages are allowed. Without that flag, the sentence says to use the same day or re-run with the flag. |
| **Amber** | Dates unknown — re-run step **01** or check `Results/source_manifest.json`. |

Per-row columns `dnac_export_day`, `nce_export_day`, `lldp_export_day` on **All APs** echo the manifest for audit.

### 5.1 Two columns — not the same thing

![Two columns](./logic_charts/03_two_columns_explained.png)

| Column | Set by | Purpose |
|--------|--------|---------|
| **`alignment_bucket`** | `classify_row` | Technical class for automation and step 05 |
| **`bucket`** | `apply_story` | What a person should do first |

**Order in code:** `alignment_bucket` is always set first. Then `apply_story` runs. **Migration can set `bucket` and skip the alignment map.** Overrides such as **`reach_split`** can set **`bucket`** even when `alignment_bucket` is `ALIGNED` or `SWITCH_DIFF_REVIEW`.

Step **03** reads the 02a **Links** sheet. A Links row whose readiness is `ignore` is loaded only when `ap_icon` is `yes`. That is how a name-and-icon row with a blank IP and no port still appears. A row with no icon and readiness `ignore` is not in this workbook.

When a loaded row has `ap_icon` `no`, on any site, the real action stays (`Enable LLDP`, `Aligned with Visio`, `Visio only`, and every other action). The **bucket** cell adds **`; Review [missing AP icon — redraw the stack: AP name, IP, then the AP icon]`**. `story_bucket` stays the original action, and the row stays on that action’s sheet. Step **03** shows `ap_icon` and `visio_layout` only. It does not repeat connector ids. The compare sheet keeps a single **`visio_ip`** column. An address removed in 02a because it was not written on that page stays blank here.

**Combined chart (alignment → story):**  
![Alignment to story](./logic_charts/03_alignment_to_story_combined.png)

Useful workbook columns in the blue banner:

| Column | What to read |
|--------|----------------|
| `bucket` | Main action |
| `controller_tags` | For example `under maintenance (DNAC)` |
| `DNAC_tags`, `NCE_tags` | Raw tag text per controller |
| `compare_flags` | Pipeline flags (`status split`, `shared IP`, …) |
| `reach_split` | Source disagreement on up/down |
| `migration_with` | Twin AP name for swaps |
| `migration_confidence` | `firm` or `potential` on migration buckets |
| `catalog_delta` | Same / changed vs prior catalog run — not an action label |
| `story_detail` | One-sentence reason |

### 5.2 Pairing catalog row to Visio shape

Name matching uses five parts: **site, floor, closet, AP number, room description**. All five matching, or a short name whose every present part matches and at least three parts exist, scores **1.0**. A site alias such as ST1 versus SWS scores **0.99**. Exactly four of five scores **0.95** (a likely pair, not a full match). Fewer than four scores **0** and does not pair.

Each Visio shape pairs with **at most one** catalog row. When more than one catalog row is eligible, the higher rank wins, in this order:

1. The row is in **LLDP**.
2. The catalog row is **up**, not down.
3. A confirmed drawing vendor fits. Cisco prefers the DNAC side. Huawei prefers the NCE side.
4. A lifecycle-clean row beats **Under Maintenance** or decom.
5. The higher name score.

**Soft name pair** is suggest-only. It does not write Visio.

![Pairing](./logic_charts/03_pairing.png)

### 5.3 How `alignment_bucket` is chosen

**Always run first** — check gates top to bottom in `classify_row`.

**Shared gates (before paired / unpaired split):**

| If this is true | `alignment_bucket` |
|-----------------|-------------------|
| Soft port on drawing, no certified port | `SOFT_VISIO_PORT_REVIEW` |
| `reach_split` and row **not** paired | `REACH_SPLIT_REVIEW` |
| Uplink sources disagree on switch or port | `SOURCE_CONFLICT_REVIEW` |
| Wire MAC matches no controller MAC | `MAC_CONFLICT_REVIEW` |

**Paired to a Visio shape**, in this order:

1. The name matches through the AP number, the port is exact, and the Visio IP equals the trusted IP → `AUTO_EDIT_READY`. Weak glue does not block this.
2. The catalog asks for a name or port change, the glue is certified, and the link is not detect-only → `AUTO_EDIT_READY`.
3. The name score is 100 and the port is exact → `ALIGNED`, or `SWITCH_DIFF_REVIEW` when the switch text differs. A close switch name stays `ALIGNED`.
4. The port is missing on the drawing → `ENABLE_LLDP` when there is no uplink and the controller is up, or when Visio is confirmed Huawei and NCE is trusted. Otherwise `MANUAL_PORT_ON_VISIO`.
5. No uplink and the controller is up, or Visio is confirmed Huawei and NCE is trusted → `ENABLE_LLDP`.
6. Anything else → `REVIEW`. A weak or detect-only link does **not** become `VISIO_GLUE_REVIEW`.

`VISIO_GLUE_REVIEW` is only the soft branch: the row is not hard-paired, a soft hint is set, and a name or port change is recommended.

**Paired chart:**

![Alignment — paired](./logic_charts/03_alignment_bucket_paired.png)

**Not paired** — see dedicated chart:

![Alignment — unpaired](./logic_charts/03_alignment_bucket_unpaired.png)

**Full single-page chart (all gates):**  
![Alignment — all gates](./logic_charts/03_alignment_bucket.png)

### 5.4 Cisco-to-Huawei migration (two catalog rows or one merged row)

Migration rules run in **`apply_story`** (`lib/story_03.py`) **before** the normal alignment-to-bucket map. If migration sets `bucket`, that label **stays**.

**Always required (except both-offline):** exactly **one controller up** and **one down** on the pair. **Both up** → **Review [both up — same place or IP, not migration]**. Same MAC on both rows when both MACs are known → **not** a swap pair.

**One catalog row only:**

| Pattern | `bucket` |
|---------|----------|
| Cisco DNA Center down, Huawei NCE up, LLDP neighbor present | **Migration (DNAC old, NCE new)** |
| Both controllers down, same AP name, Cisco side vs Huawei side | **Migration (both sources offline)** |

**Two catalog rows** are compared inside small groups (shared **IPv4** from any of `trusted_ip`, `DNAC_ip`, `NCE_ip`, `LLDP_ip`, or same parsed place bucket). They must pass **`should_pair`** first.

![Cisco–Huawei migration](./logic_charts/03_cisco_huawei_migration.png)

#### Firm vs potential (current rules)

| Tier | `bucket` | When |
|------|----------|------|
| **Firm** | Migration (old AP) + Migration (new AP) | **`_migration_ap_names_match_100`** on both rows **and** **shared IP** on the row fields above, **up/down**, MAC swap evidence. |
| **Potential** | Potential migration (old/new) | Anything else that still passes **`_migration_potential_pair_ok`**, still **up/down**, MAC ok. |

**`_migration_ap_names_match_100`** is used **only for migration classification**. Visio pairing and `alignment_bucket` still use the normal strict catalog AP name (path `_` vs `-` only). Migration adds one extra fold: optional **`_` before trailing digits in room text** (e.g. `Gym_Rm_1` = `Gym_Rm1` for migration only).

**Potential migration** includes, among others:

| Situation | Why potential |
|-----------|----------------|
| Same migration name identity, **IPs do not overlap** in export | Same AP string (incl. Gym-style typo), different controller IPv4 → confirm live twin. |
| Shared IP, **different** full AP names, same site + floor | Room description **exact**, **prefix**, or **≥ 0.94** similar (`_desc_strongly_related`). |
| Shared IP, **Cisco/Huawei**, same site + floor + **AP index**, **different closet/rack** label | Example **DC-R2509** vs **IDF-R3** — potential, not firm. |
| Cross-vendor + shared IP + place score | Weaker than “same name + same IP”; stays **potential** unless firm row above matches. |

**No shared IP, different names:** only when **`_strict_ip_change_class`** returns firm or potential (exact site/floor/closet/AP index; description exact or near-typo **and** **LLDP + controller** present for potential). Otherwise not migration.

**1:1 rule:** One **Migration (new AP)** per down old twin. Extra live APs → **Active AP, add in Visio** or **Review**.

The pipeline **will still miss** replacements with **both** new hostname **and** new IPv4 and no shared place slot. That is intentional. A comment in `lib/story_03.py` names `lib/story_03_backup_20261126_144538.py`. That file is not in this tree, so there is no rollback copy to put back.

### 5.5 How `bucket` is chosen after alignment

`apply_story` runs in this order. A label that is already set is kept.

1. Migration pairs, the both-offline row, and the one-row **Migration (DNAC old, NCE new)**. Then one **Migration (new AP)** per down old AP. An up row with a different name on a migration IP becomes **Review [shared IP — migration on another row; confirm live AP]**.
2. **DNAC-only down, no similar peer, story still empty** (`_apply_new_vs_dead`). On Visio this is the unreachable tag, or status split when `reach_split` is set. Off Visio this is **Dead AP**, or status split. There is no separate “New AP” bucket.
3. **Fallback**, only while the story is still empty. `reach_split` is first. Then `ENABLE_LLDP`. Then down and not paired is **Dead AP**. Down and paired is the unreachable tag. Soft name and soft port get the soft labels. Up and not paired is **Active AP, add in Visio**.
4. `ALIGNED` and `SWITCH_DIFF_REVIEW` become **Aligned with Visio**. `VISIO_ONLY_REVIEW` becomes **Visio only**. The other alignment classes map to the Review label in the table below. A leftover, including `VISIO_GLUE_REVIEW`, is plain **Review**. The weak-link Review label is defined and has a sheet, and this code does not assign it.
5. `AUTO_EDIT_READY` replaces plain **Review** with **Pending to modify in Visio**. A migration label is left as it is. A `Review […]` label is left as it is.
6. **Missing icon, every site.** After the action is chosen, if that Visio row has `ap_icon` `no`, **bucket** becomes `{action}; Review [missing AP icon — redraw the stack: AP name, IP, then the AP icon]`. `story_bucket` is not changed.

**Migration 1:1 rule:** Only one **Migration (new AP)** per down old. Extra live APs at the same place → **Active AP, add in Visio** if up and unpaired; **Review** if still paired on Visio.

![Story bucket paths](./logic_charts/03_story_bucket.png)

**Every human `bucket` branch (migration part A + drawing part B):**  
![All bucket cases](./logic_charts/03_bucket_all_cases.png)

**Mapping table (most common):**

| `alignment_bucket` | Typical `bucket` |
|--------------------|-------------------|
| `ALIGNED`, `SWITCH_DIFF_REVIEW` | Aligned with Visio |
| `AUTO_EDIT_READY` | Pending to modify in Visio |
| `ENABLE_LLDP` | Enable LLDP |
| `REACH_SPLIT_REVIEW` | Review [status split — up/down contradicts] |
| `SOURCE_CONFLICT_REVIEW` | Review [source uplink conflict] |
| `MAC_CONFLICT_REVIEW` | Review [MAC mismatch] |
| `VISIO_GLUE_REVIEW` | Plain **Review**, unless the soft-name or soft-port step already set a soft label. The weak-link Review text is not assigned |
| `DO_NOT_ADD_UNREACHABLE` | Dead AP, do not add in Visio *(only if no reach_split)* |
| `ADD_TO_VISIO` | Active AP, add in Visio *(reachable, not paired; includes net-new NCE-live rows without a migration twin)* |
| `VISIO_ONLY_REVIEW` | Visio only |

Migration labels (Migration old/new, Potential, both offline, DNAC old NCE new) come from **pair logic**, not from this table.

---

## 6. Step 04 — brief

Step 04 reads **`03_Catalog_vs_Visio_Compare.xlsx`** from the compare job and does **not** pair catalog rows to Visio again. All APs does not store Visio shape ids, so step 04 copies `ap_shape_id`, `interface_shape_id`, `visio_ip_shape_id`, `visio_ip_read`, `visio_ip_from`, `ap_text`, and `interface_text` from the 02a Links sheet (same file, page, and AP name; if that page is not unique, the one file-and-name match) before it decides which text to change. Links has no `visio_ip_read` column. When the row has a Visio IP and that read is blank, step 04 sets it to `exact`, the same way step 03 loads a row. It copies the drawings into `work/CDN/Vn`. The log prints `04 snapshot` every 10 files during that copy. It may then change **text only** (AP name, IPv4 on a shape, interface port, path separators). It does not add or delete shapes. The folder you uploaded is not edited in place.

`visio_fix_ready` = yes is the set step 04 may write. The categories you pass (`all`, `ap_name`, `ap_ip`, `ap_port`, `path_separators`) are a second filter on that set.

A paired row is blocked, and stays `no`, when any of these is true:

- `source_conflict` or `mac_conflict` is set.
- The story is **Migration (old AP)**, **Potential migration (old AP)**, **Migration (both sources offline)**, **Migration (DNAC old, NCE new)**, **Dead AP, do not add in Visio**, **Visio only**, **Review**, or any label that starts with `Review [`.
- `alignment_bucket` is not `AUTO_EDIT_READY` and not `SWITCH_DIFF_REVIEW`, and the story is not **Pending to modify in Visio**.

A port that is the same interface, with only a space or an extra slash, is still a planned port write when the interface shape id is known. That one fact drops an alignment block for the whole row, and it drops a story block only when the story is exactly `Review`. **Migration (old AP)** and every other story in the list above still stop the row. A weak link does not stop this port write, because the interface itself is not changing. Detect-only glue still blocks an AP-name change, an IP change, and a path-separator change. An IP whose pairing audit is `suspect` or `typo_only` stays planned and is not auto-written. **Unreachable on Visio** is not in the story block list. An IP on that row is held only when that IP audit says so.

![Step 04 gate](./logic_charts/04_visio_fix_gate.png)

---

## 7. Step 05 — brief

Step 05 reports what is **finished** versus what still needs a person (shared IPv4, status split, confirm after a step 04 edit). It does not change migration rules, and it does not edit drawings.

Step 05 reads the same `work/CDN/Vn` folder step 04 wrote for this run. On the server that folder is inside the job directory, not the tool's `work/CDN`. A local run with no job path still uses the tool's `work/CDN`.

When `02a_Visio_Inventory.xlsx` is on disk, step 05 does **not** read the Visio files again. The before-state is that inventory. The after-state is the step 04 edit log (a write counts only when the log says it stayed on disk). When the 03 workbook loads, step 05 does **not** pair catalog rows to Visio again. Spacing notes then use the port text saved on the 03 row. A run that has no 02a file still extracts the CDN copy, and a run whose 03 rows do not load still pairs once.

![Step 05](./logic_charts/05_followup.png)

---

## 8. How to judge the Cisco-to-Huawei rules at a site

The rules are built for a **conservative inventory compare**, not for “mark every Cisco AP at SSP as migrating.”

**They are appropriate when you want:**

- **Firm** migration only when **the same AP name (migration identity) and shared IPv4** tie a down record to an up record.  
- **Potential** for cross-name or cross-closet (DC vs IDF) Cisco/Huawei twins, same-name/different-IP export quirks, and room-description matches without promoting everything to firm.  
- **Both controllers up** at the same place → person review, not auto-migration.  
- **Cisco DNA Center unreachable + LLDP up** → status split, not Dead AP, until a Huawei twin is proven.  
- No automatic deletion of old shapes from migration-old rows.  
- **Visio pairing unchanged** by migration-only name normalization (Gym-style suffix).

**They will not detect:**

- Replacement with a **new name and new IPv4** and no shared place slot.  
- Program intent (“this floor is wave 3”) unless you add **project metadata** outside this code.

**Practical review for a colleague:**  
Take 10 known replacements and 10 APs that must stay Cisco. For each row in `03_Catalog_vs_Visio_Compare.xlsx`, read `reach_split`, `controller_tags`, `migration_with`, `alignment_bucket`, `bucket`, and `story_detail`. Note which **gate** in sections 5.3–5.5 stopped migration or chose Review. Change rules only when a gate is wrong on evidence, not to “sense almost all” by default.

---

## 9. Chart index (white background)

| File | Topic |
|------|--------|
| `00_four_data_sources.png` | Four inputs |
| `01_pipeline_overview.png` | Steps 01–05 |
| `01_topology.png` | AP vs switch vendor |
| `01_classify_reach_state.png` | up / down / unknown |
| `01_pick_reachability_reader.png` | **Full `controller_status` tree** |
| `01_reach_split.png` | Status disagreement note |
| `01_mac_arbitration.png` | Wire MAC vs controllers |
| `01_trusted_ip_mac.png` | Trusted addresses |
| `01_uplink.png` | CDP vs LLDP neighbor |
| `02a_visio_link.png` | Visio port link, icon pairing, same-page IP, Links export |
| `02b_visio_vendor_reader.png` | Drawing vendor hint |
| `03_two_columns_explained.png` | alignment vs bucket |
| `03_alignment_to_story_combined.png` | **End-to-end bucket logic** |
| `03_alignment_bucket_paired.png` | Paired alignment |
| `03_alignment_bucket_unpaired.png` | Unpaired alignment |
| `03_alignment_bucket.png` | All alignment gates |
| `03_pairing.png` | Catalog ↔ Visio pairing |
| `03_cisco_huawei_migration.png` | Migration pairs |
| `03_story_bucket.png` | Story paths |
| `03_bucket_all_cases.png` | Every human bucket, in `apply_story` order |
| `04_visio_fix_gate.png` | Step 04 allow/deny |
| `05_followup.png` | Step 05 |

**Regenerate PNGs:** from the tool root, `python docs/logic_charts/render_logic_charts.py` (needs network for [Kroki](https://kroki.io); writes beside each `.mmd` in `docs/logic_charts/`).

**Code map:**

| Step | Main files |
|------|------------|
| 01 | `scripts/01_build_ap_source_catalog.py`, `scripts/common.py` |
| 02a | `lib/visio_extract_core.py` |
| 02b | `lib/visio_vendor_core.py`, `scripts/02b_classify_visio_ap_vendor.py` |
| 03 | `lib/compare_core.py`, `lib/align_worklist.py`, `lib/story_03.py` |
| 04 | `lib/visio_fix_03.py`, `lib/apply_visio_core.py` |
| 05 | `scripts/05_visio_followup_report.py` |