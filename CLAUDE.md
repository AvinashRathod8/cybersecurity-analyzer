# Project Context for Claude Code

## Overview
Cybersecurity Analyzer is a web app that analyzes Python code for security vulnerabilities. An OpenAI agent runs a Semgrep scan through MCP, adds its own findings, and returns a structured report sorted by CVSS score.

- Instructions and commands should work on Windows, Mac and Linux
- See `README.md` for full setup, deployment and troubleshooting steps; keep it in step with code changes

## Architecture
- **Frontend** (`frontend/`): Next.js 15, React 19, TypeScript, Tailwind CSS 4. Port 3000 in development, static export in production
- **Backend** (`backend/`): FastAPI on Python 3.12, port 8000
  - `server.py`: API routes, report models and agent
  - `context.py`: agent instructions and prompts
  - `mcp_servers.py`: launches `semgrep mcp` over stdio, exposing only the `semgrep_scan` tool
- **Infrastructure** (`terraform/azure`, `terraform/gcp`): Azure Container Apps and Google Cloud Run
- `airline.py` is a deliberately vulnerable sample for testing the analyzer. Don't fix its vulnerabilities

## Environment variables
A `.env` file in the project root holds the required keys. It is ignored by Git and must never be committed.
- `OPENAI_API_KEY`
- `SEMGREP_APP_TOKEN`

## Commands
```bash
# Backend (from backend/)
uv run server.py

# Frontend (from frontend/)
npm install
npm run dev

# Frontend checks (from frontend/)
npm run lint
npx tsc --noEmit

# Docker (from the project root)
docker build -t cyber-analyzer .
docker run --rm --name cyber-analyzer -p 8000:8000 --env-file .env cyber-analyzer
```

There are no automated tests yet.

## Implementation details
- **Single container**: FastAPI serves the Next.js static export from `static/`. Define API routes and `/health` before the static files mount, or the mount will catch them
- **API routes** use the `/api/` prefix, e.g. `/api/analyze`
- **API URL**: the frontend calls `http://localhost:8000` in development and relative URLs in production. `NEXT_PUBLIC_API_URL` overrides this at build time
- **Static export**: `next.config.ts` needs `output: 'export'`, `trailingSlash: true` and `images.unoptimized: true`
- **Semgrep scan**: the backend writes submitted code to a temporary file, because `semgrep_scan` takes a file path, and deletes it afterwards
- **MCP version**: `mcp` is pinned to 1.12.2 because 1.12.3 broke an earlier Semgrep MCP server. Run a full analysis before changing the pin

## Deployment notes
- **Memory**: Semgrep needs at least 2 GB of RAM in the cloud. With less, it is killed (exit code -9) while loading rules
- **Platform**: Terraform builds images for `linux/amd64`, so they also work when built on ARM Macs
- **Redeploying**: Terraform doesn't detect source code changes. Use a new `docker_image_tag`, or `terraform taint` the Docker image resources
- **Scaling**: both deployments scale between 0 and 1 instances
- **Azure resource group**: must exist before `terraform apply`; Terraform only reads it

## Known limitations
- The deployed app is public, with no authentication or rate limiting
- Keys are passed to the cloud containers as plain environment variables, not through Key Vault or Secret Manager
