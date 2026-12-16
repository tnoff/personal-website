# Development

Local dev, content regeneration, build, and CI for this site. User-facing
docs (what the site is) live in [README.md](README.md); for non-obvious
internals see [AGENTS.md](AGENTS.md).

## Prerequisites

- [Hugo](https://gohugo.io/installation/) (the Dockerfile pins
  `apk add hugo`; locally any 0.139+ release works)
- Python 3.11+ (for `generate.py`)
- Docker (for the production-image build)

## Setup

Optional virtualenv for the Python generator:

```bash
virtualenv venv
source venv/bin/activate
pip install "rendercv[full]" pyyaml
```

`generate.py` is the only Python entry point; it has two runtime deps --
`pyyaml` to parse the CV, and the `rendercv` CLI (shelled out to via
`subprocess.run`) to produce the PDF. Missing `rendercv` fails only at
that step, after `resume.html` has already been (re)written, so the
failure can look partial.

## Local dev server

```bash
cd hugo-site
hugo server --bind 0.0.0.0
```

Serves on http://localhost:1313 and rebuilds on changes to `hugo-site/content/`,
`layouts/` and `static/`. No local Hugo? Use Docker:

```bash
docker run --rm -it -v $(pwd)/hugo-site:/src -p 1313:1313 hugomods/hugo:0.139.4 server --bind 0.0.0.0
```

## Regenerating resume content

`hugo-site/content/resume.html` is **generated** from
`Tyler_North_CV.yaml`. Don't edit it by hand —
`generate.py` overwrites it. (`hugo-site/content/projects.html` is
hand-authored, not generated.)

To regenerate after editing the YAML:

```bash
bash scripts/docker-generate.sh
```

The script runs `generate.py` inside a Docker container so the host
doesn't need a Python environment (it falls back to running `generate.py`
directly when Docker is unavailable). The script also rebuilds the
RenderCV PDF in `rendercv_output/` and copies it into
`hugo-site/static/`.

To regenerate automatically on every commit that touches the YAML, install
the pre-commit hook (`pip install pre-commit && pre-commit install`). The
`pre-commit` job in CI runs the same hook, so a PR that changes
`Tyler_North_CV.yaml` without the regenerated outputs fails.

## Building the static site manually

```bash
cd hugo-site
hugo --minify
# output in hugo-site/public/
```

## Production Docker image

```bash
docker build -t personal-website .
docker run --rm -p 8080:8080 personal-website
```

Override the listen port or telemetry settings with `-e PORT=...`,
`-e OTEL_EXPORTER_OTLP_ENDPOINT=...`, `-e OTEL_SERVICE_NAME=...`
(see [README.md](README.md#environment-variables)). `docker-compose.yml` runs
the same image on 8080.

The image is `nginx:alpine` serving the static output from
`/usr/share/nginx/html`. Health check endpoint: `GET /_health/`.

## Smoke test

```bash
shellcheck smoke/site-smoke.sh
SMOKE_BASE_URL=https://tyler-north.com sh smoke/site-smoke.sh        # GNU wget
docker run --rm -v "$PWD/smoke:/s:ro" -e SMOKE_BASE_URL=https://tyler-north.com alpine:3.22 sh /s/site-smoke.sh   # busybox wget, as in the image
```

The script must run under both: the image has busybox `wget` and the GitHub runner has GNU
`wget`. Keep it POSIX sh and avoid GNU-only flags (busybox `sed` has no `I` flag, and busybox
`wget` does not follow a 308).

## CI / release

CI is GitHub Actions. Three files in `.github/workflows/` carry the pipeline, plus the public smoke probe and the
fleet failure notifier. Shared logic comes from `tnoff/github-workflows`, SHA-pinned and kept current by Renovate.

**`ci.yml`** runs on pull requests. `CI result` is the one context the branch ruleset requires.

| Job | What it does |
|---|---|
| `Detect what changed` | Decides which of the others a PR needs, from the files it changes (an allow-list) |
| `Secrets, pre-commit and workflow contracts` | Secret scan (always), pre-commit (bandit and the resume regeneration check; when `*.py`, `Tyler_North_CV.yaml`, `scripts/`, `Dockerfile.generate` or the pre-commit config changed), the workflow contracts check (when `.github/` changed) |
| `Spellcheck` | `spellcheck.yml` in the prebuilt `ci-base-images:spellcheck` container, over the rendered pages. Only when `hugo-site/` changed |
| `Build and scan image` | `docker-build-check.yml`: builds the Dockerfile and scans the image. Only when `Dockerfile`, `Dockerfile.generate`, `hugo-site/` or `smoke/` changed. Pushes nothing |
| `Bump version` | On `renovate/dev-*` PRs: bumps `VERSION` and writes a changelog fragment |

**`cd.yml`** runs on every push to `main`, and one run does what that push needs:

* `Release` mirrors the repo to its GitLab copy on every push. When `VERSION` changed it also folds the changelog
  fragments, tags the commit and creates the GitHub release, all in the one run.
* `Push image` and `Trigger docker-apps bump` run only when `VERSION` changed **and** an image input changed
  (`Dockerfile`, `Dockerfile.generate`, `hugo-site/` or `smoke/`): they build and push the image to OCIR (logging in with a short-lived token from the job's GitHub OIDC
  identity), then send `repository_dispatch` (`bump_source: personal-website`) to `docker-apps`, whose `bump-image-pin.yml` opens
  the PR that bumps the pin. So an image change that does not bump `VERSION` ships nothing until the next bump.
* `Publish TechDocs` publishes this site to Backstage when `docs/`, `mkdocs.yml`, `catalog-info.yaml` or the root
  README changed.

**`scheduled.yml`** runs weekly, and by hand from the Actions tab: Renovate and stale-branch pruning. A manual run
does Renovate only, unless you tick branch cleanup.

**`smoke-public.yml`** runs `smoke/site-smoke.sh` against https://tyler-north.com every 15 minutes from a GitHub runner (dispatched from the cluster; its `schedule:` is a backup), checks the certificate, and posts to `#smoke-tests` on failure. See the Smoke test section of [README.md](README.md). It is deliberately its own file.

Renovate's code updates go on `renovate/dev-` branches, which bump `VERSION`. Everything that is not code (action and
workflow pins, pre-commit hooks) is one grouped `ci tooling` PR with no bump, so it never releases.

`VERSION` is the single source of truth: bump it and add a changelog fragment, and CI tags the commit and pushes the
new image. Don't tag manually.

Pre-commit runs diff-scoped, not `--all-files`: the resume hook is `pass_filenames: false`, so under `--all-files` it would fire on every pull request.
