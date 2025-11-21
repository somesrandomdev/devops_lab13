# Lab 13 – Kubernetes P2 Notes App

## Files
| Filename | Purpose |
| -------- | ------- |
| `01-namespace.yaml` | Creates `notes-app` namespace |
| `02-pv.yaml` | Host-path PV (1 Gi, RWO) |
| `03-pvc.yaml` | PVC that binds to PV |
| `04-configmap.yaml` | ConfigMap with `APP_TITLE`, `APP_ENV` |
| `05-secret.yaml` | Secret with base64 `DB_PASSWORD` |
| `06-deployment.yaml` | Single-container Deployment (replicas=2) |
| `07-deployment-multi.yaml` | Multi-container Deployment (nginx + busybox sidecar) |
| `08-resourcequota.yaml` | ResourceQuota for namespace |

## Answers to Questions

1. **Rollback**  
   `kubectl rollout undo deployment notes-deployment -n notes-app`

2. **Scale to 3 replicas**  
   `kubectl scale deployment notes-deployment --replicas=3 -n notes-app`

3. **Apply ResourceQuota**  
   `kubectl apply -f 08-resourcequota.yaml`

## Tested on
Minikube with Docker driver on Ubuntu 22.04
