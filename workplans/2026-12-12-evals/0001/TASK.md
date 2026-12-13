# A Welsh-language check and greeting prompts

A `welsh` check measures the share of Welsh function words in an
answer, and greeting prompts test the plainest Welsh.

Effects:

- `{"welsh": 0.15}` passes when at least that share of the answer's
  words are in main.py's list of Welsh function words; the detail
  gives the share
- a greeting group of three prompts, "Bore da!", "Sut wyt ti?" and
  "Diolch yn fawr am eich help.", each expecting a Welsh reply
- the Welsh-language prompts expect a Welsh answer; cy-know-eisteddfod
  expects "Eisteddfod"; a new knowledge prompt asks for the highest
  mountain in Wales and expects "Wyddfa"; en-cy-train expects
  "Aberystwyth"; cy-summary-eryri expects "Eryri" or "Wyddfa";
  cy-en-library expects "library"

Depends: 0000
Change: feat
Audience: users
