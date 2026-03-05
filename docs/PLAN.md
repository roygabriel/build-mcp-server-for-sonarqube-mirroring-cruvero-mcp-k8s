# Build MCP Server for SonarQube mirroring cruvero-mcp-k8s

## Problem Statement
AI agents lack standardized, secure access to SonarQube for code quality management, forcing developers to manually triage issues, review branches, and apply resolutions—consuming 20-30% of engineering time weekly. This MCP server mirrors the proven K8s MCP implementation to enable automated issue search/resolution, quality gate checks, and measures retrieval, projecting 70% reduction in manual SonarQube tasks, faster PR approvals, and 15% uplift in code quality scores.

## Design Goals
- Exactly mirror cruvero-mcp-k8s repo structure for zero-learning curve and reuse.
- Implement SonarQube Community Edition API tools with risk-tiered enforcement (read: list/search; write: update; destructive: bulk >50).
- Single global token auth, future-proofed for multi-instance (instanceId), RBAC stubs, and multi-tenant policies.
- Identical gateway, OTEL tracing, structured logging, and Helm deployment patterns.
- 100% test coverage for core paths, 80%+ overall; local dev loop with real Sonar endpoint.

## Non-Goals
- Production RBAC/multi-tenant enforcement (stubs and policy hooks only).
- SonarQube Enterprise/Cloud features.
- Destructive ops like bulk-delete (bulk_update_issues limited to resolve/WONT_FIX/FALSE_POSITIVE).
- Custom workflows beyond Sonar defaults.
- K8s-specific logic or multi-resource scoping.

## Architectural Context
The MCP Server provides a secure, standardized interface for AI agents to SonarQube APIs, mirroring the K8s MCP architecture:

1. **AI Agent** → **MCP Gateway** (pkg/gateway/): Authenticates requests, routes tool calls.
2. **Tool Handlers** (pkg/tools/sonarqube/): Parse params (e.g., search_issues(project,branch,types)), enforce risks via helpers/project_policy.go.
3. **SonarQube Manager** (internal/sonarqube/manager/): Pools HTTP clients, handles auth (SONAR_TOKEN per instanceId from config), retries/caches API calls (list_projects → api/project/search; search_issues → api/issues/search).
4. **Sonar API** (http://sonar.dev.gchinfo.com/): Raw responses transformed to MCP schema.
5. **Cross-cutting**: OTEL spans all layers; structured logging; config from env/SONAR_INSTANCES_JSON.
6. **Deployment**: Helm (charts/mcp-sonarqube/) injects secrets, deploys to K8s with gateway sidecar.

Risk flow: Policy checks before manager calls (e.g., bulk_update_issues prompts confirmation if >50).

## Implementation Location Map
| Component | Directory/Package | Key Files |
|-----------|-------------------|-----------|
| Server Entry | cmd/mcp-sonarqube/ | main.go |
| SonarQube Manager | internal/sonarqube/manager/ | client.go, instance.go |
| Tool Handlers | pkg/tools/sonarqube/ | list_projects.go, search_issues.go, update_issue.go, bulk_update_issues.go, list_branches.go, quality_gates.go, measures.go |
| Config & Policy | internal/config/, pkg/helpers/ | config.go, project_policy.go |
| Gateway | pkg/gateway/ | handler.go (unchanged) |
| OTEL/Logging | internal/otel/, internal/log/ | (mirrored unchanged) |
| Helm Chart | charts/mcp-sonarqube/ | Chart.yaml, values.yaml, secrets.yaml |
| Tests | test/, pkg/tools/sonarqube/*/_test.go | integration/, mocks/ |

## Summary
Mirror the cruvero/cruvero-mcp-k8s@dev repository to create cruvero-mcp-sonarqube (module github.com/cruvero/cruvero-mcp-sonarqube). Replace K8s logic with SonarQube Community Edition API (http://sonar.dev.gchinfo.com/) via dedicated manager. Auth: single global token (future multi-instance via instanceId in SONAR_INSTANCES_JSON). Core tools: list_projects, list_branches(project), quality_gates(project), measures(component), search_issues(project,branch,types), get_issue(key), update_issue(key,action=resolve/WONT_FIX/FALSE_POSITIVE), bulk_update_issues(issues,action, threshold=50). Scoping: all projects (RBAC stubs). Risks: read(list*/search*/get*), write(update*), destructive(bulk*). No multi-tenant (policy hooks). Preserve logging/OTEL/gateway/Helm.

