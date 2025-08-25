# DevOps Cloud Project

Proyecto de práctica con FastAPI, Kubernetes, Docker, Terraform, Ansible, Jenkins, Prometheus, Grafana, NGINX Ingress y n8n. 

## Requisitos
- Docker
- Kind (Kubernetes local)
- Helm
- Python 3.10+
- Terraform (opcional nube)
- Ansible
- Jenkins
- n8n

## Flujo local
1. Construir imagen: `docker build -t fastapi-app ./app`
2. Desplegar K8s: `kubectl apply -f k8s/`
3. Instalar Ingress NGINX (si no está):
   ```bash
   helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
   helm repo update
   helm install ingress-nginx ingress-nginx/ingress-nginx --namespace ingress-nginx --create-namespace
