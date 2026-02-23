---
type: Notes
title: GCP kubernetes challenge
tags: []
---

1. Project Overview
Objective
To modernize a legacy application by containerizing it using Docker, storing the image in Artifact Registry, and orchestrating the deployment using Kubernetes (GKE) to ensure scalability and reliability.

Architecture
The workflow follows a standard CI/CD deployment pattern:

Local Environment (Cloud Shell): Source code is retrieved and a Dockerfile is built.

Artifact Registry: The resulting Docker image is versioned and stored securely.

GKE Cluster: A Deployment pulls the image from the registry and runs it as Pods, exposed to the internet via a Load Balancer Service.

<div align="center">

![image](../Images/Media/image.png)

</div>


<!-- restart numbering -->

1. Implementation Steps
Task 1: Create and Build the Docker Image
Initialize Environment: Open Cloud Shell and run the progress-checking script.

```bash
source <(gsutil cat gs://spls/gsp318/script.sh)
```
Get Source Code:

```bash
gsutil cp gs://spls/gsp318/valkyrie-app.tgz .
tar -xzf valkyrie-app.tgz
cd valkyrie-app
```
Create Dockerfile: Create a file named Dockerfile in the valkyrie-app directory and paste the following:

```dockerfile
FROM golang:1.10
WORKDIR /go/src/app
COPY source .
RUN go install -v
ENTRYPOINT ["app","-single=true","-port=8080"]
```
Build Image: Replace [IMAGE_NAME] and [TAG] with your specific requirements (e.g., valkyrie-app:v1).

```bash
docker build -t [IMAGE_NAME]:[TAG] .
```
Task 2: Test the Container Locally
Run Container: Map the ports and run it in the background.

```bash
docker run -p 8080:8080 [IMAGE_NAME]:[TAG] &
```
Verify: Use the Web Preview button in Cloud Shell to view the app on port 8080.

Task 3: Push to Artifact Registry

<div align="center">

![image](../Images/Media/image%20(1).png)

</div>

Create Repository: Navigate to Artifact Registry in the console or use gcloud to create a Docker repository in your assigned region.

<div align="center">

![image](../Images/Media/image%20(2).png)

</div>

Authenticate Docker:

```bash
gcloud auth configure-docker [REGION]-docker.pkg.dev
```
Tag for Registry: Format the tag so Docker knows where to push it.

```bash
docker tag [IMAGE_NAME]:[TAG] [REGION]-docker.pkg.dev/[PROJECT_ID]/[REPOSITORY]/[IMAGE_NAME]:[TAG]
```
Push:

```bash
docker push [REGION]-docker.pkg.dev/[PROJECT_ID]/[REPOSITORY]/[IMAGE_NAME]:[TAG]
```

<div align="center">

![image](../Images/Media/image%20(3).png)

</div>

Task 4: Deploy to Kubernetes
Get Credentials:

```bash
gcloud container clusters get-credentials valkyrie-dev --zone [ZONE]
```
Update Deployment Manifest:

Open k8s/deployment.yaml.

Find the image: field and replace the placeholder with your full Artifact Registry path: [REGION]-docker.pkg.dev/[PROJECT_ID]/[REPOSITORY]/[IMAGE_NAME]:[TAG].

Deploy:

```bash
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
```
Verify: Go to Kubernetes Engine > Services & Ingress and click the External IP of the valkyrie-dev service.

<div align="center">

![image](../Images/Media/image%20(4).png)

</div>

