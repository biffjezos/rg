# Status (2026-12-26)

## Next, in this order (owner, 2026-12-26)

| # | Item | Who | State |
|---|---|---|---|
| 1 | scriptonait uses hmmly-ml and deletes its own copies (D-01, D-06, D-14) | scriptonait | PR #125 approved, waiting for merge |
| 2 | Cleanup: D-28, D-29 | hmmly-ml | after 1 |
| 3 | All code for fahrstuhlmusik, small fixes included, before the owner tests | fahrstuhlmusik | after 2 |
| 4 | Owner tests: a Pascal card and a remote RTX 5090, then a review of fahrstuhlmusik | owner, gate | after 3 |
| 5 | Own kernels and FP8 | hmmly-ml | after 4 |
| 6 | fsd-17: shared libraries, then training and generation on a GPU | fsd-17 | after 4 |
| 7 | Miri on again (D-13) | all | once fahrstuhlmusik works |

Show the owner this plan after each item is done. Stop before the distillation / teacher job.

Data preparation: done (2026-12-26). It lives in hmmly-media.

Owner: agents not needed for the very next step are paused; the gate wakes them.

Done, untested on a card: attention and audio encoding through cuBLAS; half precision for
norms, position encoding, activation, loss, optimizers and stored weights on CUDA; server
parts; more than one GPU on CUDA. Open in fahrstuhlmusik: it creates fp32 models only, so half
storage for training is not used yet. The shared deployment approach is done in fahrstuhlmusik (deploy/README.md).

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
| hmmly-media | PRs up to #32 merged |
| hmmly-ml | PRs up to #70 merged; ready for scriptonait |
| hmmly-security | PRs up to #10 merged; no v0.7.0 tag yet |
| fahrstuhlmusik | data preparation done (PRs #58 to #60) |
| scriptonait | PRs up to #124 merged |
| fsd-17 | data preparation done (PRs #4 to #7); the rest waits |
| bbn | PRs up to #160 merged |

## Known debts
- D-01: scriptonait keeps copies of library code (for example bench.rs).
- D-05: closed (hmmly-ml uses hmmly-tokenizer).
- D-06: model configuration copy in hmmly-ml until scriptonait adopts it; scriptonait still keeps older copies of hmmly-ml crates (hmmly-compute, hmmly-compute-cuda, hmmly-ml-llm).
- D-07: closed (scriptonait PR #112).
- D-08: closed (scriptonait PR #111).
- D-09: closed (scriptonait PR #111).
- D-13: Miri is off (owner). Re-enable when fahrstuhlmusik works and run it over everything added meanwhile.
- D-14: one shared sampler for audio and the language model is in hmmly-ml; closes when scriptonait adopts it.
- D-18: closed (fahrstuhlmusik PR #59).
- D-19: closed (scriptonait PR #111).
- D-21: closed (scriptonait PR #119, #120).
- D-22: closed (scriptonait PR #121).
- D-23: closed (scriptonait PR #113 to #118).
- D-24: closed (fahrstuhlmusik uses hmmly-ml's model-file code since PR #49).
- D-26: closed (model code moved to hmmly-ml: hmmly-ml PRs #35-#37, fahrstuhlmusik PR #49).
- D-27: closed (hmmly-media PR #23).
- D-28: audio and the language model save the optimizer state in two formats; make it one after the nine moves.
- D-29: CUDA has two attention kernels (audio recomputes, the language model keeps a table), and each GPU trainer repeats the mean, norm and clip arithmetic; make one of each after the moves, nothing slower.
- D-30: closed (hmmly-ml PR #66, fsd-17 PR #7: one generator, in hmmly-pseudorandom).
- D-31: scriptonait publishes its web page without waiting for the server image build (rule: publish after it succeeds).

## Later (after everything else)
- Rust GPU code instead of CUDA C++. Candidates seen 2026-12-24: NVIDIA cuda-rust (cuTile Rust, cuda-oxide), both early stage; cuTile Rust needs Ampere or newer.
- Once everything works: find a way to support cards that need CUDA below 13 and those that need 13 (or drop Pascal). Until then CUDA 12.9.x.
