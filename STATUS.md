# Status (2026-12-23)

## Priority (owner, 2026-12-23)
1. fahrstuhlmusik complete (app and server): train and generate music on NVIDIA GPUs.
2. The core libraries (hmmly-ml, hmmly-media, hmmly-security) as needed for 1, then the rest of the plan.
3. scriptonait, fsd-17, bbn: report only; no further work until 1 is done.

| Repository | Now | Next |
|---|---|---|
| hmmly-media | text modules allowed, PR pending; document extraction deferred | qa, instruct, corpus; then hmmly-audio, document extraction |
| hmmly-ml | CPU generation and CUDA inference merged (not yet tested on a card); EnCodec decoder in review | generation loop, CUDA Pascal inference, EnCodec decoder, training, CUDA training, encoder, capability report |
| hmmly-security | PR #2 merged, HS256 gone | owner installs CI workflows, then tag v0.7.0 |
| fahrstuhlmusik | GPU check allowed, PR pending; then adopt generation | delete Burn/candle; adopt hmmly-ml |
| scriptonait | License removal allowed (131d6b8), push pending | server token change; adopt libraries |
| fsd-17 | Test token change requested | import from libraries |
| bbn | No open request | - |

## Waiting on the owner

- May hmmly-media use four MPL-2.0 parts (selectors, cssparser, cssparser-macros, dtoa-short) for finding the main text of a web page?
- scriptonait: recover or drop the unpushed v25 work?

## Known debts
- D-01: scriptonait keeps copies of library code (for example bench.rs).
- D-04: one-row matvec pair in hmmly-ml: delete or re-justify at the SIMD step.
- D-05: closed (hmmly-ml uses hmmly-tokenizer).
- D-06: model configuration copy in hmmly-ml until scriptonait adopts it.
- D-07: scriptonait keeps prep.rs until it adopts hmmly-text.
- D-08: scriptonait keeps screenplay.rs until it adopts hmmly-text.
- D-09: scriptonait keeps mix.rs until it adopts hmmly-text.
- D-10: hmmly-ml-llm-ops also serves audio; rename to a neutral name.
- D-11: move the kernel launch helper to hmmly-compute-cuda before a second kernel crate needs it.
- D-12: fahrstuhlmusik keeps its own resampling until it adopts hmmly-audio.
- D-13: Miri is off (owner). Re-enable when fahrstuhlmusik works and run it over everything added meanwhile.
- D-14: LLM generation must reuse the audio sampler (one shared one) when it moves to hmmly-ml.
- D-18: fahrstuhlmusik keeps its own audio file decoding until it adopts hmmly-audio.
- D-19: scriptonait keeps its copy of the generated-text checks until it adopts hmmly-text.
- D-20: fahrstuhlmusik commits no Cargo.lock, so every image build resolves dependency versions anew.
- D-21: scriptonait keeps its instruction-format code until it adopts hmmly-instruct.
- D-22: scriptonait keeps its corpus code until it adopts hmmly-corpus.
- D-23: document extraction stays in scriptonait: the PDF library can abort the process on a crafted file, and licences are undecided.
