# Organizational Development Standards (`org-standards.md`)

<!-- PORTABLE TEMPLATE v1.0. Fill every {{PLACEHOLDER}}. Delete any section that genuinely does not apply and say why in the amendment log. Keep the whole file at or under 120 lines. -->

- **Project:** {{PROJECT_NAME}}
- **Workspace:** {{WORKSPACE_PATH}}
- **Repository:** {{OWNER}}/{{REPO}} ({{VISIBILITY}})
- **Version:** 1.0
- **Accountable human:** {{GITHUB_HANDLE}} ({{ENFORCEMENT_POLICY}})
- **Applies to:** Stages 1 to 8, every agent, every slice, every review
- **Supremacy:** if a future decision conflicts with this file, this file wins until deliberately versioned

## 1. Boundary

1.1 This repository is one application: {{APPLICATION_PURPOSE}}.
1.2 It is not part of {{RELATED_SYSTEMS}}. It shares no database, no credentials, no deploy pipeline, and no process manager with them.
1.3 The only contracts with other systems are: {{EXTERNAL_CONTRACTS}}. Each is pinned in `SPEC.md` and owned by exactly one side.
1.4 This repository must never store {{FORBIDDEN_DATA}}.

## 2. Mandatory Reference Architecture and Tech Stack

2.1 Runtime: {{LANGUAGE_AND_VERSION}} on {{COMPUTE}} in {{REGION}}. Data: {{DATABASE}}. Files: {{STORAGE}}. Secrets: {{SECRET_MANAGER}}.
2.2 Approved dependencies: {{APPROVED_DEPS}}. Any other dependency needs a `SPEC.md` amendment first.
2.3 No CSS framework. No JavaScript framework. Server-rendered HTML only. UI tokens come from `.okf/runbooks/ui-design-tokens.md`.
2.4 {{DATABASE}} is the system of record. Nothing that matters lives only in a log line or an email inbox.
2.5 Public surface is {{PUBLIC_SURFACE}}. Everything else is authenticated admin.
2.6 Deployed artifacts are pinned by digest or version. Never `latest`.
2.7 Model calls, if any: {{LLM_POLICY}}. If this application calls no model, say so here and set `app_uses_llm: false` in the telemetry config.

## 3. Security, Identity, Data Privacy and Mandated Scanners

3.1 Zero secrets in the repository. Every credential in {{SECRET_MANAGER}}, referenced by environment variable name. A credential in `.git/config` or in code is a defect, not a preference.
3.2 Authentication: {{AUTH_MODEL}}. Session cookie `HttpOnly`, `Secure`, `SameSite=Lax`, CSRF token on every mutation.
3.3 100 percent parameterized SQL. A concatenated query fails review.
3.4 PII is {{PII_FIELDS}}. All of it is redacted from logs and from every span before export.
3.5 Public unauthenticated endpoints carry: honeypot or equivalent, timestamp check, IP rate limit, payload size cap, schema validation. No client-supplied field is trusted.
3.6 Mandated Stage 6 gates, all three, all blocking: {{SAST_TOOL}}, {{SECRET_SCANNER}} with `--redact`, {{DEP_AUDITOR}} against `requirements.txt` or the lock file.
3.7 Agent-generated patches are untrusted proposals. Reviewed like a stranger's pull request, never auto-merged, never allowed to relax a test or a rule.
3.8 Compliance exclusions: {{COMPLIANCE_EXCLUSIONS}}. If that changes, this file is amended before code is written.

## 4. Code Quality, Slicing and Verification

4.1 One slice, one owner, one path glob, {{MAX_LOC}} lines of code or fewer, one test that fails without it.
4.2 `AGENTS.md` stays at or under 150 lines.
4.3 Coverage floor: {{UNIT_COVERAGE_PCT}} percent unit coverage on new code, {{TEST_RATIO_PCT}} percent test-to-code ratio across the repository.
4.4 Every route has three tests: success, validation failure, auth failure. {{EXTRA_ROUTE_TESTS}}
4.5 No dead code, no commented-out blocks, no TODO without a tracked item.
4.6 Migrations are forward-only and applied on boot. No manual SQL in production.
4.7 Tests are deterministic. A flaky test is a defect with an owner, not a rerun.

## 5. Observability, OpenTelemetry and FinOps

