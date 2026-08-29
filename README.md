# Conceptual Data Pipeline Design for Beejan Technologies
---

## 1. Project Overview & Business Problem

**Beejan Technologies** is a telecommunications company facing a major challenge: thousands of customers complain every day about issues such as poor network quality, incorrect billing, bad customer service, and SIM card issues.

Currently, these complaints arrive from four different places:
1. **Social Media** (e.g., Twitter/X posts)
2. **Call Center Logs** (agent records and call transcripts)
3. **SMS Feeds** (text messages from customers)
4. **Website Forms** (online help tickets)

Because these complaints arrive in different formats and live in separate silos, the reporting team has to compile spreadsheets manually. This process causes delayed reports, unhappy customers, and frustrated managers.

### Objective
My goal in this assignment is to design an end-to-end **conceptual data pipeline** that brings all these complaints together, cleans them up, categorizes them automatically, and makes them available for real-time dashboards and analytics.

---

## 2. High-Level Architecture Diagram

Below is the conceptual structure showing how customer data flows step-by-step from raw complaints to actionable business insights:

```mermaid
flowchart TD
    subgraph SOURCES["1. Multi-Channel Data Sources"]
        A1["Social Media Posts<br/><i>(Unstructured API Stream)</i>"]
        A2["Call Center Logs<br/><i>(Semi-Structured Stream)</i>"]
        A3["SMS Feeds<br/><i>(Structured Batch)</i>"]
        A4["Website Forms<br/><i>(Structured Batch)</i>"]
    end

    subgraph INGESTION["2. Ingestion Layer"]
        B1["Streaming Ingestion Buffer<br/>"]
        B2["Batch Ingestion Service<br/>"]
    end

    subgraph RAW_STORE["3. Raw Landing Zone"]
        C1[("Raw Data Lake<br/>")]
    end

    subgraph TRANSFORM["4. Processing & Transformation Layer"]
        D1["Data Cleaning & Standardization"]
        D2["NLP Intent Classification<br/><i>(Network, Billing, Service, Hardware)</i>"]
        D3["Enrichment & Sentiment Analysis"]
    end

    subgraph SERVING_STORE["5. Curated Storage Layer"]
        E1[("Structured Data Warehouse<br/><i>(Star Schema: Fact & Dimensions)</i>")]
    end

    subgraph SERVING["6. Serving & Consumption Layer"]
        F1["Executive BI Dashboards"]
        F2["Support Operational Escalations"]
        F3["Advanced Analytics & ML Models"]
    end

    subgraph DATAOPS["7. Orchestration, Monitoring & DataOps"]
        G1["Workflow Scheduling & Telemetry"]
        G2["Dead-Letter Queue (DLQ)"]
    end

    %% Flow Connections
    A1 --> B1
    A2 --> B1
    A3 --> B2
    A4 --> B2

    B1 --> C1
    B2 --> C1

    C1 --> D1
    D1 --> D2
    D2 --> D3
    D3 --> E1

    E1 --> F1
    E1 --> F2
    E1 --> F3

    D1 -. Processing Error .-> G2
    G1 -. Monitoring .-> TRANSFORM
```


---

## 3. Key Design Choices & Assumptions

As a beginner designing this architecture, I made several key assumptions and design decisions:

1. **Different Speeds (Velocity):** Social media posts and call center logs happen continuously and need to be handled in real time. SMS logs and website forms arrive in scheduled batches (e.g., every hour or daily).
2. **Decoupled System:** Each step of the pipeline operates independently. If the processing step slows down, the ingestion step keeps saving incoming messages safely in a temporary buffer so no customer data is lost.
3. **Keep Original Data First (Raw Landing):** Always save a copy of the exact incoming data before changing or cleaning it. This ensures we can re-process data if business rules change later.
4. **Lakehouse Concept:** Use a **Data Lake** to store original, multi-format files and a **Data Warehouse** to store clean, structured tables ready for reporting.

---

## 4. Step-by-Step Pipeline Blueprint

