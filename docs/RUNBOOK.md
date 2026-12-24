# Lead Qualification Chain

A form submission arrives → deterministic rules qualify it → anything the rules can't resolve goes to a model → the decision is written to the CRM idempotently → `qualified` and `needs_review` leads wait for a human approval → approved leads get a follow-up email → the reviewer's decision is written back to the CRM.

Every CRM record carries the rules version that produced it and, in `decided_by`,
who made the call: `rules`, `llm`, `llm_fallback` or `human`.

## What it deliberately does NOT do

- It does not email anyone without approval.
- It does not enrich company data.
- It does not delete or merge CRM records.
- It does not split one email address across two records — it upserts.
- It does not let the model decide when the model is unsure. That lands in `needs_review` and goes to the reviewer.

## Changing the rules

1. Edit `rules.json` on GitHub
2. Increment `rules_version` which is mandatory
3. Run the `propagation-canary` workflow
4. If the canary is not green, the change **has not reached the live system**. Roll back.

The canary submits a lead through the real production form, waits, reads the record back out of the CRM, and checks two things:

1. The name on the record contains this run's execution id. If not, the record is left over from an earlier run and this run's lead never reached the CRM in time.
2. The `rules_version` on the record matches the one in `rules.json`. A mismatch means the chain is running against rules that no longer match the source of truth.

## When it breaks

| Symptom                             | Look here first                                                      |
| ----------------------------------- | -------------------------------------------------------------------- |
| Lead arrived, nothing in the CRM    | n8n Executions → search `dead_letter: true`                          |
| No email sent                       | Brevo → sender verified, daily quota                                 |
| Everything lands in `needs_review`  | `qualification_reason` on the lead: it holds the provider's error, or says the output failed validation |
| Canary fails: version mismatch      | Is `rules.json` being fetched, or is a node returning a fixed value? |
| Canary fails: record from an earlier run | The chain's own execution: dead letter, error, or slower than the 10-second wait |
| Canary passes but fields look wrong | Form field order changed, see known limits                           |

## What has actually broken

| #   | What broke                                              | What the chain did                                                                                                 |
| --- | ------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| 1   | Model provider key unpaid                               | Ambiguous leads went to `needs_review`. The provider's own error was in the execution; it is now written on the lead too. Rule-decided leads were unaffected. |
| 2   | Model ID retired (404)                                  | Same. The error message named its own replacement.                                                                 |
| 3   | Invalid request field (400)                             | Same. The chain stayed up.                                                                                         |
| 4   | Rule file host returned 502                             | **The node gave up after one try and the execution stopped.** Retry added afterwards.                              |
| 5   | CRM object slug pointed at an object that doesn't exist | Every lead went to dead letter carrying its status, rules version and the 404 and the execution finished green.    |
| 6   | CRM rejected the canary's `.invalid` email address      | Dead letter again. Green again.                                                                                    |

- Fixing 1-3 meant switching model providers. The decision logic did not change by one line.
- 4 is the only one where the system behaved wrong. Keeping rules outside the workflow buys testability and costs a dependency at the very front of the chain.
- 5 and 6 are the same shape, and that shape is the most important thing here: **the chain can lose a lead without turning a single node red.**
