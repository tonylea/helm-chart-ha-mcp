# HA-MCP Helm Chart

![Downloads](https://img.shields.io/github/downloads/tonylea/helm-chart-ha-mcp/total)

Deploys [HA-MCP](https://github.com/homeassistant-ai/ha-mcp), which lets AI assistants manage Home Assistant, using [its official image](https://github.com/homeassistant-ai/ha-mcp/pkgs/container/ha-mcp).

It runs one replica with `Recreate`, as HA-MCP doesn't support two servers on one Home Assistant.
Its settings and edit backups live on `dataVolume`.

## Values

| Value | Default |
| --- | --- |
| `image.tag` | `""` (the chart's `appVersion`) |
| `homeAssistant.url` | none; required |
| `secret.name` | none; required |
| `secret.tokenKey` | `token` |
| `secret.secretPathKey` | `secret-path` |
| `logLevel` | `INFO` |
| `settingsUI.enabled` | `false` |
| `dataVolume` | none; required, any volume source |
| `resources` | `{}` |
| `httpRoute.enabled` | `false` |
| `httpRoute.parentRefs` | `[]` |
| `httpRoute.hostnames` | `[]` |

## Fixed settings

- `MCP_HEALTHZ=true` serves `/healthz`, which the probes use.
- `HA_MCP_DISABLE_UPDATE_CHECK=true` and `FASTMCP_CHECK_FOR_UPDATES=off`, as the image tag sets the version.
- `FASTMCP_SHOW_SERVER_BANNER=false`, so the logs hold no start-up banner.

## Requirements

- A Secret with keys named by `secret.tokenKey` and `secret.secretPathKey`:
  - an administrator's long-lived access token from Home Assistant;
  - the MCP endpoint's path, such as `/private_<random string>`.
- The Gateway API's `HTTPRoute` CRD, when `httpRoute.enabled` is set.

## Usage

```sh
helm repo add ha-mcp https://tonylea.github.io/helm-chart-ha-mcp
helm install ha-mcp ha-mcp/ha-mcp --values my-values.yaml
```

An example `my-values.yaml`:

```yaml
homeAssistant:
  url: http://home-assistant:8123

secret:
  name: ha-mcp

dataVolume:
  nfs:
    server: nas.example.com
    path: /exports/ha-mcp
```

## Development

Pull requests run:

- `helm lint --strict`, and the rendered chart checked by kubeconform against Kubernetes 1.37.
- helm-unittest's tests in `tests/`.
- An install with chart-testing in a kind cluster, against the Secret in `ci/kind`.

Commits follow Conventional Commits.
Releases are versioned and tagged automatically from `main`, and published to the Helm repository on this repo's GitHub Pages.
