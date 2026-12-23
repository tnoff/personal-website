# AGENTS.md

Guidance for AI coding agents working in this repository. For an
overview of the site and how to build/run it see [README.md](README.md);
for dev server, content regeneration, and CI see [DEVELOPMENT.md](DEVELOPMENT.md).

## What this repo is

A Hugo static site served by nginx. The resume page is generated from a
single YAML CV; everything else is hand-authored markdown/HTML.

```
.
├── Tyler_North_CV.yaml          # Single source of truth for the resume page + PDF
├── generate.py                  # Renders YAML → resume.html + RenderCV PDF
├── hugo-site/
│   ├── hugo.toml                # baseURL, taxonomy disabled, HTML in MD
│   ├── content/
│   │   ├── _index.html          # Homepage — hand-authored
│   │   ├── resume.html          # GENERATED — do not edit
│   │   └── projects.html        # Hand-authored
│   ├── layouts/                 # Bootstrap 5 templates (_default/baseof, single; index)
│   ├── static/                  # Static assets + the generated PDF
│   ├── nginx.conf               # Serves :${PORT}, /_health/ liveness, gzip + headers
│   └── docker-entrypoint.sh     # envsubst into nginx.conf, then starts nginx
├── scripts/docker-generate.sh   # Wrapper that runs generate.py in Docker
├── smoke/site-smoke.sh          # Smoke test, baked into the image as /usr/local/bin/site-smoke
├── Dockerfile                   # nginx (otel build, alpine) + Hugo build
├── Dockerfile.generate          # Used by scripts/docker-generate.sh
├── mkdocs.yml                   # Backstage TechDocs site config
└── docs/                        # README.md is a symlink to ../README.md;
                                 # DEVELOPMENT / AGENTS / CONTRIBUTING are real files
```

## Non-obvious internals

### `resume.html` is generated — never hand-edit

`generate.py` reads `Tyler_North_CV.yaml` and overwrites
`hugo-site/content/resume.html` on every run. A hand-edit there will be
wiped the next time `scripts/docker-generate.sh` runs. To change resume
content, edit the YAML and re-run the script. `projects.html` is *not*
generated — it is hand-authored and edited directly.

### `rendercv_output/` flows into the site

`generate.py` also copies `rendercv_output/Tyler_Daniel_North_CV.pdf`
to `hugo-site/static/Tyler_Daniel_North_CV.pdf` so the homepage's PDF
link points at the latest render. The `rendercv_output/` directory is
the canonical artifact location — don't move it without updating the
constants at the top of `generate.py`.

### Nginx listens on 8080 (not 80)

The image runs nginx as the non-root `nginx` user, which cannot bind
80. `hugo-site/nginx.conf` listens on `${PORT}` (default 8080). If you
change the port, also update the Deployment, Service and NetworkPolicy in
`tnoff/docker-apps/apps/personal-website`.

### `/_health/` is the readiness/liveness probe

`hugo-site/nginx.conf` defines `/_health/` returning `200 OK`. The
Kubernetes manifests in `docker-apps` reference this path. Don't rename
it without updating both.

That location carries `access_log off;` **and** `otel_trace off;`. Both
are deliberate: the kubelet probes it every few seconds and nothing else
calls it — measured 2026-08-22 at 0.28 spans/s against 0.0006 spans/s of
real page views — so tracing it meant the site's entire span output was
probes, each landing in Tempo as its own single-span trace.

`otel_trace on` is set in the `http` block and inherited by every
location, so turning it off has to be explicit here. If you add another
probe-only or machine-only location, turn it off there too.

### The smoke test runs in two places and must work under busybox and GNU wget

`smoke/site-smoke.sh` runs from the image in a docker-apps CronJob (busybox `wget`, against the
`website-svc` Service) and from `smoke-public.yml` on a GitHub runner (GNU `wget`, against the
public URL). It requests `/resume/` and `/projects/` WITH the trailing slash on purpose: without
it nginx answers 301 to `http://tyler-north.com/resume/`, a public host a pod cannot reach, and
busybox `wget` does not follow the ingress's 308. If you add a page, add a check for it. The
image-input filter in `ci.yml` and `cd.yml` includes `smoke/`, so a change to the script
builds and pins a new image once `VERSION` is bumped.

### Hugo version pinning is via the Alpine package

The Dockerfile installs Hugo via `apk add --no-cache hugo`, which pulls
whatever version Alpine has for the base image's release. Major Hugo
upgrades occasionally break theme/template syntax — when bumping the
nginx base image (which usually means a new Alpine version), build
locally first and check the rendered output.

## Observability

`telemetry.yaml` declares what the site emits, written by hand: it is nginx with the OpenTelemetry module, one SERVER
span per request. The span NAMES in it are not nginx's. nginx names every span after its `location /` block, so they
all arrive as `/`, and the collector renames them from a fixed list (`/`, `/resume/`, `/projects/`, `/cv.pdf`,
`<static>`, `<meta>`, `<other>`) in `tnoff/docker-apps` `monitoring/collector/config.yaml`, because a bot's ~700
distinct paths a day would otherwise be 700 span-metrics series. **A new page needs a line in that collector rule and
in `telemetry.yaml`**, or it shows up as `<other>`.

`observability/` is what Flux applies to Grafana (a folder, one dashboard and three alert rules: span success, spans
absent and latency): the Grafana Operator turns it into resources in the `monitoring` namespace. The dashboard and the
rules were printed by `observability-lint generate-dashboard --kind web` and `generate-rules` and are edited like any
file: nothing regenerates them. CI runs `observability-lint check .` against `telemetry.yaml` and a `kubectl kustomize`
render when `observability/` or `telemetry.yaml` changes. Three choices are deliberate:

- The dashboard has no logs panel, which the generator prints by default. The site ships no logs to Loki (nginx logs to
  stdout and nothing collects them), so the panel would always be empty.
- A request counts as a success below HTTP 500, so a bot's 404 is not the site failing, and the smoke probes are counted
  as requests (on a quiet site they are most of them). The probes send the user agent `tnoff-smoke/personal-website`,
  and the collector tags those server spans `traffic=smoke` (a span attribute in Tempo, not a metric label).
- The "Edge (ingress-nginx)" row is not the site's own telemetry: it reads what ingress-nginx saw for it, which includes
  requests that failed before reaching a pod and so never reach the panels above. The collector names each ingress
  server span `ingress <app>` from the request's host and path, so the span is `ingress personal-website` (all of
  tyler-north.com except `/hathor` and `/mirror/...`); that name is declared under `external_spans` in
  `observability/lint.yaml` so the lint checks it. It counts public traffic only: the in-cluster smoke runs bypass the
  ingress.

## Conventions

- **Bootstrap 5** for layout. Add new components as Hugo partials, not
  inline `<style>` blocks.
- **Generated files carry a warning header** — `resume.html` starts with
  an `<!-- AUTO-GENERATED from Tyler_North_CV.yaml — do not edit
  directly -->` banner written by `generate.py`. `projects.html` has no
  banner because it is hand-authored. If you're unsure whether a content
  file is generated, check for the banner or `grep` `generate.py` for its
  filename.