5.1 Every request emits one span. `service.name` is `{{SERVICE_NAME}}`.
5.2 Local sink `.sdlc/otel_traces.jsonl`, cloud sink {{TRACE_BACKEND}}, both driven by `.sdlc/telemetry_config.json`.
5.3 Structured JSON logs, one line per event, no PII.
5.4 Cost ceiling {{MONTHLY_CEILING_USD}} USD per month for this service. Any new paid service needs one line in `SPEC.md` with its monthly cost.
5.5 {{AUDIT_RULE}}. Audit tables are append-only.

## 6. UI and Brand Contracts

6.1 A hex value outside `.okf/runbooks/ui-design-tokens.md` is a bug.
6.2 Radius 0 except inputs at 2px. No shadows, glows, gradients, or pill buttons.
6.3 One accent per surface. Tunnel or Pine, never both. Amber is a highlighter only, never text, never a border.
6.4 Text contrast 4.5:1 minimum. Stone and Amber never carry text.
6.5 Fraunces for statements and headings, Source Serif 4 for reading copy, Inter for UI, tables, labels, captions, IBM Plex Mono for numbers and IDs. Never a serif in a table.
6.6 No justified text, no all-caps paragraphs, no underline except links.
6.7 Naming: Cooper/Serna for commerce, Christian Serna for long-form writing, Hive Idea only as legal entity. Never "Cooper Serna", "C/S", "Serna Consulting".
6.8 Copy rules: no em dashes, no semicolons in body prose, one claim per paragraph, proof before adjectives. Full list in `.okf/runbooks/brand-and-voice.md`.
6.9 Internal tools are not exempt. The owner uses them daily.

## 7. Runbooks and Regulatory Posture

7.1 `.okf/runbooks/INDEX.md` indexes every deep standard. Agents load a runbook only when the task needs it.
7.2 Current runbooks: `ui-design-tokens.md`, `brand-and-voice.md`.
7.3 Data residency: {{REGION}} in {{CLOUD_PROJECT}} only. No data leaves that boundary without an amendment.
7.4 Regulatory scope: {{REGULATORY_SCOPE}}.

## Amendment Log

- **v1.0:** initial version for {{PROJECT_NAME}}. Derived from the Cooper/Serna portable standards.

---

## Fill-in checklist

| Placeholder | Guidance |
| :--- | :--- |
| `{{PROJECT_NAME}}` | The application name, not the brand |
| `{{APPLICATION_PURPOSE}}` | One clause, what it does |
| `{{RELATED_SYSTEMS}}` | Any sibling app it must not merge with |
| `{{EXTERNAL_CONTRACTS}}` | Endpoints or files crossing a boundary, one side owns each |
| `{{FORBIDDEN_DATA}}` | What this app must never store |
| `{{LANGUAGE_AND_VERSION}}`, `{{COMPUTE}}`, `{{DATABASE}}`, `{{STORAGE}}` | Real choices, not aspirations |
| `{{APPROVED_DEPS}}` | Named libraries. A short list beats an open door |
| `{{AUTH_MODEL}}` | Who logs in and how many roles exist |
| `{{PII_FIELDS}}` | Enumerate them. "User data" is not a list |
| `{{SAST_TOOL}}`, `{{SECRET_SCANNER}}`, `{{DEP_AUDITOR}}` | Tools you will actually run, not the ones you admire |
| `{{MAX_LOC}}` | 300 unless the language argues otherwise |
| `{{UNIT_COVERAGE_PCT}}`, `{{TEST_RATIO_PCT}}` | 80 and 35 unless you have a reason |
| `{{MONTHLY_CEILING_USD}}` | A number you would defend on an invoice |
| `{{AUDIT_RULE}}` | What must be append-only in this app |
| `{{REGION}}`, `{{CLOUD_PROJECT}}` | Residency boundary |
| `{{ENFORCEMENT_POLICY}}` | `SOLO_ADVISORY` for one human, `TEAM_STRICT` for two or more |

## How to use it

1. Copy to the new project root as `org-standards.md`.
2. Fill the placeholders. Delete nothing silently: put a reason in the amendment log.
3. Keep it under 120 lines. If it grows past that, the excess belongs in `.okf/runbooks/`.
4. Change it only by amendment, with a version bump and a one-line reason. Version it like code.
