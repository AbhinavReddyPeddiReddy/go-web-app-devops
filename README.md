# Go Web App + DevOps Assets

## Overview
A simple Go HTTP server that serves static HTML pages from the static folder. The repo includes a Dockerfile, raw Kubernetes manifests, a Helm chart, and short docs for EKS, NGINX ingress, and Argo CD to support local and cluster deployments.

## App behavior
- The server listens on 0.0.0.0:8080 using Go net/http.
- Each handler serves a single static HTML file with http.ServeFile.
- Routes:
  - /home -> static/home.html
  - /courses -> static/courses.html
  - /about -> static/about.html
  - /contact -> static/contact.html
- There is no root (/) handler, so /home must be used.

## Repository structure
- main.go: HTTP handlers and route wiring.
- main_test.go: Basic handler test for /home.
- go.mod: Module name and Go version.
- Dockerfile: Multi-stage build (golang build -> distroless runtime).
- static/: HTML pages served by the app.
  - home.html: Landing page content and navigation.
  - courses.html: Course and playlist links.
  - about.html: Author bio and links.
  - contact.html: Contact/join link (note: file ends without closing tags).
  - images/: Static image assets (not referenced by current HTML).
- k8s/manifests/: Raw Kubernetes YAML (Deployment/Service/Ingress).
- helm/go-web-app-chart/: Helm chart for Deployment/Service/Ingress templates.
- ingress-controller/nginx/: Doc for installing NGINX ingress on AWS.
- eks/: Docs for EKS prerequisites and cluster create/delete.
- gitops/argocd/: Doc for installing Argo CD.

## Architecture (short)
```
Browser
  |
  v
Ingress (optional) -> Service -> Pod (Go HTTP server) -> static/*.html
```

## Local development
### Run locally
```bash
go run .
```
Open http://localhost:8080/home (or /about, /contact, /courses).

### Run tests
```bash
go test ./...
```

## Docker
- Builds a binary with Go 1.21.
- Uses a distroless base image for runtime.
- Copies static assets into the runtime image.
- Exposes port 8080.

### Build and run
```bash
docker build -t go-web-app:local .
docker run --rm -p 8080:8080 go-web-app:local
```
Open http://localhost:8080/home.

## Kubernetes manifests (k8s/manifests)
- deployment.yaml: Deployment using placeholder image <docker-user-name>/go-web-app on port 8080.
- service.yaml: ClusterIP service on port 80 -> targetPort 8080.
- ingress.yaml: NGINX ingress with host go-web-app.local.

### Apply manifests
```bash
kubectl apply -f k8s/manifests/
```

### Access
- If using ingress, map go-web-app.local to the ingress IP in your hosts file.
- If not using ingress, port-forward the service:
```bash
kubectl port-forward svc/go-web-app 8080:80
```

## Helm chart (helm/go-web-app-chart)
- Chart.yaml: Application chart metadata.
- values.yaml: Image repo/tag and ingress defaults (ingress disabled by default).
- templates/deployment.yaml: Deployment using image tag from values.
- templates/service.yaml: ClusterIP service on port 80 -> 8080.
- templates/ingress.yaml: Host go-web-app.local with rewrite annotation.
- templates/_helpers.tpl: Naming and labeling helpers.

### Install with Helm
```bash
helm install go-web-app helm/go-web-app-chart \
  --set image.repository=<your-repo>/go-web-app \
  --set image.tag=<your-tag>
```

### Enable ingress with Helm
```bash
helm upgrade --install go-web-app helm/go-web-app-chart \
  --set ingress.enabled=true \
  --set ingress.hosts[0].host=go-web-app.local
```

## Docs and workflows
- eks/01-prereq.md: Tools needed (kubectl, eksctl, AWS CLI).
- eks/02-install-eks-fargate.md: Create/delete EKS cluster via eksctl.
- ingress-controller/nginx/01-installation.md: Apply NGINX ingress controller manifest.
- gitops/argocd/01-install.md: Install Argo CD and expose UI via LoadBalancer.

## Tests
- main_test.go checks /home returns 200 and HTML content type.
- No tests for other routes or HTML content.

## Known issues / gaps
- static/about.html and static/contact.html use invalid Doctype strings.
- static/contact.html is missing closing tags for main/body/html.
- No root path (/) handler; /home is required.
- No health checks or logging beyond startup errors.
