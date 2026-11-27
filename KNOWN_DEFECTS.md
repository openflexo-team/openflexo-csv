# openflexo-csv — Known defects

Defects of openflexo-csv that are known and not fixed yet: symptom, what is verified, how to reproduce. Identifiers are stable and never
reused: `CSV-D-<n>`. Fixed defects go to `FIXED_DEFECTS.md`.

Status legend: `TODO` · `IN PROGRESS` · `BLOCKED` · `NOT REPRODUCED` · `DONE` · `DEFERRED`.

---

## FML

### CSV-D-1 — Rows cannot be reached through an FML path  ·  `TODO`

**GitHub:** [openflexo-team/openflexo-csv#2](https://github.com/openflexo-team/openflexo-csv/issues/2)

**Symptom.** `CSVBindingFactory` builds a `CSVDocumentCSVRowPathElement` for the path of a row (`csvData.row_5`), and that
class is marked `//TODO THIS STILL DOESNT WORK`. Workaround: the fetch request `SelectCSVRow`.

**What is verified (2026-11-26, read).** The marker is still there; the behaviour was not run again. Recorded in the former
`KNOWN_ISSUES.md` (2025, section 1) and in T-CSV-1 of the former `TA-BACKLOG.md` of openflexo-technology-adapters.

**How to reproduce.** A script that evaluates a row path on a loaded CSV document, in `TestResourceCenter/AutomatedTests`, once
the test resource center follows the standard layout.

### CSV-D-2 — The URI lookup of the model slot is a stub  ·  `TODO`

**GitHub:** [openflexo-team/openflexo-csv#3](https://github.com/openflexo-team/openflexo-csv/issues/3)

**Symptom.** `CSVModelSlot.getCSVObjectWithURI` delegates to `parseAndRetrieveObject`, which only checks the `csv://` prefix and
returns null: the model slot finds no object from its URI. The same URIs are parsed in full by `CSVConverter.parseURI`, which the
actor references use (`CSVActorReference.getModellingElement`).

**What is verified (2026-11-26, read).** The two implementations above; `getCSVObjectWithURI` has no caller in the workspace, so
nothing is affected today: this is a half-implementation waiting for its first caller. Recorded in the former `KNOWN_ISSUES.md`
(2025, section 2) and in T-CSV-1 of the former `TA-BACKLOG.md` of openflexo-technology-adapters.

**Direction.** Make the model slot delegate to the converter, so that a single URI scheme exists, or remove the unused method.
