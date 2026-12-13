# Security policy

## Supported versions

Security fixes are made for the latest release only. Please update to it before reporting.

| Version | Supported |
|---|---|
| latest release (1.0.0 at the time of writing) | yes |
| older releases | no |

## Reporting a vulnerability

Report security problems by opening an issue on the GitHub page
(https://github.com/hamzat000/Recurve-tumor/issues). Include the Recurve version, the impact, and steps to
reproduce. Because issues are public, give a short description first if the details could enable misuse, and
say that more details are available. Do not include unpublished data.

Reports are acknowledged as soon as possible. A fixed problem is noted in the changelog, crediting the reporter
unless they ask otherwise.

## What Recurve does that matters for security

- Recurve is not code-signed. Download it only from the releases page
  (https://github.com/hamzat000/Recurve-tumor/releases) or Zenodo (https://doi.org/10.5281/zenodo.25098960),
  and compare each file with `SHA256SUMS.txt` on the release page (in PowerShell:
  `Get-FileHash <file> -Algorithm SHA256`).
- Recurve uses no network connection. It sends no data anywhere and downloads nothing.
- It runs as one program with your user rights and starts no other software, apart from opening the results
  folder in File Explorer when you ask.
- It reads your spreadsheet and never changes it. Macros in `.xlsm` files are never run. Results go to a new
  folder inside the output folder you choose.
- Next to the spreadsheet it may save small settings files (`<name>.recurve-calls.json`,
  `.recurve-columns.json`, `.recurve-groups.json`, `.recurve-selection.json`) holding your recurrence calls,
  column mapping and group choices. If that folder cannot be written to, calls are kept in
  `%LOCALAPPDATA%\Recurve\caller` instead. "Save a copy with these calls..." writes a new workbook beside the
  original.
