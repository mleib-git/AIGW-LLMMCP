# Apigee TokenWatch — Enterprise Multi-Model AI Gateway & Hierarchical FinOps Platform

[![Google Cloud](https://img.shields.io/badge/Google_Cloud-Apigee_X-4285F4?logo=googlecloud&logoColor=white)](https://cloud.google.com/apigee)
[![Vertex AI](https://img.shields.io/badge/Vertex_AI-Gemini_%7C_Claude_%7C_Gemma_%7C_Qwen-34A853?logo=google)](https://cloud.google.com/vertex-ai)
[![Firestore](https://img.shields.io/badge/Cloud_Firestore-Dual_Native_DBs-FFCA28?logo=firebase&logoColor=black)](https://cloud.google.com/firestore)
[![Cloud Run](https://img.shields.io/badge/Cloud_Run-FinOps_Cockpit-4285F4?logo=googlecloud&logoColor=white)](https://cloud.google.com/run)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

**Apigee TokenWatch** is a turnkey enterprise AI API Gateway and FinOps governance platform built on **Google Cloud Apigee X**, **Vertex AI**, **Vertex AI Vector Search**, **Cloud Run**, and **Dual Cloud Firestore**. It provides native Apigee X **Semantic Caching** (`<SemanticCacheLookup>` & `<SemanticCachePopulate>` delivering `$0.00` spend and `0` quota units deducted on semantic hits), **[Optional] AI Model Routing** (`ENABLE_MODEL_ROUTING=false` by default; opt-in via `--enable-routing`), unified OpenAI / Anthropic / Vertex wire-format symmetry, 5 southbound foundation model targets with native `TargetServer` `<LoadBalancer>` and automatic regional Vertex failover, real-time 3-tier hierarchical budget enforcement (**Organization > Team > User / Agent**) via native `<LLMTokenQuota>` and `<PromptTokenLimit>` policies, native Apigee X `<DataCapture>` analytics (`14 dc_*` Data Collectors), and a two-way synchronized Cloud Run FinOps Cockpit.

> 📖 **Documentation Index**:
> - 📦 **[Step-by-Step Customer Git Deployment Guide](GIT_README.md)**: Complete deployment guide for any customer GCP / Apigee X project.
> - 🧭 **[Customer Need-Based Implementation Matrix](CUSTOMER_README.md)**: Modular deployment guide (`01` through `07`) mapped to business outcomes.
> - 🚀 **[Google Cloud Shell Quickstart](CLOUDSHELL_README.md)**: Copy-paste Cloud Shell walkthrough.
> - 📘 **[Enterprise Architecture & Rollout Guide](CUSTOMER_IMPLEMENTATION_GUIDE.md)**: Day-0 to Day-2 IAM, networking, and governance reference.

---

## 🚀 Step-by-Step Deployment Guide (For Any Customer GCP / Apigee X Project)

Every customer organization deploys into its own Google Cloud Project, Apigee X Organization, Ingress hostname, and regional topology. All scripts dynamically read your `.env` file, auto-discover Vertex AI Vector Search endpoints, sync `TargetServer`s, and template your project, regions, and endpoints into the proxy bundle (`vertex_config.properties` and OIDC audiences) at deployment time — **no manual XML or JS edits are required**.

### Prerequisites
1. **Google Cloud Project** with **Apigee X** provisioned and an active runtime environment + HTTPS Ingress hostname/IP.
2. **Tools**: `gcloud` CLI (`>= 450.0.0`), `curl`, `jq`, `zip`, `python3` (all pre-installed in **Google Cloud Shell**).
3. **Deployer IAM Permissions**: `roles/apigee.admin`, `roles/aiplatform.admin` (for Vector Search provisioning), `roles/datastore.owner`, `roles/iam.serviceAccountAdmin`, `roles/resourcemanager.projectIamAdmin`, `roles/run.admin`, `roles/cloudbuild.builds.editor`.

---

### Step 0 — Clone or Extract Repository & Authenticate

```bash
# Authenticate gcloud with your Google Cloud account
gcloud auth login
gcloud config set project <YOUR_GCP_PROJECT_ID>

# Option A: From Git repository
git clone <YOUR_GIT_REPO_URL> tokenwatch-production
cd tokenwatch-production

# Option B: From the single release archive (tokenwatch-production.zip)
mkdir -p ~/tokenwatch-production && cd ~/tokenwatch-production
unzip -o ~/tokenwatch-production.zip

chmod +x setup.sh scripts/*.sh
```

---

### Step 1 — Configure `.env` with Your Customer GCP & Apigee X Details

Copy `.env.example` to `.env` and populate your target GCP Project, Apigee X environment, ingress hostname, and regional endpoints:

```bash
cp .env.example .env
```

Edit `.env` (or generate it directly):

```bash
cat > .env << 'EOF'
# ------------------------------------------------------------------------------
# 1. CUSTOMER GOOGLE CLOUD & APIGEE X PARAMETERS
# ------------------------------------------------------------------------------
PROJECT_ID="<YOUR_GCP_PROJECT_ID>"           # e.g. acme-ai-gateway-prod
APIGEE_ORG="<YOUR_GCP_ORG_NAME>"             # Usually identical to PROJECT_ID
APIGEE_ENV="<YOUR_APIGEE_ENV>"               # e.g. eval, dev, default-dev, prod
APIGEE_HOST="<YOUR_APIGEE_INGRESS_HOST>"     # e.g. ai-api.acme.com or <LB_IP>.nip.io

# ------------------------------------------------------------------------------
# 2. MULTI-REGION VERTEX AI & FAILOVER TOPOLOGY
# ------------------------------------------------------------------------------
REGION="europe-west1"                        # Primary Vertex AI, Vector Search & Cloud Run region
FALLBACK_REGION="us-central1"                # Secondary Vertex AI failover region
ANTHROPIC_REGION="europe-west1"              # Vertex AI Partner Claude region (europe-west1 or us-east5)
DEFAULT_MODEL="gemini-2.5-flash-lite"        # Default model when omitted by caller
FALLBACK_MODEL="gemini-2.5-flash"            # Failover model used by SC-VertexFailover

# Optional: Self-Hosted Open Models on Cloud Run / GKE (leave blank if unused;
# DefaultFaultRule automatically fails over to Vertex AI if unreachable)
GEMMA_URL=""                                 # e.g. https://gemma-service-xyz.a.run.app
QWEN_URL=""                                  # e.g. https://qwen-service-xyz.a.run.app/v1

# ------------------------------------------------------------------------------
# 3. DUAL NATIVE CLOUD FIRESTORE DATABASES
# ------------------------------------------------------------------------------
FIRESTORE_LOCATION="eur3"                    # Multi-region: eur3 (EU), nam5 (US), or regional
HIERARCHY_DB="tokenwatch-hierarchy"          # DB 1: Real-time Org > Team > User spend ledger
ANALYTICS_DB="tokenwatch-analytics"          # DB 2: Append-only audit trail + saved_tokens

# ------------------------------------------------------------------------------
# 4. APIGEE ARTIFACTS, [OPTIONAL] MODEL ROUTING & FINOPS COCKPIT PORTAL
# ------------------------------------------------------------------------------
PROXY_NAME="tokenwatch-gateway"
PRODUCT_NAME="tokenwatch-ai-product"
PRICING_KVM="tokenwatch-pricing-v1"
HIERARCHY_KVM="tokenwatch-hierarchy-v1"
ROUTING_KVM="tokenwatch-routing-v1"
ENABLE_MODEL_ROUTING="false"                 # OPTIONAL: Set "true" (or pass --enable-routing) to activate AI Model Routing
SERVICE_NAME="apigee-tokenwatch-cockpit"
ENABLE_IAP="false"
PORT="8080"
EOF
```

---

### Step 2 — Provision GCP APIs, Dual Firestore Databases, Keyless IAM & Vector Search

```bash
# 2a. Enable APIs, Dual Native Firestore DBs & Keyless Southbound SA (apigee-ai-gw-sa)
./scripts/01-setup-gcp-firestore.sh

# 2b. Provision (or Auto-Discover) Vertex AI Vector Search for Native Semantic Caching
./scripts/01b-setup-vector-search.sh
# (Optional: pass --with-routing if you also want the Semantic Model Routing intent index)
```

---

### Step 3 — Provision Apigee KVMs, 14 `dc_*` Data Collectors, Hierarchy Budgets & API Product

```bash
./scripts/02-sync-kvms-and-products.sh
```
* **What it provisions**:
  1. Creates environment KVMs `tokenwatch-pricing-v1` (11 models), `tokenwatch-hierarchy-v1` (3-tier Org/Team/User monthly budgets + `allowedModels`), and `tokenwatch-routing-v1` (optional routing rules).
  2. Creates 14 organization-level Apigee X **Data Collectors** (`dc_prompt_token_count`, `dc_candidates_token_count`, `dc_total_token_count`, `dc_time_to_first_token`, `dc_model`, `dc_organization`, `dc_team`, `dc_user`, `dc_agent_project`, `dc_agent_runtime`, `dc_ai_total_cost`, `dc_cache_status`, `dc_saved_tokens`, `dc_routing_tier`) for native `<DataCapture>`.
  3. Seeds initial multi-tenant hierarchy documents into Firestore DB 1 (`tokenwatch-hierarchy`).
  4. Creates the operation-based Apigee API Product `tokenwatch-ai-product` (`operationGroup` bound to `tokenwatch-gateway`).

---

### Step 4 — Template, Package & Deploy the Multi-Target Apigee Proxy + `TargetServer`s

```bash
# Standard Deployment (Semantic Cache ENABLED, TargetServers ENABLED, Model Routing OFF by default):
./scripts/03-deploy-apigee-proxy.sh

# [Optional] Enable AI Model Routing (deploys tokenwatch-llm-routing SharedFlow + enables FC-LLMRouting):
# ./scripts/03-deploy-apigee-proxy.sh --enable-routing

# [Optional] Enable Auto-Router Harness for Google Antigravity (`agy` CLI / IDE) & Claude Code (`claude` CLI):
# ./scripts/03-deploy-apigee-proxy.sh --enable-harness-router
```
* **What it deploys**:
  1. Auto-discovers Vertex AI Vector Search endpoints in `${REGION}` and templates `vertex_config.properties`, `SCL-Semantic-Cache-Lookup.xml`, `FC-LLMRouting.xml` (`enabled="false"` by default unless `--enable-routing` / `--enable-harness-router`), and OIDC audiences.
  2. Syncs Apigee `TargetServer`s `tw-vertex-primary` (`${REGION}-aiplatform.googleapis.com:443`) and `tw-vertex-fallback` (`${FALLBACK_REGION}-aiplatform.googleapis.com:443`).
  3. Packages, imports, and activates `tokenwatch-gateway` on `${APIGEE_ENV}` with Service Account `apigee-ai-gw-sa@${PROJECT_ID}.iam.gserviceaccount.com`.

---

### Step 5 — Deploy the Two-Way FinOps Cockpit Portal to Cloud Run

```bash
./scripts/04-deploy-finops-portal.sh
```
* Builds and deploys `apigee-tokenwatch-cockpit` on Cloud Run, syncing two-way with Apigee KVMs and Dual Firestore and rendering live Semantic Cache token savings (`Saved Tokens (Caching)` donut chart).

---

### Step 6 — Verify Semantic Caching (`$0.00` Hit), Multi-Protocol Wire Symmetry, Quotas & [Optional] Harnesses

```bash
# 1. Verify Native Semantic Cache (MISS -> Vector Upsert -> Semantically Rephrased HIT at $0.000000!)
./scripts/07-test-semantic-cache-and-routing.sh --apigee "${APIGEE_HOST}"
# (Add --with-routing if Optional Model Routing was enabled in Step 4)

# 2. Onboard Developer Apps & run live smoke tests across Org 1 & Org 2
./scripts/05-smoke-test-agents.sh --apigee "${APIGEE_HOST}"

# 3. Run 3-tier HTTP 429 Quota exhaustion (User -> Team -> Org) & 20x HTTP 403 Model Guard burst
./scripts/06-stress-test-quotas.sh --apigee "${APIGEE_HOST}"

# 4. [Optional — If deployed with --enable-harness-router] Setup & Test Antigravity + Claude Code Auto-Router Harnesses
# ./scripts/08-setup-and-test-harnesses.sh --apigee "${APIGEE_HOST}"
```

---

### [Optional Standalone Step 10] — 2-OAS MCP Discovery Proxy + Google ADK Agent & Dashboard Analytics

Run this extra step **independently** whenever you want to expose enterprise REST APIs as discoverable MCP tools to a Google ADK agent (`mcp-discovery-adk/`):

```bash
./scripts/10-setup-mcp-discovery-adk.sh
# Add --with-apihub to also register both OAS specs in Apigee API Hub if provisioned
# Local offline verification without GCP access:
# python3 mcp-discovery-adk/adk_agent.py --mock-local
```
* **What it deploys**:
  1. Compiles **2 OpenAPI 3.0 specifications** (`customer-crm-api-v1.yaml` and `product-catalog-api-v1.yaml`) into the Apigee **`tokenwatch-mcp-discovery`** proxy (`/v1/tokenwatch-mcp/mcp` Streamable HTTP JSON-RPC 2.0 + `/discovery`) using native `VerifyAPIKey`, `Javascript`, `AssignMessage`, `RaiseFault`, `DataCapture`, and `ServiceCallout`.
  2. Creates unified API Product **`tokenwatch-mcp-product`** binding **both** `tokenwatch-mcp-discovery` and `tokenwatch-gateway`, plus Developer App **`adk-mcp-consumer-app`** (`Agent-Runtime=google-adk`).
  3. Runs **`mcp-discovery-adk/adk_agent.py`** (`LlmAgent` + `McpToolset`) to discover tools across both OAS specs (`tools/list`) and invoke CRM + Catalog tools (`tools/call`) alongside Gemini reasoning, streaming all events onto the **TokenWatch Cockpit** (`ADK Agent & 2-OAS MCP Tool Discovery Telemetry` card + `Live Audit Events` `[MCP]` rows).

#### Quick Verification Commands (`curl`)

```bash
# A. Trigger Native Semantic Cache (Call 1 = MISS, Call 2 with rephrased prompt = HIT at $0.000000!)
curl -sS -D - -o /dev/null "https://${APIGEE_HOST}/v1/tokenwatch/v1/chat/completions" \
  -H "Authorization: Bearer ${API_KEY}" -H "Content-Type: application/json" \
  -H "X-LLM-Cache: true" -H "Organization: org-1" -H "Team: team-1" -H "User: user-2" \
  -d '{"model":"gemini-2.5-flash-lite","messages":[{"role":"user","content":"Explain in two sentences how bioluminescent deep-sea jellyfish produce light."}]}' \
  | grep -iE "^(HTTP/|x-cache:|cached-content:|x-transaction-cost-usd:|x-saved-tokens:|x-quota-deducted-units:)"

sleep 4

curl -sS -D - -o /dev/null "https://${APIGEE_HOST}/v1/tokenwatch/v1/chat/completions" \
  -H "Authorization: Bearer ${API_KEY}" -H "Content-Type: application/json" \
  -H "X-LLM-Cache: true" -H "Organization: org-1" -H "Team: team-1" -H "User: user-2" \
  -d '{"model":"gemini-2.5-flash-lite","messages":[{"role":"user","content":"Can you describe in two sentences the mechanism deep-sea bioluminescent jellyfish use to emit light?"}]}' \
  | grep -iE "^(HTTP/|x-cache:|cached-content:|x-transaction-cost-usd:|x-saved-tokens:|x-quota-deducted-units:)"

# B. [Optional — When --enable-routing is active] Dynamic AI Model Routing ("model": "auto")
curl -sS -i "https://${APIGEE_HOST}/v1/tokenwatch/v1/chat/completions" \
  -H "Authorization: Bearer ${API_KEY}" -H "Content-Type: application/json" \
  -H "X-LLM-Cache: false" -H "Organization: org-1" -H "Team: team-1" -H "User: user-2" \
  -d '{"model":"auto","messages":[{"role":"user","content":"Design a multi-region active-active Consensus architecture."}]}'
```

---

## 🏗️ High-Level Design (HLD)

### High-Level Enterprise Architecture

```mermaid
flowchart LR
    subgraph C["1. Northbound Clients (Zero GCP Keys)"]
        AGY["Google Antigravity (agy IDE / CLI)"]
        CLC["Claude Code (claude CLI)"]
        SDK["OpenAI / Anthropic / Vertex SDKs"]
    end

    subgraph GW["2. Apigee X AI Gateway (/v1/tokenwatch)"]
        AUTH["VerifyAPIKey + Identity & Cost-Center"]
        ROUTE["Optional Auto-Router (FC-LLMRouting)"]
        GUARD["403 Model Guard + PromptTokenLimit"]
        ENF["3-Tier LLMTokenQuota (EnforceOnly)"]
        CACHE["SemanticCacheLookup & Populate ($0 HIT)"]
        SSE["Native SSE EventFlow + Wire Symmetry"]
        CNT["3-Tier LLMTokenQuota (CountOnly) + DataCapture (14 dc_*)"]
    end

    subgraph T["3. Keyless Southbound Targets & Failover"]
        VSSE["vertex-sse: Gemini Stream (?alt=sse)"]
        PRIM["primary / fallback: Vertex Gemini LB"]
        ANTH["anthropic: Vertex Claude (:rawPredict)"]
        OPEN["gemma / qwen: Cloud Run & Model Garden"]
        VEC["Vertex AI Vector Search (Embeddings)"]
    end

    subgraph FIN["4. FinOps Ledger & Control Plane"]
        FS1[("Firestore: tokenwatch-hierarchy")]
        FS2[("Firestore: tokenwatch-analytics")]
        KVM[("Apigee KVMs: Pricing & Hierarchy")]
        PORTAL["Cloud Run: FinOps Cockpit (2-Way Sync)"]
    end

    AGY & CLC & SDK -->|"Virtual API Key (https://xxx.xxx.xxx.xxx.nip.io)"| AUTH
    AUTH --> ROUTE --> GUARD --> ENF --> CACHE
    CACHE <-->|"0.85 Cosine Match"| VEC
    CACHE -->|"Cache Miss / Stream"| SSE
    SSE --> VSSE & PRIM & ANTH & OPEN
    SSE --> CNT
    CNT --> FS1 & FS2
    KVM -.-> AUTH & ROUTE & CNT
    PORTAL <-->|"Live Two-Way Sync"| KVM & FS1 & FS2
```

### Functional Proxy Pipeline View (Request, Semantic Cache, SSE & Failover)

```mermaid
flowchart TD
    REQ["Inbound Request (OpenAI / Anthropic / GenAI v1beta)"] --> LOOP{"Telemetry or count_tokens?"}
    LOOP -->|"POST /v1beta:* or /count_tokens"| L200["200 OK Loopback ($0.00, 0 Quota)"]
    LOOP -->|"LLM Inference"| VAK["VA-VerifyAPIKey + KVM Hierarchy & Cost-Center"]
    VAK --> OPT["Optional FC-LLMRouting (Economy vs Reasoning)"]
    OPT --> MOD{"Model Allowed?"}
    MOD -->|"No"| E403["403 Forbidden ($0.00)"]
    MOD -->|"Yes"| PTL["PTL-LimitPromptTokens + 3x LTQ-Enforce*Quota"]
    PTL -->|"Budget Exceeded"| E429["429 Quota Exceeded"]
    PTL -->|"Within Budget"| IS_SSE{"SSE Stream (?alt=sse)?"}
    IS_SSE -->|"Yes (Antigravity Live Stream)"| TSSE["Target: vertex-sse (EventFlow text/event-stream)"]
    TSSE --> EF["JS-CalculateTokenCostSSE + 3x LTQ-Count*Quota + DataCapture"]
    IS_SSE -->|"No (Buffered JSON)"| SCL{"SCL-Semantic-Cache-Lookup"}
    SCL -->|"HIT (>= 0.85)"| CHIT["$0.00 Spend, 0 Quota Deducted, Record Saved Tokens"]
    SCL -->|"MISS / BYPASS"| TGT["5 Targets (Primary / Fallback / Anthropic / Gemma / Qwen) + Auto-Failover"]
    TGT --> SCP["SCP-Semantic-Cache-Populate + JS-CalculateTokenCost"]
    SCP --> POST["3x LTQ-Count*Quota + DataCapture + Dual Firestore + Symmetric Response"]
    CHIT --> SYM["Symmetric Wire Response + X-* FinOps Headers"]
    POST --> SYM
```

> **High-Resolution Exportable Diagrams**: Printable PNG and SVG versions are also bundled in [`docs/tokenwatch_high_level_architecture.png`](docs/tokenwatch_high_level_architecture.png) and [`docs/tokenwatch_functional_proxy_view.png`](docs/tokenwatch_functional_proxy_view.png).

### 1. Architectural Planes Overview

| Plane | Components | Core Responsibility |
| :--- | :--- | :--- |
| **1. Northbound Consumer Plane** | Antigravity IDE / CLI, Claude Code, Cloud Run Agents, GKE Services, Vertex AI Agent Platform / ADK | Authenticates strictly with an **Apigee Virtual Key** (`x-api-key`, `x-goog-api-key`, or `Authorization: Bearer`) and sends requests using **OpenAI**, **Anthropic**, or **Vertex AI** SDKs. **Zero GCP Service Account `.json` keys on client side.** |
| **2. Gateway Governance, Semantic Cache & [Opt] Routing Plane** | Apigee X Proxy `tokenwatch-gateway` + `<SemanticCacheLookup>` / `<SemanticCachePopulate>` + [Opt] `FC-LLMRouting` | Enforces Virtual Key auth, detects inbound wire protocol, resolves 3-tier hierarchy budgets & `allowedModels` from KVM, optionally routes `"model": "auto"` prompts (`--enable-routing`), enforces `403` model guard, `<PromptTokenLimit>`, and 3-tier `<LLMTokenQuota>`, serves semantic cache hits at `$0.00` spend, and translates payloads/responses symmetrically. |
| **3. Multi-Target Southbound Plane** | 5 TargetEndpoints (`primary`, `fallback`, `anthropic`, `gemma`, `qwen`) + `TargetServer` `<LoadBalancer>` + `SC-VertexFailover` | Load-balances Vertex AI via `tw-vertex-primary` / `tw-vertex-fallback` `TargetServer`s, authenticates keylessly via `<GoogleAccessToken>` / `<GoogleIDToken>`, populates Vector Search on `200 OK`, and automatically fails over to secondary-region Vertex AI on `429` / `5xx` errors. |
| **4. Dual Ledger & Analytics Plane** | Native Apigee X `<DataCapture>` (`14 dc_*` collectors) + Dual Cloud Firestore (`tokenwatch-hierarchy` & `tokenwatch-analytics`) | Records 14 native Apigee X analytics dimensions, executes atomic spend increments (`fieldTransforms.increment`) in DB 1 on cache misses, and appends immutable audit events + `saved_tokens` in DB 2. |
| **5. FinOps Control Plane** | Cloud Run `apigee-tokenwatch-cockpit` | Provides 360° Executive Spend & Caching Savings Overview and Two-Way Settings synchronization with Apigee KVMs (`tokenwatch-pricing-v1`, `tokenwatch-hierarchy-v1`) and both Firestore databases without redeploying the proxy. |

---

### 2. Native Apigee X Semantic Caching & [Optional] AI Model Routing

1. **Native Semantic Caching (`SCL-Semantic-Cache-Lookup` & `SCP-Semantic-Cache-Populate`) — Active by Default**:
   - **PreFlow Lookup**: After `JS-AuthorizeModel`, `PTL-LimitPromptTokens`, and `<LLMTokenQuota>` (`<EnforceOnly>`) succeed, `SCL-Semantic-Cache-Lookup` embeds `llm_user_prompt` via Vertex AI `text-embedding-005` (`768` dims) and queries Vertex AI Vector Search (`Threshold = 0.85`).
   - **Short-Circuit Cache Hit (`$0.00` FinOps Integration)**: On a semantic match, Apigee skips the `TargetEndpoint` (`~0.35s` latency vs `~6.8s`), sets `Cached-Content: true` and `X-Cache: HIT`, sets `tx_cost_usd = 0.000000` and `quota_weight = 0`, skips `<LLMTokenQuota>` `<CountOnly>` and Firestore DB 1 spend increments, records `X-Saved-Tokens` into `<DataCapture>` (`dc_saved_tokens`) and Firestore DB 2, and still executes `JS-ParseVertexResponse` so OpenAI, Anthropic, and Vertex clients get their native schema.
   - **Bypass Control**: Send `X-LLM-Cache: false` to bypass semantic caching (`X-Cache: BYPASS`).
2. **[Optional] AI Model Routing (`FC-LLMRouting` -> `tokenwatch-llm-routing` SharedFlow) — Disabled by Default**:
   - **Opt-In Deployment**: Controlled via `ENABLE_MODEL_ROUTING=false` (default) in `.env` or `--enable-routing` in `03-deploy-apigee-proxy.sh`.
   - **Per-Request Activation**: Even when enabled at deployment time, standard requests specifying an explicit model (`gemini-2.5-flash`, `claude-sonnet-4-6`, etc.) are never overridden (`X-LLM-Routing-Applied: false`). Routing activates only when the caller sends `"model": "auto"` or `X-LLM-Routing: true`, classifying intent (`simple`, `default`, `complex`) via `tokenwatch-routing-v1` KVM + Vertex Vector Search and selecting the highest-priority model permitted by the caller's hierarchical `allowedModels`.

---

### 3. Multi-Protocol Wire Symmetry (`OpenAI` ⇄ `Anthropic` ⇄ `Vertex AI`)

1. **Inbound Detection (`JS-ParseRequestBody.js`)**: Detects `/v1/chat/completions` (`openai`), `/v1/messages` (`anthropic`), or `:generateContent` (`vertex`) and extracts normalized `tokenwatch.model_id` and `llm_user_prompt`.
2. **Outbound Target Translation (`JS-BuildVertexPayload.js`)**: Converts payloads into Gemini `contents[]`, Anthropic `:rawPredict`, or OpenAI `/v1/chat/completions`.
3. **Symmetric Response Translation (`JS-ParseVertexResponse.js`)**: Re-serializes live or cached responses back into the exact schema requested by the client.

---

### 4. Five Southbound TargetEndpoints, `TargetServer` `<LoadBalancer>` & Automatic Failover

| TargetEndpoint | Routing Condition | Southbound Destination & LoadBalancer | Keyless Authentication |
| :--- | :--- | :--- | :--- |
| **`gemma`** (`targets/gemma.xml`) | `model_id` starts with `gemma` | Self-hosted Gemma 3 on Cloud Run (`/v1/chat/completions`) | `<GoogleIDToken>` OIDC token |
| **`qwen`** (`targets/qwen.xml`) | `model_id` starts with `qwen` | Self-hosted Qwen 3 on Cloud Run / GKE (`/chat/completions`) | `<GoogleAccessToken>` OAuth2 |
| **`anthropic`** (`targets/anthropic.xml`) | `model_id` starts with `claude-` | Vertex AI Partner Endpoint (`publishers/anthropic/models/{model}:rawPredict`) | `<GoogleAccessToken>` OAuth2 |
| **`fallback`** (`targets/fallback.xml`) | Header `X-Use-Fallback: true` | Apigee `<LoadBalancer>` -> `TargetServer` `tw-vertex-fallback` (`{fallback_region}`) | `<GoogleAccessToken>` OAuth2 |
| **`primary`** (`targets/primary.xml`) | Default route (`gemini-*`) | Apigee `<LoadBalancer>` -> `TargetServer` `tw-vertex-primary` (`{region}`) | `<GoogleAccessToken>` OAuth2 |

Every TargetEndpoint includes `<DefaultFaultRule>` (`SC-VertexFailover`) to automatically fail over `429` / `5xx` upstream errors to secondary-region Vertex AI while preserving full token metering and wire translation.

---

### 5. Wired 3-Tier Hierarchical Quotas, `<DataCapture>` & Dual Cloud Firestore

- **Wired Hierarchy KVM (`KVM-GetHierarchyQuotas` → `JS-ResolveHierarchyQuotas`)**: Maps live monthly USD budgets into `quota_org_units`, `quota_team_units`, and `quota_user_units` (`$1.00 = 10,000 units`) and intersects `allowedModels` (`403 Forbidden` via `RF-ModelNotAllowed`).
- **Split `<LLMTokenQuota>` (`<EnforceOnly>` + `<CountOnly>`) & `<PromptTokenLimit>`**: Caps prompt floods at `30,000` tokens/min and enforces monthly USD budgets across User, Team, and Org (`429 Too Many Requests`).
- **14 `dc_*` Data Collectors + Dual Cloud Firestore**: `DC-CaptureFinOpsTelemetry` populates 14 native Apigee X analytics collectors alongside atomic `fieldTransforms.increment` commits to DB 1 (`tokenwatch-hierarchy`) and immutable audit events to DB 2 (`tokenwatch-analytics`).

---

## 📁 Repository Structure

```text
tokenwatch-production/
├── README.md                           # Master HLD & Customer Git Deployment Guide
├── GIT_README.md                       # Detailed Step-by-Step Customer Git Guide
├── CUSTOMER_README.md                  # Modular Need-Based Implementation Matrix
├── CLOUDSHELL_README.md                # Google Cloud Shell Quickstart
├── CUSTOMER_IMPLEMENTATION_GUIDE.md    # Enterprise Rollout & IAM Reference
├── .env.example                        # Parameterized customer configuration template (ENABLE_MODEL_ROUTING=false)
├── setup.sh                            # End-to-end automated deployment orchestrator
├── tokenwatch-gateway.zip              # Packaged Apigee X proxy bundle
├── config/
│   ├── default-pricing.json            # 11-model pricing catalog (Gemini, Claude, Gemma, Qwen)
│   └── initial-hierarchy.json          # 3-tier enterprise hierarchy & allowedModels seed
├── docs/
│   ├── tokenwatch_high_level_architecture.png
│   ├── tokenwatch_functional_proxy_view.png
│   ├── TokenWatch_Reference_Google_Doc.docx
│   └── TokenWatch_Reference_Google_Doc.html
├── finops-portal/
│   ├── app.py                          # Two-way Apigee KVM & Dual-Firestore FinOps Cockpit
│   ├── Dockerfile                      # Cloud Run container image definition
│   └── requirements.txt
├── gateway/
│   └── apiproxy/
│       ├── tokenwatch-gateway.xml      # Proxy manifest (Semantic Cache, [Opt] Routing, 5 targets + FinOps)
│       ├── proxies/default.xml         # Multi-protocol PreFlow, SemanticCacheLookup, PostFlow & 5 RouteRules
│       ├── targets/                    # 5 Southbound TargetEndpoints + LoadBalancer + SemanticCachePopulate
│       ├── policies/                   # SCL, SCP, LTQ, PTL, DC, KVM, FC, SC, RF, AM, JS policies
│       ├── resources/jsc/              # Wire translators, KVM resolver, $0 cache-hit token cost calculator
│       └── resources/properties/vertex_config.properties
├── harness/                            # [Optional] Client configs for Antigravity & Claude Code Auto-Router Harness
│   ├── antigravity/                    #   MDM admin_settings.example.json & agy CLI profile
│   └── claude-code/                    #   ~/.claude/settings.example.json & claude CLI profile
├── sharedflows/
│   └── tokenwatch-llm-routing/         # [Optional] AI Model Routing & Coding-Harness SharedFlow
└── scripts/
    ├── 01-setup-gcp-firestore.sh       # Step 1: APIs, Dual Firestore DBs & Keyless IAM
    ├── 01b-setup-vector-search.sh      # Step 1b: Vertex AI Vector Search (Semantic Cache + [Opt] Routing)
    ├── 02-sync-kvms-and-products.sh    # Step 2: KVMs, 14 Data Collectors & API Product
    ├── 03-deploy-apigee-proxy.sh       # Step 3: Deploy Proxy (--enable-routing / --enable-harness-router opts)
    ├── 04-deploy-finops-portal.sh      # Step 4: Cloud Run FinOps Cockpit Deployment
    ├── 05-smoke-test-agents.sh         # Step 5: Developer App Onboarding & Smoke Tests
    ├── 06-stress-test-quotas.sh        # Step 6: 3-Tier 429 Quota & 20x 403 Model Guard Stress Test
    ├── 07-test-semantic-cache-and-routing.sh # Step 7: Live Semantic Cache ($0 HIT) & [Opt] Routing Verification
    └── 08-setup-and-test-harnesses.sh  # Step 8: [Opt] Antigravity & Claude Code Auto-Router Harness Setup & Test
```

---

## 📄 License

Licensed under the Apache License, Version 2.0.
