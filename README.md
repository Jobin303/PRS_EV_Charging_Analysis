# EV charging analysis

This project uses Python and Jupyter to analyze EV charging sessions. The main notebook lives in the project root. Learning exercises are in `practice/`, generated figures and tables go in `outputs/`, and slides go in `presentation/`.

## Local setup

From the project root, run these commands in PowerShell.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Save the dataset as `data/df_lv.csv`. Open the project in VS Code and select the Python interpreter in `.venv` as the notebook kernel. Read the CSV with `sep=";"`.

## Dataset snapshot

The file contains charging-session start and end times, duration in seconds, energy in watt-hours, identifiers, and a charging-point category.

| Property | Local snapshot |
|---|---|
| Download source from the file's Windows metadata | [df_lv.csv](https://d1269bxe5ubfat.cloudfront.net/obelisoe/rawData/df_lv.csv?v=1) |
| Download date | Unconfirmed |
| Local file creation date | 2026-12-06 |
| Version information | The download URL includes `v=1`. |
| File size | 547,537,365 bytes |
| Data rows | 5,848,006 |
| Earliest session start | 2025-04-14 00:00:00 |
| Latest session end | 2025-12-01 18:43:18 |
