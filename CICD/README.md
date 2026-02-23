---
type: Notes
title: GCP CI/CD
tags: []
---

### Objective

To build a functional proof-of-concept (PoC) for Jooli Inc. that automates the containerization, storage, and multi-stage deployment (Staging to Production) of a web application with built-in rollback capabilities.

### Architecture

The architecture consists of:

1. **Source:** Git repository containing application code and Skaffold configuration.

2. **Continuous Integration (CI):** Skaffold & Cloud Build create Docker images.

3. **Registry:** Artifact Registry stores and scans images.

4. **Continuous Delivery (CD):** Google Cloud Deploy manages the promotion "targets" (GKE Clusters).

5. **Runtime:** Two GKE Clusters (`cd-staging` and `cd-production`).

<div align="center">

![mermaid-drawing](../Images/Media/mermaid-drawing.png)

</div>

---

### Implementation Steps

#### Step 1: Environment Pre-work

Initialize your project environment and provision the necessary infrastructure.

1. **Set Variables & Enable APIs:**

```bash
export PROJECT_ID=$(gcloud config get-value project)
export REGION=us-west1
gcloud config set compute/region $REGION
gcloud services enable container.googleapis.com clouddeploy.googleapis.com \
artifactregistry.googleapis.com cloudbuild.googleapis.com
```

    - Create a GCS bucket: `gsutil mb gs://${PROJECT_ID}_cloudbuild`.

```bash
gcloud projects add-iam-policy-binding $PROJECT_ID \
--member=serviceAccount:$(gcloud projects describe $PROJECT_ID \
--format="value(projectNumber)")-compute@developer.gserviceaccount.com \
--role="roles/clouddeploy.jobRunner"

gcloud projects add-iam-policy-binding $PROJECT_ID \
--member=serviceAccount:$(gcloud projects describe $PROJECT_ID \
--format="value(projectNumber)")-compute@developer.gserviceaccount.com \
--role="roles/container.developer"

gsutil mb -p $PROJECT_ID gs://${PROJECT_ID}_cloudbuild
```

1. **Infrastructure:**

    - Create Artifact Registry: `cicd-challenge` (Docker format).

    - Create two GKE clusters: `cd-staging` and `cd-production` (1 node each).

```bash
gcloud artifacts repositories create cicd-challenge \
--description="Image registry for tutorial web app" \
--repository-format=docker \
--location=$REGION
```

```bash
gcloud container clusters create cd-staging --node-locations=us-west1-c --num-nodes=1 --async
gcloud container clusters create cd-production --node-locations=us-west1-c --num-nodes=1 --async
```

#### Step 2: Build and Push Image

Use Skaffold to automate the container build process.

1. **Prepare Code:** Clone the repo and navigate to `tutorials/base`.

```bash
cd ~/
git clone https://github.com/GoogleCloudPlatform/cloud-deploy-tutorials.git
cd cloud-deploy-tutorials
git checkout c3cae80 --quiet
cd tutorials/base
```

1. **Generate Skaffold Config:** Run `envsubst < clouddeploy-config/skaffold.yaml.template > web/skaffold.yaml`.

```bash
envsubst < clouddeploy-config/skaffold.yaml.template > web/skaffold.yaml
cat web/skaffold.yaml
```

Run the skaffold command to build and deploy the image to Artifact Registry.

```bash
# Run the build (The repo path is: REGION-docker.pkg.dev/PROJECT/REPO)
cd web
skaffold build --interactive=false \
--default-repo ${REGION}-docker.pkg.dev/${PROJECT_ID}/cicd-challenge \
--file-output artifacts.json
cd ..
```

<div align="center">

![image](../Images/Media/image.png)

</div>


#### Step 3: Configure Delivery Pipeline & Targets

Define the path your code takes from staging to production.

