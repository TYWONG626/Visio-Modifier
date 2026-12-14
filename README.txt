This folder is the whole local run. You do not need a webpage, and you do not need any other folder.

Put your own files here. DNAC, NCE, LLDP, and Visio drawings are not included.

  drawings\     Visio .vsdx files, in a dated folder such as Visio 25-11-2026\SSP\SSP-LAN.vsdx
  data\DNAC\    DNAC export, CSV or Excel
  data\NCE\     NCE export, plus merge_nce_ap_with_lldp.py
  data\LLDP\    LLDP JSON or the neighbors Excel, plus LLDP_JSON_to_Excel.py
  data\by_date\ optional dated copies

Open CMD in this folder. Use 64-bit Python 3.10 or newer.

  pip install -r requirements.txt

Convert, still inside this folder:

  cd data\LLDP
  python LLDP_JSON_to_Excel.py --json lldp-job-217.json --out LLDP_job_217-12-3-2026.xlsx

  cd ..\NCE
  python merge_nce_ap_with_lldp.py --nce deviceinfo.csv --lldp ..\LLDP\LLDP_job_217-12-3-2026.xlsx --out NCE_AP_with_LLDP-12-3-2026.xlsx

  cd ..\..

Then run the pipeline. Use your own file names.

  python run_full_pipeline.py --skip-spacing --soft --all --allow-mixed-exports --drawings drawings --dnac data\DNAC\Devices-12-3-2026.csv --nce data\NCE\NCE_AP_with_LLDP-12-3-2026.xlsx --lldp data\LLDP\LLDP_job_217-12-3-2026.xlsx

Results are written in Results\. Edited drawings are written in work\CDN\. The files in drawings\ are not changed.

The full flag list and the step rules are in README.md. The flowcharts are in docs\.
