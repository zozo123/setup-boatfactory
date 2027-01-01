# setup-boatfactory

GitHub Action that installs the [boatfactory](https://github.com/zozo123/boat-factory) CLI on Linux, macOS and Windows runners. It downloads the release binary and checks it against the release `checksums.txt` before installing.

**Boat factory is your low-maintenance, affordable BFF**

## Usage

```yaml
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: zozo123/setup-boatfactory@v1
      - run: boatfactory version
      - run: boatfactory doctor --offline
```

Pin a release with `version`:

```yaml
      - uses: zozo123/setup-boatfactory@v1
        with:
          version: v12.3.0
```

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `version` | `latest` | Release to install, for example `v12.3.0` or `12.3.0`. |

## Outputs

| Output | Description |
| --- | --- |
| `version` | The installed version, for example `boatfactory v12.3.0`. |

A live `boatfactory run` also needs `git` (present on GitHub runners) and a `BOAT_API_KEY` secret from [boat.dev](https://boat.dev).