### Step 1: Source Identification
* **Data Sources:** Social media posts, customer call transcripts/logs, SMS message feeds, and online web forms.
* **Formats & Frequency:**
  * **Real-time / Streaming:** Unstructured text and JSON messages from social media and call center streams.
  * **Batch:** Structured file exports (like CSVs or XML files) from SMS gateways and web forms.

---

### Step 2: Ingestion Strategy
* **Real-time Data:** Pushed into an **Event Streaming Buffer** (a temporary message queue) as soon as it happens. This acts as a buffer during traffic spikes (for example, when a major network failure causes thousands of people to tweet at once).
* **Batch Data:** Collected on a set schedule using an **Automated Batch Ingestion Service** that pulls files periodically into the system.

---

### Step 3: Processing & Transformation
This is where the raw data is turned into useful information:
1. **Cleaning:**
   * Remove invalid special characters and standardise encoding.
   * Map different field names (e.g., `tweet_body`, `user_msg`, and `feedback_text`) to a single standard column name: `complaint_text`.
   * Standardize all timestamps to UTC time.
   * Remove duplicate entries across platforms using unique identifiers.
2. **Categorization:** Use Natural Language Processing (NLP) to read the text and place complaints into four primary business categories:
   * **Network Issues:** Dropped calls, slow data, no coverage.
   * **Billing Issues:** Unexpected charges, airtime deduction errors.
   * **Customer Service:** Long hold times, unhelpful staff.
   * **Hardware/SIM:** SIM activation failures, device errors.
3. **Enrichment & Sentiment Analysis:**
   * Assign a **Sentiment Score** (from Negative to Positive) to measure how angry or upset the customer is.
   * Flag severe negative complaints containing keywords like "fraud" or "emergency" as **High-Priority Escalations**.

---

### Step 4: Storage Options
* **Raw Storage (Data Lake):** Holds untouched raw logs in open, compressed file formats for historical record-keeping and auditing.
* **Curated Storage (Data Warehouse):** Stores organized, cleaned data using a **Star Schema** model:
  * **Fact Table (`Fact_Complaints`):** Contains numbers and measurable metrics (e.g., complaint ID, resolution time, sentiment score).
  * **Dimension Tables:** Contain descriptive lookup information (`Dim_Customer`, `Dim_Channel`, `Dim_Category`, `Dim_Time`).

---

### Step 5: Serving Layer
The organized data in the warehouse is made available to different teams:
* **Executive Management:** Visual dashboards showing daily complaint trends, worst-affected regions, and top problem categories.
* **Customer Support Agents:** Real-time alert feeds that highlight high-priority complaints for quick resolution.
* **Data Analysts & Scientists:** Standard SQL access to query history, predict customer churn, and discover root causes of recurring issues.

---

### Step 6: Orchestration & Monitoring
* **Schedules:** Real-time jobs run continuously; summary tables and aggregations run on hourly or daily schedules.
* **Handling Errors:** If a message is corrupted or poorly formatted, it is sent to a **Dead-Letter Queue (DLQ)**. This prevents the whole pipeline from stopping while letting engineers fix the broken message later.
* **Alerting:** Automated system notifications warn the engineering team if a step fails or if data stops flowing.

---

### Step 7: DataOps & Production
* **Environment:** Pipeline tasks run inside isolated, scalable containers that automatically scale up when traffic increases.
* **Safe Deployments:** Pipeline code changes are managed through version control and tested in **Development** and **Staging** environments before going live into **Production**.

---

## 5. Potential Challenges & Solutions

| Challenge | Why It Happens | How My Architecture Solves It |
| :--- | :--- | :--- |
| **Messy Text & Slang** | Customers use emojis, typos, and informal language across channels. | The cleaning step uses text-normalization rules and language models to clean up noisy text. |
| **Duplicate Complaints** | A customer posts on social media *and* submits a web form for the same issue. | Identity matching rules link records by phone number/email within a short time window to merge duplicates. |
| **Data Spikes During Outages** | A network tower outage causes thousands of complaints in a few minutes. | The Ingestion Streaming Buffer safely queues incoming traffic so downstream systems don't crash. |
| **Broken File Formats** | External channels change their message format unexpectedly. | Schema validation catches bad records instantly and routes them to a Dead-Letter Queue without halting the pipeline. |
