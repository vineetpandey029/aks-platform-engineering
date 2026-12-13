# Kubernetes & AKS Platform Engineering

[![AKS](https://img.shields.io/badge/Azure_AKS-Production_Platform-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://azure.microsoft.com/products/kubernetes-service)
[![Security](https://img.shields.io/badge/Zero_Trust-RBAC_%26_NetworkPolicy-10B981?style=for-the-badge)](https://kubernetes.io/)

Complete **Kubernetes & AKS deployment architecture** (`clusters/dev|uat|prod`, `namespaces/`, `deployments/`, `autoscaling/`, `rbac/`, `network-policies/`) with HPA, liveness/readiness/startup probes, rolling updates, and rollback scripts.

```mermaid
flowchart TB
    ING["Ingress Controller / WAF"] --> SVC["ClusterIP Service"]
    SVC --> POD["AKS Pods (HPA + Probes)"]
    NP["NetworkPolicy (Default Deny)"] -.-> POD
    RBAC["Least-Privilege RBAC"] -.-> POD
```

## Quick Start
```bash
kubectl apply -f deployments/api-deployment.yaml
kubectl apply -f autoscaling/api-hpa.yaml
```
