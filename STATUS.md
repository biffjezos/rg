# Status (2026-12-25)

## Next (order set by the owner, 2026-12-25)

| # | Item | Who | State |
|---|---|---|---|
| 0 | Every app moves its data-preparation code to hmmly-media and deletes its copy. Ahead of everything below; the owner's tests come last | hmmly-media, all app agents | one step after another, see below |
| 1 | Half precision on wgpu (part 6 of 6) | hmmly-ml | done (PR #43), untested on a card |
| 1 | Cleanup, as soon as possible: D-10, D-11, D-13 (D-14 when LLM generation moves; D-04 done, PR #46) | hmmly-ml | after part 6 |
| 1 | All code for fahrstuhlmusik, small fixes included, before the owner tests | fahrstuhlmusik | started |
| 2 | Owner tests: a Pascal card and an RTX 5090 remote; a few local generation and training tests | owner | after 1 |
| 3 | Go through fahrstuhlmusik once more with its agent for improvements in security, coupling and duplication | gate, fahrstuhlmusik | after 2 is ready |
| 4 | Own kernels and FP8 | hmmly-ml | after 3 and the RTX 5090 test |
| 5 | fsd-17: use the shared libraries (bearer tokens only from hmmly-security) | fsd-17 | data preparation started; the rest waits for items 1-3 and the owner's tests |
| 6 | fsd-17: training and generation on a GPU | fsd-17 | same; data transfer to be discussed first |

## Item 0, one step after another

Owner: agents not needed for the very next step are paused; the gate wakes them.

| Step | Who | State |
|---|---|---|
| a | hmmly-ml: pin of hmmly-media 038273c | done (PR #52) |
| b | fahrstuhlmusik: dataset rules and spectral input | done (PR #58, #59, #60) |
| c | hmmly-media: saved documents, PDF, current HTML parser, no page or file limits | done (PR #19 to #27) |
| d | scriptonait: adopt the rest | done (PR #110 to #121) |
| e | fsd-17: list and move | done (PRs #4 to #7, merged 2026-12-26) |
| f | hmmly-media, then scriptonait: one library call that turns a document into plain text (today the page picks the steps and decodes character sets itself) | hmmly-media, scriptonait | hmmly-media done (PR #32); scriptonait started |

Item 0 closes with step f. Then its section here is removed and every agent deletes its own copies of the data-preparation plan. The download job and `llm-core/src/json.rs` stay in scriptonait: they are not data preparation.

Owner (2026-12-26): show the updated plan in order after each item is done, and stop before the distillation / teacher job.

bbn has no data preparation to move. Its switch to hmmly-security is merged (PR #159). Next: hmmly-ml compares what scriptonait still copies.

Done, untested on a card: attention and audio encoding through cuBLAS; half precision for
norms, position encoding, activation, loss, optimizers and stored weights on CUDA; server
parts; more than one GPU on CUDA. Open in fahrstuhlmusik: it creates fp32 models only, so half
storage for training is not used yet. The shared deployment approach is done in fahrstuhlmusik (deploy/README.md).

Owner, later the same day: bbn's security code moves to hmmly-security now. scriptonait and other bbn work: another day.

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
| hmmly-media | PRs up to #31 merged |
| hmmly-ml | PRs #48, #49 merged; then one codec interface, automatic precision, data preparation, several cards on wgpu |
| hmmly-security | PRs up to #10 merged; no v0.7.0 tag yet |
| fahrstuhlmusik | data preparation done (PRs #58 to #60) |
| scriptonait | PRs up to #123 merged (server token via hmmly-security, cargo-deny) |
| fsd-17 | data preparation done; the rest waits |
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

## Later (after everything else)
- Rust GPU code instead of CUDA C++. Candidates seen 2026-12-24: NVIDIA cuda-rust (cuTile Rust, cuda-oxide), both early stage; cuTile Rust needs Ampere or newer.
- Once everything works: find a way to support cards that need CUDA below 13 and those that need 13 (or drop Pascal). Until then CUDA 12.9.x.
