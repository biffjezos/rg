# Status (2026-12-23)

| Repository | Now | Next |
|---|---|---|
| hmmly-media | Tokenizer merged (432b824); hmmly-text (70dfb2c) allowed, PR pending | rest of data preparation, hmmly-audio, document extraction |
| hmmly-ml | d03281f (model configuration) allowed; PR pending | adopt hmmly-tokenizer and hmmly-random, delete own copy |
| hmmly-security | [PR #1](https://github.com/biffjezos/hmmly-security/pull/1) open | owner merges; release-job split later |
| fahrstuhlmusik | [PR #21](https://github.com/biffjezos/fahrstuhlmusik/pull/21) merged | own follow-ups; import from libraries |
| scriptonait | License removal allowed (131d6b8), push pending | server token change; adopt libraries |
| fsd-17 | Test token change requested | import from libraries |
| bbn | No open request | - |

## Waiting on the owner
- Music generation for fahrstuhlmusik: library only, or temporary code in the app?
- hmmly-security: remove shared-secret (HS256) tokens?
- fahrstuhlmusik: should it get a real dataset delete?
- scriptonait: recover or drop the unpushed v25 work?

## Known debts
- D-01: scriptonait keeps copies of library code (for example bench.rs).
- D-04: one-row matvec pair in hmmly-ml: delete or re-justify at the SIMD step.
- D-05: tokenizer copy in hmmly-ml until it adopts hmmly-tokenizer.
- D-06: model configuration copy in hmmly-ml until scriptonait adopts it.
- D-07: scriptonait keeps prep.rs until it adopts hmmly-text.
