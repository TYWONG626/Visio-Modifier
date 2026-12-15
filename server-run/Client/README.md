Optional. The docs page can upload the four files without this script.

Put your own files in inputs\:

  visio.zip
  a DNAC CSV or Excel
  an NCE CSV or Excel
  an LLDP JSON, or the neighbors Excel

Those files are not included. The server must already be running. From this folder:

  pip install requests
  python call_api.py --address http://127.0.0.1:8000 --key YOUR_KEY

YOUR_KEY is the API_KEY from the window that started the server. prepare_inputs.py converts an LLDP JSON with the scripts in ..\Server\data.
