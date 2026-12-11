# Go Web App - Cloud-Native Delivery

A small static website served by a Go HTTP server, with the building blocks for a Kubernetes deployment. This project is a learning exercise in taking an application from local development to a container image and a cluster-managed release.

> **Project status:** The Go app, multi-stage Dockerfile, Kubernetes manifests, Helm chart, and GitHub Actions CI/CD workflow are in this repository. The app is deployed to EKS and reports healthy and synced in Argo CD.

## Project at a glance

- **Application:** Go 1.22 `net/http` server on port `8080`
- **Pages:** Overview, delivery pipeline, architecture, and local run guide
- **Container:** Multi-stage build with a Distroless runtime image
- **Kubernetes:** Deployment, ClusterIP Service, and NGINX Ingress manifest
- **Helm:** Chart for the Deployment, Service, and optional Ingress
- **Target platform:** Kubernetes; the intended cloud target is Amazon EKS
- **Automation:** GitHub Actions for CI/CD and Argo CD for GitOps delivery to EKS

## Screenshots

### Application overview

![Go web app overview](<static/images/Screenshot 2026-12-06 182433.png>)

### GitHub Actions CI/CD

![Successful GitHub Actions pipeline](<static/images/Screenshot 2026-12-06 182232.png>)

### Argo CD on EKS

![Go web app healthy and synced in Argo CD](<static/images/Screenshot 2026-12-06 182408.png>)

## Architecture

```mermaid
flowchart LR
    Dev[Developer] -->|push code| Repo[Git repository]
    Repo --> CI[GitHub Actions<br/>tests / analysis / image build]
    CI --> Registry[Container registry]
    Registry --> Deploy[ Kubernetes Deployment ]
    Helm[Helm chart<br/>Deployment / Service / Ingress] --> Deploy
    Argo[Argo CD<br/>GitOps sync] --> Helm
    Deploy --> Svc[ClusterIP Service]
    Svc --> Pods[Go app pods :8080]
    DNS[DNS] --> LB[Load balancer]
    LB --> Ingress[Ingress controller]
    Ingress --> Svc
```

The desired traffic path is **DNS -> load balancer -> ingress controller -> Kubernetes Service -> Go app pods**. On EKS, expose the ingress controller through a cloud load balancer and point DNS at that load balancer. The repository includes an Ingress resource, but does not provision EKS, DNS, a load balancer, or an ingress controller.

## Run locally

You need Go 1.22.5 or newer.

```bash
go run .
```

Open any of the app routes:

| Page | Local URL |
| --- | --- |
| Overview | <http://localhost:8080/home> |
| Delivery pipeline | <http://localhost:8080/courses> |
| Architecture | <http://localhost:8080/about> |
| Run locally | <http://localhost:8080/contact> |

Run the unit test with:

```bash
go test ./...
```

## Build and run the container

The first Dockerfile stage compiles the Go application. The final stage copies the binary and static pages into `gcr.io/distroless/base`.

```bash
docker build -t go-web-app:local .
docker run --rm -p 8080:8080 go-web-app:local
```

Then visit <http://localhost:8080/home>.

## Deploy to Kubernetes

The plain manifests use the image `tanmaykshirsagar/go-web-app:v1`. Change that image to one you have built and pushed before applying them.

```bash
kubectl apply -f k8s/manifests/deployment.yaml
kubectl apply -f k8s/manifests/service.yaml
kubectl apply -f k8s/manifests/ingress.yaml
```

The Ingress expects an NGINX ingress controller with class `nginx`. For a quick cluster check without ingress, forward the Service port:

```bash
kubectl port-forward service/go-web-app 8080:80
```

Open <http://localhost:8080/home>. To use the Ingress host locally, configure `go-web-app.local` to resolve to the ingress controller's address. On EKS, use a real DNS name and the address of the controller's external load balancer.

## Deploy with Helm

The chart is in `helm/go-web-app-chart`. Its Ingress is disabled by default. This example enables it and sets the image and NGINX host; ensure an NGINX ingress controller is installed in the cluster first.

```bash
helm upgrade --install go-web-app ./helm/go-web-app-chart \
  --set image.repository=YOUR_REGISTRY/go-web-app \
  --set image.tag=YOUR_IMAGE_TAG \
  --set ingress.enabled=true \
  --set ingress.className=nginx \
  --set ingress.hosts[0].host=go-web-app.local \
  --set ingress.hosts[0].paths[0].path=/ \
  --set ingress.hosts[0].paths[0].pathType=Prefix
```

Replace `YOUR_REGISTRY`, `YOUR_IMAGE_TAG`, and the example host with values for your environment. Review `values.yaml` before using the chart in a shared or production cluster.

## CI and GitOps workflow

The intended delivery workflow for this project is:

1. Run Go unit tests and static analysis on each change.
2. Build and tag the container image, then push it to a registry.
3. Update the Helm image tag in Git.
4. Let Argo CD detect the Git change and sync the Helm release to EKS.
5. Route external requests through DNS, the load balancer, ingress, and the app Service.

The GitHub Actions workflow builds and tests the Go app, runs code quality checks, builds and pushes the Docker image, and updates the image tag in the Helm chart. Argo CD syncs the desired Helm release to EKS. The EKS cluster, ingress controller, load balancer, and DNS setup are environment-specific.

## Repository layout

```text
.
+-- main.go                         # HTTP handlers and server
+-- main_test.go                    # Handler test
+-- Dockerfile                      # Multi-stage Go build and Distroless runtime
+-- static/                         # Static pages and UI
+-- k8s/manifests/                  # Deployment, Service, and Ingress
`-- helm/go-web-app-chart/          # Helm chart and templates
```
---


