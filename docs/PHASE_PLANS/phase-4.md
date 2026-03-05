# Phase 4: Core UI Components

## Overview
Implement risk classification for SonarQube tools to enable safe UI interactions, mirroring structure from cruvero/cruvero-mcp-k8s@dev (dependency edge risk: 0.2). Why Now: Risk tiers must precede UI development and later phases like RBAC/multi-tenant (acceptance criteria #4), preventing unsafe exposure of write/destructive endpoints (e.g., bulk_update_issues) before integration testing and Helm deployment.

Exit criteria checklist:
- [ ] helpers/project_policy.go defines `RiskTier` enum (Read, Write, Destructive) and `ClassifyTool` function returning tier per tool/action.
- [ ] All tools annotated: `list_projects/list_branches/quality_gates/measures/search_issues` = Read; `update_issue` = Write; `bulk_update_issues` = Destructive.
- [ ] UI mocks in `ui/components/ToolCard.tsx` display tier badges (if present) or backend handlers in `sonarqube/manager/handler.go` enforce tiers.
- [ ] 100% test coverage: `go test -cover ./helpers/... ./sonarqube/tools/...`.
- [ ] No regressions: full repo `go test ./... && go vet ./...` passes.
- [ ] Evidence: commit with risk matrix updates in `docs/AUDIT/risk-matrix.md`.

## Detailed Task List
| Task ID | Task | Owner/Agent | Depends On | Deliverable | Validation Command |
|---|---|---|---|---|---|
| P4-T01 | Implement risk classification in `helpers/project_policy.go`: add `type RiskTier string` consts (`RiskRead`, `RiskWrite`, `RiskDestructive`); `func ClassifyTool(tool string, action string) RiskTier`; annotate tools in `sonarqube/tools/*.go` (e.g., `search_issues` returns `RiskRead`); enforce in `sonarqube/manager/handler.go` via middleware; add UI display logic if `ui/` exists mirroring k8s repo. Update `docs/AUDIT/risk-matrix.md`. | Cruvero Plan Architect v2 | phase-3 audit pass, cruvero/cruvero-mcp-k8s@dev (risk: 0.2) | `helpers/project_policy.go`, `helpers/project_policy_test.go` (unit tests for ClassifyTool), tool annotations, handler middleware, updated risk-matrix.md | `go test ./helpers/... ./sonarqube/tools/... ./sonarqube/manager/... -cover -v && go vet ./... && grep -r "RiskTier" sonarqube/tools/` |

## Phase-Specific Prompt
```text
You are executing Phase 4: Core UI Components for cruvero-mcp-sonarqube MCP server.
Overview: Implement risk classification (read/list/search, write/update/assign, destructive/bulk) in helpers/project_policy.go and sonarqube/ handlers, enabling safe UI tooling mirroring cruvero-mcp-k8s@dev.
Scope nodes: risk-classification-ui
Required reading: docs/PLAN.md, docs/AUDIT/risk-matrix.md, docs/WORK_NOTES/memory-palace.md, cruvero/cruvero-mcp-k8s@dev/tree/dev/helpers/project_policy.go.
Output only phase-scoped changes with validation evidence (go test output, file diffs) and explicit assumptions.
Record every key decision in UTC under WORK_NOTES.
```

## Phase-Specific Audit Prompt
```text
Audit Phase 4: Core UI Components against acceptance criteria #4 (risk classification), risk controls in helpers/project_policy.go, and deterministic behavior across tools (list_projects=Read, bulk_update_issues=Destructive).
Return findings ordered by severity with explicit pass/fail gate decision and required remediations (e.g., missing ClassifyTool test).
Verify dependency alignment with cruvero/cruvero-mcp-k8s@dev (risk: 0.2).
```

## Risks / Gates
| Risk | Trigger | Gate | Mitigation | Success Criteria |
|---|---|---|---|---|
| Dependency mismatch | handler middleware ignores risk tiers or mismatches k8s structure | phase-audit-4 | reconcile helpers/project_policy.go with cruvero-mcp-k8s@dev and retest tools | `go test ./...` passes 100%; `curl -H "Authorization: Bearer $TOKEN" $SONAR_URL/api/tools/list_projects` returns Read tier |
| Scope drift | non-phase changes (e.g., new tools) appear in sonarqube/ | phase-audit-4 | update PLAN.md + re-scope before proceeding | git diff shows only helpers/project_policy.go, sonarqube/tools/*.go, sonarqube/manager/handler.go changes |
| Quality regression | ClassifyTool returns wrong tier (e.g., bulk_update_issues=Read) | release quality gate | patch tests in project_policy_test.go and rerun | `go test -cover ./helpers/...` >=95%; `go vet ./...` clean; risk-matrix.md matches code |

## Estimated Swarm Duration
- 6h swarm time