# [CloudNativePG](https://cloudnative-pg.io/)

Features supported with manifest:

install operator

```bash
# install operator
kubectl apply --server-side -f \
  https://raw.githubusercontent.com/cloudnative-pg/cloudnative-pg/release-1.25/releases/cnpg-1.25.1.yaml

# or use helm
helm repo add cnpg https://cloudnative-pg.github.io/charts
helm upgrade -i cnpg cnpg/cloudnative-pg \
  --namespace cnpg-system --create-namespace \
  --version 0.23.2
```

install cluster

```bash
# create secret
kubectl apply -f k8s/operators/CloudNativePG/examples/secret.yaml

# create db with manifest
kubectl apply -f k8s/operators/CloudNativePG/examples/cluster.yaml
# TODO: create roels from secret (alternative to above), not working yet
kubectl apply -f k8s/operators/CloudNativePG/examples/cluster.yaml

# or create with helm
helm upgrade -i db1 cnpg/cluster \
  --namespace cnpg-system --create-namespace \
  --version 0.3.0 \
  -f k8s/operators/CloudNativePG/helm/cluster.yaml
```

## REFERENCE

- [Dashboard](https://github.com/cloudnative-pg/grafana-dashboards/blob/main/charts/cluster/grafana-dashboard.json) ([example](https://cloudnative-pg.io/documentation/1.25/images/grafana-local.png))
