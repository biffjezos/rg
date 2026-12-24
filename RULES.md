# Rules

> **Temporary (owner):** Miri is off for fahrstuhlmusik and the core libraries until fahrstuhlmusik works. All other checks stay.

Standards only ratchet upward. The baseline is the latest push on each
repository's default branch.

## The gate denies or holds anything that regresses
1. Security (privacy counts): maintain or improve.
2. Coupling: maintain or reduce.
3. Duplication: maintain or reduce.

## Owner rules
- No legacy code and no backwards compatibility. Never.
- No working tokens or credentials ever in a repository (code, docs,
  templates, examples, CI, commit messages, history). A real one found: tell
  the gate at once without quoting it; it must be rotated.
- No password recovery is a feature.
- Web tokens are cookie-only, API tokens bearer-only.
- App server tokens: at least 32 characters or the server does not start, no
  dev or loopback exception, constant-time comparison, published values refused.
- Own code carries no license field and no license file. Third-party notices
  and dependency license checks stay.
- No PR before all steps are cleared, committed and pushed. Open a PR only if
  the gate allowed everything. The owner merges; agents never merge.
- The gate is the authority: questions go to the gate, not to the owner and not
  as an answer round between agents. The gate decides or escalates, then tells
  those who need the answer.

## Build and deploy (one approach for every app and host)
- Every app is built and deployed the same way. vast.ai and Railway run the
  same image, built by CI from the same Dockerfile and started by the same
  start script. No host-specific build.
- The build number is always the short commit ID (7 characters), taken by CI,
  never written by hand. It tags the image, is printed at start, reported by
  `/health` and shown in the app. It also replaces hand-written cache-busting
  versions (`?v=...`).
- The workflow and start script exist once and are used by reference where
  possible, not copied and edited per app.

## Architecture
- hmmly-media: all preprocessing (text, audio, video), codecs, tokenizers,
  corpus and data preparation, document extraction.
- hmmly-ml: models and everything that runs or trains them.
- hmmly-ml may depend on hmmly-media, never the reverse.
- hmmly-security: authentication, keys, verification.
- Apps import from the libraries. Missing ML or media code is requested from
  the library's agent, not written in the app. A local copy is deleted in the
  same change that adopts the library.

## Code
- New `unsafe` needs a named reason and a test that Miri runs.
- Third-party CI actions are pinned by commit SHA, installed CI tools by
  version. A new or touched workflow step follows this.
- New dependencies, lint allows and license exceptions are stated in the review
  request with a reason.
