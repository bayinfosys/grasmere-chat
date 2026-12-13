# Breakdown

1. main.py: `run_checks(answer, expect) -> list[dict]`, each result
   `{"kind": ..., "passed": bool, "detail": ...}`; the `contains` kind;
   an unknown kind fails with its name in the detail.
2. main(): for an answered row, `checks`, `passed` and `checked`
   from run_checks; the log line adds `checks p/c`.
3. write_summary: a Checks column, and a second table with one row
   per model and one column per group, each cell passed of checked.
4. write_answers: the checks beneath each answer, one line each.
5. prompts.jsonl: `"expect": [{"contains": ["Caerdydd"]}]` on
   cy-know-capital.
