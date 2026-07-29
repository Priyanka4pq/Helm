# Helm Charts

A personal collection of Helm charts for learning and practice, packaged as a local Helm chart repository.

## Contents

- **payments/** — a simple Helm chart deploying a sample "payments" service
- **shipping/** — a simple Helm chart deploying a sample "shipping" service
- **index.yaml** — the Helm repository index, generated with `helm repo index .`
- **payments-0.1.0.tgz**, **shipping-0.1.0.tgz** — packaged chart archives

## Using this repo as a Helm chart repository

Add it locally (from a cloned copy) or serve it over HTTP/GitHub Pages, then:

```bash
helm repo add my-charts <repo-url-or-local-path>
helm repo update
helm search repo my-charts
```

## Installing a chart

```bash
helm install payments-release ./payments/
helm install shipping-release ./shipping/
```

## Rendering templates without installing

```bash
helm template ./payments/
```

## Packaging a chart after changes

```bash
helm package payments/
helm repo index . --url <repo-url>
```

## Notes

- Charts are for learning/demo purposes and use a placeholder container (`sh -c 'echo ...; sleep 3600'`) to stay running for inspection.
- Values can be customized in each chart's `values.yaml`.
