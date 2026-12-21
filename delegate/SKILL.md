---
name: delegate
description: Choose workers by task, coordinate their work, and verify the result. Use only when the user explicitly asks to delegate work or use subagents. Discussing delegation or editing this skill does not authorize launching agents.
---

# Delegate

Keep the current parent in charge of architecture, scope, integration decisions, and final verification. When Astra or Fable is the parent, delegate implementation, including follow-up fixes. Save the parent's usage for decisions and checking the result.

## Choose workers

- **Sol** is the default for implementation, including backend work, migrations, data, tests, and fixes. Use Sol for code review. Keep small UI changes within a broader Sol assignment.
- **Opus** handles work primarily focused on frontend design, UX, or user-facing copy.
- **Astra** can diagnose a specific difficult blocker or review a high-risk decision. If Astra is already the parent, resolve the question there. Send the decision back to the implementation worker.
- **Fable** only orchestrates when it is already the parent. Never launch a Fable worker.
- Never assign implementation to Sonnet, even as a fallback. Do not use Haiku.

Use the host's supported delegation tools and available model identifiers. In T3 Code, follow its routing, checkout, and monitoring instructions. If the selected model is unavailable, report the limitation and ask before switching. Never use a CLI wrapper to bypass model selection.

## Assign work

- Give each worker a clear outcome, relevant context, ownership boundaries, and checks that demonstrate completion. Label it `<model>:<task>` where supported.
- Parallelize independent tasks with separate write ownership. Sequence dependent changes and pass along the decisions the next worker needs. A single implementation worker is enough for tightly coupled work.
- Request a short summary of changes, verification results, and unresolved questions. Include a detailed report only when useful.

## Integrate and verify

Resolve conflicts and check the combined diff against the request. Run relevant integration checks and investigate gaps without repeating the worker's entire investigation. Route corrections to the responsible worker. Summarize who handled each part, what you verified, and any remaining risks.
