# Breakdown

1. main.py: WELSH_WORDS, a frozen set of about sixty Welsh function
   words and common verb forms, leaving out words that are also
   English, such as i, a, am, hi and dim, so English text scores near
   0; `welsh_share(text)`, the share of words() in that set.
2. run_checks: the `welsh` kind, passing at or above its threshold.
3. prompts.jsonl: the greeting group first, each with max_tokens 128;
   `expect` on the existing prompts as TASK.md lists, with
   `{"welsh": 0.15}` on every prompt answered in Welsh;
   cy-know-mountain, "Beth yw'r mynydd uchaf yng Nghymru?", expecting
   "Wyddfa".
