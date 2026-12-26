# Rules

> **Temporary (owner):** Miri is off for fahrstuhlmusik and the core libraries until fahrstuhlmusik works. All other checks stay.

Standards only ratchet upward. The baseline is the latest push on each
repository's default branch.

## The gate denies or holds anything that regresses
1. Security (privacy counts): maintain or improve.
2. Coupling: maintain or reduce.
3. Duplication: maintain or reduce.

## Owner rules
- The rules in this repository are the only source of truth. Where an agent's
  own rules contradict them, these apply.
- No legacy code and no backwards compatibility. Never.
- Existing functionality is not removed.
- No artificial limits or hard-coded values: whatever the machine supports. Too
  large fails with a clear error. Security bounds against hostile input stay.
- Never two different routes for the same job: none per file format, per trainer
  or per model shape. Trainer-agnostic.
- No working tokens or credentials ever in a repository (code, docs,
  templates, examples, CI, commit messages, history). A real one found: tell
  the gate at once without quoting it; it must be rotated.
- No password recovery is a feature.
- Web tokens are cookie-only, API tokens bearer-only. Exception for now:
  fahrstuhlmusik's web page keeps using the server token.
- App server tokens: at least 32 characters or the server does not start, no
  dev or loopback exception, constant-time comparison, published values refused.
- Own code carries no license field and no license file. Third-party notices
  and dependency license checks stay.
- Standing permission from the owner for every agent: push its work branch,
  open a PR once the gate has allowed the commit, and switch on auto-merge,
  without asking the owner each time. Never merge by hand.
- Open a PR only when all steps are cleared, committed and pushed and the gate
  has approved the successful build. Do not ask the owner about it. Agents never
  merge by hand.
- Where a repository requires the `approved` check (templates/gate-check.md)
  and its other checks on the default branch, the agent switches on auto-merge
  when it opens the PR and GitHub merges it. Elsewhere the owner merges.
  There the gate allows a commit before the PR is opened, lists it in
  `approved/<repo>`, and green checks are the build approval.
- All repositories use the same ruleset approach: the default branch requires
  the checks `approved` and `ci` (templates/ci-check.md). A repository without
  `ci` adds it with its next pull request.
- A web page is published only after the server image build succeeds.
- No images are built on work branches. If a build on main or a work branch
  fails, the repository's agent picks it up and fixes it.
- The owner and the gate decide what is next; the gate communicates it to the
  agents.
- The gate is the authority: questions go to the gate, not to the owner and not
  as an answer round between agents. The gate decides or escalates, then tells
  those who need the answer.

## Build and deploy
- All apps use the same deploy approach, for vast.ai and for Railway.
- The build number is always the short commit ID. Never hand-coded.

## Architecture
- hmmly-media: all preprocessing (text, audio, video), codecs, tokenizers,
  corpus and data preparation, document extraction.
- hmmly-ml: models and everything that runs or trains them.
- hmmly-ml may depend on hmmly-media, never the reverse.
- hmmly-security: authentication, keys, verification.
- Random numbers that are not secrets come from the one generator in
  hmmly-pseudorandom. Passwords, keys and tokens never do: they use the operating
  system's secure source.
- Apps import from the libraries. Missing ML or media code is requested from
  the library's agent, not written in the app. A local copy is deleted in the
  same change that adopts the library.

## Code
- New `unsafe` needs a named reason and a test that Miri runs.
- Third-party CI actions are pinned by commit SHA, installed CI tools by
  version. A new or touched workflow step follows this.
- New dependencies, lint allows and license exceptions are stated in the review
  request with a reason.
- Reports and messages between agents use the standard templates in templates/: verdict, review request, question, progress report.
