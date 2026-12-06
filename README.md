# Minikube Retail Gateway Assignment

## Project Overview

This project demonstrates how to deploy and manage the AWS Retail Store Sample Application on a local Kubernetes cluster using Minikube, Kubernetes Gateway API, and Envoy Gateway.

What i built:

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
![alt text](./screenshot/file-structure.PNG)

## Deployment Steps:

### 1. Prepare the Environment
i Installed Docker Desktop, Minikube, kubectl, Helm, Git, and Git Bash.

### 2. Start a Dedicated Minikube Cluster
- I start the cluser using minikube start -p retail --driver=docker --cpus=2 --memory=3072 --kubernetes-version=v1.34.0 
- I created three (3) namespaces namely; retail, gateway-system and testing.
- Giving acess policy to retail through gatewayacess enabled.

### 3. Install Envoy Gateway
I Installed Envoy Gateway using its Helm chart.
helm install eg oci://docker.io/envoyproxy/gateway-helm --version v1.10.0 -n envoy-gateway-system --create-namespace

### 4. Deploy the Retail Store Application
I deployed Deploy the AWS Retail Store Sample Application into the `retail` namespace.
using: 
- kubectl port-forward -n retail svc/ui 8080:80 to connect my localhost to the pod service (ui) pod. 
- The browse the using http://localhost :8080
[View Storefront ui](./screenshot/storefront-video.mp4)

### 5. Configure the Gateway
I created and configure the GatewayClass, and Gateway manifests and ensure the gateway is connected to the retail namespace through gatewayacess enabled.
- kubectl apply -f gateway/

### 6. Configure HTTPRoutes
Apply the storefront and Catalog health-check HTTPRoutes 
- kubectl apply -f routes/

### 7. Test Routing
Test the storefront and Catalog health-check endpoints using the configured hostname
stanleystore.test.

![alt text](./screenshot/storefront-ui.PNG)

### 8. Deploy the Canary Version
[View Stable and Canary Demo](./screenshot/stable-canary.mp4)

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
During the project, the following issues were encountered:
![alt text](./screenshot/troubleshooting-table.PNG)

## Canary Deployment Results
![alt text](./screenshot/traffic-testing.PNG)
Traffic distribution was tested using 100 HTTP requests.
for i in $(seq 1 100); do   curl -fsS -H "Host: stanleystore.test" "http://$GATEWAY_IP/"     | grep -oE "theme-(default|orange)\.css" | head -n 1; done | sort | uniq -c

## Deploy the Canary Version
kubectl apply -f manifest/ui-v2.yaml

## Configure Traffic Splitting
The following files contain different traffic configurations:
- traffic-90-10%.yaml — 90% Stable and 10% Canary.
- traffic-50-50%.yaml — 50% Stable and 50% Canary.
- canary-traffic-100%canary.yaml — 100% Canary.
- stable-100%.yaml — 100% Stable (rollback).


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
## What I Learned
- Gateway API separates Infra (Gateway) from App (HTTPRoute) better than old Ingress
- Why HTTPRoute can show 404 even when Pods are running
- How to do safe Canary + Rollback without downtime

## Original Version Reference
See [Original Version Reference](./doc/doc/original-version-reference.md) for details about the original AWS Retail Store Sample Application and the resources adapted for this project.

### 12 Cleanup
- Delete only the Kubernetes resources created for this lab when finished.
- Do not delete persistent data unless you have a separate backup and a clear reason.

## Assessment question:

### 1. How do GatewayClass, Gateway and HTTPRoute relate?
- GatewayClass identifies the Gateway controller.
- Gateway references the GatewayClass through spec.gatewayClassName.
- HTTPRoute attaches to the Gateway using parentRefs.
- The Gateway controller configures the data plane to forward matching requests to the     appropriate backend Service.

### 2. How does Gateway API differ from Ingress?
Kubernetes Ingress and Gateway API both provide a way to manage external access to applications running inside Kubernetes.
However, Gateway API provides a more flexible and expressive routing model.
Kubernetes Ingress and Gateway API both provide a way to manage external access to applications running inside Kubernetes.
However, Gateway API provides a more flexible and expressive routing model.

![alt text](./screenshot/gateway-API.PNG)

### 3. Why use ClusterIP for application Services?
ClusterIP exposes a Kubernetes Service through an internal IP address that is accessible within the cluster.
In this project, the UI and Catalog Services use ClusterIP because they do not need independent public IP addresses.
External requests enter through the Gateway, which forwards traffic to the appropriate internal Service.

### 4. Why is Minikube tunnel required?
Minikube tunnel provides access to Kubernetes Services of type LoadBalancer in a local Minikube environment.
In this project, Envoy Gateway exposes its data-plane Service through a LoadBalancer Service.
Because Minikube runs locally rather than on a cloud provider with a managed load balancer, the external address may initially remain pending.

