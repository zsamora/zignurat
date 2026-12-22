# Zignurat

Digital records management and certificate issuing for parish registries.

Parish records still live in paper books. Zignurat lets people request certificates online, and parishes transcribe each record as they answer a request, digitizing their books one request at a time.

![Zignurat demo](docs/notariat_preview.gif)

## Roles

The interface is in Spanish.

| Role | Can do |
|---|---|
| Administrador | Manage organizations and members; read every parish's records |
| Organización | Manage its own books, records and members; see requests addressed to it |
| Validador | Everything an organization can, plus issue certificates signed as themselves |
| Usuario | Request certificates and follow their requests |
| Visitor | Request a certificate and look it up with email and reference code |

## Architecture

```
identirat/   Identity service: accounts, roles, password checks (bcrypt), JWT issuance
notariat/    Registry service: organizations, books, baptism records, certificates, requests
utils/       Shared Go module: authentication middleware and sessions
charts/      Helm chart: both services, their PostgreSQL StatefulSets and HTTP routes
k8s/         Cluster-wide setup (GatewayClass) and the Argo CD Application
```

Users log in to Notariat through Identirat. Each service has its own PostgreSQL database.

## Tech stack

- Go, Gin, GORM, PostgreSQL 17
- Server-rendered HTML with htmx, Alpine.js and Tailwind CSS
- PDF generation with gopdf
- Kubernetes (minikube), Helm, Gateway API (Envoy Gateway), Argo CD

## Running it locally

Requirements: Docker, minikube, kubectl, Helm and openssl. Commands are for bash (Linux, macOS or WSL).

```bash
# 0. Initialize local Kubernetes cluster (CNI Calico is for networking security)
minikube start --cni=calico

# 1. Cluster and platform setup (once)
helm install eg oci://docker.io/envoyproxy/gateway-helm --version v1.8.1 \
  -n envoy-gateway-system --create-namespace
kubectl apply -f k8s/platform/gatewayclass.yaml

# 2. Install Argo CD
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# 3. Secrets (once, never committed)
kubectl create namespace zignurat
kubectl -n zignurat create secret generic zignurat-secrets \
  --from-literal=JWT_SECRET="$(openssl rand -hex 32)" \
  --from-literal=SESSION_SECRET="$(openssl rand -hex 32)" \
  --from-literal=IDENTIRAT_DB_PW="$(openssl rand -hex 16)" \
  --from-literal=NOTARIAT_DB_PW="$(openssl rand -hex 16)" \
  --from-literal=INTERNAL_TOKEN="$(openssl rand -hex 32)"

# 4. Build the images inside minikube
minikube image build -t zignurat/identirat:local -f identirat/Dockerfile .
minikube image build -t zignurat/notariat:local -f notariat/Dockerfile .

# 5. Deploy the application with Argo CD
kubectl apply -f k8s/argocd/zignurat.yaml

# 6. Expose the Gateway for local development
minikube tunnel
```

`minikube tunnel` may ask for your password. Then open:

- Identirat: http://identirat.localhost
- Notariat: http://notariat.localhost

### Argo CD

Open the Argo CD UI on https://localhost:8080 with port forwarding:

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Login with `admin` and the password obtained with:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
```

### Demo accounts

| Account | Password | Role |
|---|---|---|
| admin@identirat.com | identiratadmin123 | Administrador (Identirat) |
| admin@notariat.com | notariatadmin123 | Administrador (Notariat) |
| org@notariat.com | notariatorg123 | Organización (Santo Espíritu Sagrado) |
| validator@notariat.com | notariatvalidator123 | Validador (Santo Espíritu Sagrado) |
| user@notariat.com | notariatuser123 | Usuario |
