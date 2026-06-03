# COMILION

COMILION is a web-based ERP and double-entry accounting system, derived from
[SQL-Ledger](https://github.com/ISLNA/sql-ledger) (Dieter Simader / DWS Systems,
version 3.2.12). Features from
[SQL-Ledger123](https://github.com/ISLNA/sql-ledger123) (Armaghan Saqib /
Run my Accounts community fork) are integrated step by step.

## Lineage

| Source | Repository | Version | Role |
|--------|------------|---------|------|
| Base | [ISLNA/sql-ledger](https://github.com/ISLNA/sql-ledger) | 3.2.12 | Foundation — Dieter Simader's original |
| Features | [ISLNA/sql-ledger123](https://github.com/ISLNA/sql-ledger123) | 2.8.33 | RMA / Run my Accounts fork — features ported selectively |

Both upstream projects are maintained by the
[International SQL-Ledger Network Association (ISLNA)](https://github.com/ISLNA/).

## Project layout

```
comilion/              ← working tree (this repository)
comilion-base/
  sql-ledger-main/     ← reference copy of ISLNA/sql-ledger
  sql-ledger123-main/  ← reference copy of ISLNA/sql-ledger123
```

Reference copies in `comilion-base/` are kept for diffing and cherry-picking
RMA features. They are not part of the COMILION runtime.

## Development approach

1. **Start from SQL-Ledger 3.2.12** — preserve upstream architecture and
   upgrade path.
2. **Port RMA features incrementally** — each feature is reviewed, adapted to
   the 3.2.x codebase, and documented before merge.
3. **Track progress** in `docs/RMA-FEATURES.md`.

COMILION ships with the RMA-inspired theme **`comilion-rma.css`** as the default
stylesheet for login and admin. The original **`sql-ledger.css`** is unchanged and
selectable under System → Defaults → Stylesheet.

Phase 1 (CSS) and Phase 2 (menu) are complete. Phase 3 will add jQuery/Select2
via `SL/Form.pm` when you are ready.

## Core features (inherited from SQL-Ledger)

- Double-entry accounting
- Accounts payable / receivable
- Inventory and assembly
- Multi-currency support
- Customizable document templates (HTML, TeX, text)
- Web-based interface (Perl + SQL backend)
- Multi-language support

## License

GNU General Public License v2 — inherited from SQL-Ledger.
