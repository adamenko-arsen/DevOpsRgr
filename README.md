# LibraryPlatform

- [LibraryPlatform](#libraryplatform)
  - [About](#about)
  - [Installation](#installation)
    - [Kubernetes](#kubernetes)
    - [State](#state)

## About
This is a demo project used in the KPI DevOps course

## Installation

### Kubernetes
Create exactly 5 virtual servers, install Kubernetes, Flunnel plugin and attach to them these roles (label role=...):
- 1: <none> (control plane)
- 2: gateway
- 3: backend
- 4: backend
- 5: database

### State
SSH to database host and move PostgreSQL data directory content to /data/database

### Deployment
Run this command to deploy the application:
```bash
cd /root
git clone https://github.com/adamenko-arsen/DevOpsRgr.git
cd ./DevOpsRgr/src/deployment
kubectl apply -f app/backend/backend.deployment.yaml
kubectl apply -f app/backend/backend.svc.yaml
kubectl apply -f app/backend/backend.svc.yaml
kubectl apply -f infrastructure/database/database.sts.yaml
kubectl apply -f infrastructure/database/database.svc.txt
kubectl apply -f infrastructure/backend-ingress/backend-ingress.ingress.yaml
kubectl apply -f infrastructure/nginx-service/nginx-service.svc.yaml
```
