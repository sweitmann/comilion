# RMA feature porting roadmap

This document tracks features present in
[ISLNA/sql-ledger123](https://github.com/ISLNA/sql-ledger123) (Run my Accounts /
RMA fork, v2.8.33) that may be ported into COMILION (based on SQL-Ledger
3.2.12).

Status key: **pending** · **in progress** · **done** · **skipped**

---

## New modules (files only in sql-ledger123)

| Feature | Key files | Status | Notes |
|---------|-----------|--------|-------|
| Revolut API integration | `revolut.pl`, `sql/Pg-upgrade-revolut.sql` | pending | Mojolicious app; JWT/RSA auth; bank sync |
| Bank transfers | `trf.pl`, `SL/Trf.pm`, `bin/mozilla/trf.pl` | pending | Transfer module |
| Enhanced reports | `reports.pl`, `bin/mozilla/reports.pl` | pending | Additional reporting UI |
| Graphs | `graphs.pl`, `bin/mozilla/graphs.pl` | pending | Chart/graph output |
| Checklists | `cl.pl`, `bin/mozilla/cl.pl` | pending | |
| CSV import/export | `SL/CSV.pm`, `samples/*.csv` | pending | Sample CSV templates included |
| Exchange rates | `exchangerates.pl` | pending | |
| SIE import (Sweden) | `bin/sieimport.pl` | pending | Swedish accounting standard |
| Label printer | `wlprinter.pl`, `wlprinter/` | pending | Wireless label printing |
| Custom layer | `custom.pl`, `custom_*.pl`, `bin/mozilla/custom*.pl` | pending | Per-module customization hooks |
| Base64 utility | `base64.pl` | pending | |
| Mojolicious entry | `mojo.pl` | pending | Alternative web front-end |

## New SL modules

| Module | Status | Notes |
|--------|--------|-------|
| `SL/CSV.pm` | pending | CSV handling |
| `SL/JS.pm` | pending | JavaScript helpers |
| `SL/Trf.pm` | pending | Transfers backend |

## RMA chart of accounts

| File pattern | Status |
|--------------|--------|
| `sql/RMA_*-chart.sql` | pending |
| `sql/RMA_*-gifi.sql` | pending |
| `sql/RMACH_*-chart.sql` | pending |
| `sql/RMA_Basiskontenplan*.sql` | pending |

## Database / schema

| Feature | Key files | Status |
|---------|-----------|--------|
| Revolut tables | `sql/Pg-upgrade-revolut.sql` | pending |
| Custom tables | `sql/Pg-custom_tables.sql` | pending |
| Ledger address | `sql/ledger_address.sql` | pending |
| Extended upgrade scripts | `sql/Pg-upgrade-2.8.*.sql` (many) | pending | Review individually against 3.2.x schema |

## UI / CSS

| Feature | Status |
|---------|--------|
| jQuery UI theme (`css/jquery-ui-*.css`) | pending | copied to `css/` for Phase 3 |
| Select2 (`css/select2-*.css`) | pending | copied to `css/` for Phase 3 |
| RMA theme (`css/comilion-rma.css`) | **done** | Phase 1 — adapted from sql-ledger123 |
| Menu accordion (`menuOpen`/`menuClose`) | **done** | Phase 2 — `bin/mozilla/menu.pl` |
| Menu assets (PNG/GIF) | **done** | `menu_open.png`, `menu_close.png`, `submenu_lines.png` |
| Additional themes (cognita, nkp, purple2, ie8) | pending |
| Flick calendar widget | pending |

## Infrastructure

| Feature | Key files | Status |
|---------|-----------|--------|
| Docker setup | `setup/docker/` | pending |
| Distribution metadata | `dist.json` | pending |
| MCC codes | `doc/mcc_codes.json` | pending |

## Modified core modules (require careful merge)

These exist in both repos but differ significantly. Each needs a dedicated
diff review before porting RMA changes into the 3.2.x base:

- `SL/AA.pm`, `SL/AM.pm`, `SL/BP.pm`, `SL/CA.pm`, `SL/CP.pm`
- `SL/CT.pm`, `SL/Form.pm`, `SL/GL.pm`, `SL/HR.pm`, `SL/IC.pm`
- `SL/IM.pm`, `SL/IR.pm`, `SL/IS.pm`, `SL/JC.pm`, `SL/Mailer.pm`
- `SL/Menu.pm`, `SL/OE.pm`, `SL/OP.pm`, `SL/PE.pm`, `SL/RC.pm`
- `SL/RP.pm`, `SL/User.pm`, `SL/VR.pm`
- All `bin/lynx/*.pl` and `bin/mozilla/*.pl` wrappers
- `menu.ini`, `menu.pl`, `setup.pl`

## Features in SQL-Ledger 3.2.x not in RMA fork

These are native to the COMILION base and should be preserved:

- `SL/PM.pm`, `SL/RD.pm`, `SL/SM.pm` — project management, recurring
  documents, salesmen
- `bin/mozilla/cm.pl`, `js.pl`, `rd.pl`, `sm.pl`, `sr.pl`
- Newer upgrade scripts (`sql/Pg-upgrade-3.*.sql`)
- `doc/templates/`, `doc/faq.html`, `doc/UPGRADE`

---

## Suggested porting order

1. **CSV import/export** (`SL/CSV.pm`, samples) — low risk, high utility
2. **SIE import** — useful for Swedish users
3. **Exchange rates** — standalone script
4. **Enhanced reports / graphs** — UI additions
5. **Bank transfers** — new module + schema
6. **Revolut integration** — external API, separate Mojolicious app
7. **Custom layer** — architectural; port last or adapt per module
8. **Core module merges** — ongoing, feature-by-feature

Update the **Status** column as work progresses.
