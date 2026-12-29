# k8s-aks-labs

Kubernetes manifests for a small Node.js app (from my docker-node-mongo repo) that stores visits in MongoDB. The same manifests run on a local kind cluster and on Azure Kubernetes Service (AKS). Lab work from week 9 of my Azure and DevOps training.

The cluster itself is built with Terraform and deployed to from GitHub Actions in [aks-terraform-cicd](https://github.com/jasonwalker3003/aks-terraform-cicd).

## What's in it

| File | What it does |
|---|---|
| `kind-config.yaml` | A one-node local kind cluster called `lab`, publishing ports 30080 and 30081 to this PC only. |
| `namespace.yaml` | The `demo` namespace that everything else lives in. |
| `config.yaml` | A ConfigMap with the database's hostname (`mongo-service`). |
| `mongo.yaml` | MongoDB: a Deployment with a readiness probe and resource requests and limits, plus an internal ClusterIP Service, `mongo-service`. |
| `mongo-express.yaml` | Mongo Express, a web admin tool for MongoDB, on NodePort 30081. Local use only. |
| `app.yaml` | The app: two replicas reading their settings from the ConfigMap and Secret, with a readiness probe, plus `app-service` on NodePort 30080. |
| `app-public.yaml` | A LoadBalancer Service for AKS, limited to one IP address with `loadBalancerSourceRanges`. `MY_IP` is filled in when it's applied. |

The MongoDB password is a Kubernetes Secret created from the command line in each cluster. It's never stored in this repo.

## Run it on kind

```bash
kind create cluster --config kind-config.yaml
docker build -t docker-node-mongo:1.0.0 ../docker-node-mongo
kind load docker-image docker-node-mongo:1.0.0 --name lab

kubectl apply -f namespace.yaml -f config.yaml
kubectl --namespace demo create secret generic mongo-secret \
  --from-literal=username=root --from-literal=password="$(openssl rand -hex 16)"
kubectl apply -f mongo.yaml -f mongo-express.yaml -f app.yaml
kubectl --namespace demo rollout status deployment/app

curl -s http://localhost:30080/
```

Mongo Express is at http://localhost:30081 (user `admin`, password from the Secret).

## Run it on AKS

Needs an AKS cluster attached to the container registry (`az aks create ... --attach-acr <registry>`), with the image pushed there.

```bash
kubectl config use-context <aks-context>
MYIP=$(curl -s https://api.ipify.org)

kubectl apply -f namespace.yaml -f config.yaml
kubectl --namespace demo create secret generic mongo-secret \
  --from-literal=username=root --from-literal=password="$(openssl rand -hex 16)"
kubectl apply -f mongo.yaml -f app.yaml
kubectl --namespace demo set image deployment/app app="<registry>.azurecr.io/docker-node-mongo:1.0.0"
sed "s#MY_IP#$MYIP#" app-public.yaml | kubectl apply -f -

LB=$(kubectl --namespace demo get service app-public -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
curl -s "http://$LB/"
```

Mongo Express isn't deployed on AKS: an admin tool doesn't belong on a cluster facing the internet.

## What I learned
- Kubernetes is declarative: I describe what I want in YAML, and its controllers keep the cluster matching it, replacing pods that fail or are deleted.
- Services find pods by label and give them one stable name, so pods can come and go behind them; the database only gets an internal ClusterIP Service.
- The same manifests run on kind and AKS. On AKS, the nodes pull from my private registry with a managed identity, and the load balancer is locked to my IP with an NSG rule that AKS manages.

## Week 10: ingress, storage, Helm and AKS

| File | What it does |
|---|---|
| `traefik-values.yaml` | Helm values for Traefik on kind: a NodePort on 30080 (published to the PC by `kind-config.yaml`), with both the Ingress and Gateway API providers turned on, and routes from any namespace allowed to attach. |
| `ingress.yaml` | An Ingress that routes by hostname through Traefik: `app.localtest.me` to the app, and `express.localtest.me` to mongo-express. Unknown hosts get a 404 from Traefik itself. |
| `gateway-route.yaml` | The same routing with Gateway API: an HTTPRoute for `gw.localtest.me` that attaches to Traefik's Gateway via `parentRefs`. |
| `mongo.yaml` (updated) | MongoDB now stores its data on a PersistentVolumeClaim, with a `Recreate` strategy, so the data survives the pod being deleted. |
| `mosquitto.yaml` | A Mosquitto message broker whose config file comes from a ConfigMap, and a secret file from a Secret, mounted as files rather than built into the image. |
| `charts/demo-app/` | My own Helm chart for the app, with MongoDB as a StatefulSet. It was installed, upgraded and rolled back on kind, then installed on AKS, pulling from ACR. |
| `traefik-values-aks.yaml` | Traefik on AKS: an Azure load balancer locked to my IP with `loadBalancerSourceRanges`, set at install time and never stored in Git. |

The AKS cluster (`rg-aks-w10`) was deleted at the end of the week. The `mosquitto-secret` and `mongo-secret` Secrets are created with `kubectl` and are never committed.

- An ingress controller is a reverse proxy running in the cluster: one entry point, and one load balancer in the cloud, routes to many apps by hostname. Gateway API splits that into a Gateway owned by the platform team and HTTPRoutes owned by app teams.
- A PersistentVolumeClaim asks for storage, and the StorageClass provisions it: a folder on kind, an Azure managed disk on AKS. `helm uninstall` leaves claims behind on purpose, so the data has to be deleted deliberately.
- AKS pulls from ACR with the kubelet identity, not the cluster identity. `--attach-acr` just grants it AcrPull on the registry, with no password or pull secret stored in the cluster.

## Week 11: operators, RBAC and the Online Boutique shop

| File | What it does |
|---|---|
| `cnpg-cluster.yaml` | A two-instance PostgreSQL cluster run by the CloudNativePG operator. About ten lines of YAML become pods, volumes, Services and generated secrets, and the operator fails over to the replica if the primary dies. |
| `rbac.yaml` | A `pod-viewer` ServiceAccount, a `pod-reader` Role and a RoleBinding: it can read pods and their logs in `demo`, and nothing else. Checked with `kubectl auth can-i --as`. |
| `boutique/charts/microservice/` | One shared Helm chart for every Online Boutique service: a Deployment and Service, an optional Ingress, and probes. Hardened for the `restricted` Pod Security level: non-root, no privilege escalation, all capabilities dropped, RuntimeDefault seccomp and a read-only root filesystem. |
| `boutique/charts/redis/` | A small separate chart for `redis-cart`, the only service that keeps state (the carts), with the same hardening and TCP probes on 6379. |
| `boutique/values/` | One values file per service, holding only what's different: image, port, the addresses of the services it calls, and its resources. |
| `boutique/helmfile.yaml` | All twelve releases in one file, deployed into the `boutique` namespace with `helmfile sync`. One service can be updated with `--selector name=<service>`. |

### Run the shop

```bash
cd boutique
helmfile sync                                      # all twelve releases, waits until ready
kubectl --namespace boutique get pods
curl -s http://boutique.localtest.me:30080/ | grep -o '<title>.*</title>'
helmfile --selector name=frontend diff             # preview a change to one service
helmfile destroy && kubectl delete namespace boutique
```

On kind, Traefik from week 10 routes `boutique.localtest.me` to the frontend. The same `helmfile.yaml` ran unchanged on a two-node AKS cluster with Entra ID sign-in (`--enable-aad --enable-azure-rbac --disable-local-accounts`), reached through a Traefik load balancer locked to my IP. That cluster (`rg-aks-w11`) was deleted after the lab.

- An operator puts a DBA's knowledge into a controller: I declared a two-instance PostgreSQL, and when I deleted the primary, the operator promoted the replica and repointed the `-rw` Service with no input from me.
- One chart with a values file per service means a fix is made once and applies everywhere: hardening all eleven services was one change to one template. Helmfile then deploys the whole shop, or one service, from a single committed file.
- Kubernetes access works like Azure access: a Role is a role definition, a RoleBinding is a role assignment, and the namespace is the scope. On AKS with Azure RBAC, even a subscription Owner needs a data-plane role such as Azure Kubernetes Service RBAC Cluster Admin to use `kubectl`.
