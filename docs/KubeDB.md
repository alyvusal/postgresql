# KubeDB (Paid)

## Operator install

```bash
helm upgrade -i kubedb oci://ghcr.io/appscode-charts/kubedb \
  --namespace kubedb --create-namespace \
  --version v2025.3.24 \
  --burst-limit=10000 \
  --wait \
  --debug
```

## Install DB

```bash

```
