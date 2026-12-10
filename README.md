# Apigee TokenWatch — Quick Git & Terraform Setup

Enterprise AI Gateway, MCP Discovery, and FinOps Cockpit for **Google Cloud Apigee X**, deployed with **Terraform**.

![TokenWatch Production Architecture (Terraform IaC)]
<img width="3200" height="1880" alt="image" src="https://github.com/user-attachments/assets/684e3f19-bb8e-4dba-bed5-9d559e4037d4" />


## What Gets Deployed

- **AI Gateways:** `tokenwatch-gateway` (`/v1/tokenwatch`) + Apigee GA Native LLM Proxy `tokenwatch-llm-native` (`/v1/tokenwatch-llm`, `<ProxyOperationMode>LLM</ProxyOperationMode>`)
- **Governance & Budgets:** `14` Apigee DataCollectors, encrypted KVMs (`tokenwatch-pricing-v1`, `tokenwatch-hierarchy-v1`, `tokenwatch-routing-v1`), `PromptTokenLimit`, 3-tier `<LLMTokenQuota>` (`Organization > Team > User`), and optional `80%` Soft-Cap fallback to `gemini-2.5-flash`
- **2-OAS MCP Discovery + Google ADK (Optional, on by default):** `tokenwatch-mcp-discovery` (`/v1/tokenwatch-mcp`, `<ProxyOperationMode>MCP</ProxyOperationMode>`), `tokenwatch-mcp-product`, and `adk-mcp-consumer-app`
- **FinOps Portal:** Dual Firestore DBs (`tokenwatch-hierarchy`, `tokenwatch-analytics`) + Cloud Run Cockpit (`apigee-tokenwatch-cockpit`)

## Prerequisites

- A GCP project with **Apigee X** provisioned (`apigee_env` + HTTPS hostname `<YOUR_APIGEE_HOST>`)
- Tools installed: `terraform >= 1.6.0`, `gcloud`, `python3`

---

## Step 1 — Push or Clone the Repository

**From `tokenwatch-production-tf.zip` to Git:**
```bash
mkdir -p tokenwatch-production && cd tokenwatch-production
unzip -o ../tokenwatch-production-tf.zip
git init && git add . && git commit -m "Add Apigee TokenWatch Terraform"
git remote add origin <YOUR_GIT_REPO_URL> && git push -u origin main
```

**Or clone an existing repo:**
```bash
git clone <YOUR_GIT_REPO_URL> tokenwatch-production
cd tokenwatch-production
```

## Step 2 — Log in to Google Cloud

```bash
gcloud auth login
gcloud auth application-default login
gcloud config set project <YOUR_GCP_PROJECT_ID>
```

*(Need your Apigee environment or hostname? Run `gcloud apigee environments list --organization=<YOUR_GCP_PROJECT_ID>` or inspect `envgroups` in Apigee Console.)*

## Step 3 — Configure `terraform.tfvars`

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

# Optional toggles
enable_native_llm_proxy   = true
enable_mcp_discovery      = true
enable_soft_cap_downgrade = false # Set true for automatic 80% Soft-Cap -> gemini-2.5-flash
enable_model_routing      = false
enable_harness_autorouter = false
enable_vector_search      = false # Set true to build Vertex Vector Search (~25 min)
deploy_cockpit            = true
```

## Step 4 — Deploy with Terraform

```bash
terraform init
terraform apply
```

Get your Cockpit URL and test keys:
```bash
export COCKPIT_URL="$(terraform output -raw cockpit_url)"
export DEMO_API_KEY="$(terraform output -raw demo_app_api_key)"
export ADK_MCP_API_KEY="$(terraform output -raw adk_mcp_api_key)"
echo "Cockpit: ${COCKPIT_URL}"
```

---

## Quick Verification

**1. Test AI Gateway & GA Native LLM Proxy:**
```bash
export APIGEE_HOST="<YOUR_APIGEE_HOST>"

curl -sS -i "https://${APIGEE_HOST}/v1/tokenwatch-llm/v1/chat/completions" \
  -H "Authorization: Bearer ${DEMO_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{"model":"gemini-2.5-flash","messages":[{"role":"user","content":"Reply with OK."}]}'
```

**2. Test Google ADK + 2-OAS MCP Discovery Agent:**
```bash
cd ../mcp-discovery-adk
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
APIGEE_HOST="${APIGEE_HOST}" APIGEE_MCP_API_KEY="${ADK_MCP_API_KEY}" \
  GOOGLE_CLOUD_PROJECT="<YOUR_GCP_PROJECT_ID>" .venv/bin/python adk_agent.py --demo
```

Open **`${COCKPIT_URL}`** to view live token spend, MCP tool discovery metrics, and audit logs.
