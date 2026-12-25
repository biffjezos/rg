# Status (2026-12-24)

## Next (owner, 2026-12-24; see DECISIONS.md and plan revision 6)

| Item | Who | State |
|---|---|---|
| Attention and audio encoding through cuBLAS | hmmly-ml, then fahrstuhlmusik | done (hmmly-ml PR #29, fahrstuhlmusik PR #42); untested on a card |
| Norms, position encoding, activation, loss, optimizers, stored weights | hmmly-ml | half precision on CUDA done (hmmly-ml PR #30), untested on a card; rest open |
| Server parts (shared server, session, storage) | fahrstuhlmusik, hmmly-ml | steps 1-5 allowed; artifact storage and routes done (hmmly-ml PR #32); latest-version lookup done (hmmly-ml PR #33); artifact-only router and single-version delete done (hmmly-ml PR #34); fahrstuhlmusik adopted it (PR #48) |
| Shared deployment approach | fahrstuhlmusik first | done in fahrstuhlmusik (PR #42); see deploy/README.md |
| Updated README for fahrstuhlmusik | fahrstuhlmusik | open |
| Different locations and backends for training and generation | fahrstuhlmusik, hmmly-ml | separate training and generation servers first; then backends |
| More than one GPU for training and generation | hmmly-ml, fahrstuhlmusik | done (hmmly-ml PR #31, fahrstuhlmusik PR #46), never run on a card |

After the RTX 5090 card test: FP8, own kernels.
scriptonait, fsd-17 and bbn importing the new libraries: another day.

## First card test (owner, GTX 1070, relayed by hmmly-ml)
All 6 checks passed. Generation 103 frames/s (real time needs 150). Training 24.7 s per step (12 layers, width 768, context 4500).

## Repositories

| Repository | Now |
|---|---|
| hmmly-media | PR #11 merged, idle |
| hmmly-ml | PR #32 merged (model files stored and served as streams, list, delete); PR #34 merged (artifact storage complete for fahrstuhlmusik) |
| hmmly-security | PR #2 merged; no CI workflow and no v0.7.0 tag yet |
| fahrstuhlmusik | PR #48 merged (models and checkpoints in the shared artifact store; users select graphics cards; a finished job removes only the audio it trained on) |
| scriptonait | PR #108 merged; paused |
| fsd-17 | test token change requested, not merged; paused |
| bbn | paused |

## Waiting on the owner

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
- D-13: Miri is off (owner). Re-enable when fahrstuhlmusik works and run it over everything added meanwhile.
- D-14: LLM generation must reuse the audio sampler (one shared one) when it moves to hmmly-ml.
- D-18: fahrstuhlmusik keeps its own audio file decoding until it adopts hmmly-audio.
- D-19: scriptonait keeps its copy of the generated-text checks until it adopts hmmly-text.
- D-20: fahrstuhlmusik commits no Cargo.lock, so every image build resolves dependency versions anew.
- D-21: scriptonait keeps its instruction-format code until it adopts hmmly-instruct.
- D-22: scriptonait keeps its corpus code until it adopts hmmly-corpus.
- D-23: document extraction stays in scriptonait: the PDF library can abort the process on a crafted file, and licences are undecided.
- D-24: fahrstuhlmusik keeps its own model-file code beside hmmly-ml's until it adopts training.
- D-26: fahrstuhlmusik still holds model code that plan revision 4 puts in hmmly-ml: the Spectral model and its CUDA kernels, and the Transformer model's shape, file format and new-weight code.

## Later (after everything else)
- Rust GPU code instead of CUDA C++. Candidates seen 2026-12-24: NVIDIA cuda-rust (cuTile Rust, cuda-oxide), both early stage; cuTile Rust needs Ampere or newer.
- Once everything works: find a way to support cards that need CUDA below 13 and those that need 13 (or drop Pascal). Until then CUDA 12.9.x.
