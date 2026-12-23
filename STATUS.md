# Status (2026-12-23)

| Repository | Now | Next |
|---|---|---|
| hmmly-media | screenplay detection (e5a4b48) allowed, PR pending | mix, qa, instruct, corpus; then hmmly-audio, document extraction |
| hmmly-ml | PR #16 merged; tokenizer switch (cd32936) allowed, PR pending | hmmly-ml-audio (Full-Song model) |
| hmmly-security | PR #1 merged (0fa89f3) | remove HS256 (in progress) |
| fahrstuhlmusik | Dataset delete and training fixes (9730101) allowed, PR pending | import generation from hmmly-ml |
| scriptonait | License removal allowed (131d6b8), push pending | server token change; adopt libraries |
| fsd-17 | Test token change requested | import from libraries |
| bbn | No open request | - |

## Waiting on the owner
- scriptonait: recover or drop the unpushed v25 work?

## Known debts
- D-01: scriptonait keeps copies of library code (for example bench.rs).
- D-04: one-row matvec pair in hmmly-ml: delete or re-justify at the SIMD step.
- D-05: tokenizer copy in hmmly-ml until it adopts hmmly-tokenizer.
- D-06: model configuration copy in hmmly-ml until scriptonait adopts it.
- D-07: scriptonait keeps prep.rs until it adopts hmmly-text.
- D-08: scriptonait keeps screenplay.rs until it adopts hmmly-text.