1. **Pipeline Definition:** Modify `delivery-pipeline.yaml` to point to your clusters (`cd-staging`, `cd-production`) and apply it using:

    ```bash
    cp clouddeploy-config/delivery-pipeline.yaml.template clouddeploy-config/delivery-pipeline.yaml
    sed -i "s/targetId: staging/targetId: cd-staging/" clouddeploy-config/delivery-pipeline.yaml
    sed -i "s/targetId: prod/targetId: cd-production/" clouddeploy-config/delivery-pipeline.yaml
    sed -i "/targetId: test/d" clouddeploy-config/delivery-pipeline.yaml
    ```

    ```bash
    gcloud config set deploy/region us-west1
    gcloud beta deploy apply --file=clouddeploy-config/delivery-pipeline.yaml

    gcloud beta deploy delivery-pipelines describe web-app
    ```

    - Rename contexts to `cd-staging` and `cd-production`.

    ```bash
    # Define the names of your targets
    CONTEXTS=(cd-staging cd-production)
    
    # Loop through and get credentials/rename contexts
    for CONTEXT in ${CONTEXTS[@]}
    do
        # Use just REGION (us-west1) here
        gcloud container clusters get-credentials ${CONTEXT} --region ${REGION}
        
        # Rename the context so it's easier to use (matches the error's suggested path)
        kubectl config rename-context gke_${PROJECT_ID}_${REGION}_${CONTEXT} ${CONTEXT}
    done
    ```

    - Apply the `web-app-namespace.yaml` to both contexts.

    ```bash
    for CONTEXT in ${CONTEXTS[@]}
    do
        kubectl --context ${CONTEXT} apply -f kubernetes-config/web-app-namespace.yaml
    done
    ```

    ```bash
    envsubst < clouddeploy-config/target-staging.yaml.template > clouddeploy-config/target-cd-staging.yaml
    envsubst < clouddeploy-config/target-prod.yaml.template > clouddeploy-config/target-cd-production.yaml

    sed -i "s/staging/cd-staging/" clouddeploy-config/target-cd-staging.yaml
    sed -i "s/prod/cd-production/" clouddeploy-config/target-cd-production.yaml

    ```

    ```bash
    gcloud beta deploy apply --file=clouddeploy-config/target-cd-staging.yaml
    gcloud beta deploy apply --file=clouddeploy-config/target-cd-production.yaml
    ```

#### Step 4: Release and Promotion

Deploy the application and move it through the environments.

1. **Create Release 001:**

    Bash

    ```bash
    cd ~/cloud-deploy-tutorials/tutorials/base/web
    
    gcloud beta deploy releases create web-app-001 \
    --delivery-pipeline=web-app \
    --region=$REGION \
    --images=leeroy-app=${REGION}-docker.pkg.dev/${PROJECT_ID}/cicd-challenge/leeroy-app \
    --source=. \
    --description="First release"
    ```

<div align="center">

![image](../Images/Media/image%20(1).png)

</div>


1. **Promote to Production:**

    ```bash
    gcloud beta deploy releases promote \
    --release=web-app-001 \
    --delivery-pipeline=web-app \
    --region=$REGION \
    --to-target=cd-production
    ```

    - In the Console (Cloud Deploy), select `web-app-001`.

    - Click **Promote** to `cd-production`.

    - **Crucial:** Manually **Approve** the rollout in the Cloud Deploy console.



#### Step 5: Version 2 & Rollback

Simulate an update and a recovery from failure.

Use cloud shell editor

1. **Modify:** Change `app.go` to include "v2!!".

2. **Rebuild & Release:** Run `skaffold build` again to update `artifacts.json`, then create release `web-app-002`.

```bash
cd ~/cloud-deploy-tutorials/tutorials/base/web

skaffold build --interactive=false \
--default-repo ${REGION}-docker.pkg.dev/${PROJECT_ID}/cicd-challenge \
--file-output artifacts.json
```

```bash
gcloud beta deploy releases create web-app-002 \
--delivery-pipeline=web-app \
--region=$REGION \
--images=leeroy-app=${REGION}-docker.pkg.dev/${PROJECT_ID}/cicd-challenge/leeroy-app \
--source=.
```

1. **Rollback:**

    - If staging has an issue, go to the `web-app` delivery pipeline.

    - Select the `cd-staging` target.

    - Click **Rollback** and select `web-app-001`.

