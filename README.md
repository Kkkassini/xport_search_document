# X‑Port Search Network Call Architecture

> **Scope**: This document describes every network call path for X‑Port’s Search platform across the two major subsystems: **Indexation** and **Search API**. It covers protocols, ports, authentication, typical payloads, sequence flows, timeouts/retries, and firewall/ingress rules. Replace `TODO:` items with environment‑specific values before sign‑off.

---

## 1) Components & Ports

| Component | Role | Protocol | Port | Direction | Notes |
|---|---|---:|---:|---|---|
| **Search API (Docker)** | Handles search requests, orchestrates retrieval & ranking | HTTP/HTTPS | **4095** | Inbound from Frontend; Outbound to data stores | FastAPI JWT Bearer auth |
| **Indexation API (Docker)** | Daily job to fetch updated content and trigger ingestion | HTTP/HTTPS | **6010** | Inbound (ops), Outbound to X‑Port Core, NiFi | Exposes health/trigger endpoints |
| X‑Port Core API (External) | Source of truth for URLs & metadata | HTTPS | 443 | Outbound from Indexation API | External dependency |
| **Apache NiFi (Docker)** | Ingestion pipeline (convert/parse/vectorize) | HTTP (admin/UI) | **9010** | Inbound (UI Interface) + Outbound to data stores and Indexationi API | NiFi calls ES, Postgres, Milvus, indexation API (md5 matching, file convert, etc.) |
| **PostgreSQL (Docker)** | Metadata store | TCP | **5432** | Inbound from NiFi & Search API & Indexation API | Auth via user/pass, TLS optional |
| **Elasticsearch (Docker)** | Full‑text index | HTTP | **9400** | Inbound from NiFi & Search API | Kibana on 5601 as UI |
| **Kibana (Docker)** | Observability for ES | HTTP | **5601** | Inbound (browser) | Admin/analytics use only |
| **Milvus (Docker)** | Vector DB for embeddings | gRPC | **19530** | Inbound from NiFi & Search API & Indexation API | Embeddings + metadata |
| Object Storage / Local Volume | Raw document staging | n/a | n/a | Local mount | Used by Indexation and NiFi


---

## 2) Service Endpoints (Logical API Contract)

### 2.1 Search API (port 4095)

**Base URL**: `https://sdfxportsearch.capgsolution.com:4095` 

| Endpoint | Method | Auth | Purpose | Req Payload (JSON) | Resp (200) |
|---|---|---|---|---|---|
| `/xport_search` | POST | Bearer | Hybrid search across ES+Milvus+Postgres | `{ "query": "string",  "content_type": "all", "page": 1, "document_per_page": 100, ... }` | (TO fill later)|


**Outbound calls from Search API:**
- **Elasticsearch** `http://elasticsearch:9400/_search`
- **Milvus gRPC** `milvus://milvus:19530` (e.g., `Search` / `Query`)
- **PostgreSQL** `postgres://postgres@postgres:5432` (read metadata, facets)


### 2.2 Indexation API (port 6010)

**Base URL**: `http://daily_update:6010`

| Endpoint | Method | Auth | Purpose |
|---|---|---|---|
| `/update` | POST | Internal token | Triggers full daily sync |
| `/get_md5` | GET | Internal token | Get MD5 value of file as metadata |
| `/health` | GET | None | Liveness probe |

**Outbound calls from Indexation API:**
- **X‑Port Daily Update List** `https://x-port.capgemini.com/wp-json/cg-portfolio/v1/get-posts-editions` (Bearer token)
- **X-Port Gallery** `https://x-port.capgemini.com/group-priorities-gallery/wp-json/wp/v2/demo`
- **X-Port Collateral Catalog**: `https://x-port.capgemini.com/wp-json/wp/v2/collaterals-taxonomy`
- **X-Port Group Priority Catalog**: `https://x-port.capgemini.com/wp-json/wp/v2/group-priorities`
- **X-Port GP Offers Catalog**: `https://x-port.capgemini.com/wp-json/wp/v2/group-priority-offers/`
- **X-Port BL Offers Catalog**: `https://x-port.capgemini.com/wp-json/wp/v2/offers/`
- **X-Port Sector Offers Catalog**: `https://x-port.capgemini.com/wp-json/wp/v2/sector-offers/`

