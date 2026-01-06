# GitOps Manifest Repository for [azure-aks-terraform-infra repository](https://github.com/ejejosh/azure-aks-terraform-infra)

This repository contains all Kubernetes manifests and Helm charts for deploying application using ArgoCD and GitOps best practices. It includes observability, Istio service mesh configuration, and a sample web application (`voting-app`) with frontend, backend, and in-cluster PostgreSQL database. Secrets are managed via Vault and injected into the cluster using External Secrets.

---

# Repository Structure


## Components

### Istio Service Mesh

- **istio-base**: Base Istio CRDs and namespaces.
- **istiod**: Istio control plane deployment.
- **istio-gateway**: Istio ingress gateway with LoadBalancer.
- **vs-and-certs**: VirtualServices for Grafana and voting-app, along with cert-manager certificates for TLS.

### Observability Stack

- **Grafana**: Dashboards and metrics.
- **Prometheus**: Metrics collection.
- **Loki**: Log aggregation.

### Voting App (Sample Web App)

- **Frontend**: Simple UI to vote.
- **Backend**: Processes votes.
- **PostgreSQL**: Persistent in-cluster database.
- **Secrets**: Managed via Vault and injected with External Secrets.
