<!-- SPEC-KIT:BEGIN (managed by Abhinav's Claude spec-kit — keep this block; it is shared with teammates via git) -->
## Working agreement — spec-first + verify (applies to everyone on this repo)

The product owner (Abhinav) describes features in business language and is not a hands-on programmer. Across this repo, any Claude Code user should follow this.

### Spec-first for any new feature or non-trivial change
When asked for a **new feature, a new button/page, or a change to how something behaves** (not a quick bug-fix, typo, or an already-speced task), do NOT jump straight to code. Act as the lead engineer and run the `/spec` intake:
1. Read the relevant code first — where it lives, data model, roles, similar existing feature.
2. Interview: ask the missing prerequisites (trigger, preconditions, business rules, data read/written, edge cases, downstream effects, out-of-scope, and a **verifiable done-criteria**). Ask in small batches; use the question tool for choices.
3. Write a short spec (`docs/specs/<name>.md`) and get **explicit approval** ("APPROVED" / "haan build karo") before editing any source file.

If the ask is clearly a quick fix or the user says "just do it / no questions", skip the interview. Use judgment — the goal is to catch practical workflow gaps the owner can't see, not to slow trivial work.

### Build inside the agentic loop
After approval: **gather context → make the change → verify the work → repeat until the done-criteria pass.** Define a clear, verifiable stop condition so success isn't a "good enough" guess. Follow the existing code's patterns and conventions.

### Verify before "done" (never skip)
Never report a change as done from a successful edit or clean build alone. For any UI change, run the `verify-frontend-change` skill (run it in the browser, interact with the change, check the console/network, test edge cases, confirm nothing neighbouring broke) and report exactly what was verified and with what data. On multi-dev repos: git commit + push BEFORE any deploy.

### Improve the system, not just the fix
When a result misses the standard, don't only fix that one instance — encode the lesson (into this file, `/spec`, or a verification skill) so every future iteration benefits.
<!-- SPEC-KIT:END -->
