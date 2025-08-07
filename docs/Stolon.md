# [Stolon](https://github.com/sorintlab/stolon)

- Stolon Keeper: database engine
- Stolon Sentinel: discovers and monitors Stolon keepers and calculates the optimal cluster view
- Stolon Proxies: enables the PostgreSQL service endpoint with a fixed IP and DNS name for accessing the PostgreSQL service

For [details](https://github.com/sorintlab/stolon/blob/master/examples/kubernetes/README.md)

```bash
# create ns, role and bindings
kubectl apply -f k8s/operators/stolon/examples/base

kubectl -n stolon run -i -t stolonctl --image=sorintlab/stolon:master-pg10 --restart=Never --rm -- /usr/local/bin/stolonctl --cluster-name=kube-stolon --store-backend=kubernetes --kube-resource-kind=configmap init

# Create the sentinels
kubectl apply -f k8s/operators/stolon/examples/stolon-sentinel.yaml

# Create the keeper's password secret
# This creates a password secret that can be used by the keeper to set up the initial database superuser.
kubectl apply -f k8s/operators/stolon/examples/secret.yaml

# Create the stolon keepers statefulset
kubectl apply -f k8s/operators/stolon/examples/stolon-keeper.yaml

# Create the proxies
kubectl apply -f k8s/operators/stolon/examples/stolon-proxy.yaml

# Create the proxy service
kubectl apply -f k8s/operators/stolon/examples/stolon-proxy-service.yaml

# Test
kubectl -n stolon port-forward services/stolon-proxy-service 5432
psql --host stolon-proxy-service  --port 5432 postgres -U stolon -W
```

[Simulate master death](https://github.com/sorintlab/stolon/blob/master/examples/kubernetes/README.md#simulate-master-death)

```bash
kubectl -n stolon delete statefulset stolon-keeper --cascade=false
kubectl -n stolon delete pod stolon-keeper-0

# check data
postgres=# select * from test;
```
