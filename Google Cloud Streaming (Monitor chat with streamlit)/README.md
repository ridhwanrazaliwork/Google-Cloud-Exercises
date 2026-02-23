---
type: Notes
title: Google Cloud Streaming (Monitor chat with streamlit)
tags: []
---

System Architecture
The solution uses a Streaming AI pattern to move from raw ingestion to human-in-the-loop moderation.

Ingestion: A Python script simulates live chat, publishing to a Pub/Sub Topic.

Storage (Raw): Pub/Sub is configured with a BigQuery Subscription to stream raw text directly into a landing table.

Intelligence: BigQuery ML connects to Vertex AI to use Gemini. A Continuous Query processes new rows instantly, using a prompt to classify sentiment.

Enrichment/Filtering: Flagged "unsportsmanlike" messages are moved to a secondary table.

Fast Access Storage: A second continuous query exports flagged data to Cloud Bigtable for millisecond-latency retrieval by the frontend.

Moderation UI: A Streamlit app polls Bigtable so moderators can ban or suspend users.

<div align="center">

![Untitled diagram-2026-01-11-090616](../Images/Media/Untitled%20diagram-2026-01-11-090616.png)

</div>



Implementation Steps

1. Infrastructure Setup (CLI)
Initialize your environment variables and create the storage backends:

```bash
# Set Variables
export GCP_PROJECT_ID=$(gcloud config get-value project)
export GCP_REGION="us-west1"

# BigQuery Setup
bq mk --location=$GCP_REGION esports_analytics
bq mk --table esports_analytics.raw_chat_messages message_id:STRING,user_id:STRING,timestamp:TIMESTAMP,message_text:STRING,game_id:STRING,server_region:STRING

# Bigtable Setup
gcloud bigtable instances create instance --display-name="Mod-Instance" --cluster-config=id=my-cluster,zone=us-west1-b,nodes=1
cbt -instance instance createtable unsportsmanlike families=messages
```

You can see the bigtable configured in the Google Cloud Console.

<div align="center">

![image](../Images/Media/image.png)

</div>

2. Streaming Configuration (Console)
Pub/Sub: Create topic esports_messages_topic.

Subscription: Create a subscription and set the delivery type to Write to BigQuery. Point it to the raw_chat_messages table.

IAM Fix: Grant the BigQuery Data Editor role to the Pub/Sub service account shown in the error message so it can write the data.

Compute Permissions: Add the Pub/Sub Publisher role to your Compute Engine service account so the Python script can send messages.

1. Data Generation
Run the simulator to start the flow of chat messages:

Bash

pip install google-cloud-pubsub
python3 message_generator.py
4. AI Setup (BigQuery ML)
Connect BigQuery to Gemini:

Create Connection: In BigQuery, add a Vertex AI Remote Model connection named esports_qwiklab.

IAM: Grant the Vertex AI User role to the connection’s service account.

Build Model:

SQL

CREATE OR REPLACE MODEL `esports_analytics.gemini_model`
REMOTE WITH CONNECTION `us-west1.esports_qwiklab`
OPTIONS (ENDPOINT = 'gemini-1.5-flash');
5. Continuous Queries (The "Brain")
Run these as Continuous Queries (under "More" > "Continuous query mode"):

Query A: Classification This uses Gemini to analyze messages as they arrive and inserts "unsportsmanlike" rows into a filtered table.

```sql
INSERT INTO `esports_analytics.unsportsmanlike_messages`
SELECT * FROM ML.GENERATE_TEXT(
MODEL `esports_analytics.gemini_model`,
(SELECT *, CONCAT("Classify this chat as sportsmanlike or unsportsmanlike: ", message_text) AS prompt
FROM APPENDS(TABLE `esports_analytics.raw_chat_messages`)),
STRUCT(0.2 AS temperature)
) WHERE ml_generate_text_llm_result = 'unsportsmanlike';
```
Query B: Export to Bigtable Note: Ensure the Bigtable App Profile priority is set to Low in the console before running.

```sql
EXPORT DATA OPTIONS (
format = 'CLOUD_BIGTABLE',
uri = 'https://bigtable.googleapis.com/projects/[PROJECT]/instances/instance/tables/unsportsmanlike'
) AS SELECT user_id AS rowkey, message_text, timestamp
FROM APPENDS(TABLE `esports_analytics.unsportsmanlike_messages`);
```
6. Launch Moderation Dashboard
Deploy the frontend for the human moderators:

```bash
pip install streamlit google-cloud-bigtable
streamlit run app.py --server.port 8080
```


Streamlit output:

<div align="center">

![image](../Images/Media/image%20(1).png)

</div>

<div align="center">

![image](../Images/Media/image%20(2).png)

</div>

