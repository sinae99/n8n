# n8n (VERSION 2) Helm Deployment


## Prerequisites

- A running Kubernetes cluster
- `kubectl` configured to access the cluster
- `helm` v3 installed

---

## Helm Chart Source


```
https://riatlas.github.io/chart__n8n
```

Chart name:

```
n8n/n8n
```

---

## Files

- `values.yaml`  
  my configuration values for the n8n Helm chart.

---

check **hostname** value for UI check. ( configure the dns on your system based on your ip and hostname )

## Installation

### 1. Add the Helm repository

```bash
helm repo add n8n https://riatlas.github.io/chart__n8n
helm repo update
```

---

### 2. Create the namespace 

```bash
kubectl create namespace n8n
```

---

### 3. Install n8n using Helm

From this directory:

```bash
helm install my-n8n n8n/n8n \
  --namespace n8n \
  -f values.yaml
```

---

## Verification

```bash
kubectl get pods -n n8n
kubectl get svc -n n8n
kubectl get ingress -n n8n
```

---

## Notes

- n8n runs over **HTTP internally** inside the cluster.
- This setup is low resource comsuming install.

---

## Cleanup

To remove the deployment:

```bash
helm uninstall my-n8n -n n8n
```
