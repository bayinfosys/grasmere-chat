# Checks declared by each prompt

A prompt in prompts.jsonl may declare an `expect` list of checks;
main.py scores each answer against them and reports the scores.

Effects:

- a prompt line may hold `"expect": [{"contains": ["Caerdydd"]}]`; a
  `contains` check passes when the answer holds any of the words,
  case-insensitive
- each row of results.jsonl holds `checks`, each check with its kind
  and whether it passed, and `passed` and `checked` counts
- summary.md gains a Checks column, passed of checked, per model, and
  a table of passed checks per model and group
- answers.md shows each answer's checks beneath it
- cy-know-capital expects "Caerdydd"
- the exit code is unchanged: 0 when every request was answered

Depends: none
Change: feat
Audience: users
