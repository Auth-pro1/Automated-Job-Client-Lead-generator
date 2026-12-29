# Automated Job & Client-Lead generator

An automated job and client lead generation system built with **n8n**. It discovers relevant job opportunities and client requests tailored to a defined candidate profile, filters and ranks potential matches, prevents duplicate entries through historical and batch-level deduplication, and delivers qualified leads directly to Telegram.

---

## Screenshots

### Main Discovery & Scoring Workflow

![Job & Client Lead Discovery and Processing](./screenshots/main-workflow.png)

### AI Qualification Sub-Workflow

![AI Qualification Sub-Workflow](./screenshots/ai-subworkflow.png)

### Sample Telegram Output

![Telegram Output](./screenshots/telegram-output.png)

---

## System Architecture

```text
                 ┌────────────────────────────┐
                 │      SCHEDULED TRIGGER     │
                 └──────────────┬─────────────┘
                                │
                                ▼
                 ┌────────────────────────────┐
                 │       TAVILY SEARCH API    │
                 │   Job & Client Discovery   │
                 └──────────────┬─────────────┘
                                │
                                ▼
                 ┌────────────────────────────┐
                 │     CANDIDATE PROCESSING   │
                 │   Pre-filter & Normalize   │
                 │      URLs and Results     │
                 └──────────────┬─────────────┘
                                │
                                ▼
                 ┌────────────────────────────┐
                 │      TWO-LAYER DEDUPE      │
                 │                            │
                 │    Database History Check  │
                 │    Current Batch Check     │
                 └──────────────┬─────────────┘
                                │
                                ▼
                      ┌──────────────────┐
                      │  NEW CANDIDATE?  │
                      └────────┬─────────┘
                               │
                     ┌─────────┴─────────┐
                     │                   │
                    NO                  YES
                     │                   │
                     ▼                   ▼
              ┌────────────┐  ┌────────────────────────┐
              │  DISCARD   │  │  POSTGRESQL / SUPABASE │
              │  DUPLICATE │  │   Store Raw Candidates │
              └────────────┘  └───────────┬────────────┘
                                          │
                                          ▼
                              ┌────────────────────────┐
                              │    BATCH PROCESSING    │
                              │                        │
                              │    Gemini AI           │
                              │    Structured JSON     │
                              └───────────┬────────────┘
                                          │
                                          ▼
                              ┌────────────────────────┐
                              │  AI QUALIFICATION      │
                              │  Relevance Assessment  │
                              │  Match & Confidence    │
                              │  Scoring               │
                              └───────────┬────────────┘
                                          │
                                          ▼
                              ┌────────────────────────┐
                              │    RANKING & SELECTION │
                              │        TOP 8 LEADS     │
                              └───────────┬────────────┘
                                          │
                                ┌─────────┴─────────┐
                                │                   │
                                ▼                   ▼
                     ┌──────────────────┐ ┌──────────────────┐
                     │  JOB OPPORTUNITIES│ │ CLIENT-INTENT    │
                     │                  │ │ LEADS            │
                     └─────────┬────────┘ └─────────┬────────┘
                               │                    │
                               └─────────┬──────────┘
                                         │
                                         ▼
                              ┌────────────────────────┐
                              │   TELEGRAM DELIVERY    │
                              │  Qualified Opportunities│
                              └────────────────────────┘
```

---

## Engineering Decisions That Made It Reliable

- **Deterministic pre-filtering before the LLM:** Normalizes URLs, removes tracking parameters, filters irrelevant domains and content, and eliminates obvious mismatches before sending candidates for AI evaluation. This reduces unnecessary LLM calls.

- **Two-layer deduplication:** Checks incoming URLs against both historical database records and the current processing batch to prevent duplicate entries and notifications.

- **Bounded retries and batching:** Limits retry passes when search results are insufficient and processes AI qualification in smaller batches to reduce memory consumption and prevent individual parsing errors from disrupting the entire run.

- **Safe delivery and alert capping:** Handles empty results gracefully, ranks qualified leads using match and confidence scores, limits each digest to the top eight results, and separates job opportunities from client-intent leads.

- **Persistent state:** Maintains lead records in PostgreSQL/Supabase to support deduplication, processing-state tracking and recovery from interrupted or failed runs.

---

## Selected Code Snippets

The following examples highlight selected JavaScript implementation patterns used in the system.

Full workflow exports, credentials, personal search queries and other sensitive configuration details are intentionally excluded.

### 1. URL Normalization

Removes common tracking parameters and URL fragments to produce consistent URLs for comparison and deduplication.

[View URL Normalization (JSON)](./code-snippets/01-url-normalization.json)

### 2. Two-Layer Deduplication

Compares incoming candidates against previously recorded database entries and duplicates within the current processing batch.

[View Two-Layer Deduplication (JSON)](./code-snippets/02-two-layer-deduplication.json)

### 3. Digest Ranking and Result Capping

Ranks qualified opportunities using combined match and confidence scores, then limits the output to the top eight results.

[View Digest Ranking and Result Capping (JSON)](./code-snippets/03-digest-ranking-top-8.json)

---

## Technology Stack

| Component | Technology |
|---|---|
| Workflow orchestration | n8n (self-hosted) |
| Database and persistence | PostgreSQL / Supabase |
| Search and discovery | Tavily API |
| AI qualification | Google Gemini |
| Structured AI responses | JSON output |
| Notifications | Telegram Bot API |
| Custom processing | JavaScript |

---

## Walkthrough

Happy to walk through the architecture, explain key implementation decisions or share a sanitized workflow demonstration on request.
