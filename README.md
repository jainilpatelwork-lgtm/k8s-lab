# Kubernetes Lab

A small Kubernetes deployment on a single-node [k3s](https://k3s.io) cluster. It runs the Python service from my [CI/CD pipeline project](https://github.com/jainilpatelwork-lgtm/cicd-pipeline), pulled from GitHub Container Registry.

## What is in it

- **Namespace** `demo`, to keep the app separate from the system pods.
- **Deployment** with 3 replicas, a rolling update strategy (`maxSurge: 1`, `maxUnavailable: 0`), readiness and liveness probes on `/health`, CPU and memory requests and limits, and `allowPrivilegeEscalation: false` with all Linux capabilities dropped.
- **Service** that gives the pods one stable address inside the cluster.

## Run it

Install k3s (single node), then apply the manifests:

    curl -sfL https://get.k3s.io | sh -
    mkdir -p ~/.kube
    sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
    sudo chown $USER:$USER ~/.kube/config
    export KUBECONFIG=$HOME/.kube/config

    kubectl apply -f k8s/
    kubectl -n demo rollout status deployment/webapp

Reach the service from your machine with a port-forward:

    kubectl -n demo port-forward svc/webapp 8081:80
    curl localhost:8081/health

## What I tested

- **Self-healing:** deleted a pod on purpose. The Deployment created a replacement within seconds and the service kept answering.
- **Rolling update:** changed `APP_VERSION` from `v1` to `v2` in the manifest and applied it. Pods were replaced one at a time, with a new pod started before an old one was removed.
- **Rollback with no downtime:** ran `kubectl rollout undo` while a test pod called the service every half second. All 80 requests returned HTTP 200.

## Notes

- `kubectl rollout undo` only changes the cluster, not the manifest file, so keep the file in step with the cluster (as with any GitOps-style workflow).
- Single-node k3s for learning; it has no high availability.

## Stack

Kubernetes (k3s) · kubectl · Docker image from GHCR
