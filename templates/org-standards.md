# Engineering Standards

**Owner:** Cooper/Serna, Christian Serna (`@cs45977`), sole accountable human.
**Version:** 1.0, 2026-12-10.
**Scope:** every Cooper/Serna project, all eight A/SDLC stages, every agent and every slice.
**Authority:** this file outranks a project's own notes, a framework default, and an agent's good intentions. It loses only to a deliberate amendment (section 10).

## 1. Repositories and boundaries

1.1 One repository per deployable application. A repository may hold several processes of the same app. It never holds two unrelated apps.
1.2 Applications share no database, no credentials, no deploy pipeline, and no process manager. A second app is a second repository.
1.3 Every cross-app boundary is one pinned contract, named in `SPEC.md`, owned by exactly one side, versioned on change.
1.4 No application reads another application's source, rendered output, or database. Talk over the contract or do not talk.
1.5 An application that stops must not take an unrelated application with it. That is the test for whether the boundary is real.

## 2. Stack

2.1 Python 3.12 for services. FastAPI and Uvicorn for HTTP. Jinja2 for server-rendered HTML.
2.2 Postgres for anything with more than one user or more than one machine. SQLite only for single-user local tools, and the choice is stated in `SPEC.md`.
2.3 Google Cloud, `us-central1`, project `agent-pro-492820`, unless a project records a different region and reason.
2.4 Static output only, no SPA. Server-rendered HTML, no CSS framework, no JavaScript framework beyond small inline scripts that the page genuinely needs to function.
2.5 Dependencies are named in `SPEC.md`. Adding one mid-build requires an amendment to `SPEC.md` first.
2.6 Background work is a queue or a cron, never a `sleep` inside a request.
2.7 Deployed images are pinned by digest or explicit version. Never `latest`.

## 3. Security

3.1 Zero secrets in any repository. Credentials live in Secret Manager or an environment file excluded from version control. A credential in `.git/config`, in code, or in a commit is a defect, not a preference.
3.2 Authentication is explicit: who logs in, how many accounts, how many roles. Default is one admin identity and no roles beyond admin and read-only.
3.3 Sessions use `HttpOnly`, `Secure`, `SameSite=Lax` cookies with a CSRF token on every mutating request.
3.4 100 percent parameterized SQL. String-built queries fail review.
3.5 PII is a written list, not a category. Email, phone, name, company, and free-text messages are PII by default. All of it is redacted from logs and from telemetry spans before export.
3.6 Any unauthenticated endpoint carries a honeypot or equivalent, a timestamp check, an IP rate limit, a payload size cap, and schema validation. No client-supplied field is trusted.
3.7 Stage 6 runs three deterministic gates, all blocking: Opengrep SAST, gitleaks with `--redact`, and a dependency audit against the lock file. A missing tool degrades to LLM-only review and says so out loud.
3.8 Agent-generated patches are untrusted proposals. Reviewed like a stranger's pull request, never auto-merged, never permitted to relax a test or a rule to make themselves pass.
3.9 Card data, government identifiers, and health data are out of scope for every project. If one ever needs them, it is a deliberate amendment with a compliance review, not a feature branch.

## 4. Code quality and verification

4.1 One slice, one owner, one path glob, 300 lines of code or fewer, and one test that fails without it.
4.2 `AGENTS.md` stays at or under 150 lines. Guidance past that is an index, not a memory.
4.3 80 percent unit coverage on new code, and a 35 percent test-to-code ratio across the repository.
4.4 Every route has three tests: success, validation failure, auth failure. Unauthenticated routes add rate-limit and abuse tests.
4.5 Migrations are forward-only and applied on boot. No manual SQL against production.
4.6 Tests are deterministic. A flaky test is a defect with an owner, not a rerun.
4.7 No dead code, no commented-out blocks, no TODO without a tracked item.

## 5. Observability and cost

5.1 Every request emits one span with `service.name` set. Model calls add `gen_ai.*` attributes; everything else uses standard HTTP and DB attributes.
5.2 Traces go to a local JSONL file and, when cloud-hosted, to Cloud Trace. Both are driven by one configuration file, not by scattered settings.
5.3 Logs are structured JSON, one line per event, no PII.
5.4 Cost ceiling is 50 USD per month per service unless a project writes down a different number and why. A new paid service needs one line in `SPEC.md` with its monthly cost.
5.5 State that must survive an argument is append-only and auditable. Nothing that matters lives only in a log line or an inbox.

## 6. Interface and brand

6.1 One token file per project is the only place a hex value appears. A hex in a component is a bug.
6.2 Radius 0 except inputs at 2px. No shadows, glows, gradients, or pill buttons.
6.3 One accent per surface. Tunnel or Pine, never both. Amber is a highlighter, never text, never a border.
6.4 Text contrast 4.5:1 minimum. Stone and Amber never carry text.
6.5 Fraunces for statements and headings, Source Serif 4 for reading copy, Inter for UI, tables, labels, captions, IBM Plex Mono for numbers and IDs. Never a serif in a table.
6.6 No justified text, no all-caps paragraphs, no underline except links.
6.7 Naming: Cooper/Serna for commerce, Christian Serna for long-form writing, Hive Idea only as the legal entity. Never "Cooper Serna", "C/S", or "Serna Consulting".
6.8 Copy rules: no em dashes, no semicolons in body prose, one claim per paragraph, proof before adjectives.
6.9 Internal tools are not exempt. The owner uses them daily.

## 7. Data and reversibility

7.1 Deletes that cannot be undone require an explicit flag and a stated reason. Archive first.
7.2 Every database has a tested restore path. An untested backup is a hope.
7.3 User-visible data export exists for anything the owner would be angry to lose.

## 8. Operations

8.1 Every service has a health check and a written runbook covering start, stop, deploy, rollback, and the two most likely failures.
8.2 Rollback is one command. If it is not, deployment is not finished.
8.3 Self-hosted services run in Docker Compose with pinned image tags and a restart policy.
8.4 No service depends on the owner's laptop being awake.

## 9. Process

9.1 A stage exit is a signed receipt, not a conversation. Chat is not state.
9.2 Decisions are written to the project ledger when they are made, with a reason. A decision not written down will be re-litigated.
9.3 Artifacts are versioned like code. A change to a contract is a commit with a version bump and a one-line reason.
9.4 A gate signed by someone who did not read the artifact is worse than an unsigned gate, because it looks approved.

## 10. Amendments

10.1 Change this file only by adding an entry here, bumping the version, and stating the reason in one line.
10.2 A project may override a rule only by recording the override in that project's own copy, with the rule number, the replacement, and the reason. Silent divergence is a defect.

- **v1.0, 2026-12-10:** Initial firm-wide standard. Consolidates the rules proven on the Cooper/Serna site and CRM work.
