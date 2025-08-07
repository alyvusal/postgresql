# [StackGres](https://stackgres.io/)

install operator

```bash
helm repo add stackgres-charts https://stackgres.io/downloads/stackgres-k8s/stackgres/helm/

helm upgrade -i stackgres-operator stackgres-charts/stackgres-operator \
  --create-namespace --namespace  stackgres \
  --version 1.15.2

# get ui password
kubectl -n stackgres port-forward services/stackgres-restapi 8443:443
kubectl get secret -n stackgres stackgres-restapi-admin --template '{{ printf "username = %s\npassword = %s\n" (.data.k8sUsername | base64decode) ( .data.clearPassword | base64decode) }}'
```

UI: [https://localhost:8443](https://localhost:8443/)

create cluster

```bash
kubectl -n stackgres create secret generic pgbench-user-password-secret \
  --from-literal=pgbench-create-user-sql="create user pgbench password 'admin123'"

kubectl apply -f k8s/operators/StackGres/examples/cluster.yaml
```
