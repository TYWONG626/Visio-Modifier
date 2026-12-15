# Visio-Modifier

Two Python files sit in this folder. Use them before the server, when the drawings or the switch output are not ready yet.

The server itself is in `server-run`. Open `server-run\README.md` for the commands that start the webpage and prepare the input files.

## Visio files that are still .vsd

If a drawing set has both `.vsd` and `.vsdx`, convert every `.vsd` to `.vsdx` first. The pipeline reads `.vsdx`.

Open PowerShell in this folder and run:

```powershell
python convert_vsd_to_vsdx.py --folder "path\to\the drawings" --overwrite
```

Replace `path\to\the drawings` with the folder that holds the `.vsd` files. Each `.vsd` is written as a `.vsdx` beside it. A full conversion needs the Aspose license file next to this script, or Microsoft Visio installed.

## Long switch commands in the JSON

`JSON_Filter.py` slices long command output taken from a switch. One-line text longer than the limit is split into shorter pieces. Short output is left as it is.

Open PowerShell in this folder and run:

```powershell
python JSON_Filter.py collection.json -o out.json
python JSON_Filter.py collection.json --command "display lldp neighbor"
```

`collection.json` is the switch capture. `out.json` is the sliced file. `--command` keeps one command, for example `display lldp neighbor`.
