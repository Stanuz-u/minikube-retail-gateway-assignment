# Minikube Retail Gateway Assignment

## Project Overview

This project demonstrates how to deploy and manage the AWS Retail Store Sample Application on a local Kubernetes cluster using Minikube, Kubernetes Gateway API, and Envoy Gateway.

The project covers:

- Kubernetes GatewayClass and Gateway configuration
- HTTP routing using HTTPRoute
- Host-based and path-based routing
- URL rewriting for the Catalog health-check endpoint
- Canary deployments using separate Stable and Canary versions
- Traffic splitting between application versions
- Resilience testing and troubleshooting

## Architecture

![alt text](./screenshot/Architecture-Flow.png)

The architecture shows how user requests enter through Envoy Gateway and are routed to the appropriate application service.

The storefront route distributes traffic between the Stable and Canary UI versions.

The Catalog health-check route rewrites:

`/api/catalog/health` → `/health`

The rewritten request is forwarded to the Catalog Service on port 80.

## Technologies Used

- Docker Desktop
- Minikube
- Kubernetes
- kubectl
- Helm
- Kubernetes Gateway API
- Envoy Gateway
- Git and GitHub

## Repository Structure

minikube-retail-gateway-assignment/
│
├── canary/
│   ├── canary-traffic-100%canary.yaml
│   ├── stable-100%.yaml
│   ├── traffic-50-50%.yaml
│   └── traffic-90-10%.yaml
│
├── doc/
│   └── doc/
│       └── original-version-reference.md
│
├── gateway/
│   └── envoy/
│       ├── gateway.yaml
│       ├── gatewayclass.yaml
│       ├── httproute.yaml
│       ├── invalid-route.yaml
│       └── testing-route.yaml
│
├── manifest/
│   ├── namespaces/
│   ├── retail-store-app.yaml
│   └── ui-v2.yaml
│
├── screenshot/
│   ├── Architecture-Flow.png
│   ├── auto scale ui pod.PNG
│   ├── canary ui.PNG
│   ├── delete pod-pod auto replace.PNG
│   ├── error-500-pod service mismatch.PNG
│   ├── gateway status.png
│   ├── namespace gatewayaccess enable troubleshoot.PNG
│   ├── stable-canary.mp4
│   ├── storefront ui.PNG
│   └── traffic-testing.PNG
│
└── README.md

## Deployment Steps:

### 1. Prepare the Environment
i Installed Docker Desktop, Minikube, kubectl, Helm, Git, and Git Bash.

### 2. Start a Dedicated Minikube Cluster
i start the cluser using minikube start -p retail --driver=docker --cpus=2 --memory=3072 --kubernetes-version=v1.34.0 

### 3. Install Envoy Gateway
i Installed Envoy Gateway using its Helm chart.
helm install eg oci://docker.io/envoyproxy/gateway-helm --version v1.10.0 -n envoy-gateway-system --create-namespace

### 4. Deploy the Retail Store Application
i deployed Deploy the AWS Retail Store Sample Application into the `retail` namespace.
using kubectl port-forward -n retail svc/ui 8080:80 to connect my localhost to the pod service (ui) pod. The browse the using http://localhost :8080

### 5. Configure the Gateway
i created and configure the GatewayClass, and Gateway manifests ensure thegateway is connect to the retail namespace.

### 6. Configure HTTPRoutes
Apply the storefront and Catalog health-check HTTPRoutes.

### 7. Test Routing
Test the storefront and Catalog health-check endpoints using the configured hostname.

### 8. Deploy the Canary Version
Deploy the Canary UI with a different theme from the Stable UI.

### 9. Test Traffic Splitting
i applied the different HTTPRoute traffic configurations:
- 90% Stable / 10% Canary
- 50% Stable / 50% Canary
- 0% Stable / 100% Canary
- Rollback: 100% Stable / 0% Canary
Apply only one traffic configuration at a time.

### 10. Perform Resilience Testing

Scale the Stable UI deployment, delete one Pod, and observe Kubernetes recreate the Pod.

### 11. Perform Troubleshooting Tests
Test invalid backend references and namespace authorization using HTTPRoute status conditions.

## Canary Deployment Results
Traffic distribution was tested using 100 HTTP requests.
for i in $(seq 1 100); do   curl -fsS -H "Host: stanleystore.test" "http://$GATEWAY_IP/"     | grep -oE "theme-(default|orange)\.css" | head -n 1; done | sort | uniq -c

**Observed result:**

## Deploy the Canary Version
kubectl apply -f manifest/ui-v2.yaml

## Configure Traffic Splitting
The following files contain different traffic configurations:
traffic-90-10%.yaml — 90% Stable and 10% Canary.
traffic-50-50%.yaml — 50% Stable and 50% Canary.
canary-traffic-100%canary.yaml — 100% Canary.
stable-100%.yaml — 100% Stable (rollback).
The observed result represents the 100% Canary configuration. It does not represent the 90/10 traffic-splitting test.

## Catalog Health Check

The Catalog health-check route was configured to rewrite the incoming request path.

**Original request:**
http://stanleystore.com/api/catalog/health

**Rewritten path:**

/health

**Backend Service:**
catalog:80
```
A successful response of HTTP 200 indicates that the health-check endpoint responded successfully.

## Troubleshooting
![alt text](./screenshot/troubleshooting-table.PNG)

Useful diagnostic commands:
```bash
kubectl get gateway -A
kubectl get httproutes -A
kubectl get pods -A
kubectl get svc -A
kubectl describe gateway retail-gateway -n gateway-system
kubectl get events -A --sort-by=.lastTimestamp
```

## Original Version Reference
See [Original Version Reference](./doc/original-version-reference.md) for details about the original AWS Retail Store Sample Application and the resources adapted for this project.

