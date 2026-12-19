# Agent instructions

GitOps (Kustomize) deployments for HTTP MCP servers in the mcp-servers namespace.

Follow org defaults: https://github.com/DataKnifeAI/.github/blob/main/AGENTS.md
Shared skills: https://github.com/DataKnifeAI/agent-skills

Do not add vendor-only instruction files (`CLAUDE.md`, `.cursorrules`, Copilot
copies, Cursor `.mdc`).

## This repository

### GitOps MCP

Kustomize GitOps manifests for HTTP MCP servers in namespace `mcp-servers`.

## Key paths

- `mcp-servers/<name>/` — deployment, service, configmap, `secret.yaml.example`
- Root `kustomization.yaml` — wire new servers here

## Conventions

- Labels: `app`, `component: mcp-server`, `managed-by: gitops`
- Naming: `{server}-mcp`; HTTP transport port 8000; probes on `/health`
- Never commit live `secret.yaml`; non-root UID 1000; drop capabilities
- Validate with `kubectl apply --dry-run=client` before merge
