# QualityCore — Browser Edition

Open **[QualityCore](index.html)** in any modern browser — desktop, phone or tablet — with no installation.

## What is it?

QualityCore is an APQP / PFMEA / Control Plan / PPAP / MSA / EHS management system built by **TKOT RSS**.  
It runs entirely in the browser using Pyodide (Python in WebAssembly); no server or internet connection is needed after the page loads.

## How to use

1. Open `index.html` (or the GitHub Pages link).
2. Create a client (your company / facility).
3. Set up the first administrator account.
4. Add parts and start working.

Your data is stored in your browser's IndexedDB.  
Use the **Your data** button to save a backup file (`.qcdata`) to your device — do this regularly.  
The backup file can be loaded again from any device.

## Changes in this build (November 2026)

| Area | Fix |
|------|-----|
| Bug | `/admin/system` page no longer crashes in the browser edition |
| Security | Exported data files no longer contain live session tokens |
| Security | AI key is blanked in exported data files |
| Security | Password hashes now embed the iteration count, so data files work between the browser and Windows server editions |

## Sharing with clients

Share only the `qualitycore/` folder link — **not** your Dropbox `Clients/` folder.  
Each client's data lives only in their own browser until they save a backup file.
