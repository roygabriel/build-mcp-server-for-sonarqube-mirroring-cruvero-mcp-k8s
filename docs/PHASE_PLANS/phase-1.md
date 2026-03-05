# Phase 1: Core Services & Interfaces Segment A

## Overview
Execute the first scoped segment of this workstream with deterministic outputs and validation. Mirrors cruvero/cruvero-mcp-k8s@dev repository structure (dependency edge: cruvero/cruvero-mcp-k8s@dev → cruvero-mcp-sonarqube, risk: 0.2) to create module github.com/cruvero/cruvero-mcp-sonarqube, replacing K8s with SonarQube Community Edition API integration (http://sonar.dev.gchinfo.com/).

## Why Now
This phase establishes the foundational repository structure, SonarQube manager/client, core tools/handlers, and Helm chart deployment, which must precede later phases for multi-instance support (SONAR_INSTANCES_JSON), RBAC/project scoping, risk tier enforcement (read/write/destructive), and gateway/OTEL extensions. Early mirroring of cruvero-mcp-k8s@dev (risk 0.2) ensures consistent interfaces, config (SONAR_URL, SONAR_TOKEN, bulkThreshold=50), logging, and single global token auth, preventing integration debt and enabling deterministic tool testing before advanced features.

## Detailed Task List
| Task ID | Task | Owner/Agent | Depends On | Deliverable | Validation Command |
|---|---|---|---|---|---|
| P1-T01 | Mirror repo structure from cruvero/cruvero-mcp-k8s@dev: init go.mod (module github.com/cruvero/cruvero-mcp-sonarqube); create internal/sonarqube/manager.go (type Client struct {http.Client; URL, Token string}; func NewClient(cfg config.Config) *Client); copy/adapt internal/config/config.go (SONAR_URL, SONAR_TOKEN, BulkThreshold int=50, SONAR_INSTANCES_JSON []Instance); create pkg/tools/sonarqube/__init__.go; update Makefile, go.mod, .golangci.yml to match k8s. | Cruvero Plan Architect v2 | none | implementation + evidence (git diff origin/main --name-only \| grep -E 'sonarqube|config') | `go mod tidy && go vet ./internal/sonarqube ./internal/config && tree internal/sonarqube/` |
| P1-T02 | Implement tools/handlers: pkg/tools/sonarqube/list_projects.go (func ListProjects(ctx context.Context, c *sonarqube.Client) ([]string, error)); list_branches.go (func ListBranches(ctx, c *Client, project string) ([]string, error)); quality_gates.go (func QualityGates(ctx, c *Client) ([]QualityGate, error)); measures.go (func Measures(ctx, c *Client, component, metricKeys string) (Measures, error)); search_issues.go (func SearchIssues(ctx, c *Client, project, branch string, types []string) ([]Issue, error)); get_issue.go (func GetIssue(ctx, c *Client, key string) (*Issue, error)); update_issue.go (func UpdateIssue(ctx, c *Client, key, action string) error {actions: resolve_as/WONT_FIX/FALSE_POSITIVE}); bulk_update_issues.go (func BulkUpdateIssues(ctx, c *Client, updates []BulkUpdate) error {if len(updates)>50 {use bulk API}}); create internal/handlers/project_policy.go (func CheckProjectPolicy(project string) error; default: allow all); register handlers in internal/handlers/tools.go (mcp.AddTool("list_projects", sonarqube.ListProjectsHandler)). | Cruvero Plan Architect v2 | P1-T01 | implementation + evidence (ls pkg/tools/sonarqube/*.go \| wc -l == 8) | `go test ./pkg/tools/sonarqube/... ./internal/handlers/... -race -v -cover` |
| P1-T03 | Create Helm chart charts/mcp-sonarqube/: Chart.yaml, values.yaml (sonar.url, sonar.instancesJson, bulkThreshold=50); templates/secrets.yaml (sonarToken from secret); templates/deployment.yaml (envFrom secretRef sonar-token, volumeMounts); templates/service.yaml; _helpers.tpl. | Cruvero Plan Architect v2 | P1-T01 | implementation + evidence | `helm lint charts/mcp-sonarqube/ && helm template mcp-sonarqube charts/mcp-sonarqube/ --set-string sonar.token=dummy --debug \| grep -q SONAR_TOKEN` |
| P1-T04 | Copy internal/gateway/, internal/otel/, internal/logging/ from cruvero-mcp-k8s@dev unchanged; ensure cmd/mcp-server/main.go registers sonarqube tools, config loads SONAR_*, OTEL exporter, gateway mux includes /tools/sonarqube paths. | Cruvero Plan Architect v2 | P1-T01 | implementation + evidence (git show cruvero/cruvero-mcp-k8s@dev:internal/gateway \| diff - internal/gateway/) | `go test ./internal/gateway ./internal/otel ./internal/logging -race && go run cmd/mcp-server/main.go --help \| grep -q SONAR` |

## Phase-Specific Prompt
```text
You are executing Phase 1: Core Services & Interfaces Segment A.
Overview: Execute the first scoped segment of this workstream with deterministic outputs and validation.
Scope nodes: cruvero-mcp-sonarqube
Required reading: docs/PLAN.md, docs/AUDIT/risk-matrix.md, docs/WORK_NOTES/memory-palace.md.
Output only phase-scoped changes with validation evidence (e.g., go test output, helm template snippets) and explicit assumptions (e.g., Sonar API base /api/v2).
Record every key decision in UTC under WORK_NOTES (e.g., "2024-01-01T12:00Z: Used single SONAR_TOKEN for global auth per future multi-instance").
```

## Phase-Specific Audit Prompt
```text
Audit Phase 1: Core Services & Interfaces Segment A against acceptance criteria 1-4, risk controls (read/write/destructive tiers in project_policy.go), and deterministic behavior (no external deps beyond Sonar API).
Return findings ordered by severity with explicit pass/fail gate decision and required remediations (e.g., "FAIL: missing bulk_threshold=50 in config.go; remediate: add field").
Verify dependency edge cruvero-mcp-k8s@dev → cruvero-mcp-sonarqube (risk 0.2) via structure parity.
```

## Exit Criteria Checklist
- [ ] All Detailed Task List validation commands pass without errors
- [ ] Full suite: `go test ./... -race -coverprofile=coverage.out && go tool cover -func=coverage.out \| awk '/total:/ {print $3}' \| cut -d'%' -f1 \| xargs test {} -ge 75`
- [ ] Linting clean: `golangci-lint run ./...`
- [ ] Structure parity: `find . -name '*.go' \| grep sonarqube \| wc -l >= 15 && ls pkg/tools/sonarqube/ \| grep -E 'list_|search_|update_|bulk_' \| wc -l == 8`
- [ ] Config parsable: `go run internal/config/config.go --help \| grep -E 'SONAR_URL|SONAR_TOKEN|bulkThreshold|SONAR_INSTANCES_JSON'`
- [ ] Helm dry-run deploys: `helm install mcp-sonarqube-dry charts/mcp-sonarqube/ --dry-run --debug --set-string sonar.token=dummy` exits 0
- [ ] Acceptance criteria 1-4 met (repo mirror, tools impl, Helm secrets, gateway/OTEL unchanged)
- [ ] Risks gated: phase-audit-1 passes

## Risks / Gates
| Risk | Trigger | Gate | Mitigation | Success Criteria |
|---|---|---|---|---|
| Dependency mismatch | go mod tidy fails or API client init errors | phase-audit-1 | reconcile cruvero-mcp-k8s@dev contracts (e.g., config pkg) and retest Sonar API calls | all phase validation commands pass; `go test ./internal/sonarqube/manager_test.go` mocks Sonar responses |
| Scope drift | files outside internal/sonarqube/, pkg/tools/sonarqube/, charts/mcp-sonarqube/ | phase-audit-1 | revert non-phase changes, update PLAN.md + re-scope | `git diff --name-only \| grep -v -E 'sonarqube|tools|mcp-sonarqube' \| wc -l == 0` |
| Quality regression | test coverage <75%, race detected, vet/lint fails | release quality gate | patch handlers/project_policy.go and rerun full checks incl. golangci-lint | clean quality signal: `go vet ./... && golangci-lint run` |

## Estimated Swarm Duration
- 9h swarm time