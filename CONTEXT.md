# CONTEXT.md — build brief for the agent (make.fun tiny-spreadsheet-01-run-20261201)

Entry: a Node 22 `main.ts` spreadsheet evaluator, repo budget 8,192 bytes total (LICENSE+README included), so keep code minified/dense.

Contract (verbatim constraints from kit rules):
- Read every `/input/<id>/workbook.txt` (UTF-8; one cell per line `<ref>\t<content>`, lines end with newline).
- Write `/output/<id>/values.txt`: one line `<ref>\t<value>` for every formula cell, each ending in newline, in any order.
- Value format: number = JavaScript `String(x)` (0 for minus zero); text = JSON string; boolean = TRUE/FALSE; error = one of #DIV/0! #VALUE! #REF! #NAME? #N/A #NUM! #CIRC!.
- Formula subset: references/ranges (with `$` absolutes), arithmetic `+ - * / ^` (left-assoc `^`), postfix `%`, prefix `-`/`+`, `&`, comparisons, and SUM AVERAGE MIN MAX COUNT IF VLOOKUP INDEX MATCH CONCAT LEFT RIGHT LEN DATE YEAR MONTH DAY, with #CIRC! for formula cells on a reference cycle.
- Semantics MUST match kit's program/generator/subject/sheet.mjs exactly (first-error propagation, coercion rules, 15-significant-digit text conversion, Excel serial dates with serial 61 = 1900-03-01, blank = 0, ranges only where marked reference args).
- The scored set is drawn after the deadline from a drand round; correctness against sheet.mjs semantics is everything; score is 1,000 x mean points per instance (max 1,000,000), and a reward needs beating the house baseline.
- README must keep the three live make.fun badges; LICENSE is the kit's starter MIT text byte for byte.
- main.ts, README.md and LICENSE written for this entry.
