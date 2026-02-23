---
type: Notes
title: Google Cloud streaming (Esports simulation)
tags: []
---

### System Architecture

The pipeline follows a standard streaming ETL (Extract, Transform, Load) pattern on Google Cloud.

1. **Ingestion:** Python-based simulation script publishes game events to a **Pub/Sub Topic**.

2. **Processing:** A **Dataflow Pipeline** (Apache Beam) subscribes to the messages, transforms the raw JSON data, and calculates real-time updates.

3. **Storage:** Processed data is written into three **BigQuery Tables** (`raw_events`, `player_score_updates`, `team_score_updates`).

4. **Presentation:** **BigQuery Views** aggregate the latest scores to provide live Leaderboards.

---

### Implementation Steps

#### Phase 1: Environment & Resource Setup

1. **Initialize Variables:** Open Cloud Shell and set your project constants.

```bash
export PROJECT_ID=$(gcloud config get-value project)
export REGION="us-central1" 
export BUCKET_NAME="${PROJECT_ID}-bucket"
```

    - Create a topic: `gcloud pubsub topics create esports_events_topic`

    - Create a subscription: `gcloud pubsub subscriptions create esports_events_topic-sub --topic=esports_events_topic`

3. **Create BigQuery Dataset:**

    - `bq --location=US mk --dataset esports_analytics`



Confirm creation of resources in Pub/Sub and BigQuery.

<div align="center">

![image](../Images/Media/image.png)

</div>

#### Phase 2: Code Configuration

1. **Download Assets:**

```bash
mkdir esports && cd esports
wget https://storage.googleapis.com/spls/gsp1298/esports-simulation.py 
wget https://storage.googleapis.com/spls/gsp1298/esports-pipeline.py
```

## esports-pipeline.py

This Python script defines a real-time Apache Beam pipeline that:

Reads Data: Ingests live e-sports game events from a Google Cloud Pub/Sub subscription.
Parses Data: Converts each incoming message from its raw JSON format into a usable data record.
Processes in Parallel: Splits the data stream into three branches for different tasks:
Branch 1 (Archive): Writes the raw, unmodified events directly to a BigQuery table.
Branch 2 (Player Scores): Calculates individual player scores, keeps a running total for each player, and writes the updates to a player leaderboard table in BigQuery.
Branch 3 (Team Wins): Counts team wins, maintains a cumulative total for each team, and writes the updates to a team leaderboard table in BigQuery.

## esports-simulation.py

This Python script acts as a data generator, simulating live e-sports match events.

Configuration: It sets the Google Cloud project and the specific Pub/Sub topic to send data to.
Simulation Loop: It runs an infinite loop to continuously create new matches.
Event Generation: In each loop, it simulates a full match by:
Randomly selecting two teams and players.
Generating a sequence of events: match_start, player_elimination, and match_end.
Assigning a random winner for the match.
Publishing: Each event is converted into a JSON message and published to the Google Cloud Pub/Sub topic, making the data available for real-time processing by other applications.

2. **Fix Permissions & Policies:** * **Disable Soft Delete:** In the Cloud Storage console, go to your bucket's **Protection** tab and disable the "Soft delete policy" to avoid Dataflow staging errors.

    - **Grant IAM Roles:** In the IAM console, find your Compute Engine service account and add the **Cloud Dataflow Service Agent** role.

#### Phase 3: Pipeline Execution

1. **Start Data Simulation:** In a Cloud Shell terminal, run:

```bash
pip install google-cloud-pubsub
python3 esports-simulation.py
```

```bash
python3 -m venv df-env && source df-env/bin/activate
pip install apache-beam[gcp]
python3 esports-pipeline.py --project=$PROJECT_ID --region=$REGION --runner=DataflowRunner --streaming --temp_location=gs://$BUCKET_NAME/temp --job_name=esports-leaderboard-pipeline
```

You will see the pipeline and their logs.

<div align="center">

![image](../Images/Media/image%20(1).png)

</div>

Observe the results in bigquery.

you will see new tables being created

<div align="center">

![image](../Images/Media/image%20(2).png)

</div>

#### Phase 4: Data Verification & Visualization

1. **Create Live Views:** In BigQuery, run the `CREATE OR REPLACE VIEW` queries for both `player_leaderboard_live` and `team_leaderboard_live` to rank players and teams by their most recent scores.

```sql
-- Query 1: Create the Player Leaderboard View
-- This view finds the most recent score for each player and ranks them.

CREATE OR REPLACE VIEW `esports_analytics.player_leaderboard_live` AS
SELECT
-- Use the RANK() window function to calculate the rank in real-time
RANK() OVER (ORDER BY total_score DESC) as rank,
player_id,
total_score,
last_updated
FROM (
-- This subquery gets only the single most recent score for each player
SELECT
   player_id,
   total_score,
   last_updated,
   ROW_NUMBER() OVER (PARTITION BY player_id ORDER BY last_updated DESC) as rn
FROM
   `esports_analytics.player_score_updates`
)
WHERE rn = 1;

-- Query 2: Create the Team Leaderboard View
-- This view finds the most recent score for each team and ranks them.

CREATE OR REPLACE VIEW `esports_analytics.team_leaderboard_live` AS
SELECT
-- Use the RANK() window function to calculate the rank in real-time
RANK() OVER (ORDER BY total_wins DESC) as rank,
team_id,
total_wins,
last_updated
FROM (
-- This subquery gets only the single most recent score for each team
SELECT
   team_id,
   total_wins,
   last_updated,
   ROW_NUMBER() OVER (PARTITION BY team_id ORDER BY last_updated DESC) as rn
FROM
   `esports_analytics.team_score_updates`
)
WHERE rn = 1;
```

1. **Query Results:**

    - View Player Ranks: `SELECT * FROM esports_analytics.player_leaderboard_live ORDER BY rank;`

```sql
SELECT * FROM `esports_analytics.player_leaderboard_live` ORDER BY rank;

SELECT * FROM `esports_analytics.team_leaderboard_live` ORDER BY rank;
```

You will see the output of the leadeboard on the query results

<div align="center">

![image](../Images/Media/image%20(3).png)

</div>

<div align="center">

![image](../Images/Media/image%20(4).png)

</div>

<div align="center">

![Untitled diagram-2026-01-10-161941](../Images/Media/Untitled%20diagram-2026-01-10-161941.png)

</div>

<div align="center">

![image](../Images/Media/image%20(5).png)

</div>


