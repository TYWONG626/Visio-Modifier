This folder is enough to host the webpage. You do not need local-run.

  Client\    optional upload script. Put your four files in Client\inputs.
  Server\    the program, the guides, and the flowcharts.

Open CMD in Server. Use 64-bit Python 3.10 or newer.

  cd Server
  pip install -r requirements.txt
  python -c "import secrets; print(secrets.token_urlsafe(32))"
  set API_KEY=paste-the-string-here
  python -m uvicorn api.main:app --host 0.0.0.0 --port 8000

Leave that window open. On this PC open http://127.0.0.1:8000/docs and click Authorize. The header name is X-API-Key. Paste the same key.

Upload four files on POST /run-to-compare: a zip of the Visio drawings, a DNAC export, an NCE export, and an LLDP neighbors Excel. The page cannot convert an LLDP JSON file. Convert it first with Server\data\LLDP\LLDP_JSON_to_Excel.py, then upload the Excel.

Another computer on the same network uses http://<this PC's IPv4>:8000/docs. Run ipconfig and read IPv4 Address.

To stop the server, press Ctrl+C in that window. A restart forgets job ids that were only in memory.

Step rules are in Server\README.md. Flowcharts are in Server\docs.
