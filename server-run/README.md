# Visio-Modifier

This download is the server version. It hosts the webpage that compares Cisco DNA Center (DNAC), Huawei NCE, and LLDP with Visio LAN drawings, then can update text on those drawings.

Use 64-bit Python 3.10 or newer. DNAC, NCE, LLDP, and the Visio zip are not in this download. You add those files after you unzip.

| Folder | What it is |
|--------|------------|
| `server-run\Server` | The program. Start it here. |
| `server-run\Client` | Where you put the input files, and where you run `prepare_inputs.py`. |

## 1. Start the server

Open **PowerShell** in `server-run\Server`. Leave this window open.

```powershell
pip install -r requirements.txt
python -c "import secrets; print(secrets.token_urlsafe(32))"
$env:API_KEY="paste-the-string-here"
python -m uvicorn api.main:app --host 0.0.0.0 --port 8000
```

`python -c` prints a long key. Copy that key into `$env:API_KEY="..."`, then run the uvicorn line.

On this PC open [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs). Click **Authorize** and paste the same key. The header name is `X-API-Key`.

Another computer on the same network uses `http://<this PC's IPv4>:8000/docs`. In PowerShell run `ipconfig` and read **IPv4 Address**.

To stop the server, click that window and press **Ctrl+C**.

## 2. Put the input files in Client\inputs

Open a second PowerShell window in `server-run\Client`. Put your files in `Client\inputs`. Keep the original file names. The name must show which source it is.

| File | Name contains |
|------|----------------|
| Visio zip | `visio.zip` |
| DNAC export, CSV or Excel | `dnac` or `Devices` |
| NCE export, CSV or Excel | `nce` or `deviceinfo` |
| LLDP JSON, or the neighbors Excel | `lldp` |

Then run:

```powershell
python prepare_inputs.py
```

Dated copies are written to `Client\inputs\by_date`. One folder per collection day, with `DNAC`, `NCE`, and `LLDP` inside it.

The guides and flowcharts are in `server-run\Server\docs`. Step-by-step pipeline rules are in `server-run\Server\README.md`.