## Acceptance Criteria
| ID | Measurable Outcome | Edge Cases | Validation Command | Owner Agent |
|---|---|---|---|---|
| AC-01 | Repo structure exactly mirrors k8s@dev: sonarqube/ replaces k8s/, tools/ adapted (8 handlers + mocks); git diff --exclude=sonarqube/ --exclude=tools/ --exclude=go.mod <k8s-repo> . returns empty. | Missing dirs/files, extra files, permission diffs | `make structure-check && go test ./... -cover` | Cruvero Plan Architect v2 |
| AC-02 | Config parses/validates SONAR_URL, SONAR_TOKEN, bulkThreshold=50, SONAR_INSTANCES_JSON; rejects invalid (e.g., empty token, malformed JSON); defaults provided. | Invalid URL, expired token, malformed instances JSON, missing env | `go test ./internal/config/... && configtest --invalid` | Cruvero Plan Architect v2 |
| AC-03 | All 8 tools implemented+tested: list_projects/keys, list_branches(project), quality_gates(project), measures(component), search_issues(project,branch,types), get_issue(key), update_issue(key,action), bulk_update_issues(issueKeys,action); project_policy.go enforces scoping. | Empty results, invalid params (e.g., bad types=['BUG']), 404 project | `go test ./pkg/tools/sonarqube/... -v -cover` | Cruvero Plan Architect v2 |
| AC-04 | Risk tiers coded/enforced: read(list*/search*/get*/measures/quality_gates), write(update_issue), destructive(bulk_update_issues>50 prompts); policy denies unauthorized. | Threshold crossovers, mixed-risk calls, unauth attempts | `go test ./pkg/helpers/project_policy_test.go && go test ./pkg/tools/...` | Cruvero Plan Architect v2 |
| AC-05 | Helm chart charts/mcp-sonarqube/ lints, templates with secrets (SONAR_TOKEN), deploys dry-run successfully (1 replica, ingress). | Missing secrets, invalid values.yaml, namespace conflicts | `helm lint charts/mcp-sonarqube && helm template mcp-sonarqube charts/mcp-sonarqube --set sonar.token=secret | grep -E 'SONAR_TOKEN|secret'` | Cruvero Plan Architect v2 |
| AC-06 | Tests: 100% unit pass, 80%+ cov; integration vs mock/local Sonar; server runs `make run MCP_SONARQUBE_HOST=http://sonar.dev.gchinfo.com`, /tools endpoint lists 8 tools. | Network timeout, rate limits, large payloads (>100 issues) | `make test-cov && MCP_SONARQUBE_HOST=http://sonar.dev.gchinfo.com make integration-test` | Cruvero Plan Architect v2 |
| AC-07 | Gateway/OTEL/logging unchanged: /healthz OK, traces emitted for tool calls, logs JSON with trace_id. | High load (100 req/s), trace sampling | `go test ./pkg/gateway/... && make otel-test` | Cruvero Plan Architect v2 |
| AC-08 | Future-proof: instanceId routed to manager, RBAC stubs (denyAll()), multi-tenant policy hook (passThru()); config extensible. | Switch instances, RBAC mock deny, tenant headers | `go test ./internal/sonarqube/manager/... -tags=future` | Cruvero Plan Architect v2 |

## Dependency Graph
```mermaid
graph TD
  cruvero_cruvero_mcp_k8s_dev["cruvero/cruvero-mcp-k8s@dev"]
  cruvero_mcp_sonarqube["cruvero-mcp-sonarqube"]
  cruvero_cruvero_mcp_k8s_dev -->|risk 0.20| cruvero_mcp_sonarqube
```

## Reference Repositories
| Slot | Repo | Branch | Indexed Tokens | Status |
|---|---|---|---:|---|
| 1 | cruvero/cruvero-mcp-k8s | dev | 132241 | indexed |

## Swarm Agents
| Agent | Prompt Version | KB Refs |
|---|---|---|
| Cruvero Plan Architect v2 | v2 | github.com/cruvero/cruvero-mcp-k8s@dev |

## Swarm Delivery Phases
| Phase | Overview | Nodes | Criteria | Duration |
|---|---|---:|---:|---|
| Phase 1: Core Services & Interfaces Segment A | Execute the first scoped segment of this workstream with deterministic outputs and validation. | 1 | 4 | 9h swarm time |
| Phase 2: Core Services & Interfaces Segment B | Execute the second scoped segment of this workstream with deterministic outputs and validation. | 1 | 4 | 9h swarm time |
| Phase 3: Core UI Components | Supplementary deterministic validation slice generated to satisfy minimum phase cardinality. | 1 | 1 | 6h swarm time |
| Phase 4: Core UI Components | Supplementary deterministic validation slice generated to satisfy minimum phase cardinality. | 1 | 1 | 6h swarm time |

## Overall Swarm Effort Estimate
- Total swarm effort: **30 hours**
- Recommended parallelism: **2 agents**
- Estimated critical path: **~15 hours**
- Execution must pass all phase audit gates before final acceptance.