- **PostgreSQL**: upsert offer/file metadata `postgres://...`
- **Elasticsearch**: upsert file text content and metadata `http://elasticsearch:9400`
- **Milvus gRPC**: save embedding of files to vector DB `milvus://milvus:19530`


### 2.3 NiFi (port 9010)

- **Inbound**: Indexation API triggers download files to specific path which then triggers Pipeline. A interface is also available, protected by user/password
- **Outbound**:
  - **Elasticsearch** `http://elasticsearch:9400/`
  - **PostgreSQL** via JDBC
  - **IndexationAPI**

**Data path**: `raw docs (volume) → convert → text extract → enrich → vectorize → write(Postgres, ES, Milvus)`

---

## 3) Sequence Diagrams (Mermaid)

### 3.1 Search Request Flow

```mermaid
sequenceDiagram
    autonumber
    participant U as User (Browser)
    participant FE as X‑Port Frontend
    participant API as Search API :4095
    participant ES as Elasticsearch :9400
    participant MV as Milvus :19530
    participant PG as Postgres :5432

    U->>FE: enters query `q`
    FE->>API: POST /api/v1/search (Bearer JWT)
    API->>ES: HTTP _search(q, filters)
    API->>MV: gRPC VectorSearch(embedding(q))
    API->>PG: SQL fetch metadata/facets
    ES-->>API: hits + scores
    MV-->>API: vector hits + distances
    PG-->>API: rows
    API->>API: fuse + rank + highlight
    API-->>FE: 200 results (JSON)
    FE-->>U: render results
```

### 3.2 Daily Indexation Flow

  

```mermaid

sequenceDiagram

autonumber

participant SCH as Scheduler/Cron

participant IDX as Indexation API :6010

participant CORE as X‑Port Core API

participant VOL as Shared Volume

participant NIFI as NiFi :9010

participant PG as Postgres :5432

participant ES as Elasticsearch :9400

participant MV as Milvus :19530

  

SCH->>IDX: POST /api/v1/run

IDX->>CORE: GET /api/v1/changes?since=T-24h (Bearer)

CORE-->>IDX: URLs + metadata

IDX->>VOL: download docs to specific path in volume

IDX->>PG: upsert offer metadata

IDX->>NIFI: start ingestion pipeline

NIFI->>VOL: read raw docs

NIFI->>NIFI: convert/extract/vectorize

NIFI->>PG: write file metadata

NIFI->>ES: bulk index text

NIFI->>MV: upsert embeddings

NIFI-->>IDX: pipeline status

```

  

---

  

## 4) Authentication, Authorization & Secrets

  

- **Frontend → Search API**: Bearer in `Authorization: Bearer <token>`; 

- **Indexation API → X‑Port Core**: Service account Bearer token.

- **Secrets**: Load via environment variables.

---


## 5) Network Policy & Firewall Matrix


| Source | Destination | Port/Proto | Purpose | Policy |
|---|---|---|---|---|
| X-Port WordPress | Search API | 4095/TCP | App traffic | ALLOW |
| Search API | Elasticsearch | 9400/TCP | Query | ALLOW (internal only) |
| Search API | Milvus | 19530/TCP | Vector search (gRPC) | ALLOW (internal only) |
| Search API | Postgres | 5432/TCP | Metadata reads | ALLOW (internal only) |
| Scheduler/Ops | Indexation API | 6010/TCP | Trigger jobs | ALLOW (restricted) |
| Indexation API | X‑Port Core | 443/TCP | Change feed | ALLOW (egress) |
| Indexation API | NiFi | 9010/TCP | Start pipeline | ALLOW (internal only) |
| NiFi | Elasticsearch | 9400/TCP | Bulk ingest | ALLOW (internal only) |
| NiFi | Postgres | 5432/TCP | Metadata writes | ALLOW (internal only) |
| NiFi | Milvus | 19530/TCP | Embedding upsert | ALLOW (internal only) |
| Admin IPs | Kibana | 5601/TCP | Observability | ALLOW (IP allowlist) |



---


