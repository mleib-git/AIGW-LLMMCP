# Apigee TokenWatch (Terraform Edition) — Multi-Model AI Gateway, MCP Discovery & FinOps Cockpit

[![Terraform](https://img.shields.io/badge/Terraform-%3E%3D1.6.0-844FBA?logo=terraform&logoColor=white)](https://developer.hashicorp.com/terraform)
[![Google Cloud](https://img.shields.io/badge/Google_Cloud-Apigee_X-4285F4?logo=googlecloud&logoColor=white)](https://cloud.google.com/apigee)
[![Vertex AI](https://img.shields.io/badge/Vertex_AI-Gemini_%7C_Claude_%7C_Gemma_%7C_Qwen-34A853?logo=google)](https://cloud.google.com/vertex-ai)
[![Firestore](https://img.shields.io/badge/Cloud_Firestore-Dual_Native_DBs-FFCA28?logo=firebase&logoColor=black)](https://cloud.google.com/firestore)
[![Cloud Run](https://img.shields.io/badge/Cloud_Run-FinOps_Cockpit-4285F4?logo=googlecloud&logoColor=white)](https://cloud.google.com/run)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

Declarative **Infrastructure-as-Code (Terraform)** distribution of **Apigee TokenWatch** — a multi-runtime AI API Gateway, 2-OAS MCP Discovery Hub, and hierarchical FinOps governance platform built on **Google Cloud Apigee X**, **Vertex AI**, **Cloud Run v2**, and **Dual Cloud Firestore**.

Proxy bundles (`*.zip`) are templated, compiled, and packaged dynamically at `terraform apply` time into `terraform/.build/` via `hashicorp/archive` and `hashicorp/local` — **zero prebuilt archives or GCP client keys are stored in Git**.


<img width="3200" height="1880" alt="image" src="https://github.com/user-attachments/assets/684e3f19-bb8e-4dba-bed5-9d559e4037d4" />


---

## Architecture & What Terraform Provisions

| Layer | Provisioned Terraform Resources | Configuration Files |
| :--- | :--- | :--- |
| **APIs & Keyless Southbound IAM** | Enables required GCP APIs, provisions `apigee-ai-gw-sa`, grants `roles/datastore.user`, `roles/aiplatform.user`, `roles/serviceAccountTokenCreator`, and grants Cloud Run cockpit runtime SA `roles/apigee.environmentAdmin` + `roles/datastore.user` | [`terraform/apis_iam.tf`](terraform/apis_iam.tf) |
| **Dual Native Cloud Firestore** | Database 1 **`tokenwatch-hierarchy`** (seeded `organizations`, `teams`, `users`) & Database 2 **`tokenwatch-analytics`** (append-only `apigee_logs`, protected with `deletion_policy = "ABANDON"`) | [`terraform/firestore.tf`](terraform/firestore.tf) |
| **Apigee Telemetry, KVMs & TargetServers** | `14` `dc_*` DataCollectors, `3` encrypted KVMs (`tokenwatch-pricing-v1` with 12 models, `tokenwatch-hierarchy-v1`, `tokenwatch-routing-v1`), `tw-vertex-primary` & `tw-vertex-fallback` TargetServers | [`terraform/apigee_platform.tf`](terraform/apigee_platform.tf) |
| **Main AI Gateway & API Product** | Renders `vertex_config.properties`, `SCL-Semantic-Cache-Lookup.xml`, `FC-LLMRouting.xml`, `gemma.xml`; deploys **`tokenwatch-gateway`** (`/v1/tokenwatch`), optional `tokenwatch-llm-routing` SharedFlow, **`tokenwatch-ai-product`**, and **`tokenwatch-demo-app`** (plus optional harness apps) | [`terraform/apigee_gateway.tf`](terraform/apigee_gateway.tf) |
| **Apigee GA Native LLM Proxy** | Optional (`enable_native_llm_proxy = true`): deploys **`tokenwatch-llm-native`** (`/v1/tokenwatch-llm`, `<ProxyOperationMode defaultFormat="OPENAI_CHAT_COMPLETIONS">LLM</ProxyOperationMode>`) sharing the 3-tier quotas, optional Soft-Cap & Firestore telemetry | [`terraform/apigee_native_llm.tf`](terraform/apigee_native_llm.tf) |
| **2-OAS MCP Discovery + ADK** | Optional (`enable_mcp_discovery = true`): compiles `customer-crm-api-v1.yaml` & `product-catalog-api-v1.yaml` into **`tokenwatch-mcp-discovery`** (`/v1/tokenwatch-mcp`, `<ProxyOperationMode>MCP</ProxyOperationMode>`), bundles **`tokenwatch-mcp-product`** + **`adk-mcp-consumer-app`** | [`terraform/apigee_mcp_discovery.tf`](terraform/apigee_mcp_discovery.tf) |
| **Optional Vertex Vector Search** | Optional (`enable_vector_search = true`): provisions `STREAM_UPDATE` Vector Search indexes (`semantic-cache-index`, `semantic-routing-index`) & public `IndexEndpoint` (`~25` min GCP provisioning) | [`terraform/vector_search.tf`](terraform/vector_search.tf) |
| **Two-Way FinOps Cockpit** | Optional (`deploy_cockpit = true`): creates Artifact Registry repo `tokenwatch`, builds `finops-portal/` via Cloud Build, and deploys Cloud Run v2 **`apigee-tokenwatch-cockpit`** | [`terraform/cockpit_cloudrun.tf`](terraform/cockpit_cloudrun.tf) |

---

## Key FinOps & Governance Features

- **3-Tier Hierarchical Budgets (`Organization > Team > User`)**: Seeded into KVM & Firestore (`$1.00 = 10,000` units) and enforced natively using `<LLMTokenQuota>` (`EnforceOnly` + `CountOnly`) and `<PromptTokenLimit>`, returning `HTTP 429` at `100%` utilization and `HTTP 403` for disallowed models.
- **Optional `80%` Soft-Cap Automatic Fallback (`enable_soft_cap_downgrade = true`)**: Before hitting `100%`, traffic above `default_soft_cap_pct` (`80%`) transparently routes to `default_soft_cap_fallback_model` (`gemini-2.5-flash`, or `claude-haiku-4-5` for Vertex Anthropic `:rawPredict` calls), reloads economy pricing from KVM, and adds `X-TokenWatch-Requested-Model`, `X-TokenWatch-Served-Model`, `X-TokenWatch-Downgraded`, and `X-TokenWatch-Budget-Pct` headers.
- **Zero GCP Credentials on Clients**: Consumers (OpenAI/Anthropic/Vertex SDKs, Google ADK, Claude Code, Antigravity) authenticate only with an Apigee Virtual API Key; Apigee connects keylessly to Vertex AI and Cloud Run using `<GoogleAccessToken>` / `<GoogleIDToken>`.

---

## Prerequisites

1. A **Google Cloud Project** with **Apigee X** provisioned, an active environment (e.g., `default-dev`, `eval`, `prod`), and an HTTPS ingress hostname (`<YOUR_APIGEE_HOST>`).
2. Local or Cloud Shell tooling:
   - `terraform >= 1.6.0` (uses `hashicorp/google >= 6.0.0`, `hashicorp/archive`, `hashicorp/local`)
   - `gcloud` CLI (authenticated for Cloud Build cockpit builds)
   - `python3` (used by `apigee_mcp_discovery.tf` to compile OAS specs into `JS-McpDiscoveryEngine.js`)
3. Deployer IAM permissions:
   `roles/apigee.admin`, `roles/datastore.owner`, `roles/iam.serviceAccountAdmin`, `roles/resourcemanager.projectIamAdmin`, `roles/run.admin`, `roles/artifactregistry.admin`, `roles/cloudbuild.builds.editor` (plus `roles/aiplatform.admin` if enabling `enable_vector_search`).

---

## Step-by-Step Deployment

### Step 1 — Push or Clone the Repository

**Initialize a new Git repository from `tokenwatch-production-tf.zip`:**
```bash
mkdir -p tokenwatch-production && cd tokenwatch-production
unzip -o ../tokenwatch-production-tf.zip
git init && git add . && git commit -m "Initial Apigee TokenWatch Terraform setup"
git remote add origin <YOUR_GIT_REPO_URL>
git push -u origin main
```

> [`.gitignore`](.gitignore) excludes `terraform.tfvars`, `*.tfstate*`, `.terraform/`, `.build/`, `*.zip`, `.venv/`, `__pycache__/`, and credential files so secrets and build artifacts are never pushed to Git.

**Or clone an existing repository:**
```bash
git clone <YOUR_GIT_REPO_URL> tokenwatch-production
cd tokenwatch-production
```

---

### Step 2 — Authenticate with Google Cloud

```bash
gcloud auth login
gcloud auth application-default login
gcloud config set project <YOUR_GCP_PROJECT_ID>
```

Discover your Apigee X environment name and ingress hostname if needed:
```bash
gcloud apigee environments list --organization="<YOUR_GCP_PROJECT_ID>"
gcloud apigee envgroups list --organization="<YOUR_GCP_PROJECT_ID>"
```

---

### Step 3 — Configure `terraform/terraform.tfvars`

```bash
cd terraform
cp terraform.tfvars.example terraform.tfvars
```

Edit `terraform.tfvars` (`project_id`, `apigee_env`, and `region` are the core project settings):

```hcl
project_id      = "<YOUR_GCP_PROJECT_ID>"
apigee_env      = "default-dev"
region          = "europe-west1"
fallback_region = "us-central1"

# Feature Toggles
enable_native_llm_proxy       = true
enable_mcp_discovery          = true
enable_soft_cap_downgrade     = false # Set true for automatic 80% Soft-Cap -> Flash fallback
enable_model_routing          = false # Set true for SharedFlow model="auto" routing
enable_harness_autorouter     = false # Set true for Antigravity & Claude Code harness apps
enable_vector_search          = false # Set true to build Vertex Vector Search (~25 min)
enable_apihub                 = false
deploy_cockpit                = true
cockpit_allow_unauthenticated = true  # Set false when placing Cloud Run behind IAP
```

#### Main Terraform Variables (`terraform/variables.tf`)

| Variable | Default | Description |
| :--- | :--- | :--- |
| `project_id` | *(required)* | GCP Project ID hosting Apigee X, Dual Firestore, Vertex AI, and Cloud Run |
| `apigee_org` | `""` (`project_id`) | Apigee X organization ID if different from `project_id` |
| `apigee_env` | `"default-dev"` | Target Apigee X environment name |
| `region` | `"europe-west1"` | Primary GCP region for Vertex AI, Artifact Registry, and Cloud Run |
| `fallback_region` | `"us-central1"` | Secondary GCP region for Vertex AI `TargetServer` failover |
| `firestore_location` | `""` (`region`) | Cloud Firestore location (`eur3`, `nam5`, or region ID) |
| `deployer_member` | `""` | Optional IAM member (e.g., `user:alice@example.com`) granted `serviceAccountUser` on `apigee-ai-gw-sa` |
| `enable_native_llm_proxy` | `true` | Deploys Apigee GA Native LLM Proxy `tokenwatch-llm-native` (`/v1/tokenwatch-llm`) |
| `enable_mcp_discovery` | `true` | Compiles 2 OAS specs into `tokenwatch-mcp-discovery` (`/v1/tokenwatch-mcp`) & creates ADK app |
| `enable_soft_cap_downgrade` | `false` | Enables automatic downgrade to `gemini-2.5-flash` / `claude-haiku-4-5` at `default_soft_cap_pct` |
| `default_soft_cap_pct` | `80` | Soft-cap utilization threshold percentage (`100%` remains HTTP `429` hard-cap) |
| `enable_model_routing` | `false` | Deploys `tokenwatch-llm-routing` SharedFlow and activates `FC-LLMRouting` |
| `enable_vector_search` | `false` | Provisions `STREAM_UPDATE` Vertex AI Vector Search indexes & endpoint (`~25` min) |
| `deploy_cockpit` | `true` | Builds `finops-portal/` Docker image and deploys `apigee-tokenwatch-cockpit` on Cloud Run v2 |

---

### Step 4 — Deploy with Terraform

```bash
terraform init
terraform plan
terraform apply
```

### Step 5 — Retrieve Terraform Outputs

```bash
export COCKPIT_URL="$(terraform output -raw cockpit_url)"
export DEMO_API_KEY="$(terraform output -raw demo_app_api_key)"
export ADK_MCP_API_KEY="$(terraform output -raw adk_mcp_api_key)"

echo "Cockpit UI:       ${COCKPIT_URL}"
echo "Native LLM Path:  $(terraform output -raw native_llm_proxy_basepath)"
echo "Gateway SA:       $(terraform output -raw southbound_service_account)"
```

---

## Verification

### 1. Test `/v1/tokenwatch` and `/v1/tokenwatch-llm`

```bash
export APIGEE_HOST="<YOUR_APIGEE_HOST>"

# Symmetric Multi-Protocol Gateway (/v1/tokenwatch)
curl -sS -i "https://${APIGEE_HOST}/v1/tokenwatch/v1/chat/completions" \
  -H "Authorization: Bearer ${DEMO_API_KEY}" \
  -H "Content-Type: application/json" \
  -H "Organization: org-1" -H "Team: team-1" -H "User: user-2" \
  -d '{"model":"gemini-2.5-flash","messages":[{"role":"user","content":"Reply with OK."}]}'

# Apigee X GA Native LLM Proxy (/v1/tokenwatch-llm)
curl -sS -i "https://${APIGEE_HOST}/v1/tokenwatch-llm/v1/chat/completions" \
  -H "Authorization: Bearer ${DEMO_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{"model":"gemini-2.5-flash","messages":[{"role":"user","content":"Reply with OK."}]}'
```

### 2. Test 2-OAS MCP Discovery & Google ADK Agent

```bash
cd ../mcp-discovery-adk

# Offline local mock verification (no GCP credentials needed)
python3 adk_agent.py --mock-local

# Live ADK run against Apigee X MCP Discovery + LLM Gateway
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
APIGEE_HOST="${APIGEE_HOST}" APIGEE_MCP_API_KEY="${ADK_MCP_API_KEY}" \
  GOOGLE_CLOUD_PROJECT="<YOUR_GCP_PROJECT_ID>" .venv/bin/python adk_agent.py --demo
```

Open **`${COCKPIT_URL}`** in your browser to inspect real-time spend charts, `Saved Tokens (Caching)`, Soft-Cap downgrade badges, MCP tool discovery counts, and live audit events, and edit pricing or budgets two-way without redeploying proxies.

---

## Repository Structure

```text
tokenwatch-production/
├── README.md                              # Standalone Terraform Edition Git README
├── LICENSE                                # Apache License 2.0
├── .gitignore                             # Excludes tfstate, tfvars, .terraform, .build, *.zip & keys
├── config/
│   ├── default-pricing.json               # Reference model pricing JSON
│   └── initial-hierarchy.json             # Reference Org > Team > User seed JSON
├── docs/
│   ├── tokenwatch_tf_architecture_overview.png / .svg
│   ├── tokenwatch_tf_architecture.png / .svg
│   ├── tokenwatch_high_level_architecture.png / .svg
│   └── tokenwatch_functional_proxy_view.png / .svg
├── finops-portal/                         # Cloud Run FinOps Cockpit (Python HTTP server + UI)
│   ├── app.py
│   ├── Dockerfile
│   ├── requirements.txt
│   └── templates/
├── gateway/                               # Main Apigee gateway bundle source
│   └── apiproxy/
├── gateway-native-llm/                    # Apigee GA Native LLM Proxy source
│   └── apiproxy/
├── sharedflows/                           # Optional LLM Routing SharedFlow source
│   └── tokenwatch-llm-routing/
├── mcp-discovery-adk/                     # 2-OAS -> MCP Proxy compiler + Google ADK client
│   ├── README.md
│   ├── adk_agent.py
│   ├── build_mcp_proxy_from_oas.py
│   ├── requirements.txt
│   ├── oas/                               # customer-crm-api-v1.yaml, product-catalog-api-v1.yaml
│   └── apiproxy/
├── harness/                               # Example Antigravity & Claude Code client configs
│   ├── antigravity/
│   └── claude-code/
└── terraform/                             # Declarative Terraform Infrastructure-as-Code
    ├── README.md
    ├── versions.tf
    ├── variables.tf
    ├── locals.tf
    ├── apis_iam.tf
    ├── firestore.tf
    ├── vector_search.tf
    ├── apigee_platform.tf
    ├── apigee_gateway.tf
    ├── apigee_native_llm.tf
    ├── apigee_mcp_discovery.tf
    ├── cockpit_cloudrun.tf
    ├── outputs.tf
    ├── terraform.tfvars.example
    └── templates/
```

---

## Teardown

```bash
cd terraform
terraform destroy
```

> **Note:** Both Firestore databases (`tokenwatch-hierarchy` and `tokenwatch-analytics`) are configured with `deletion_policy = "ABANDON"` in [`terraform/firestore.tf`](terraform/firestore.tf) so `terraform destroy` leaves historical audit and ledger databases intact unless deleted manually in GCP.

---

## License

Licensed under the **Apache License, Version 2.0**. See [`LICENSE`](LICENSE).
