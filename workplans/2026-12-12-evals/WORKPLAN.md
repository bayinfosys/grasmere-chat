# Workplan 2026-12-12-evals: scored Welsh evals

New features: the evals application scores each answer against checks
its prompt declares, for knowledge and for Welsh, and runs as a
marigold application whose outputs show the scores per model.

## Goal

`marigold application start evals` sends each prompt in prompts.jsonl
to each model in models.yaml, scores every answer against the checks
the prompt declares, writes the scores per model and per group beside
the answers, and exits 0 when every request was answered; the README
gives the commands to install, run and read it.

## Context

- evals/main.py: for each model, then each prompt, one chat completion
  through the marigold API, with temperature 0.3, top_p 0.9 and
  `chat_template_kwargs = {"enable_thinking": false}`; it measures
  seconds, token counts, repetition and loops, and writes
  results.jsonl, summary.md and answers.md to /outputs; it exits 0
  when every request was answered
- evals/prompts.jsonl: twelve prompts in groups knowledge, language,
  translation, summary, writing and long; each line holds id, group,
  messages and an optional max_tokens
- evals/models.yaml: grasmere-e4b-ftpo, grasmere-e4b and the baseline
  google/gemma-4-e4b-it, which is gated on Hugging Face
- evals/marigold.toml: `[execution] command = ["python", "main.py"]`;
  the EVAL_ settings in `[environment]`
- the executor image has httpx and no YAML library; main.py reads
  models.yaml line by line
- README.md and marigold-registry.toml give the registry as
  grasmere-chat.marigold.run; the CNAME, and the address that serves
  the registry, is grasmere.marigold.run
- a run on marigold 0.8.3.dev14 (2026-12-12): grasmere-e4b-ftpo in
  4-bit across two 12 GB cards answered "Beth yw prifddinas Cymru?" in
  Welsh, naming no capital

## Findings

- the evals record each answer but judge none: whether the capital is
  Caerdydd, or whether a reply is in Welsh, is read by hand from
  answers.md (0000, 0001)
- no prompt tests the plainest Welsh: a greeting such as "Bore da"
  (0001)
- README.md and marigold-registry.toml name a registry address that
  does not resolve (0002)
- the evals README describes the outputs but not how to run the
  application or where its outputs land on the host (0003)

## Decisions

1. A prompt declares its checks in an optional `expect` list; each
   check is one of `contains`, any of the given words in the answer,
   case-insensitive, and `welsh`, the answer's share of Welsh function
   words reaching a threshold.
2. Checks are scores, reported per model and per group; the exit code
   still says only whether every request was answered, so a run
   verifies the platform whatever the models answer.
3. The Welsh measure is a fixed word list in main.py, with no model:
   deterministic and free of downloads. Judging with a model served by
   marigold is a later workplan.
4. Prompt text keeps to the words a Welsh speaker would type, accents
   included where the word needs them.

## Tasks

0000  Checks declared by each prompt
0001  A Welsh-language check and greeting prompts
0002  The registry at grasmere.marigold.run
0003  Running the evals

## Dropped
