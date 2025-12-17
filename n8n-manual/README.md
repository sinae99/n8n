# n8n with  k3s + ansible

**Ansible playbook** for ----> deploying **n8n** on a **single‑node k3s Kubernetes cluster**


---

## Repository Structure

```
.
├── n8n-manual
│   ├── ansible           # Ansible configuration, inventory, playbooks, roles
│   └── k8s               # Kubernetes manifests (copied to target server)
└── README.md             # This file
```

---

## Assumptions

### 1. server access

- you can SSH into the server as **root**
- all ansible playbooks **must be run as root**

>  Root access is mandatory

---

### 2. k3s cluster

- **K3s is already installed** on the server
- k3s cluster is:
  - single‑node
  - accessible via `kubectl`


---

### 3. DNS

- you have a **domain** pointing to ----> the server IP
- you are able to modify `/etc/hosts` locally for testing if needed

Example:

```text
1.2.3.4   n8n-srv
```

---

### 4. Local Machine

- ansible is installed
- SSH access to the server as root
- repository cloned locally

---

## Conf

Before running the installer, review the configuration files.

### Inventory

File:

```
n8n-manual/ansible/inventory/hosts.ini
```

Example:

```ini
[n8n]
server1 ansible_host=1.2.3.4
```

---

### Global Variables

File:

```
n8n-manual/ansible/inventory/group_vars/all.yaml
```

> Review this file carefully and adjust values according to your environment.

---


## Running the Deployment

From the repository root:

```bash
cd n8n-manual/ansible
ansible-playbook playbooks/site.yaml
```

This is the **only command** you need to run.

---

## How the Deployment Works

1. You run Ansible **from your local machine**
2. Ansible connects to the server as `root`
3. Preflight checks are executed
4. K3s availability is verified
5. Kubernetes manifests are copied to the server
6. Manifests are applied in dependency order
7. n8n becomes accessible via Ingress

---



## Verify

### 1. Check Pods

On the server:

```bash
kubectl get pods -n n8n
```

all pods should be in `Running` or `Completed` state.

---

### 2. Check Services

```bash
kubectl get svc -n n8n
```

ensure ----> PostgreSQL, Redis, and n8n services exist.

---

### 3. Check Ingress

```bash
kubectl get ingress -n n8n
```

Confirm the host matches your configured domain.

---

## Accessing n8n UI

open browser and go to:

```
https://<your-domain>
```

you should see the n8n sign.



