# Apigee TokenWatch — Multi-Model AI Gateway, MCP Discovery & FinOps Cockpit

[![Google Cloud](https://img.shields.io/badge/Google_Cloud-Apigee_X-4285F4?logo=googlecloud&logoColor=white)](https://cloud.google.com/apigee)
[![Vertex AI](https://img.shields.io/badge/Vertex_AI-Gemini_%7C_Claude_%7C_Gemma_%7C_Qwen-34A853?logo=google)](https://cloud.google.com/vertex-ai)
[![Firestore](https://img.shields.io/badge/Cloud_Firestore-Dual_Native_DBs-FFCA28?logo=firebase&logoColor=black)](https://cloud.google.com/firestore)
[![Cloud Run](https://img.shields.io/badge/Cloud_Run-FinOps_Cockpit-4285F4?logo=googlecloud&logoColor=white)](https://cloud.google.com/run)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

**Apigee TokenWatch** is a multi-runtime AI API Gateway, MCP Discovery Hub, and hierarchical FinOps governance platform built on **Google Cloud Apigee X**, **Vertex AI**, **Cloud Run**, and **Dual Cloud Firestore**. It supports **Terraform Infrastructure-as-Code** (`terraform/`) as well as **step-by-step deployment scripts** (`scripts/`).

![TokenWatch Production Architecture (Terraform IaC)]
<img width="3200" height="1880" alt="image" src="https://github.com/user-attachments/assets/684e3f19-bb8e-4dba-bed5-9d559e4037d4" />

> Detailed architecture & policy diagram: [`docs/tokenwatch_tf_architecture.png`](docs/tokenwatch_tf_architecture.png) · Functional proxy pipeline: [`docs/tokenwatch_functional_proxy_view.png`](docs/tokenwatch_functional_proxy_view.png)

---

## Key Capabilities

| Area | Implemented Components |
| :--- | :--- |
| **Dual AI Gateways** | **`tokenwatch-gateway`** (`/v1/tokenwatch`) with OpenAI / Anthropic / Vertex AI wire symmetry & SSE streaming, plus companion **Apigee X GA Native LLM Proxy** **`tokenwatch-llm-native`** (`/v1/tokenwatch-llm`, `<ProxyOperationMode>LLM</ProxyOperationMode>`) |
| **3-Tier Hierarchical Budgets & Soft-Cap** | `Organization > Team > User` monthly USD budgets (`$1 = 10,000` units) enforced with native `<LLMTokenQuota>` (`EnforceOnly` + `CountOnly`), `<PromptTokenLimit>`, `403` allowed-model guard, and optional **80% Soft-Cap Automatic Fallback** (`gemini-2.5-flash` / `claude-haiku-4-5`) |
| **2-OAS MCP Discovery + Google ADK** | `mcp-discovery-adk/` compiles two OpenAPI 3.0 specs (`customer-crm-api-v1.yaml`, `product-catalog-api-v1.yaml`) into **`tokenwatch-mcp-discovery`** (`/v1/tokenwatch-mcp`, `<ProxyOperationMode>MCP</ProxyOperationMode>`) consumed by `adk_agent.py` (`LlmAgent` + `McpToolset`) |
| **Semantic Caching & Optional Routing** | Native Apigee `<SemanticCacheLookup>` & `<SemanticCachePopulate>` backed by Vertex AI `text-embedding-005` + Vector Search (`$0.00` cost and `0` quota deducted on cache hit), plus optional `tokenwatch-llm-routing` SharedFlow (`FC-LLMRouting`) |
| **Dual Firestore & FinOps Cockpit** | Isolated `tokenwatch-hierarchy` (budgets, pricing & atomic increments) and `tokenwatch-analytics` (LLM, Soft-Cap & MCP telemetry) synced live two-way with Apigee KVMs, `14 dc_*` DataCollectors, and Cloud Run **`apigee-tokenwatch-cockpit`** |
| **Zero Client GCP Keys** | Clients and coding agents (`harness/`) authenticate solely with Apigee Virtual API Keys; Apigee authenticates keylessly to Vertex AI and Cloud Run via `<GoogleAccessToken>` / `<GoogleIDToken>` (`apigee-ai-gw-sa`) |

---

## Documentation Guides

- **[Terraform Quickstart (`GIT_TF_README.md`)](GIT_TF_README.md)** & **[Terraform Module Reference (`terraform/README.md`)](terraform/README.md)** — Recommended declarative IaC deployment
- **[Shell Scripts & Architecture Deep Dive (`GIT_README.md`)](GIT_README.md)** — Full step-by-step deployment using `scripts/` and `.env`
- **[Google Cloud Shell Walkthrough (`CLOUDSHELL_README.md`)](CLOUDSHELL_README.md)** — Copy-paste setup inside Cloud Shell
- **[Use-Case Matrix (`CUSTOMER_README.md`)](CUSTOMER_README.md)** & **[Rollout Reference (`CUSTOMER_IMPLEMENTATION_GUIDE.md`)](CUSTOMER_IMPLEMENTATION_GUIDE.md)** — Modular feature guide and Day-2 operations

---

## Prerequisites

1. A **Google Cloud Project** with **Apigee X** provisioned, an active environment (e.g., `default-dev`, `eval`, `prod`), and an HTTPS ingress hostname (`<YOUR_APIGEE_HOST>`).
2. CLI tools installed locally or in Cloud Shell:
   - Option A (Terraform): `terraform >= 1.6.0`, `gcloud`, `python3`
   - Option B (Scripts): `gcloud >= 450.0.0`, `curl`, `jq`, `zip`, `python3`
3. Deployer IAM permissions: `roles/apigee.admin`, `roles/datastore.owner`, `roles/iam.serviceAccountAdmin`, `roles/resourcemanager.projectIamAdmin`, `roles/run.admin`, `roles/cloudbuild.builds.editor` (plus `roles/aiplatform.admin` if enabling Vector Search).

---

## Quick Start

### 1. Clone and Authenticate

```bash
git clone <YOUR_GIT_REPO_URL> tokenwatch-production
cd tokenwatch-production

gcloud auth login
gcloud auth application-default login
gcloud config set project <YOUR_GCP_PROJECT_ID>
```

Discover your Apigee environment and ingress hostname if needed:

```bash
gcloud apigee environments list --organization="<YOUR_GCP_PROJECT_ID>"
gcloud apigee envgroups list --organization="<YOUR_GCP_PROJECT_ID>"
```

---

### Option A — Deploy with Terraform (Recommended)

Terraform compiles the 2-OAS MCP proxy dynamically, templates proxy configs, packages all Apigee bundles into `terraform/.build/` at apply time, creates APIs/IAM/Firestore/KVMs/DataCollectors/Proxies/Products, and deploys the FinOps Cockpit on Cloud Run.

```bash
cd terraform
cp terraform.tfvars.example terraform.tfvars
```

Edit `terraform.tfvars` (only `project_id`, `apigee_env`, and `region` are required):

```hcl
project_id      = "<YOUR_GCP_PROJECT_ID>"
apigee_env      = "default-dev"
region          = "europe-west1"
fallback_region = "us-central1"

# Feature toggles
enable_native_llm_proxy   = true
enable_mcp_discovery      = true
enable_soft_cap_downgrade = false # Set true for automatic 80% Soft-Cap -> gemini-2.5-flash
enable_model_routing      = false
enable_harness_autorouter = false
enable_vector_search      = false # Set true to provision Vertex AI Vector Search (~25 min)
deploy_cockpit            = true
```

Apply and inspect outputs:

```bash
terraform init
terraform plan
terraform apply

export COCKPIT_URL="$(terraform output -raw cockpit_url)"
export DEMO_API_KEY="$(terraform output -raw demo_app_api_key)"
export ADK_MCP_API_KEY="$(terraform output -raw adk_mcp_api_key)"
echo "Cockpit UI: ${COCKPIT_URL}"
```

---

### Option B — Deploy with Shell Scripts

```bash
cp .env.example .env
# Edit .env with PROJECT_ID, APIGEE_ORG, APIGEE_ENV, APIGEE_HOST, REGION, and FALLBACK_REGION
chmod +x setup.sh scripts/*.sh

./scripts/01-setup-gcp-firestore.sh
# Optional Vector Search for Semantic Caching / Model Routing:
# ./scripts/01b-setup-vector-search.sh
./scripts/02-sync-kvms-and-products.sh
./scripts/03-deploy-apigee-proxy.sh
./scripts/04-deploy-finops-portal.sh

# Optional add-ons:
./scripts/10-setup-mcp-discovery-adk.sh   # 2-OAS MCP Discovery Proxy + ADK Agent
./scripts/11-deploy-native-llm.sh         # Apigee GA Native LLM Proxy
```

Or run `./setup.sh` to execute the end-to-end scripted sequence (`01` through `05`).

---

## Verification & Local Smoke Tests

**1. Test Multi-Protocol AI Gateway & GA Native LLM Proxy:**

```bash
export APIGEE_HOST="<YOUR_APIGEE_HOST>"

# Symmetric OpenAI endpoint (/v1/tokenwatch)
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

**2. Test the 2-OAS MCP Discovery Proxy & Google ADK Agent:**

```bash
# Offline local mock (no GCP credentials required)
python3 mcp-discovery-adk/adk_agent.py --mock-local

# Live ADK run against Apigee X MCP Discovery + LLM Gateway
cd mcp-discovery-adk
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
APIGEE_HOST="${APIGEE_HOST}" APIGEE_MCP_API_KEY="${ADK_MCP_API_KEY}" \
  GOOGLE_CLOUD_PROJECT="<YOUR_GCP_PROJECT_ID>" .venv/bin/python adk_agent.py --demo
```

**3. Quota & Cache Verification Scripts:**

```bash
./scripts/05-smoke-test-agents.sh --apigee "${APIGEE_HOST}"
./scripts/06-stress-test-quotas.sh --apigee "${APIGEE_HOST}"
./scripts/07-test-semantic-cache-and-routing.sh --apigee "${APIGEE_HOST}"
```

---

## Repository Structure

```text
tokenwatch-production/
├── README.md                            # Root Git README (Terraform + Scripts overview)
├── LICENSE                              # Apache License 2.0
├── .gitignore                           # Ignores tfstate, tfvars, .env, keys, build zips & venvs
├── .env.example                         # Environment template for scripted deployments
├── GIT_TF_README.md                     # Terraform-focused deployment guide
├── GIT_README.md                        # Scripted deployment & architecture deep dive
├── CLOUDSHELL_README.md                 # Google Cloud Shell quickstart
├── CUSTOMER_README.md                   # Modular feature matrix
├── CUSTOMER_IMPLEMENTATION_GUIDE.md     # Day-0 to Day-2 enterprise rollout guide
├── setup.sh                             # End-to-end scripted deployment orchestrator
├── config/
│   ├── default-pricing.json             # Default model pricing catalog
│   └── initial-hierarchy.json           # Seed Organization > Team > User hierarchy
├── docs/
│   ├── tokenwatch_tf_architecture_overview.png / .svg
│   ├── tokenwatch_tf_architecture.png / .svg
│   ├── tokenwatch_high_level_architecture.png / .svg
│   └── tokenwatch_functional_proxy_view.png / .svg
├── finops-portal/                       # Cloud Run FinOps Cockpit (UI + KVM/Firestore sync)
│   ├── app.py
│   ├── Dockerfile
│   └── requirements.txt
├── gateway/                             # Main Apigee proxy bundle (packaged at deploy time)
│   └── apiproxy/
├── gateway-native-llm/                  # Apigee X GA Native LLM Proxy (<ProxyOperationMode>LLM)
│   └── apiproxy/
├── sharedflows/                         # Optional AI Model Routing SharedFlow
│   └── tokenwatch-llm-routing/
├── mcp-discovery-adk/                   # 2-OAS -> MCP Discovery Proxy + Google ADK agent
│   ├── oas/                             # customer-crm-api-v1.yaml & product-catalog-api-v1.yaml
│   ├── build_mcp_proxy_from_oas.py
│   ├── adk_agent.py
│   └── apiproxy/
├── harness/                             # Example configs for Antigravity & Claude Code CLI
│   ├── antigravity/
│   └── claude-code/
├── terraform/                           # Declarative Terraform IaC modules & templates
│   ├── README.md
│   ├── terraform.tfvars.example
│   └── *.tf
└── scripts/                             # Step-by-step deployment, smoke & stress test scripts
    └── *.sh
```

---

## Public Git & Security Notes

- **No prebuilt proxy archives or secrets are tracked:** Proxy bundles (`*.zip`), `.env`, `terraform.tfvars`, `*.tfstate*`, service-account JSON keys, and `.venv/` are excluded via [`.gitignore`](.gitignore) and generated on demand during `terraform apply` or script execution.
- **No GCP credentials on AI clients:** Developers and agents use Apigee Virtual API Keys; backend calls to Vertex AI and Cloud Run use Apigee's bound GCP Service Account (`<GoogleAccessToken>` / `<GoogleIDToken>`).

---

## License

Licensed under the **Apache License, Version 2.0**. See [`LICENSE`](LICENSE).
