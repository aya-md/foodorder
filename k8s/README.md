# FoodOrder on Kubernetes (local, kind)

Personal extension, separate from the internship work. It runs the same app on a local Kubernetes cluster.

## Architecture

| Workload | Kind | Role |
|---|---|---|
| `db` | StatefulSet + PVC | MySQL 8, data survives restarts |
| `app` | Deployment (2 containers) | PHP-FPM + Nginx in one Pod, init container shares `public/`, PVC for uploads |
| `reverb` | Deployment | WebSocket server, same image, different command |

Configuration: ConfigMap `foodorder-config` (non-secret), Secret `foodorder-secrets` (not in the repo), ConfigMap `nginx-config`.
Ports: app on localhost:8000 (NodePort 30080), Reverb on localhost:8081 (NodePort 30081).

## Run it

```bash
kind create cluster --name foodorder --config k8s/kind-config.yaml
docker build -f Dockerfile.k8s -t foodorder:k8s --build-arg VITE_REVERB_APP_KEY=<reverb app key> .
kind load docker-image foodorder:k8s --name foodorder

kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/configmap.yaml
kubectl create secret generic foodorder-secrets -n foodorder --from-env-file=<your env file>
kubectl apply -f k8s/mysql.yaml
kubectl apply -f k8s/app.yaml
kubectl apply -f k8s/reverb.yaml

kubectl exec -n foodorder deploy/app -c php -- php artisan migrate --force
kubectl exec -n foodorder deploy/app -c php -- php artisan db:seed --class=QuietCupSeeder --force
```

The env file needs APP_KEY, DB_PASSWORD, REVERB_APP_KEY, REVERB_APP_SECRET and MYSQL_ROOT_PASSWORD (one `NAME=value` per line, name written once).

## Limits

Local single-node cluster, one replica per workload, no Ingress or TLS, image loaded manually instead of pulled from a registry.
