# Phase 2: Core Services & Interfaces Segment B

## Overview
Execute the second scoped segment of this workstream with deterministic outputs and validation. This phase mirrors the repository structure from the dependency edge cruvero/cruvero-mcp-k8s@dev → cruvero-mcp-sonarqube (risk: 0.2), replacing k8s/ with sonarqube/ and adapting tools/ for SonarQube APIs.

## Why Now
This phase establishes core SonarQube API integrations (pkg/sonarqube/client.go, pkg/tools/*), configurations (internal/config/config.go), and risk classifications (pkg/risk/classifier.go), which must precede later phases like Helm chart deployment (Phase 3), multi-tenant isolation (Phase 4), and RBAC enforcement. Without these stable interfaces, downstream phases risk integration failures and unclassified destructive operations.

## Detailed Task List
| Task ID | Task | Owner/Agent | Depends On | Deliverable | Validation Command |
|---|---|---|---|---|---|
| P2-T01 | Implement config in internal/config/config.go and cmd/mcp-sonarqube/main.go using viper: support SONAR_URL (default http://sonar.dev.gchinfo.com), SONAR_TOKEN (required secret), BulkThreshold=50 (int), SONAR_INSTANCES_JSON (string map[instanceId]struct{URL,Token}). Update pkg/sonarqube/client.go to inject config.Client from global config. | Cruvero Plan Architect v2 | phase-1 audit pass; cruvero/cruvero-mcp-k8s@dev mirror | internal/config/config.go, cmd/mcp-sonarqube/main.go, pkg/sonarqube/client.go + config_test.go | `go test -v ./internal/config ./cmd/mcp-sonarqube` |
| P2-T02 | Implement risk classification in pkg/risk/classifier.go: read tier (list_projects, list_branches, quality_gates, measures, search_issues), write tier (update_issue, bulk_update_issues if >bulkThreshold), destructive stub (bulk-delete). Tag tool handlers e.g. // @risk read. | Cruvero Plan Architect v2 | phase-1 audit pass | pkg/risk/classifier.go + classifier_test.go | `go test -v ./pkg/risk && go vet ./pkg/risk` |
| P2-T03 | Implement and test tools in pkg/tools/: list_projects(http.Client.Get("/api/projects/search")), list_branches(project), quality_gates, measures, search_issues(project,branch,types), get_issue(key), update_issue(key,action Resolve/WONT_FIX/FALSE_POSITIVE), bulk_update_issues(issues[]Issue,action). Add helpers/project_policy.go. Unit/integration tests; local run with MCP_SONARQUBE_HOST=http://sonar.dev.gchinfo.com SONAR_TOKEN=dummy. | Cruvero Plan Architect v2 | phase-1 audit pass | pkg/tools/*.go, helpers/project_policy.go + *_test.go in pkg/sonarqube pkg/tools test/integration/ | `go test -v -cover ./pkg/tools ./pkg/sonarqube ./test/integration && go tool cover -func=coverage.out \| grep total` |
| P2-T04 | Future-proof: add instanceId string param to all tools e.g. tools.SearchIssues(ctx, instanceId, project,...); stub RBAC in pkg/auth/rbac.go (CheckAccess(ctx, instanceId, action) bool); multi-tenant policy stub in helpers/project_policy.go (func AllowedProject(userId, instanceId, project string) bool). | Cruvero Plan Architect v2 | phase-1 audit pass | pkg/tools/* updated sigs, pkg/auth/rbac.go, helpers/project_policy.go + tests | `go test -v ./pkg/auth ./helpers && gofmt -l . \| grep -v '^$' \| wc -l \| test 0 = $(cat)` |

## Exit Criteria Checklist
- [ ] All validation commands pass with 100% success rate
- [ ] Code coverage >80% (`go test -cover ./pkg/... ./internal/...`)
- [ ] No linting errors (`go vet ./... && staticcheck ./...`)
- [ ] Acceptance criteria 1-4 met: repo mirrors k8s (sonarqube/ replaces k8s/), config supports vars, all tools implemented with handlers, risk classification defined
- [ ] Dependency edge cruvero/cruvero-mcp-k8s@dev → cruvero-mcp-sonarqube (risk: 0.2) reconciled (git diff --name-only origin/dev cruvero-mcp-k8s shows only sonarqube/tools adaptations)
- [ ] Local MCP server runs: `MCP_SONARQUBE_HOST=http://sonar.dev.gchinfo.com SONAR_TOKEN=... go run cmd/mcp-sonarqube/main.go` responds to /tools/list_projects (curl localhost:8080/tools/list_projects)

## Phase-Specific Prompt
```text
You are executing Phase 2: Core Services & Interfaces Segment B.
Overview: Execute the second scoped segment of this workstream with deterministic outputs and validation.
Scope nodes: cruvero/cruvero-mcp-k8s@dev
Required reading: docs/PLAN.md, docs/AUDIT/risk-matrix.md, docs/WORK_NOTES/memory-palace.md.
Output only phase-scoped changes with validation evidence and explicit assumptions. Implement exact files: internal/config/config.go, pkg/sonarqube/client.go, pkg/tools/*, pkg/risk/classifier.go, helpers/project_policy.go, pkg/auth/rbac.go. Record every key decision in UTC under WORK_NOTES.
```

## Phase-Specific Audit Prompt
```text
Audit Phase 2: Core Services & Interfaces Segment B against acceptance criteria, risk controls, and deterministic behavior. Verify dependency edge cruvero/cruvero-mcp-k8s@dev → cruvero-mcp-sonarqube (risk: 0.2). Check files: internal/config/config.go (SONAR_* vars), pkg/tools/* (all 8 tools), pkg/risk/classifier.go (tiers), helpers/project_policy.go.
Return findings ordered by severity with explicit pass/fail gate decision and required remediations.
```

## Risks / Gates
| Risk | Trigger | Gate | Mitigation | Success Criteria |
|---|---|---|---|---|
| Dependency mismatch | git diff shows unmapped k8s/ remnants or API contract fails | phase-audit-2 | reconcile cruvero/cruvero-mcp-k8s@dev mirror and retest pkg/tools | all phase validation commands pass; `git diff --name-only cruvero-mcp-k8s sonarqube/` limited to adaptations |
| Scope drift | files outside pkg/sonarqube pkg/tools internal/config pkg/risk pkg/auth helpers/project_policy | phase-audit-2 | update PLAN + re-scope before proceeding | only phase-scoped deliverables remain; `find . -name '*.go' \| grep -vE '(sonarqube|tools|config|risk|auth|project_policy)' \| wc -l` == 0 |
| Quality regression | test coverage <80% or vet fails | release quality gate | patch and rerun full checks incl. `go test -race ./...` | clean quality signal: coverage>80%, no race/vet errors |

## Estimated Swarm Duration
- 9h swarm time