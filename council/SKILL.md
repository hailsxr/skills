---
name: council
description: Convene independent reviewers only when the user explicitly asks to run council or requests a council review. A mention or question about the skill does not authorize delegation.
---

# Council

Adapted from t3dotgg/tstack's `council` skill. Upstream uses three providers;
this version uses Claude and OpenAI because only those are enabled here, with
two OpenAI members (Sol and Astra). When another provider is turned on, name
it as a member in the request or in CLAUDE.md.

Honor the scope of the request. For a review-only request, report findings
and scores to the user and stop. Leave files, PRs, and comments untouched.

When fixes are authorized, address outstanding PR comments, fix known issues, and run
relevant checks. Give council the updated implementation; do not defer known
fixes until reviews return. If the user wants to discard the implementation
and explore new ideas, skip fixes to code being replaced.

Bring in delegates to help with the user's request, usually for review or
feedback. If the user's instructions name council members, use those.
Otherwise use three members:

- the latest Claude Opus, at high reasoning effort
- the latest GPT Sol, at high reasoning effort
- the latest GPT Astra, at medium reasoning effort

In T3 Code, use `orchestrator_capabilities` to resolve the models, then
`delegate_task` to start one delegate per model in parallel. Elsewhere, use
the harness's subagent tools. If a member's provider is unavailable, report
it instead of substituting.

Give each delegate the request and relevant context. For review or feedback,
keep their work read-only. Collect their responses and summarize the useful
findings, disagreements, and recommended next steps. With only two members,
call out every disagreement explicitly and give your own view as the
tie-breaker, with reasons.

Do not wait idle. When a result arrives, check its findings against the code
at once and decide what to fix while the other delegates run. Do not edit
files while a delegate still reviews the same checkout. If the user's
instructions mark a delegate as non-blocking, do not wait for it; treat a
late result as feedback and do not record its score.

For a code review, ask each delegate for a score out of 10.
Count each full review pass as one round.
A fresh review after fixes starts a new round.

If creating or updating a PR is authorized, put the results in its description.
Put this section before the model and harness line at the end:

```markdown
## Council review

Rounds: 2

| Delegate | Round 1 | Round 2 |
| --- | --- | --- |
| Claude Opus | 7/10 | 9/10 |
| GPT Sol | 8/10 | 10/10 |
| GPT Astra | 7/10 | 9/10 |
```

If a delegate gives no score, write `no score`. Do not invent one.
Do not post a comment for this. If a PR update is outside the request,
put the same results in the final reply only.

For authorized fixes, apply the recommendations you agree with and request a fresh
review after. Continue this process until all delegates are satisfied with the
outcome, or a round turns up only nits. Report leftover nits instead of starting
another round for them.

Do not let repeated reviews result in scope creep. It is your job to fight to
keep scope limited. Add tests or helpers only when they address a real problem,
never to chase nits or a higher score. If review changes start to grow the diff
meaningfully, stop immediately and check with the user.
