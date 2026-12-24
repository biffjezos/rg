# One deployment approach for app servers

Source: fahrstuhlmusik `83fbbae`, not merged yet. Replace `<commit>` with the merge commit once it is.

## Build
`.github/workflows/image.yml` in fahrstuhlmusik is the one image workflow. Call it, pinned to a commit:

    jobs:
      image:
        permissions: {contents: read, packages: write}
        uses: biffjezos/fahrstuhlmusik/.github/workflows/image.yml@<commit>
        with: {image: ghcr.io/<owner>/<name>, context: ., file: ./<server>/Dockerfile}

- Context is the repository root, with a `.dockerignore` that is an allow-list (`*`, then `!` entries).
- Build number is the short commit ID, never hand-coded: image tag `build-<id>`, Dockerfile `ARG BUILD_NUMBER` declared last, also `ENV`.
- The Rust image version equals `rust-toolchain.toml` (a test checks it).
- `latest` and `edge` only from main or release tags.

## Environment (same names in every app)
| Name | Meaning |
|---|---|
| `PORT` | HTTP port, default 8080 |
| `DATA_DIR` | persistent data, default `/app/data` (mount storage here) |
| `API_TOKEN` | required, at least 32 characters, own value; the server does not start without it |
| `ALLOWED_ORIGINS` | required, comma list of page origins; one bad entry refuses all; no wildcard |
| `CLOUDFLARE_TUNNEL` | `quick` for a temporary HTTPS address, empty for none; a failed tunnel does not stop the server |

## Server
- `GET /healthz` without token: `{"ok":true,"status":"ok","build":"<id>",...}`. Every other route needs `Authorization: Bearer <API_TOKEN>`.
- The entrypoint prints the build, refuses an empty `API_TOKEN`, keeps the token out of the tunnel process, prints `Server address: https://...` and execs the server.

## Hosts
Vast.ai and Railway use the same approach: the GHCR image, port 8080, storage at `/app/data`, the variables above. A GPU server needs a GPU host.
