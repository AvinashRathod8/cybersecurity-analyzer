# Cybersecurity Analyzer

An AI agent that reviews Python code for security vulnerabilities. Upload a `.py` file and it runs a [Semgrep](https://semgrep.dev) scan, adds its own analysis using an OpenAI model, and returns a report ranked by CVSS score, with a suggested fix for each issue.

It runs locally, in a single Docker container, or on Azure Container Apps or Google Cloud Run using Terraform.

![Cybersecurity Analyzer](assets/cyber.png)

## Contents

- [How it works](#how-it-works)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Run with Docker](#run-with-docker)
- [API](#api)
- [Deploy to the cloud](#deploy-to-the-cloud)
- [Security notes](#security-notes)
- [Troubleshooting](#troubleshooting)
- [Customize the UI](#customize-the-ui)
- [Development](#development)

## How it works

```mermaid
flowchart LR
    UI["Next.js frontend"] -->|POST /api/analyze| API["FastAPI backend"]
    API --> Agent["Security Researcher agent<br/>(OpenAI Agents SDK)"]
    Agent <--> LLM["OpenAI<br/>gpt-4.1-mini"]
    Agent <-->|MCP over stdio| Semgrep["semgrep mcp"]
```

1. The frontend sends the contents of the uploaded file to the backend.
2. The backend writes the code to a temporary file and starts Semgrep's MCP server as a subprocess.
3. The agent calls one tool, `semgrep_scan`, then looks for issues that Semgrep missed.
4. The backend deletes the temporary file and returns a structured report, highest CVSS score first.

| Layer | Technology |
| --- | --- |
| Frontend | Next.js 15, React 19, TypeScript, Tailwind CSS 4 |
| Backend | Python 3.12, FastAPI, OpenAI Agents SDK, Semgrep |
| Infrastructure | Docker, Terraform, Azure Container Apps, Google Cloud Run |

## Project structure

```
cybersecurity-analyzer/
├── airline.py            # Deliberately vulnerable sample to analyze
├── Dockerfile            # Builds the frontend and backend into one image
├── backend/
│   ├── server.py         # FastAPI app, report models and agent
│   ├── context.py        # Agent instructions and prompts
│   └── mcp_servers.py    # Semgrep MCP server configuration
├── frontend/
│   └── src/
│       ├── app/          # Main page and layout
│       ├── components/   # File upload, code view and results table
│       └── types/        # Shared TypeScript types
└── terraform/
    ├── azure/            # Azure Container Apps
    └── gcp/              # Google Cloud Run
```

## Getting started

### Prerequisites

- [Node.js](https://nodejs.org) 20 or later
- [uv](https://docs.astral.sh/uv/getting-started/installation/), which manages Python and the backend dependencies
- An [OpenAI API key](https://platform.openai.com/api-keys)
- A free [Semgrep](https://semgrep.dev) account and API token. Create the token under **Settings → Tokens** with the **Agent (CI)** and **Web API** scopes.

### 1. Clone the repo

```bash
git clone https://github.com/avinashrathod8/cybersecurity-analyzer.git
cd cybersecurity-analyzer
```

### 2. Add your keys

Create a file named `.env` in the project root, without quotes or spaces around the `=`:

```
OPENAI_API_KEY=your-openai-key
SEMGREP_APP_TOKEN=your-semgrep-token
```

Both are required. Git ignores `.env`, so your keys won't be committed.

### 3. Start the backend

```bash
cd backend
uv run server.py
```

The API runs at http://localhost:8000.

### 4. Start the frontend

In a second terminal, from the project root:

```bash
cd frontend
npm install
npm run dev
```

### 5. Analyze some code

1. Open http://localhost:3000. Use `localhost` rather than the network address that Next.js also prints, or the frontend won't find the backend.
2. Click **Open python file...** and choose `airline.py` from the project root.
3. Click **Analyze code**. An analysis usually takes 1 to 2 minutes.

`airline.py` contains intentional flaws, including SQL injection and an unsafe `eval`, so you should see several issues. You only need to upload it, not run it.

## Run with Docker

The image serves the frontend and the API together on port 8000. With Docker running, and from the project root:

```bash
docker build -t cyber-analyzer .
docker run --rm --name cyber-analyzer -p 8000:8000 --env-file .env cyber-analyzer
```

Open http://localhost:8000. Press `Ctrl+C` to stop the container.

## API

| Method | Path | Description |
| --- | --- | --- |
| `POST` | `/api/analyze` | Analyzes Python code and returns a report |
| `GET` | `/health` | Health check |
| `GET` | `/docs` | Interactive API documentation |

Request body for `/api/analyze`:

```json
{ "code": "print(eval(input()))" }
```

Example response:

```json
{
  "summary": "Analyzed 20 characters of Python code. Semgrep found 1 issues, and I identified 0 additional issues.",
  "issues": [
    {
      "title": "Arbitrary code execution via eval",
      "description": "User input is passed directly to eval...",
      "code": "print(eval(input()))",
      "fix": "Use ast.literal_eval or parse the input explicitly.",
      "cvss_score": 9.8,
      "severity": "critical"
    }
  ]
}
```

The API returns `400` if the code is empty and `500` if the OpenAI key is missing or the analysis fails.

## Deploy to the cloud

Terraform builds the image on your machine, pushes it to a private registry and deploys it. Both deployments use 1 CPU and 2 GB of memory, and scale between 0 and 1 instances.

> [!WARNING]
> These deployments create a **public URL with no login**. Anyone who finds it can run analyses on your OpenAI account. They can also incur cloud charges, so set a budget alert and [clean up](#clean-up) when you finish.

You need [Terraform](https://developer.hashicorp.com/terraform/install) 1.0 or later and Docker running.

### 1. Load your keys

Run this from the project root. Terraform reads any variable that starts with `TF_VAR_`. These last only for the current terminal session, so use the same terminal for the remaining steps.

**Mac/Linux:**

```bash
set -a; source .env; set +a
export TF_VAR_openai_api_key="$OPENAI_API_KEY"
export TF_VAR_semgrep_app_token="$SEMGREP_APP_TOKEN"
```

**Windows (PowerShell):**

```powershell
Get-Content .env | Where-Object { $_ -match '^\s*[^#\s].*=' } | ForEach-Object {
    $name, $value = $_.Split('=', 2)
    Set-Item -Path "env:$($name.Trim())" -Value $value.Trim()
}
$env:TF_VAR_openai_api_key = $env:OPENAI_API_KEY
$env:TF_VAR_semgrep_app_token = $env:SEMGREP_APP_TOKEN
```

### 2a. Azure Container Apps

You need the [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli). Sign in, create the resource group that Terraform expects, and register the services it uses:

```bash
az login
az group create --name cyber-analyzer-rg --location eastus
az provider register --namespace Microsoft.App --wait
az provider register --namespace Microsoft.OperationalInsights --wait
az provider register --namespace Microsoft.ContainerRegistry --wait
```

Then deploy:

```bash
cd terraform/azure
terraform init
terraform workspace new azure
terraform apply
terraform output app_url
```

To view the logs:

```bash
az containerapp logs show --name cyber-analyzer --resource-group cyber-analyzer-rg --follow
```

### 2b. Google Cloud Run

You need the [gcloud CLI](https://cloud.google.com/sdk/docs/install) and a Google Cloud project with billing enabled. Set your project ID (not the project name):

```bash
# Mac/Linux
export TF_VAR_project_id="your-project-id"
```

```powershell
# Windows (PowerShell)
$env:TF_VAR_project_id = "your-project-id"
```

Sign in and enable the required APIs, again using your own project ID:

```bash
gcloud auth login
gcloud config set project your-project-id
gcloud auth application-default login
gcloud services enable run.googleapis.com artifactregistry.googleapis.com cloudbuild.googleapis.com
```

Then deploy:

```bash
cd terraform/gcp
terraform init
terraform workspace new gcp
terraform apply
terraform output service_url
```

To view the logs:

```bash
gcloud run services logs read cyber-analyzer --region us-central1 --limit 50
```

### Configuration

Override any of these by setting `TF_VAR_<name>`:

| Cloud | Variable | Default |
| --- | --- | --- |
| Azure | `project_name` | `cyber-analyzer` |
| Azure | `resource_group_name` | `cyber-analyzer-rg` |
| GCP | `project_id` | None (required) |
| GCP | `region` | `us-central1` |
| GCP | `service_name` | `cyber-analyzer` |
| Both | `docker_image_tag` | `latest` |

Azure resources are created in the resource group's region. The `location` variable in the Azure configuration isn't currently used.

### Redeploy after a code change

Terraform doesn't detect changes to the source code. Deploy with a new image tag each time:

```bash
terraform apply -var="docker_image_tag=v2"
```

### Clean up

From the same `terraform/azure` or `terraform/gcp` folder:

```bash
terraform destroy
```

On Azure, this keeps the resource group because Terraform didn't create it. To delete it and everything in it, run `az group delete --name cyber-analyzer-rg`.

## Security notes

This is a teaching project. Before using it for anything real, bear in mind:

- **Your code leaves your machine.** Submitted code is sent to OpenAI, so don't upload anything confidential.
- **There is no authentication or rate limiting** on the API.
- **Keys are passed as plain environment variables** in both cloud deployments. Azure Key Vault or Google Secret Manager would be safer.
- **Terraform state contains your keys in plain text.** Git ignores the state files, but don't share them.
- **Results need human review.** The findings, CVSS scores and fixes are generated by a model and may be wrong or incomplete.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| The first analysis times out | Semgrep may still be downloading resources after a fresh install. Try again. |
| "User doesn't have the Pro Engine installed" | You can ignore this warning. |
| "OpenAI API key not configured" | Check that `.env` is in the project root and contains `OPENAI_API_KEY`. |
| Semgrep is killed (`SIGKILL` or exit code -9) | Give the container at least 2 GB of memory. |
| Port 8000 is in use | Find the process with `lsof -i :8000` (Mac/Linux) or `netstat -ano \| findstr :8000` (Windows). |
| `MissingSubscriptionRegistration` on Azure | Run the `az provider register` commands again. |
| `terraform workspace new` says the workspace exists | Run `terraform workspace select azure` (or `gcp`). |
| `unpigz: corrupted` during `terraform apply` | In the `build` block of `main.tf`, add `builder = "default"` and set `dockerfile = "${path.module}/../../Dockerfile"`. |
| An organization policy blocks `allUsers` on Google Cloud | This affects some Google Workspace accounts. Ask your admin for an exception, or open the app privately with `gcloud run services proxy cyber-analyzer --region us-central1`. |

## Customize the UI

The interface lives in `frontend/src`. With `npm run dev` running, the browser updates each time you save a file. You only need the backend running to test an analysis.

| To change | Edit |
| --- | --- |
| Colors and font | `app/globals.css` |
| Heading, subtitle and page layout | `app/page.tsx` |
| Browser tab title | `app/layout.tsx` |
| Code box | `components/CodeInput.tsx` |
| Upload and analyze buttons | `components/FileUpload.tsx` |
| Results table and severity badges | `components/AnalysisResults.tsx` |

For example, to make the upload button blue, change `--primary` in `app/globals.css`:

```css
--primary: #2563eb;
```

If you use Docker, rebuild the image to see your changes.

## Development

Run the frontend checks from `frontend/`:

```bash
npm run lint
npx tsc --noEmit
```

There are no automated tests yet.

- **Dependencies:** use `uv add <package>` in `backend/` and `npm install <package>` in `frontend/`.
- **MCP version:** `mcp` is pinned to 1.12.2 because a later release broke an earlier Semgrep MCP server. Test a full analysis before changing it.
- **Backend URL:** the frontend calls `http://localhost:8000` in development and its own origin in production. Set `NEXT_PUBLIC_API_URL` at build time to override this.
