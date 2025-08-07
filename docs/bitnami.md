# Bitnami

```bash
helm upgrade -i bitnami-postgresql bitnami/postgresql \
  --namespace bitnami-postgres --create-namespace \
  --version 16.7.21 \
  -f k8s/helm/bitnami-postgresql.yaml

# To enable CDC (Change Data Capture) add `-f k8s/helm/bitnami-postgresql-cdc.yaml` to the endo of above command
```
