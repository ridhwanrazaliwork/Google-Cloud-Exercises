---
type: Notes
title: Google Cloud (Apache Beam & Bigtable)
tags: []
---

### Implementation Architecture

The solution follows a modern **Streaming AI/ML pattern** on Google Cloud.

1. **Ingestion:** Real-time DLC purchase events are sent to a **Pub/Sub Topic**.

2. **Enrichment Storage:** **Cloud Bigtable** acts as a high-performance NoSQL store for customer demographic data.

3. **Processing (The "Brain"):** A **Dataflow Pipeline** (Apache Beam) consumes the stream and performs three main actions:

    - Uses a **Bigtable Enrichment Handler** to pull user demographics in real-time.

    - Converts the combined data into **Pytorch Tensors**.

    - Runs **Inference** using a pre-trained PyTorch model to generate top-3 item recommendations.

4. **Orchestration:** A **Vertex AI Workbench (Jupyter)** notebook manages the model training and pipeline deployment.

<div align="center">

![Untitled diagram-2026-01-11-074618](../Images/Media/Untitled%20diagram-2026-01-11-074618.png)

</div>


---

### Step-by-Step Implementation Guide

#### Phase 1: Infrastructure Setup (Cloud Shell)

Run these commands to provision the backbone of your system:

1. **Set Environment Variables:**

```bash
export PROJECT_ID="qwiklabs-gcp-01-c55e0294d436"
```

```bash
gcloud bigtable instances create instance \
    --display-name="My Bigtable Instance" \
    --cluster-config=id=my-cluster,zone=us-east1-c,nodes=1
```

    - Create Topic: `gcloud pubsub topics create customer-data`

    - Create Subscription: `gcloud pubsub subscriptions create customer-data_sub --topic=customer-data`

#### Phase 2: Model Training & Environment (Vertex AI)

<div align="center">

![image](../Images/Media/image.png)

</div>


1. **Access Notebook:** Go to **Vertex AI > Workbench**, open the `vertex-ai-jupyterlab` instance, and launch the `bigtable_enrichment_transform` notebook.


<!-- restart numbering -->

1. **Configure Environment:** Install dependencies (PyTorch, Apache Beam) and define your constants:

    - `PROJECT_ID`: `qwiklabs-gcp-01-c55e0294d436`

    - `INSTANCE_ID`: `instance`

    - `TABLE_ID`: `customer_data`

2. **Train PyTorch Model:** Execute the training cells to convert purchase history into tensors and save the model weights.

#### Phase 3: Data Loading & Streaming

1. **Seed Bigtable:** Run the notebook cells to create the Bigtable table schema and load existing customer demographics.

2. **Publish Test Data:** Trigger the script that sends simulated purchase messages into the `customer-data` Pub/Sub topic.

#### Phase 4: Pipeline Execution & Inference

1. **Initialize Enrichment:** Use the `BigTableEnrichmentHandler` in your Python code. This ensures that every time a purchase comes in via Pub/Sub, the pipeline automatically looks up the buyer's profile in Bigtable.

2. **Run Inference:** Pass the enriched data to the `PyTorchModelHandlerTensor`.

3. **Start the Pipeline:** Run the final Dataflow cell. You will see output showing three recommended DLC items for each incoming purchase event.



Notebook: bigtable_enrichment_transform-v1.0.0

