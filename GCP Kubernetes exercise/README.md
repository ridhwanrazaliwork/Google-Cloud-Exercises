---
type: Notes
title: GCP Kubernetes exercise
tags: []
---

1. Project Objective
The objective of this implementation is to transition a monolithic application into a decoupled microservices architecture using Kubernetes. By the end, you will have a scalable, resilient system where the frontend, authentication, and logic (fortune) components operate as independent deployments.

2. Architecture Overview
The final architecture consists of three distinct layers:

Frontend Deployment: Acts as a reverse proxy/router, receiving external HTTPS traffic.

Auth Service: An internal service that generates JWT tokens for user authentication.

Fortune Service: An internal service that provides application data (fortunes).

LoadBalancer/NodePort: Entry points that provide stable IP addresses for these services.

<div align="center">

![image](../Images/Media/image.png)

</div>




<!-- restart numbering -->

1. Implementation Steps
Step 1: Environment Setup
Initialize your environment and provision the cluster.

Start Cloud Shell and set your default compute zone:

```bash
gcloud config set compute/zone <YOUR_ZONE>
```
Create the GKE Cluster:

```bash
gcloud container clusters create io --zone <YOUR_ZONE>
```
Fetch Sample Code:

```bash
gcloud storage cp -r gs://spls/gsp021/* .
cd orchestrate-with-kubernetes/kubernetes
```
Step 2: Basic Deployment & Service Exposure
Test a simple Nginx deployment to verify cluster functionality.

Create Nginx Deployment:

```bash
kubectl create deployment nginx --image=nginx:1.27.0
```
Expose Internally: Create a LoadBalancer to get a public IP.

```bash
kubectl expose deployment nginx --port 80 --type LoadBalancer
```
Step 3: Working with Pods & Port Forwarding

<div align="center">

![image](../Images/Media/image%20(1).png)

</div>


Deploy a specific application pod and interact with it manually.

Create the Fortune Pod:

```bash
kubectl create -f pods/fortune-app.yaml
```
Manual Verification: Use port-forwarding to test the pod locally (Open a 2nd terminal).

```bash
kubectl port-forward fortune-app 10080:8080
```
Test Connectivity:

```bash
curl http://127.0.0.1:10080
```
Step 4: Configuring Secure Services & Labels
Kubernetes uses labels to connect Services to Pods.

Create Secrets & ConfigMaps: (Required for HTTPS).

```bash
kubectl create secret generic tls-certs --from-file tls/
kubectl create configmap nginx-proxy-conf --from-file nginx/proxy.conf
```
Deploy Secure Pod & Service:

```bash
kubectl create -f pods/secure-fortune.yaml
kubectl create -f services/fortune-app.yaml
```
Fix Service Connectivity: Add the label that the service is looking for.

```bash
kubectl label pods secure-fortune 'secure=enabled'
```
Step 5: Implementing Microservices (Final Architecture)
Break the application into three deployments: Auth, Fortune, and Frontend.

Deploy Auth Microservice:

```bash
kubectl create -f deployments/auth.yaml
kubectl create -f services/auth.yaml
```
Deploy Fortune Microservice:

```bash
kubectl create -f deployments/fortune-service.yaml
kubectl create -f services/fortune-service.yaml
```
Deploy Frontend Microservice:

```bash
kubectl create configmap nginx-frontend-conf --from-file=nginx/frontend.conf
kubectl create -f deployments/frontend.yaml
kubectl create -f services/frontend.yaml
```
Step 6: Verification
Retrieve the External IP of the frontend service and test the final application.

```bash
kubectl get services frontend

# Once the External IP is ready:

curl -k https://<external-ip>
```

