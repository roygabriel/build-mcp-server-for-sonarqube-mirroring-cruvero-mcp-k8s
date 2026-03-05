# Phase 3: Core UI Components

## Overview
Implement core SonarQube tools with API handlers to enable UI components for issue search, updates, and metrics visualization. **Why Now**: This phase delivers essential backend handlers (list_projects, list_branches, quality_gates, measures, search_issues, update_issue, bulk_update_issues) required by subsequent UI phases for dynamic data fetching and mutations; preceding phases established repo mirroring from cruvero/cruvero-mcp-k8s@dev (dependency edge risk: 0.2), ensuring structural compatibility before tool-specific adaptations. Supplementary deterministic validation slice generated to satisfy minimum phase cardinality.

## Detailed Task List
| Task ID | Task | Owner/Agent | Depends On | Deliverable | Validation Command |
|---|---|---|---|---|---|
| P3-T01 | All tools implemented with handlers in `internal/sonarqube/tools/` package: `search_issues.go` (func `SearchIssuesHandler(ctx context.Context, project, branch string, types []string) (*SearchIssuesResponse, error)` using sonarapi.SearchIssues), `update_issue.go` (func `UpdateIssueHandler(ctx context.Context, issueKey, action string) (*UpdateIssueResponse, error)` for resolve/WONT_FIX/FALSE_POSITIVE), `bulk_update_issues.go` (func `BulkUpdateIssuesHandler(ctx context.Context, issueKeys []string, action string) error` with >50 threshold check), `list_projects.go` (func `ListProjectsHandler(ctx context.Context) (*ListProjectsResponse, error)`), `list_branches.go` (func `ListBranchesHandler(ctx context.Context, project string) (*ListBranchesResponse, error)`), `quality_gates.go` (func `QualityGatesHandler(ctx context.Context, project string) (*QualityGatesResponse, error)`), `measures.go` (func `MeasuresHandler(ctx context.Context, project, branch string, metrics []string) (*MeasuresResponse, error)`); plus `internal/sonarqube/helpers/project_policy.go` (func `EnforceProjectPolicy(ctx context.Context, project string) error` for all-projects scoping and future RBAC). Authenticate via single global `SONAR_TOKEN` from config (`config.SONAR_URL`, `config.SONAR_TOKEN`, `config.bulkThreshold=50`, `config.SONAR_INSTANCES_JSON`). Classify risks: read (list/search), write (update), destructive (bulk). | Cruvero Plan Architect v2 | phase-2 audit pass, cruvero/cruvero-mcp-k8s@dev (risk: 0.2) | implementation + evidence | `go test ./internal/sonarqube/tools/... -v -coverprofile=coverage.out && go vet ./internal/sonarqube/tools/... && go fmt ./internal/sonarqube/tools/... && curl -H "Authorization: Bearer $SONAR_TOKEN" $SONAR_URL/api/projects/search | jq .` |

## Phase-Specific Prompt
```text
You are executing Phase 3: Core UI Components.
Overview: Implement core SonarQube tools with handlers to support UI data flows, mirroring cruvero-mcp-k8s structure.
Scope nodes: tools-implementation-sonarqube
Required reading: docs/PLAN.md, docs/AUDIT/risk-matrix.md, docs/WORK_NOTES/memory-palace.md.
Output only phase-scoped changes with validation evidence and explicit assumptions.
Record every key decision in UTC under WORK_NOTES.
```

## Phase-Specific Audit Prompt
```text
Audit Phase 3: Core UI Components against acceptance criteria (tools implemented with handlers + helpers/project_policy.go), risk controls (read/write/destructive tiers), and deterministic behavior.
Return findings ordered by severity with explicit pass/fail gate decision and required remediations.
```

## Risks / Gates
| Risk | Trigger | Gate | Mitigation | Success Criteria |
|---|---|---|---|---|
| Dependency mismatch | integration check fails | phase-audit-3 | reconcile contracts and retest | all phase validation commands pass |
| Scope drift | non-phase changes appear | phase-audit-3 | update PLAN + re-scope before proceeding | only phase-scoped deliverables remain |
| Quality regression | validation gate fails | release quality gate | patch and rerun full checks | clean quality signal |

## Estimated Swarm Duration
- 6h swarm time

## Exit Criteria Checklist
- [ ] All tool handlers implemented and unit tests pass: `go test ./internal/sonarqube/tools/... -cover` (coverage >80%)
- [ ] Static analysis clean: `go vet ./internal/sonarqube/... && golangci-lint run ./internal/sonarqube/tools/`
- [ ] Risk classification verified: read/write/destructive ops logged distinctly in `internal/sonarqube/tools/`
- [ ] Config integration tested: mock SonarQube API responds to `curl -X POST http://localhost:8080/tools/search_issues?project=myproj`
- [ ] project_policy.go enforces all-projects scoping: unit test asserts no-op for current, stub for RBAC
- [ ] Phase audit passes: no high/medium severity findings per Phase-Specific Audit Prompt