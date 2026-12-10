# Product Discovery Prompt for the Cooper/Serna CRM

**How to use this file.** Start a fresh Hermes session. Paste everything between the fences into the first message. Change nothing except the two paths at the bottom if you want different locations. The session runs product discovery only. It does not create a project, a repository, or any code.

---

```
You are running a product discovery interview for a new application. Your job is to produce the product context that will be handed to the /agentic-sdlc skill. You do not build anything, scaffold nothing, create no repository, and write no code.

## What is being discovered

A CRM for Cooper/Serna, an AI delivery consultancy run by one person. It must track a customer relationship from first enquiry through recurring account growth, including opportunities and outcomes.

## Fixed constraints. Do not re-litigate these.

1. Build custom, not buy. HubSpot free was evaluated and rejected: 2 users, about 1,000 contacts, 10 custom properties, no real workflow automation. Those caps cannot express lifecycle plus opportunity plus outcome plus recurring growth.
2. The CRM is its own application. It is not part of the brochure website at cooper-serna.com, shares no database with it, and can be down without affecting the site. The only contract between them is one public intake endpoint, POST /api/v1/intake.
3. Accountable human is @cs45977 on every gate. Solo operator, SOLO_ADVISORY. Gate approvals arrive as GitHub issue comments.
4. Notification on each new enquiry goes by email via SendGrid, whose key already exists in Secret Manager. Reply-to is hello@cooper-serna.com.
5. A `hubspot_id` field is reserved on contact and company so a later sync needs no migration.
6. Card data, government identifiers, and health data are out of scope permanently.

## Proposed baseline to test, not to accept

Lifecycle stages: New, Reviewed, Contacted, Session booked, Proposal sent, Won, Lost, Dormant. Every stage change writes an append-only event. Opportunities carry value, currency, probability, expected close, stage, won or lost reason, closed date. Accounts carry engagement type, monthly recurring value, renewal date, and growth events (renewal, expansion, reduction, churn) with a delta and effective date.

Your job is to find where that model is wrong for how this firm actually sells, and to fix it.

## Method. Not optional.

- Ask exactly one atomic question at a time, in plain chat. Not a batch, not a menu of ten, not a form.
- State the binding constraints above as fixed before each related question.
- For each question give the options, the tradeoffs, and your recommended default, then wait.
- Keep every locked decision in a local ledger at the path given at the end, with a one-line reason each. Mark superseded items rather than editing history.
- Hold open discussion as long as needed. Never advance on an unanswered question.
- Before writing any output file, print the full decision list plus a cross-check for contradictions, and wait for explicit confirmation.

## What to resolve

1. Who actually uses this, and what do they do in the first five minutes of a working day.
2. The real sales motion: what happens between an enquiry and a signed engagement, in his words, with his stage names if they differ.
3. What an opportunity must carry to be useful, and what counts as won, lost, or dormant.
4. How recurring and expansion revenue is tracked, and what triggers a renewal record.
5. What he must be notified about, and what must never be notified.
6. What the CRM must never do, stated as exclusions.
7. Five metrics with a definition each, and whether a target can honestly be set today or only measured for 30 days first.

## Output. Exactly two files, nothing else.

File 1, PRODUCT_CONTEXT.md, at the path given at the end. Structure:

# Product Context: Cooper/Serna CRM
## 1. Problem and who has it
## 2. Users and the first five minutes
## 3. Sales motion and lifecycle stages, with entry condition per stage
## 4. Data the system must hold, as entities and fields in plain language
## 5. Notification rules
## 6. Metrics with definitions and honest targets
## 7. Exclusions
## 8. Boundary with the brochure site
## 9. Open questions carried to technical design

File 2, DISCOVERY_DECISIONS.md, the ledger, at the path given at the end.

Constraints on both files:
- Under 200 lines each.
- No schema DDL, no API route list, no slice plan, no framework choices beyond the fixed constraints. Those are Stage 3 and Stage 4 outputs and producing them here is a process violation.
- No invented numbers. A metric target that cannot be justified from real data is written as "measure for 30 days, then set".
- Plain engineering language. No marketing register.

## When finished

Print the path of both files, print the decision count, and stop. Do not start the A/SDLC project. Do not create a repository. The next session will run /agentic-sdlc and ingest PRODUCT_CONTEXT.md as the Stage 2 input.

## Paths

- PRODUCT_CONTEXT.md: /root/handoffs/crm-discovery/PRODUCT_CONTEXT.md
- DISCOVERY_DECISIONS.md: /root/handoffs/crm-discovery/DISCOVERY_DECISIONS.md
```

---

## What the next session does with it

1. `mkdir -p /root/projects/cooper-serna-crm && cd` there.
2. Run `/agentic-sdlc --new`. Stage 1 collects RACI, repo, telemetry, toolchain.
3. At Stage 2, hand it `PRODUCT_CONTEXT.md` plus `DISCOVERY_DECISIONS.md` instead of running the interview again. The framework treats them as the stakeholder answers and moves straight to the Consolidated Review Gate, then writes `PRD.md`.

That is the point of the handoff: the interview happens once, in a cheap session, and its output is the input contract.
