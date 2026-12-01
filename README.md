# ShopLite on Kubernetes

ShopLite is a small online shop made of five services. This part of the project
runs the whole stack on Kubernetes: a local `kind` cluster, plain YAML
manifests, and the container images that were pushed to AWS ECR.

```
Browser --https--> frontend (nginx + React)
                      |  /api/catalog/*    -> catalog   :3000
                      |  /api/inventory/*  -> inventory :8081
                      |  /api/orders/*     -> orders    :8082
                      v
        orders --> catalog, inventory
        catalog, inventory, orders --> postgres :5432
```

Only the frontend is reachable from outside the cluster. The backends and
Postgres only have internal (`ClusterIP`) Services.

## What runs in the cluster

All objects live in the `shoplite` namespace.

| Service   | Kubernetes object        | Image (ECR repo)     | Port | Reachable from            |
|-----------|--------------------------|----------------------|------|---------------------------|
| frontend  | Deployment + Service     | `shoplite/frontend`  | 80, 443 | outside (port-forward) |
| catalog   | Deployment + Service     | `shoplite/catalog`   | 3000 | cluster only              |
| inventory | Deployment + Service     | `shoplite/inventory` | 8081 | cluster only              |
| orders    | Deployment + Service     | `shoplite/orders`    | 8082 | cluster only              |
| postgres  | StatefulSet + headless Service + 1 GiB PVC | `postgres:17-alpine` | 5432 | backends only |

The Service names (`postgres`, `catalog`, `inventory`, `orders`, `frontend`) must
stay exactly as they are. nginx and the backends find each other by these names.

## Repository layout

```
k8s/
├── namespace.yaml        the shoplite namespace
├── postgres.yaml         init.sql ConfigMap, headless Service, StatefulSet, volume
├── catalog.yaml          Service + Deployment
├── inventory.yaml        Service + Deployment
├── orders.yaml           Service + Deployment
├── frontend.yaml         Service + Deployment (mounts the TLS secret)
├── network-policy.yaml   optional: who may talk to whom
└── kustomization.yaml    sets the image tag for all four images
```

## Configuration

Nothing secret is stored in Git. Two Secrets are created by hand:

| Secret         | Created from                    | Used by                                   |
|----------------|---------------------------------|-------------------------------------------|
| `shoplite-env` | your local `.env` file          | Postgres, backends (DB settings), frontend (`SERVER_NAME`) |
| `shoplite-tls` | a certificate and key           | frontend (nginx HTTPS)                    |

Create `.env` from the example and set real values. Use the same password in
`POSTGRES_PASSWORD` and `DB_PASSWORD`, and set `SERVER_NAME` to the host name you
will open in the browser (for example `shoplite.test`).

```bash
cp .env.example .env
```

`.env` and the `certs/` folder are git-ignored. Never commit them.

## Prerequisites

