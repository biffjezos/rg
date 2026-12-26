# Status (2026-12-26)

## Current priority: fahrstuhlmusik after the owner's test (2026-12-26)

The owner tested build cd4487a. Its points, by the owner's numbers:

| Points | State |
|---|---|
| 4 same server twice, 8 published model, 9 counts, 11 and 14 training stage, both errors | done (PR #70) |
| 3 Recordings tab | done (PR #71); saving to disk open |
| 2 processing lags the browser | open (one record per recording done) |
| 1 choose where training runs | open; browser generation done (PR #73), never run on a GPU |
| 5, 6, 7, 10, 12, 13 | open |

Added since, in the owner's priority: tokenizing in the browser (library function merged, hmmly-ml PR #73; server adopts it, PR #76 merged; browser part published as a09f646, WebGPU never run); saving recordings and libraries (hmmly-library merged, app part open); training pauses while generating on one GPU (merged, PR #74, not run on a GPU); parameter count and saving a new model before training (merged, PR #75); then preprocessing on the server (GPU if faster), with the choice to upload originals, processed audio or tokens, then feeding the server as needed (as an alternative to uploading everything), then stop (owner). Not to be started: default folder, button progress, browser training, checkpoint sending.

Next after browser tokenizing: upload of original files, tokenized on the server, before saving libraries (merged, PR #80; M4A and MP4 still go decoded).
Now (owner): saving recording libraries to file, tokens included (started; builds on 3c3db99, not yet merged).
Then: create and save a model in the browser without a server (the server way stays).

Also added: the training server sends each checkpoint to the generation server (not to be started for now).

Also done: server status light, Libraries page with Models and Recordings, review findings (PRs #66 to #68), tunnel error messages (PR #72; the cause of the owner's tunnel failure is unknown).


## Agreed with the owner (the gate checks every review against this list)

| Agreed | State |
|---|---|
| 1 choose where training runs: server, this computer's CPU or WebGPU | open (browser training not started) |
| 2 processing music does not freeze or lag the browser | merged (PR #81, longest stall 61 ms in test); owner to confirm |
| 3 Recordings tab; survives reloads with processing state; processed files can be saved to file; independent of any server | tab done; saving in work |
| 4 model library with the same server twice; 8 published model; 9 counts; 11 and 14 training stage; both errors | done |
| 5 parameter count and RAM/VRAM hint | done |
| 6 save a new model to file before training, without a server | only through a server; ordered |
| 7 prepare recordings on WebGPU if faster | built; never run on WebGPU |
| 10 starting training does not stop preprocessing | open (not reproduced) |
| 12 default folder on the local disk | not to be started for now |
| 13 button shows progress | not to be started for now |
| Upload originals, processed audio or tokens; all stay | originals merged |
| Server tokenizing on CUDA, Vulkan or other supported backend, CPU | works; backend names open |
| Upload everything and leave, or feed the server as needed | feeding open |
| Training server sends checkpoints to the generation server | not to be started for now |
| Browser training | not to be started for now |
| Never two different routes: none per file format, trainer or model shape; trainer-agnostic | ordered; broken: Spectral and Transformer train differently, MP4/M4A decode differently |
| Processing recordings can be stopped | merged (PR #81) |
| Long albums are processed | broken; library fix merged (hmmly-media #34, 91360e2), app open |
| A removed recording is never processed or sent | merged (PR #81) |
| A failed recording is not retried unasked and says why it failed | merged (PR #81) |
| MP3s that worked before are read | not reproduced; each failure now says why |
| Processing can be started again | merged (PR #81) |
| Location choice above the list; processing starts only when asked | merged (PR #81) |
| Page name shown once, in the enlarged smaller heading | open |
| A model file can be loaded, also without a server | only with a server; ordered |
| Copy puts the model into the Train settings (duplicating stays, renamed) | missing; ordered |
| Processing includes tokenizing; Train only trains | browser options merged (PR #81); server options still tokenize at Train |
| Browser tokenizing is fast enough to use | too slow on CPU; WebGPU never run |
| A generation can always be seen and stopped; a new one is not refused | broken after a reload; ordered |
| Original-file upload does no processing in the browser | merged (PR #81); MP4/M4A still decoded here |
| Decoding place is a choice; one decoding path for all formats | ordered; after long albums |
| Audio can be processed without a remote server | broken since PR #81: without a server Process ends silently (owner; cause found); first |
| Order of work: processing without a server, browser tokenizing speed, long albums, tokenizing during processing, generation 409, load model, create model, Copy, one heading, one decoding path, one training path, WebGPU, training pauses preprocessing, saving recordings | ordered (fix the bug list) |
| Nothing existing is removed | rule |

## Order after that (owner)

| # | Item | Who | State |
|---|---|---|---|
| 3 | Miri back on | all | open |
| 4 | fsd-17: shared libraries, GPU training and generation | fsd-17 | open |
| 6 | Stop building images from a work branch | fsd-17 | open |
| 8 | Own kernels and benchmarking | hmmly-ml | on hold |
| 9 | CUDA and Pascal cards | hmmly-ml | open |
| 10 | bbn message encryption | hmmly-security, bbn | open |

The order is the owner's (numbering as given). After each step report to the owner what is open. Stop before the distillation / teacher job.

Data preparation: done (2026-12-26). It lives in hmmly-media.

Owner: agents not needed for the very next step are paused; the gate wakes them.

Done, untested on a card: attention and audio encoding through cuBLAS; half precision for
norms, position encoding, activation, loss, optimizers and stored weights on CUDA; server
parts; more than one GPU on CUDA. fahrstuhlmusik creates new models in half precision (PR #62).
The shared deployment approach is done in fahrstuhlmusik (deploy/README.md).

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
| hmmly-media | PRs up to #35 merged |
| hmmly-ml | PRs up to #76 merged |
| hmmly-security | PRs up to #10 merged; no v0.7.0 tag yet |
| fahrstuhlmusik | PRs up to #81 merged; publication of ba0bd6c not yet confirmed |
| scriptonait | PRs up to #127 merged |
| fsd-17 | data preparation done (PRs #4 to #7); the rest waits |
| bbn | PRs up to #160 merged |

## Known debts
- D-01: closed (scriptonait PR #125).
- D-05: closed (hmmly-ml uses hmmly-tokenizer).
- D-06: closed (scriptonait PR #125).
- D-07: closed (scriptonait PR #112).
- D-08: closed (scriptonait PR #111).
- D-09: closed (scriptonait PR #111).
- D-13: Miri is off (owner). Re-enable when fahrstuhlmusik works and run it over everything added meanwhile.
- D-14: closed (scriptonait PR #125).
- D-18: closed (fahrstuhlmusik PR #59).
- D-19: closed (scriptonait PR #111).
- D-21: closed (scriptonait PR #119, #120).
- D-22: closed (scriptonait PR #121).
- D-23: closed (scriptonait PR #113 to #118).
- D-24: closed (fahrstuhlmusik uses hmmly-ml's model-file code since PR #49).
- D-26: closed (model code moved to hmmly-ml: hmmly-ml PRs #35-#37, fahrstuhlmusik PR #49).
- D-27: closed (hmmly-media PR #23).
- D-28: closed (hmmly-ml PR #72): one optimizer state format.
- D-29: mean, norm and clip arithmetic made one (hmmly-ml PR #72). Open: CUDA has two attention kernels (audio recomputes, the language model keeps a table): merge with own kernels (on hold), timed on a card before and after, nothing slower.
- D-30: closed (hmmly-ml PR #66, fsd-17 PR #7: one generator, in hmmly-pseudorandom).
- D-31: closed (scriptonait PR #127): scriptonait publishes its web page without waiting for the server image build (rule: publish after it succeeds).
- D-32: fsd-17 server-image.yml builds an image from a work branch.
- D-33: fahrstuhlmusik still reads and writes the float WAV between decoding and tokenizing with hound; hmmly-audio has no streaming WAV writer or reader.

## Later (after everything else)
- After the current plan: hmmly-security takes over bbn's message encryption and bbn uses it (existing messages need no reader).
- Rust GPU code instead of CUDA C++. Candidates seen 2026-12-24: NVIDIA cuda-rust (cuTile Rust, cuda-oxide), both early stage; cuTile Rust needs Ampere or newer.
- Once everything works: find a way to support cards that need CUDA below 13 and those that need 13 (or drop Pascal). Until then CUDA 12.9.x.
