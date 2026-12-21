# type

Spatial knowledge graph app inside **Carbon Suite**.

## Features
- Force-directed canvas with `[[Title|rel]]` links and autocomplete.
- Relation types: `ref`, `supports`, `derived_from`, `contradicts`.
- Note states: `spark`, `canon`, `tension`, `deprecated`.
- Lenses (`All`, `Tensions`, `Ego`), **Tune** palette/motion controls, and JSON/Markdown export & import.

## Storage
- IndexedDB database: `type_v01_vault` (stores `docs`, `blocks`, `edges`, and `meta`).
- Includes `tombstones` in JSON export/import so deleted note titles do not immediately resurrect.
