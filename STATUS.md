# Status (2026-12-25)

## Next (order set by the owner, 2026-12-25)

| # | Item | Who | State |
|---|---|---|---|
| 1 | Half precision on wgpu (part 6 of 6) | hmmly-ml | done (PR #43), untested on a card |
| 1 | Cleanup, as soon as possible: D-04, D-10, D-11, D-13 (D-14 when LLM generation moves) | hmmly-ml | after part 6 |
| 1 | All code for fahrstuhlmusik, small fixes included, before the owner tests | fahrstuhlmusik | started |
| 2 | Owner tests: a Pascal card and an RTX 5090 remote; a few local generation and training tests | owner | after 1 |
| 3 | Go through fahrstuhlmusik once more with its agent for improvements in security, coupling and duplication | gate, fahrstuhlmusik | after 2 is ready |
| 4 | Own kernels and FP8 | hmmly-ml | after 3 and the RTX 5090 test |
| 5 | fsd-17: use the shared libraries (bearer tokens only from hmmly-security) | fsd-17 | waits for items 1-3 and the owner's tests; then the owner and the gate talk |
| 6 | fsd-17: training and generation on a GPU | fsd-17 | same; data transfer to be discussed first |

Done, untested on a card: attention and audio encoding through cuBLAS; half precision for
norms, position encoding, activation, loss, optimizers and stored weights on CUDA; server
parts; more than one GPU on CUDA. Open in fahrstuhlmusik: it creates fp32 models only, so half
storage for training is not used yet. The shared deployment approach is done in fahrstuhlmusik (deploy/README.md).

Postponed: hmmly-security, login included. scriptonait and bbn: another day.

fsd-17 goals after the libraries: near real-time generation on a remote GPU; more detailed depth
and segmentation maps and 3D world; fill holes and estimate unseen backsides of objects.
Requirements: walking and cycling speed; the server may compute only a few frames per second
while the 3D view on the client stays fluid; update rate is a user setting; live camera and video
files both stay; any phone with one camera, extra phone abilities used when present.

## First card test (owner, GTX 1070, relayed by hmmly-ml)
All 6 checks passed. Generation 103 frames/s (real time needs 150). Training 24.7 s per step (12 layers, width 768, context 4500).

## Repositories

| Repository | Now |
|---|---|
| hmmly-media | PR #12 merged (spectrogram and EnCodec input conversion); idle |
| hmmly-ml | PR #43 merged (all backends, part 6 of 6: half storage on wgpu); card detection for wgpu, then cleanup |
| hmmly-security | PR #2 merged; no CI workflow and no v0.7.0 tag yet |
| fahrstuhlmusik | PR #50 merged (step 1 of 6: current libraries, fixed versions, small fixes); step 2 next |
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
- D-24: closed (fahrstuhlmusik uses hmmly-ml's model-file code since PR #49).
- D-26: closed (model code moved to hmmly-ml: hmmly-ml PRs #35-#37, fahrstuhlmusik PR #49).

## Later (after everything else)
- Rust GPU code instead of CUDA C++. Candidates seen 2026-12-24: NVIDIA cuda-rust (cuTile Rust, cuda-oxide), both early stage; cuTile Rust needs Ampere or newer.
- Once everything works: find a way to support cards that need CUDA below 13 and those that need 13 (or drop Pascal). Until then CUDA 12.9.x.
