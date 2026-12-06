# CONTEXT-AWARE-PROACTIVE-NETWORK-SELECTION-A-REINFORCEMENT-LEARNING-FRAMEWORK-FOR-OPTIMISING-MOBILE
Proactive 5G carrier recommendation and verifiable 6-domain QoS settlement—engineered with PyTorch A2C, rootless Podman containers, quorum-gated Nginx failover, bounded stream brokering, and cryptographic Merkle auditing
## 🎥 Project Demo

[Watch the Project Demo on YouTube](https://youtu.be/DWQ_oWB4xDI)
##  Automated API Load Testing & Performance Analytics 
[watch the demo on youtube](https://youtu.be/eFfldI0EHNE)
## Enterprise Dataset Expansion & Advanced Feature Synthesis
[watch the demo on youtube](https://youtu.be/zYqCfl24oJg)
## Podman Deployment Demonstration
[watch the demo on youtube](https://youtu.be/AsjGI_re1xw)
## Quorum-Gated Multi-Replica Failover & Zero-Drop Ingress Topology
[watch the demo on youtube](https://youtu.be/Ml5egpx5rGw)
## Bounded Stream Broker — QoS Telemetry Ingestion Module
[watch the demo on youtube](https://youtu.be/2BPsjztISrs)
## Coupled 6-Domain QoS Telemetry & Ledger Topology
 [Watch on YouTube](https://youtu.be/_bI1McsR75M)
1. Data Collection
The system starts with historical/synthesized mobile network records containing device, geographical, temporal, carrier, and network-context information. The raw data is stored as CSV and processed using Pandas.

2. Original / Old Columns
The original dataset columns used as the base data are: Device ID, Latitude, Longitude, Epoch Timestamp, Date, Country Code, IP Address, and Device Metadata. Carrier is generated/assigned during the data-processing pipeline and is used as the target for network selection.

3. New / Engineered Columns
The preprocessing pipeline creates the following additional contextual features: Hour_of_Day, Day_of_Week, Is_Weekend, Geohash_Zone, Traffic_Load_Index, 5G_Capability, Roaming_Status, Horizontal_Accuracy, Signal_Reliability_Score, and Carrier. The code also derives IP Address and Device Metadata where required during dataset enrichment.

4. Feature Engineering & Signal Simulation
GPS coordinates are converted into Geohash_Zone values, timestamps are transformed into Hour_of_Day, Day_of_Week and Is_Weekend, and traffic conditions are represented using Traffic_Load_Index. The apply_signal_physics logic simulates signal strength using tower-distance calculations, density-based dampening and atmospheric noise, from which Horizontal_Accuracy and Signal_Reliability_Score are calculated.

5. ML Input Features
The final ML/RL feature set uses Latitude, Longitude, Hour_of_Day, Traffic_Load_Index, 5G_Capability, Roaming_Status, Horizontal_Accuracy, Signal_Reliability_Score and Geohash_Zone. Carrier is used as the target label for evaluating network-selection performance.

6. Data Preprocessing
The dataset is divided into 80% training and 20% testing data using stratified splitting. Geohash_Zone is handled using One-Hot Encoding, numerical features are normalized using StandardScaler, and Carrier labels are converted using Label Encoding. The encoders are fitted only on the training data to avoid data leakage.

7. Machine Learning Models
Four supervised ML algorithms are trained and compared: Logistic Regression, K-Nearest Neighbors (KNN), Random Forest, and Gradient Boosting. Gradient Boosting achieved the highest ML test accuracy of 81.23%, followed by KNN at 76.44%, Random Forest at 73.70%, and Logistic Regression at 61.24%.

8. Reinforcement Learning Models
A PyTorch-based DeepPolicyNet is used with ReLU hidden layers, a softmax output layer, and the Adam optimizer. Four RL approaches are evaluated: DQN, Double DQN, REINFORCE, and Advantage Actor-Critic (A2C), with training performed for 100 epochs.

9. Highest Accuracy & Best Model
A2C achieved the highest overall test accuracy of 83.52%. REINFORCE achieved 83.50%, Double DQN 83.49%, and DQN 83.39%. The A2C model was selected as the best RL policy and saved for deployment, while Gradient Boosting was the best-performing ML classifier at 81.23%.

10. Deployment & Real-Time Recommendation
The trained models are integrated with a Flask backend for online inference. The system accepts Device ID, current carrier, country, latitude, longitude, date, time, and device model, processes the contextual information, and provides a proactive carrier recommendation among Verizon, T-Mobile, AT&T, and Sprint along with Traffic Load, 5G Capability, Roaming Status, Horizontal Accuracy, Signal Reliability Score, and the reason for the recommendation. The project demo is available at: https://youtu.be/DWQ_oWB4xDI

Automated API Load Testing & Performance Analytics:-
Automated API Load Testing and Performance Analytics validates the production scalability and thread-safety of our hybrid reinforcement learning network selector. The system processed a total of 200,000 requests streamed from the dataset against the Flask backend. Out of these, 199,676 requests resulted in successful API responses, yielding an impressive success rate of 99.84%. The average API latency across all active multithreaded requests was recorded at 233.02 milliseconds, demonstrating high-speed execution under heavy concurrent load. A maximum peak latency of 5,771.81 milliseconds occurred due to initial thread-pool queue saturation and server cold-start backpressure. These comprehensive performance metrics provide audit-ready analytical proof of the system's enterprise-grade reliability and throughput

Enterprise Dataset Expansion & Advanced Feature Synthesis:-
To bridge the gap toward enterprise-grade readiness, an advanced data synthesis module (extended_dataset_tasks.py) was engineered to programmatically inject five critical real-world telemetry parameters across the entire dataset without modifying core training files. This extension tracks dynamic user mobility states (stationary, pedestrian, vehicular), assigns application slicing profiles (URLLC critical vs. eMBB high-bandwidth), calculates thermal battery drain rates, models core network jitter and packet loss, and computes a unified composite reinforcement learning reward score. To validate system execution instantly, a companion verification script (demo_extended.py) performs stratified random sampling to output dynamic analytical reports, ensuring robust performance under complex real-world edge cases.

 Podman Deployment Demonstration:-
This repository serves as the live deployment demonstration for the Context-Aware Proactive Network Selection framework, showcasing a containerized, full-stack application built to optimize mobile Quality of Service (QoS) using machine learning metrics. To ensure optimal performance for the interactive web dashboard while maintaining data integrity, this demo utilizes a sampled version of the extended network telemetry dataset. The application features a dual-mode Flask API engineered to handle both real-time data sampling for rapid frontend streaming in "Live Telemetry" mode, and deep database queries for specific device IDs in "DB Query Search" mode. Built using Python, Flask, HTML, CSS, and JavaScript, the system ensures enterprise-grade security by being containerized with Podman within a Windows Subsystem for Linux (WSL2) environment, leveraging a rootless, daemonless architecture and isolated Linux IP resolution. While this repository is dedicated solely to the deployment and UI demonstration, the core Reinforcement Learning algorithms (A2C, DQN), comprehensive machine learning models, and the complete un-sampled dataset are maintained in a separate repository. A full video demonstration of the system and its Podman deployment can be viewed on YouTube at https://youtu.be/AsjGI_re1xw.



# Quorum-Gated Multi-Replica Failover & Zero-Drop Ingress Topology

## Overview
Demonstrates a reverse-proxy ingress and containerized replica setup for Smart Network Selection, routing traffic with zero dropped requests while processing `200,000` rows across `23` columns into `replica_failover_trace.jsonl`.

## Video Demo
- YouTube Walkthrough: https://youtu.be/Ml5egpx5rGw

## Network & Container Roles
- `http://127.0.0.1:8080/` — Nginx reverse proxy front door (`quorum_nginx`) receiving requests and forwarding to the replica.
- `10.89.0.1` and `10.89.0.3` — Internal Podman container/gateway network addresses used between `quorum_nginx` and `qos_replica_1`.
- `qos_replica_1` — Containerized Flask service (`5001` inside Podman, mapped to `5011` on Windows) serving the interactive dashboard and handling requests with HTTP `200` status.

## Verification Summary
- Verified HTTP `200` responses in both `quorum_nginx` and `qos_replica_1` logs during execution.
- Processed all `200,000` rows and `23` columns with `0` dropped requests into `replica_failover_trace.jsonl`.
ingress_http_status: 200 and _ingress_attempts: 1 confirm that every row succeeded on its first pass through the Nginx ingress proxy (200 OK) with zero retries or dropped requests.<img width="1342" height="572" alt="image" src="https://github.com/user-attachments/assets/41641e69-9be3-4a19-9848-00fff77b5bf0" />


# Bounded Stream Broker — QoS Telemetry Ingestion Module

## Overview
Part of the **QoS Context-Aware Proactive Network Selection** project, this module focuses on reliable, bounded ingestion of high-volume mobile network telemetry (`200,000` rows, `23` features) into a reconciled JSONL stream.

## Video Walkthrough
* Demo Video: https://youtu.be/2BPsjztISrs

## Key Engineering Highlights
* **Containerized Service Layout:** Two-container architecture (`stream_broker` and `broker_nginx`) orchestrated with Podman on Windows/WSL2, using direct host port `5015` (mapped to container port `5005`) for broker API calls and port `8085` (mapped to container port `80`) for Nginx routing.
* **Bounded Queue & Backpressure:** Enforces an in-memory queue cap (`MAX_QUEUE_SIZE = 8000`) with HTTP `429` backpressure handling and bounded client retries to prevent unbounded memory growth during bursts.
* **Idempotency & Fault Isolation:** Attaches a canonical SHA-256 digest (`_idempotency_sha256`) per record to block duplicate writes on retries and routes undeliverable batches to a dead-letter queue (`dead_letter_queue.jsonl`).
* **Verified Run Metrics:** Reconciled `200,000` unique rows (`23` columns) into `reconciled_stream_output.jsonl` with `0` dead-letter rows (`dead_letter_queue.jsonl` count = `0`) and `queue_depth = 0` upon completion.
* <img width="1472" height="620" alt="image" src="https://github.com/user-attachments/assets/f6cfe68c-89fe-4c63-9234-a1e123a0f272" />



## Coupled 6-Domain QoS Telemetry & Ledger Topology

A deterministic ledger and observability prototype that evaluates network telemetry across six coupled domains: telecom slicing, usage billing and escrow (USD), sequential hash-chain and Merkle auditing, SLA and risk exposure, anomaly and dead-letter quarantine routing, and device mobility/energy coupling.

## Video Walkthrough

* **Demo & Audit Walkthrough:** [Watch on YouTube](https://youtu.be/_bI1McsR75M)

## Coupled Domains & Capabilities

* **Telecom Network Slicing:** Evaluates slice profiles (`URLLC`, `eMBB_HighBandwidth`, `eMBB_Standard`, `mMTC`), roaming status, reliability scores, and jitter loss.
* **FinTech Usage Billing & Escrow (USD):** Computes gross usage charges, roaming surcharges, SLA penalty credits, escrow holdbacks, and net settled balances in USD with conservation checks.
* **Accounting Hash Chain & Merkle Audit:** Computes entry hashes, sequential chain digests, chunk and global Merkle roots, Merkle inclusion proofs, and tamper verification.
* **SLA Underwriting & Risk Exposure:** Combines mobility and battery energy stress to lift dynamic reliability floors and calculate risk-weighted exposure (USD).
* **Anomaly & Dead-Letter Quarantine:** Flags rolling jitter spikes, handover flips, reliability-reward divergence, and late watermark arrivals, while routing out-of-bounds or invalid rows to dead-letter quarantine.
* **Device Energy & Mobility Coupling:** Tracks energy cost proxies, per-device rolling state, sequence watermarks, checkpoint recovery, and compensating watermark adjustments.

## Core Modules

* `ledger_engine.py`: Streams telemetry in chunks, validates bounds, calculates settlements and risk/escrow metrics, maintains hash chains and Merkle roots, and generates outputs.
* `ledger_invariants.py`: Enforces conservation checks, bounded idempotency tracking, and Merkle inclusion proof verification.
* `test_ledger_invariants.py`: Runs automated tests for conservation, watermark adjustments, tamper detection, checkpoint-resume equivalence, Merkle proofs, and quarantine routing.
* `policy_config.json`: Defines versioned policy tariffs, stress and SLA weights, watermark thresholds, input bounds, and canary policy overrides.
* `live_topology_server.py`: Serves streaming rows, manifest data, telemetry reports, Merkle proofs, file artifacts, and SQLite audit queries over HTTP.
* `topology_visualizer.html`: Provides the interactive 6-domain topology view, row scrubber/jump controls, metrics guide, and inspection modals.

## Artifacts & Separate SQLite Audit 

* **10 File Artifacts:**
  * `cross_domain_ledger.jsonl`: Append-only settled row records containing policy metadata, financial fields (USD), anomaly flags, and entry/chain hashes.
  * `anomaly_compliance_exceptions.jsonl`: Captures rows that trigger jitter spikes, handover flips, reliability-reward divergence, or late watermark flags.
  * `reconciliation_adjustments.jsonl`: Appends compensating escrow and net settlement deltas (USD) for late high-jitter arrivals.
  * `ledger_wal.jsonl`: Write-ahead log entries recording ordered row ingestion and idempotency metadata.
  * `audit_chain_manifest.json`: Summarizes run metrics, policy weights, checkpoint counts, invariant status, and final chain/Merkle digests.
  * `checkpoint_state.json`: Persists checkpointed row progress, chain state, device state snapshots, and cumulative totals for resumption.
  * `run_telemetry_report.json`: Reports chunk processing and database commit times, latency percentiles, throughput, backpressure waits, lock retries, and quarantine counts.
  * `policy_comparison_report.json`: Compares baseline policy results against canary policy overrides across SLA breaches, net settlement, escrow, and risk (USD).
  * `domain_summary.csv`: Provides domain-level rollups and per-carrier settlement, risk, escrow, and anomaly summaries.
  * `dead_letter_quarantine.jsonl`: Isolates telemetry rows that fail input validation bounds together with their quarantine reason codes.
* **Separate SQLite Audit (`cross_domain_audit.db` / SQLite Audit View):** Stores database tables, checkpoints, fencing state, carrier reconciliation views, and conservation discrepancy checks separately from the 10 file artifacts.

## Running & Verifying

1. Run the test suite (`python .\test_ledger_invariants.py -v`).
2. Run the engine with canary comparison (`python .\ledger_engine.py --compare-policy embedded`).
3. Verify on-disk chain, Merkle, and conservation integrity (`python .\ledger_engine.py --verify`).
4. Start the web server (`python .\live_topology_server.py`) and open the browser UI.
   <img width="1475" height="881" alt="image" src="https://github.com/user-attachments/assets/fc885338-1626-4ada-bab5-9add774e8e4b" />
   <img width="1467" height="935" alt="image" src="https://github.com/user-attachments/assets/352c6447-ed11-4c83-a12b-ddd895a4c5c5" />
   <img width="1457" height="687" alt="image" src="https://github.com/user-attachments/assets/62b801c5-92e7-4c59-9c2d-66db4721a6dd" />
   <img width="1462" height="635" alt="image" src="https://github.com/user-attachments/assets/684301c0-1b66-41fe-b7bd-ba30ce2ffb85" />
   <img width="1457" height="720" alt="image" src="https://github.com/user-attachments/assets/08463072-f83c-4370-96ac-e5630bce3caf" />
   <img width="1461" height="827" alt="image" src="https://github.com/user-attachments/assets/d86e0e13-12bc-4a27-a021-4bb47698c3bf" />


   


   