- Docker
- [kind](https://kind.sigs.k8s.io/) and `kubectl`
- AWS CLI, logged in (`aws configure`), to pull the images from ECR
- `openssl`

## Deploy

Run everything from the repository root.

### 1. Create the cluster

```bash
kind create cluster --name shoplite
```

### 2. Pull the images from ECR and load them into the cluster

kind runs inside its own container, so it cannot see your laptop's images or
ECR. Load them by hand. Use an image tag that exists in all four ECR repos.

```bash
REGISTRY=010044720133.dkr.ecr.ap-southeast-2.amazonaws.com

# newest tag in each repo (all four should print the same SHA)
for r in frontend catalog inventory orders; do
  aws ecr describe-images --repository-name shoplite/$r --region ap-southeast-2 \
    --query 'sort_by(imageDetails,&imagePushedAt)[-1].imageTags[0]' --output text
done

TAG=<paste the SHA here, without the angle brackets>

aws ecr get-login-password --region ap-southeast-2 \
  | docker login --username AWS --password-stdin $REGISTRY

for s in frontend catalog inventory orders; do
  docker pull $REGISTRY/shoplite/$s:$TAG
  kind load docker-image $REGISTRY/shoplite/$s:$TAG --name shoplite
done
```

### 3. Create the namespace and the Secrets

```bash
kubectl apply -f k8s/namespace.yaml

kubectl create secret generic shoplite-env --from-env-file=.env -n shoplite

mkdir -p certs
openssl req -x509 -nodes -newkey rsa:2048 -days 365 \
  -keyout certs/tls.key -out certs/tls.crt \
  -subj "/CN=shoplite.test" -addext "subjectAltName=DNS:shoplite.test"
kubectl create secret tls shoplite-tls --cert=certs/tls.crt --key=certs/tls.key -n shoplite
```

Use your own host name in `CN` and `subjectAltName` if `SERVER_NAME` is not
`shoplite.test`. The certificate is self-signed, so the browser shows a warning.

### 4. Set the image tag and apply

```bash
sed -i "s/REPLACE_WITH_SHA/$TAG/g" k8s/kustomization.yaml
kubectl apply -k k8s/
kubectl get pods -n shoplite -w
```

Always use `kubectl apply -k k8s/` (kustomize). Do not use `kubectl apply -f k8s/`,
because the images would have no tag.

Wait until all five pods show `Running` and `1/1`. The backends may restart a
couple of times while Postgres starts. The orders service (Java) is the slowest,
about 30 seconds.

### 5. Open the app

```bash
kubectl port-forward -n shoplite svc/frontend 8443:443
```

Leave this terminal open. It looks frozen, but the tunnel is working. In a
second terminal:

```bash
curl -k --resolve shoplite.test:8443:127.0.0.1 https://shoplite.test:8443/api/catalog/products
```

For the browser, add this line to `C:\Windows\System32\drivers\etc\hosts`
(open Notepad as Administrator), using your `SERVER_NAME`:

```
127.0.0.1 shoplite.test
```

Then open `https://shoplite.test:8443` and accept the certificate warning.
Remove the hosts line when you are done, especially if you used a real domain
such as `micropulse.duckdns.org`, so the real site opens normally again.

nginx answers only the host name set in `SERVER_NAME`. Any other `Host` header
gets an empty reply (status 444).

## Verify

| What you check              | Command                                                                 | Expected                          |
|-----------------------------|-------------------------------------------------------------------------|-----------------------------------|
| All pods are healthy        | `kubectl get pods,svc,pvc -n shoplite`                                  | 5 pods `1/1 Running`, PVC `Bound` |
| API works through nginx     | `curl -k --resolve HOST:8443:127.0.0.1 https://HOST:8443/api/catalog/products` | JSON list of 3 products    |
| An order works end to end   | `curl -k --resolve HOST:8443:127.0.0.1 -X POST https://HOST:8443/api/orders/orders -H 'Content-Type: application/json' -d '{"productId":1,"quantity":2}'` | `201`, stock of product 1 goes from 20 to 18 |
| Backends are not published  | `kubectl get svc -n shoplite`                                           | only `ClusterIP`, no `NodePort` or `LoadBalancer` |
| Data survives a pod restart | `kubectl delete pod postgres-0 -n shoplite`, wait, then read `/api/orders/orders` | the order is still there |
| Wrong host name is refused  | `curl -k --resolve other.test:8443:127.0.0.1 https://other.test:8443/`  | empty reply                       |

Replace `HOST` with your `SERVER_NAME`.

## Network policy (optional)

`k8s/network-policy.yaml` does in Kubernetes what the two Docker networks did:
only the frontend (and orders) may reach the backends, and only the backends may
reach Postgres.

```bash
kubectl apply -f k8s/network-policy.yaml
```

Test it with a throwaway pod that has none of the allowed labels. Both calls
should time out:

```bash
kubectl run tmp --rm -it --restart=Never --image=busybox -n shoplite -- wget -T 3 -qO- http://postgres:5432
kubectl run tmp --rm -it --restart=Never --image=busybox -n shoplite -- wget -T 3 -qO- http://catalog:3000/health
```

kind's default network plugin may not enforce policies. If the calls still
succeed, the policy files are correct but the cluster is not enforcing them. If
pods stop becoming ready after applying it, remove it:

```bash
kubectl delete -f k8s/network-policy.yaml
```

## Update to a new version

1. Push new images to ECR (a merge to `main` does this) and note the new SHA.
2. Pull and load the new images into kind (step 2 above, with the new `TAG`).
3. Change the tag in `k8s/kustomization.yaml` and apply:

```bash
sed -i "s/$OLD_TAG/$NEW_TAG/g" k8s/kustomization.yaml
kubectl apply -k k8s/
kubectl rollout status deployment/orders -n shoplite
```

If you change `.env`, delete and recreate the Secret, then restart the pods:

```bash
kubectl delete secret shoplite-env -n shoplite
kubectl create secret generic shoplite-env --from-env-file=.env -n shoplite
kubectl rollout restart deployment/frontend deployment/catalog deployment/inventory deployment/orders -n shoplite
```

## Roll back

Go back to the previous image of one service:

```bash
kubectl rollout undo deployment/orders -n shoplite
```

Or put the old tag back in `k8s/kustomization.yaml` and run
`kubectl apply -k k8s/` again. The old image must still be loaded in kind.

## Troubleshooting

| Symptom                              | Cause and fix                                                                 |
|--------------------------------------|-------------------------------------------------------------------------------|
| `CreateContainerConfigError`         | A Secret is missing. Check `kubectl get secrets -n shoplite`; create `shoplite-env` and `shoplite-tls`. |
| `ImagePullBackOff` / `ErrImagePull`  | The image is not loaded in kind, or the tag is wrong. Repeat step 2 with a tag that exists in all four repos. |
| `CrashLoopBackOff`                   | Read the logs: `kubectl logs <pod> -n shoplite`. Check the values in `.env`.   |
| `Pending` for a long time            | The image is still downloading. Check with `kubectl describe pod <pod> -n shoplite`. |
| `Could not connect` on port 8443     | The port-forward is not running. Start it again and leave it open.            |
| Empty reply from the server          | The host name does not match `SERVER_NAME`. Use the same name in the URL and `--resolve`. |
| `invalid reference format`           | `TAG` is empty or contains `<` `>`. Set it to the real SHA.                   |

Useful commands:

```bash
kubectl get pods -n shoplite
kubectl describe pod <pod> -n shoplite
kubectl logs deployment/frontend -n shoplite --tail=50
kubectl get events -n shoplite --sort-by=.lastTimestamp
```

## Clean up

```bash
kubectl delete -k k8s/                      # remove the app (the Postgres volume stays)
kubectl delete namespace shoplite           # remove everything, including the data
kind delete cluster --name shoplite         # remove the whole cluster
```

## Limits of this setup

- The certificate is self-signed. A real deployment would use a trusted
  certificate (for example cert-manager with Let's Encrypt).
- The frontend is opened with `kubectl port-forward`. On a real server, expose
  it with a `NodePort` Service or an Ingress controller.
- One replica per service and one Postgres pod. There is no autoscaling and no
  database backup.