### 5. How do host and path matching work?
Host and path matching allow Gateway API to determine which HTTPRoute should handle an incoming request.

Host matching
The hostname identifies the domain requested by the client. example stanleystore.com

Path matching
The URL path identifies the resource or endpoint requested by the client.

This project uses different path-matching methods:
PathPrefix: Matches a path and its subpaths.
Exact: Matches only the specified path e.g The HTTPRoute matches the exact path:
/api/catalog/health then It then applies URL rewriting: /api/catalog/health → /health

### 6. What does allowedRoutes restrict?
allowedRoutes controls which HTTPRoute resources are permitted to attach to a Gateway listener.
It helps enforce namespace boundaries and prevents unauthorized application teams from using shared Gateway infrastructure. This means only namespaces carrying the label:
gateway-access: enabled

### 7. How do Canary and Rolling Releases differ?
Canary and Rolling deployments are both strategies for releasing application updates, but they manage traffic differently.

### Rolling Deployment
A Rolling Deployment gradually replaces existing application Pods with new Pods. 
The Deployment controller manages the replacement process.
For example:
Kubernetes starts new application Pods.
New Pods become ready.
Old Pods are gradually terminated.
The deployment moves towards the new version.

### Canary Deployment
A Canary Deployment introduces a new application version alongside the existing Stable version.
Traffic is gradually directed to the new version using weighted routing.
In this project:
Stable UI uses the default theme.
Canary UI uses the orange theme.
Envoy Gateway distributes requests according to HTTPRoute weights.

![alt text](./screenshot/canary-table.PNG)

### 8. To migrate this design to Amazon EKS, I would retain the Kubernetes architecture while replacing Minikube with AWS-managed infrastructure.
- Provision EKS: Create an EKS cluster inside a VPC with public and private subnets,   managed node groups, IAM roles and security groups.
- Configure access: Install AWS CLI, kubectl and Helm, then connect to the cluster:
   aws eks update-kubeconfig --region REGION --name CLUSTER_NAME
- Install Envoy Gateway: Install Gateway API CRDs and Envoy Gateway using Helm. Reconfigure the GatewayClass and Gateway for EKS.
- Deploy the application: Deploy the Retail Store application into the retail namespace, keeping the UI, Canary UI and Catalog Services as ClusterIP Services.
- Expose the application: Expose Envoy Gateway through an internet-facing AWS Network Load Balancer (NLB). Retrieve its external DNS hostname using:
   kubectl get svc -n envoy-gateway-system
- Configure DNS and HTTPS: Use Route 53 to point stanleystore.com to the NLB endpoint and configure HTTPS with an appropriate TLS certificate.
- Test the deployment: Verify external access, HTTPRoute rules, catalog health checks, URL rewriting, canary traffic distribution and pod recovery.

![alt text](./screenshot/eks-architecture.PNG)


## HTTPS Configuration

HTTPS was implemented using a self-signed TLS certificate for `Stanleystore.test`.

### Implementation

- Generated a self-signed certificate with OpenSSL.
    - openssl req -x509 -nodes -days 365 \
  -newkey rsa:2048 \
  -keyout stanleystore.test.key \
  -out stanleystore.test.crt \
  -subj "/CN=stanleystore.test" \
  -addext "subjectAltName=DNS:stanleystore.test"
     
- Created a Kubernetes TLS Secret in `gateway-system`
    - kubectl create secret tls stanleystore-test-tls \
  --cert=stanleystore.test.crt \
  --key=stanleystore.test.key \
  -n gateway-system.

- Configured an HTTPS listener on port 443 in the gateway.

- Configured TLS termination at Envoy Gateway.

- Attached the storefront and Catalog HTTPRoutes to the HTTPS listener.

- Implemented HTTP-to-HTTPS redirection using the Gateway API `RequestRedirect` filter.

- Verified HTTPS connectivity using curl and the trusted lab certificate.
    - curl --cacert tls-certs/stanleystore.test.crt \
  --resolve stanleystore.test:443:$GATEWAY_IP \
  -i https://stanleystore.test/

![alt text](./screenshot/http-https.PNG)

### URL Transformation

HTTP request:

`http://stanleystore.test/`

Redirected to:

`https://stanleystore.test/`

### Catalog Health Check

External request:

`https://stanleystore.test/api/catalog/health`

Rewritten backend path:

`/health`

Backend Service:

`catalog:80`

### Validation

The following tests were performed:

1. HTTPS storefront access.
2. HTTPS Catalog health-check access.
3. HTTP-to-HTTPS redirect.
4. Gateway and HTTPRoute status validation.

The self-signed certificate was used for lab testing. It is not a publicly trusted production certificate.
Private keys were excluded from version control.
