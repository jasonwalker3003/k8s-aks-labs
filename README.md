# k8s-aks-labs

Kubernetes manifests for a small Node.js app (from my docker-node-mongo repo) that stores visits in MongoDB. The same manifests run on a local kind cluster and on Azure Kubernetes Service (AKS). Lab work from week 9 of my Azure and DevOps training.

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
