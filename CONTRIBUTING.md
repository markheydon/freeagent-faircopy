# Contributing

Thank you for contributing to FreeAgent Faircopy.

Read [GOALS.md](GOALS.md), [SCOPE.md](SCOPE.md), [CONVENTIONS.md](CONVENTIONS.md), [VERSIONING.md](VERSIONING.md), and the public [ROADMAP.md](ROADMAP.md).

## Development

```bash
bash scripts/verify-no-em-dash.sh
dotnet format Faircopy.slnx --verify-no-changes
dotnet build Faircopy.slnx -c Release -warnaserror
dotnet test Faircopy.slnx -c Release --no-build
```

For documentation-only or mixed changes, run `bash scripts/verify-no-em-dash.sh` to guard against em dashes in product-scope markdown.

## FreeAgent API access

Faircopy does not own FreeAgent HTTP or OAuth code. If you need a new generic read operation, contribute it to [freeagent-dotnet](https://github.com/markheydon/freeagent-dotnet) rather than adding a one-off client here.

## Samples and tests

Use synthetic data only in fixtures and samples. Do not commit real company exports or live transaction descriptions.

## Pull requests

Follow [plan/PULL_REQUEST_POLICY.md](plan/PULL_REQUEST_POLICY.md) and [plan/LABEL_STRATEGY.md](plan/LABEL_STRATEGY.md).

By participating, you agree to [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).