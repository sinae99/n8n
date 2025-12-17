# n8n Kubernetes Deployment

**n8n** on a **single-node K3s cluster**.


---

# Core n8n Components

## n8n Main
- provides ----> **UI** + **REST API** + **webhook endpoints**
- schedules ----> workflow
- communicates with ----> Redis (queue), PostgreSQL (database), and MinIO (binary storage)

## n8n Workers
- consume workflow jobs from ----> Redis
- execute workflows
- write execution results to ----> PostgreSQL



## PostgreSQL
- persistent database
- stores:
  - workflow definitions
  - credentials
  - execution history
  - system metadata
- a **StatefulSet** with **PVC**
- exposed via ----> an internal **ClusterIP Service**

## Redis 
- required for ----> **queue-mode** execution
- allows n8n Main to ----> enqueue jobs
- StatefulSet + PVC + ClusterIP Service

## MinIO (not enable now)
- local filesystem storage for ----> binary workflow data
- StatefulSet + PVC + ClusterIP Service



## Traefik

- handles routing for ----> HTTP/HTTPS
- ingress resources point to `traefik` svc


## Ingress
- exposes n8n externally
- eoutes:
  - `/` → n8n Main UI/API
  - `/webhook/*` → n8n webhook handlers


---

# k8s Objects

| Component       | Kubernetes Objects                                     |
|----------------|---------------------------------------------------------|
| Namespace      | `Namespace`                                            |
| n8n Main       | `Deployment`, `Service`, `ConfigMap`, `Secret`          |
| n8n Workers    | `Deployment`, `ConfigMap`, `Secret`                     |
| PostgreSQL     | `StatefulSet`, `Service`, `PersistentVolumeClaim`, `Secret` |
| Redis          | `StatefulSet`, `Service`, `PersistentVolumeClaim`, `Secret` |
| MinIO          | `StatefulSet`, `Service`, `PersistentVolumeClaim`, `ConfigMap`, `Secret` |
| Ingress        | `Ingress` (Traefik)                            |

---

# Execution Flow

1. **User triggers workflow** → n8n Main receives it.  
2. Main enqueues job into **Redis**.  
3. **Worker pods** pull job and execute workflow logic.  
4. Results are stored in **PostgreSQL**.  
5. Binary attachments stored in **MinIO**.  
6. Ingress exposes the application securely to developers.


