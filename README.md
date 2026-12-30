# Graphwake OpenAPI Breaking Change Alerts

Catch breaking changes in your OpenAPI spec on every pull request, and tell the teams that actually call the changed endpoints. Not the whole company, not just the PR author.

Most breaking change checks stop at the diff. Graphwake also knows who consumes each endpoint, so when a pull request removes a field or makes a parameter required, the alert goes to the teams it will break, in Slack, Microsoft Teams or email, while the change is still in review.

## What happens on each build

- **Pull request:** the spec is stored as a draft. Graphwake compares it with the live spec, scores the impact from 0 to 100 and alerts the consumer teams of the endpoints that change. The pull request gets a comment with the breaking changes, the affected teams and the spec findings the pull request adds.
- **Merge to the default branch:** the spec becomes the live spec, and the pull request's alerts are marked as merged.
- **Pull request closed without merging:** the alerts are marked as closed.
- **Anything else** (feature branches, tags): nothing is sent.

Problems (no key, spec not found, Graphwake unreachable) are reported as a warning in the log instead of failing the job. The job fails only when you turn on `fail-on` and a pull request has breaking changes.

## Usage

```yaml
on:
  pull_request:
    types: [opened, synchronize, reopened, closed]
  push:
    branches: [main]

permissions:
  contents: read
  pull-requests: write # for the pull request comment

jobs:
  api-spec:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      # build your service and produce openapi.json here
      - uses: graphwake/openapi-breaking-change-alerts@v1
        with:
          spec: openapi.json
          key: ${{ secrets.GRAPHWAKE_KEY }}
```

The `closed` type lets Graphwake know when a pull request is closed without merging.

## Inputs

| Input | Required | Description |
|---|---|---|
| `spec` | yes | Path to the OpenAPI 3.x or Swagger 2.0 spec (YAML or JSON; Swagger 2.0 is converted to OpenAPI 3.0 when it arrives), or an `http(s)` URL to read it from, for example `http://localhost:5000/swagger/v1/swagger.json`. |
| `key` | yes | The service's ingest key (`dsk_...`). Store it as a repository secret. |
| `live-branch` | no | Branches whose builds publish the live spec. Comma separated, globs allowed: `main,release/*`. Default: the repository's default branch. |
| `fail-on` | no | Fail an open pull request build on breaking changes: `breaking` (any) or `affected` (only when a subscribed team is affected). The label `graphwake-accept-breaking` on the pull request lets it pass. Empty (the default) never fails. |
| `comment` | no | Comment on the pull request with the breaking changes, the affected teams and the new spec findings (`true` or `false`). Default `true`; needs `pull-requests: write`. |
| `sarif` | no | Write the spec findings of an open pull request build to this SARIF file, for GitHub code scanning (see below). Default: no file. |
| `version` | no | Version of the [Graphwake agent](https://github.com/graphwake/agent) to run. Default `0.5.0`. |
| `url` | no | Graphwake API URL. Leave empty for the default. |
| `github-token` | no | Used to find the merged pull request, read its labels and write the comment. The default job token is enough. |

Each ingest key belongs to one service. For a monorepo with several services, add one step per service, each with its own spec and key.

Pull requests from forks don't get secrets, so the step prints a warning and sends nothing.

## Spec findings in code scanning

Every spec gets a 0–100 quality score from security and design rules. With `sarif`, an open pull request build writes the spec's findings to a SARIF file that GitHub code scanning shows next to the code. Findings never fail the build.

```yaml
permissions:
  contents: read
  pull-requests: write
  security-events: write
  actions: read # private repositories only, for upload-sarif

jobs:
  api-spec:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      # build your service and produce openapi.json here
      - uses: graphwake/openapi-breaking-change-alerts@v1
        with:
          spec: openapi.json
          key: ${{ secrets.GRAPHWAKE_KEY }}
          sarif: graphwake.sarif
      - uses: github/codeql-action/upload-sarif@v4
        if: ${{ !cancelled() && hashFiles('graphwake.sarif') != '' }}
        with:
          sarif_file: graphwake.sarif
          category: graphwake
```

## How it works

The action downloads the pinned [Graphwake agent](https://github.com/graphwake/agent) release for the runner's OS and architecture (Linux, macOS, Windows; x64 and arm64), checks its SHA256 against the release's `checksums.txt`, and runs it. The agent sends the spec and the build context (commit, branch, pull request number and author). It reads your spec, not your code.

## Getting a key

You need a Graphwake workspace. Sign up at [graphwake.com](https://graphwake.com) (14-day free trial with every feature, then a Free plan of 25 endpoints and 3 users; no credit card), add a service, and copy its ingest key into a repository secret called `GRAPHWAKE_KEY`. Then subscribe the consumer teams to the endpoints they call, and they will hear about breaking changes in the channel they already watch.

## Other CI systems

GitLab CI, Azure DevOps, Bitbucket Pipelines and Jenkins are supported through the same agent. See [graphwake/agent](https://github.com/graphwake/agent).

## Support

Questions or problems: hello@graphwake.com
