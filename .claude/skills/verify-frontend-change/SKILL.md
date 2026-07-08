---
name: verify-frontend-change
description: Verify any UI / frontend change end-to-end before declaring it done. Use after editing any React/Vite/Next page, component, button, form, or style — run this before saying "done" or "deployed".
---

# Verifying frontend changes

Never report a UI change as complete based on a successful edit or a clean build alone. A build passing does NOT mean the feature works. Verify the running result:

1. **Run it.** Start the dev server (or open the deployed URL if already live) and open the exact page you changed in the browser (use the `dev-browser` CLI / Chrome tools).
2. **Interact with the change directly.** Don't just look at the layout — exercise it:
   - New control (button, input, toggle, drill, export, filter): actually click/use it and confirm it does what the spec said.
   - Form: submit it with valid data AND with bad/empty data; confirm both the success path and the validation/error path.
   - Data-driven view: check it with real data, and check the empty state (no data yet).
3. **Check the browser console:** zero new errors or warnings. Read the console messages, don't assume.
4. **Check the network tab** if data is read/written: confirm the right reads/writes happen (correct collection/node, org-scoped), and no failed requests.
5. **Check permissions/roles** if the feature is role-gated: log in (or simulate) as an allowed user AND a non-allowed user; confirm each sees the correct thing.
6. **Check it didn't break neighbours:** the surrounding page, totals/dashboards, and any downstream view the spec listed as affected.

If any step fails, fix the issue and rerun from step 1 — do not hand back partial work. Only after every check passes, report it as done, and state exactly what you verified and with what data.

For multi-dev repos: commit + push BEFORE any Firebase deploy. Never claim "deployed"/"up to date" without confirming against the real running app or the real data source (e.g. Tally).
