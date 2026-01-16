# How to Run Namastro Infra Repository

This document explains **step-by-step** how to run the Namastro Kubernetes
infrastructure using **Helm** and **ArgoCD**.

---

## 1️⃣ Prerequisites

Make sure the following are installed:

- Kubernetes cluster (Minikube / Kind / EKS / GKE)
- kubectl
- Helm (v3+)
- ArgoCD
- NGINX Ingress Controller

Check:
```bash
kubectl version
helm version
### Install Ingress Controller
```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/cloud/deploy.yaml

Start Kubernetes Cluster (Local):
minikube start
Verify cluster:
kubectl get nodes
Enable Ingress Controller:
minikube addons enable ingress
Verify:
kubectl get pods -n ingress-nginx



Install ArgoCD-----

Create namespace:
kubectl create namespace argocd

Install ArgoCD components:
kubectl apply -n argocd \
-f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

Verify:
kubectl get pods -n argocd


Access ArgoCD UI------

Port forward ArgoCD server:
kubectl port-forward svc/argocd-server -n argocd 8080:443

Open browser:
https://localhost:8080

Login credentials:

kubectl -n argocd get secret argocd-initial-admin-secret \
-o jsonpath="{.data.password}" | base64 --decode

Username:
admin


Deploy Root Helm Chart using ArgoCD-----

Apply ArgoCD Application manifest:

kubectl apply -f argocd/namastro-app.yaml

Verify:

kubectl get applications -n argocd
Status should be:

Synced | Healthy


Verify Deployment:

kubectl get pods -n namastro
kubectl get svc -n namastro
kubectl get ingress -n namastro

Local Domain Mapping----
Edit hosts file:
sudo nano /etc/hosts
Add:

127.0.0.1 namastro.local

Test Application Routing

curl http://namastro.local/auth
curl http://namastro.local/user

Cleanup:

kubectl delete -f argocd/namastro-app.yaml
kubectl delete namespace namastro


[ Kubernetes Cluster ]
        ↓
[ Ingress Controller ]   ← STEP 1
        ↓
[ ArgoCD ]               ← STEP 2
        ↓
[ Root Ingress YAML ]    ← STEP 4
        ↓
[ Services → Pods ]
