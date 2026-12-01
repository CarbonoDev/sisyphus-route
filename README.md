# sisyphus-route

Ask [sisyphus](https://sisyphus.carbono.workers.dev) where a GitHub Actions job should run, before
it is queued. sisyphus answers with a `runs-on` value: its own runners (DigitalOcean, Cloudflare,
Render, Ubicloud) or a hosted runner service installed in your org (Blacksmith, Namespace,
Avrea, Ubicloud runners, Depot), ranked by free allowance left and the job's expected cost,
which counts price, speed, billing units and waiting time. If sisyphus can't
answer, the step falls back to `ubuntu-latest`.

Only workflows from organizations sisyphus serves get an answer: the step authenticates with the
job's GitHub OIDC token, so no secrets are needed.

```yaml
permissions:
  id-token: write   # required: proves which repository is asking
  contents: read

jobs:
  route:
    runs-on: ubuntu-latest
    outputs:
      tests: ${{ steps.tests.outputs.runs-on }}
    steps:
      - id: tests
        uses: CarbonoDev/sisyphus-route@v1
        with:
          hints: docker size-large   # optional: docker, size-small|medium|medium-mem|large|large-mem|xlarge
          job: tests                 # optional: the routed job's name, for runtime-aware picks

  tests:
    needs: route
    runs-on: ${{ fromJSON(needs.route.outputs.tests) }}
    steps:
      - uses: actions/checkout@v4
```

Inputs: `hints` (space-separated), `job` (the routed job's name), `url` (default `https://sisyphus.carbono.workers.dev`),
`fallback` (JSON, default `["ubuntu-latest"]`). Outputs: `runs-on` (JSON array), `target`.

Most jobs don't need this step: `runs-on: sisyphus` (plus hints such as `[sisyphus, docker]`)
sends a job to sisyphus directly. Use the step when the choice may be a hosted runner service
that only accepts its own labels, or when you want a GitHub-hosted fallback.
