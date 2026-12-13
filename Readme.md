# Pathnex Kubernetes lab

This repository deploys Nginx, Grafana, Prometheus, and Node Exporter to an Amazon EKS cluster using Argo CD and local Helm charts.

## Components

| Application | Namespace | Kubernetes workload | Service |
|---|---|---|---|
| Nginx | `practice-nginx` | Deployment | NodePort |
| Grafana | `practice-monitoring` | Deployment with persistent storage | NodePort |
| Prometheus | `practice-monitoring` | StatefulSet with persistent storage | ClusterIP |
| Node Exporter | `practice-monitoring` | DaemonSet | ClusterIP |

Prometheus discovers Node Exporter pods in `practice-monitoring` and scrapes their `metrics` port. The charts request `gp2` persistent volumes for Grafana and Prometheus.

## Prerequisites

- An EKS cluster and a machine with network access to its Kubernetes API
- AWS CLI credentials with permission to access the cluster
- `kubectl`, Helm 3, and Git installed

For an EC2 bastion on Amazon Linux, install the tools using the official [kubectl installation guide](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/), [AWS CLI installation guide](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html), and [Helm installation guide](https://helm.sh/docs/intro/install/). `kubectx` and `kubens` are optional.

Configure AWS credentials and select the cluster:

```sh
aws configure
aws eks update-kubeconfig --region <region> --name <cluster-name>
kubectl get nodes
```

## Install Argo CD

Create the Argo CD namespace and install Argo CD:

```sh
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

To open the Argo CD UI through a LoadBalancer, change the server service type and wait for its address:

```sh
kubectl patch svc argocd-server -n argocd --type merge -p '{"spec":{"type":"LoadBalancer"}}'
kubectl get svc argocd-server -n argocd --watch
```

Open the service's external address in a browser. The initial username is `admin`; retrieve the initial password with:

```sh
kubectl get secret argocd-initial-admin-secret -n argocd \
  -o jsonpath='{.data.password}' | base64 --decode; echo
```

## Deploy the applications

The Argo CD Applications target the `practice-nginx` and `practice-monitoring` namespaces. Create both before applying the manifests:

```sh
kubectl create namespace practice-nginx
kubectl create namespace practice-monitoring
kubectl apply -f argo-apps/
```

The Applications track the `main` branch of this repository and use automated sync, pruning, and self-healing. Check sync status and workloads with:

```sh
kubectl get applications -n argocd
kubectl get pods,services,deployments -n practice-nginx
kubectl get pods,services,statefulsets,daemonsets -n practice-monitoring
```

## Access the services

Nginx and Grafana use NodePort services; Prometheus and Node Exporter use ClusterIP services. No external LoadBalancer is created for these chart services. For a temporary local connection, use port forwarding:

```sh
kubectl port-forward -n practice-nginx svc/pathnex-nginx-service 8080:80
```

Then open `http://localhost:8080`. For Grafana:

```sh
kubectl port-forward -n practice-monitoring svc/pathnex-grafana-service 3000:80
```

Open `http://localhost:3000`. Configure Grafana credentials in `grafana/values.yaml` (`adminUser` and `adminPassword`) before relying on chart-provided credentials. Prometheus is available locally with:

```sh
kubectl port-forward -n practice-monitoring svc/pathnex-prometheus 9090:9090
```

Open `http://localhost:9090`. To inspect all service types and addresses, run `kubectl get svc -A`.

## Sync after a change

Argo CD automatically syncs changes from the tracked branch. To request a sync manually:

```sh
kubectl patch application pathnex-nginx -n argocd --type merge \
  -p '{"operation":{"sync":{}}}'
```

Replace `pathnex-nginx` with `pathnex-grafana`, `pathnex-prometheus`, or `pathnex-node-exporter` as needed.

## Cleanup

Delete the Argo CD Applications, then remove the lab namespaces and Argo CD:

```sh
kubectl delete -f argo-apps/
kubectl delete namespace practice-monitoring practice-nginx argocd
```

Also remove the EKS cluster and bastion resources when they are no longer needed. Check your cloud account for leftover load balancers, disks, or other billable resources.
