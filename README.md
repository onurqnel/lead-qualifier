# Lead Qualifier

**An AI lead-intake pipeline that uses an LLM only where plain rules can't decide, and never emails a lead until a human approves.** It comes with a canary test that proves a rules change actually reached the running system.

**Stack:** n8n (self-hosted, Docker) · JavaScript · Gemini API with structured output · Attio API (CRM) · Brevo API (email). Every integration is a raw HTTP call, with no vendor SDKs or prebuilt nodes.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/diagram-pipeline-dark.png">
  <img src="docs/images/diagram-pipeline.png" alt="Flowchart: a lead is settled by deterministic rules or, when ambiguous, by a schema-checked LLM. The decision is saved to the CRM, and only a human approval releases the follow-up email. Failed CRM writes go to a dead letter.">
</picture>

## Highlights

- **Controlled LLM output.** The model has to answer in a fixed JSON schema, and the code checks the answer again. If the call fails, the output is invalid or the model is unsure, a person decides.
- **Human in the loop.** The follow-up email has exactly one trigger: a reviewer choosing *approve* on a password-protected form.
- **End-to-end testing.** A canary sends a test lead through the live form and checks what was written to the CRM.
- **Traceable decisions.** Every CRM record stores who decided (`rules`, `llm`, `llm_fallback` or `human`), why, and under which rules version.
- **Failure handling.** API calls in the pipeline retry, and a lead the CRM refuses is kept with the error. [Six real failures](docs/RUNBOOK.md#what-has-actually-broken) are written up in the runbook.

## The LLM step

Rules run first and cost nothing. Free-email addresses and very short messages are rejected, and companies of 100+ people in the target industries are accepted. Only what's left goes to the model, and every possible answer has a defined outcome:

| The model returns | Saved as | `decided_by` | What happens next |
| --- | --- | --- | --- |
| `qualified` and a reason | `qualified` | `llm` | Human approval |
| `not_qualified` and a reason | `not_qualified` | `llm` | Stays in the CRM, no email |
| `unclear` | `needs_review` | `llm_fallback` | Human approval, with the model's reason |
| Output that fails the schema check | `needs_review` | `llm_fallback` | Human approval |
| An error or an empty response | `needs_review` | `llm_fallback` | Human approval, with the provider's error |


## The canary: a green run can still be wrong

The rules live in [`rules.json`](rules.json), outside the workflow, and are fetched for every lead. Editing them and having them live are therefore two separate events, and a pipeline running old rules still finishes green. The canary tests for exactly that:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/diagram-canary-dark.png">
  <img src="docs/images/diagram-canary.png" alt="Sequence diagram: the canary reads the expected version from rules.json, submits a lead through the live form, waits 10 seconds, reads the CRM record back, and fails unless the run id and the rules version both match.">
</picture>

Here it catches a deliberately broken update. Every step before the final check is green, but `rules.json` says 1.0.0 and the live workflow wrote 0.9.0:

![The canary failing at its last step with the message: rules.json says 1.0.0, live workflow wrote 0.9.0, the update did not arrive](docs/images/propagation-failed.png)

The canary's own message is shorter than the 20-character minimum, so the rules reject it. It travels all the way to the CRM without emailing a reviewer.

<details>
<summary>The same test passing (local run, with a stand-in for Attio)</summary>

![The canary with all six nodes green](docs/images/propagation-passed.png)

</details>

## See it run

### 1. A clear lead, approved

The rules accept the lead without a model call. The run then waits at *Human Approval* until someone decides.

| The lead comes in | A person decides |
| --- | --- |
| <img src="docs/images/intake-form.png" alt="Intake form filled in by a fictional lead from a 140-person agency" width="300"> | <img src="docs/images/approval-form.png" alt="Approval form showing the lead, the reason it qualified, and an approve or reject choice" width="400"> |

After approval, the follow-up is sent and the decision is written back to the CRM (click to enlarge):

![Workflow run for an approved lead: green from the form to the follow-up email, with the LLM branch unused](docs/images/chain-approved.png)

### 2. An ambiguous lead, rejected

The rules can't settle it, so it goes to the model. The model answers `unclear`, so a person decides. They reject it: the CRM is updated and no email is sent.

![Workflow run for an ambiguous lead: it passes through the LLM and human approval, and the follow-up email branch stays unused](docs/images/llm-needs-review.png)

### 3. A lead the CRM refuses

Every node that ran is green, yet the lead never reached the CRM. The dead letter keeps the whole lead and the CRM's error, so the lead can be recovered.

![The CRM write failing and sending the lead to Dead Letter while every node that ran stays green](docs/images/dead-letter.png)

<img src="docs/images/dead-letter-record.png" alt="Dead letter record with the full lead, its status, the rules version and the CRM's 404 error" width="560">

## Run it yourself

You need Docker and accounts for Attio, Brevo and Google AI (Gemini). No keys are stored in this repo.

1. Start n8n: `docker run -it --rm -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n`
2. Import both files from [`workflows/`](workflows/).
3. Create the credentials the HTTP nodes use: header auth with your own API keys for Attio, Brevo and Gemini, and basic auth for the approval form.
4. In Attio, add these attributes to the *People* object. If one is missing, Attio rejects the write and the lead goes to the dead letter.
   - `lead_status`: select, with the options `qualified`, `not_qualified` and `needs_review`
   - `qualification_reason`, `rules_version`, `decided_by`, `source`: text
5. In the code nodes, replace `leads@example.com` (your verified Brevo sender), `reviewer@example.com` (who approves leads) and the sender name in *Build Followup Email*.
6. Point *Fetch Rules* (pipeline) and *Read Expected Version* (canary) at the raw URL of your own `rules.json`.
7. Set the form URL in the canary's *Submit Canary Lead* node to your instance, then run the canary.

## About

Built by [Onur Onel](https://github.com/onurqnel),
Released under the [MIT License](LICENSE).
