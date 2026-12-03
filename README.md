# sisyphus-route

Ask [sisyphus](https://sisyphus.carbonodev.com) where a GitHub Actions job should run, before it is
queued. sisyphus answers with a `runs-on` value:

- one of its own runners (DigitalOcean, Render, Cloudflare, Ubicloud, Fly, Namespace Compute),
- a hosted runner service installed in your org (Blacksmith, Namespace, Avrea, Ubicloud runners,
  WarpBuild, Depot), or
- GitHub-hosted.

It picks the lowest expected cost for the job. That counts price, speed, billing units and waiting
time. A free allowance that is left counts as a price of zero. GitHub-hosted is free in public
repositories and while the org's included Actions minutes last. After that it competes at GitHub's
price. If sisyphus can't answer, the step falls back to `ubuntu-latest`.

Only workflows from organizations sisyphus serves get an answer. The step asks GitHub for the job's
OIDC token (audience `sisyphus`) and sends it to sisyphus, which reads the repository and its owner
from the token. No secrets are needed.

```yaml
permissions:
  id-token: write   # required: proves which repository is asking
  contents: read

jobs:
  route:
    runs-on: sisyphus-route   # a tiny sisyphus runner for route jobs only (see below)
    timeout-minutes: 5
    outputs:
      tests: ${{ steps.tests.outputs.runs-on }}
    steps:
      - id: tests
        uses: CarbonoDev/sisyphus-route@5d849f3470f5422fc3e20be712db270bb23ac5ae # v1
        with:
          hints: docker size-large   # optional
          job: tests                 # optional: the routed job's name, for run-time-aware picks

  tests:
    needs: route
    runs-on: ${{ fromJSON(needs.route.outputs.tests) }}
    steps:
      - uses: actions/checkout@v4
```

## Pin the action to a commit

Use the full commit SHA with the tag as a comment, as above. A tag can move; a SHA can't. To see
the commit `v1` points to:

```sh
gh api repos/CarbonoDev/sisyphus-route/commits/v1 --jq .sha
```

`@v1` also works. The pull requests sisyphus opens pin the SHA for you. They use `@v1` only when
sisyphus could not look the commit up.

## The route job's own runner

Run the route job on `sisyphus-route`, a pool label of its own. sisyphus starts its smallest runner
for it and picks the provider almost only by how soon the runner can start. It registers the
runner with only that label, so only route jobs can take it. The runner is billed for the time it
is up: by the second on most providers, by the started minute on Ubicloud and Namespace Compute.

- Don't use `[sisyphus, route]` or plain `sisyphus`: a runner with those labels can be handed
  other `sisyphus` jobs.
- `ubuntu-latest` also works. In a private repository GitHub then bills the route job a whole
  minute per run, out of the included minutes the routed jobs could use. Choose it if you'd rather
  not depend on sisyphus to start the route job: the fallback below only helps once the route job
  is running.

## Inputs and outputs

| Input | Default | |
| --- | --- | --- |
| `hints` | empty | Space-separated hints, listed below |
| `job` | empty | The routed job's `name:` or job id. sisyphus uses the job's past run times and steers away from providers where it keeps failing. |
| `url` | `https://sisyphus.carbono.workers.dev` | sisyphus's base URL |
| `fallback` | `["ubuntu-latest"]` | `runs-on` (JSON) when sisyphus can't answer |

Hints:

- `docker`: the job needs Docker (build, run, `services:`, `container:`).
- `size-small`, `size-medium`, `size-medium-mem`, `size-large`, `size-large-mem`, `size-xlarge`:
  the minimum size. In vCPU / GB: 1/2, 2/4, 2/8, 4/8, 4/16, 8/16. The default is `size-medium`.
- `provider-<name>`: a hard pin. Only that provider is considered: `digitalocean`, `render`,
  `cloudflare`, `ubicloud`, `fly` or `namespace-compute`. If it can't take the job when the step
  asks, the step uses the fallback. Once the job is queued, it waits for that provider.
- `root`: run the job as root instead of the `runner` user with sudo. It applies on sisyphus's own
  runners only.
- `ubuntu-latest` or a versioned label such as `ubuntu-24.04`: the job's own GitHub label. It is
  not a routing hint. You get it back as is when GitHub-hosted wins.

`macos` and `arm64` are accepted, but no runner offers them today, so the step falls back.

| Output | |
| --- | --- |
| `runs-on` | A JSON array; read it with `fromJSON` |
| `target` | The provider or service sisyphus picked (`github` for GitHub-hosted), or `fallback` |

When sisyphus picks one of its own runners, `runs-on` is `sisyphus`, your routing hints and a
`prefer-<provider>` label. sisyphus adds that label; you never write it yourself. It is a
preference, not a pin: if the provider has no room when the job is queued, sisyphus routes the job
again. With a `provider-<name>` hint the pin stays and there is no `prefer-` label. For a hosted
service or GitHub-hosted, `runs-on` is that service's label alone.

The step's log line says what was chosen and why: `sisyphus: <target> (<kind>): <reason>`. The
kind is `provider` or `label`.

## When the fallback is used

The step never fails. It sets `runs-on` to `fallback` and `target` to `fallback`, with a warning
in the log, when:

- the job has no `id-token: write` permission, or GitHub gives no OIDC token;
- sisyphus can't be reached or doesn't answer within 20 seconds;
- sisyphus refuses the token, for example because the organization isn't served;
- a hint has a character other than letters, digits, `.` and `-`, is longer than 41 characters,
  or names an unknown size;
- nothing can take the job right now: no provider has that capability or size, or every one that
  fits is full or over budget;
- sisyphus answers with any other error.

The step does not wait for capacity. A job sent straight to `runs-on: sisyphus` does.

## Do you need it?

Most jobs don't. `runs-on: sisyphus` (plus hints such as `[sisyphus, docker]`) sends a job
straight to sisyphus's own runners. Use the route step when the best place may be a hosted runner
service, which only accepts its own labels, or GitHub-hosted, and the workflow runs often enough
to pay for the extra job.
