---
name: planrelay
description: Prevent AI drift and silent product assumptions. Start or load PlanRelay feature specs, check Product Decision Memory, raise provisional visual decisions with auto-resume Slack watchers, and attach PR screenshots for human sign-off.
---

# PlanRelay Workflow (Cross-Tool Agent Skill)

Use the `planrelay` MCP server (`https://api.planrelay.com/mcp`) whenever you work on a product feature so you never silently guess UX placement, defaults, copy, or business rules.

## 1. Starting or loading a feature
1. Check verified workspace conventions with `get_product_memory` (pass the relevant `area` such as `settings`, `billing`, `emails`, or `navigation`) or read `skill://planrelay/references/memory/<area>.md`.
2. Call `get_spec` to load the active feature's goal, current `specVersion`, and any feature-scoped decisions.
3. If no active feature exists yet (or the user asks to start one), call `start_feature` with a crisp `title` and `goal` — PlanRelay creates Draft Spec v0 and posts it to Slack for the Product Lead while you keep scoping.

## 2. When you hit product or UX ambiguity
Do **not** silently guess and bury the assumption in a diff — and do **not** stall idly waiting for the user to manually type "continue".
1. Call `ask_decision` with:
   - `question`: plain-language product question
   - `context`: 1–2 sentences explaining what changes between options
   - `options`: 2–4 concrete choices
   - `provisionalDefault`: your recommended reversible default so you keep building immediately
   - `scope`: `"feature"` (default, feature-specific) or `"workspace"` (ONLY for reusable cross-feature conventions)
   - `memoryKey`: optional stable slug (e.g. `"emails.zero_activity"`) so future overrides supersede instead of duplicating
   - `reversible`: `true` for normal UX/product choices; `false` only for destructive, billing, or security-critical decisions
   - `images`: optional placement/UI screenshots (`uploadId` from `create_upload_url` preferred over base64)
2. Keep provisional choices cleanly isolated (standalone component or config flag) so switching takes a 1-line edit if the Product Lead overrides in Slack.
3. Multiple provisional calls automatically batch into one compact Slack queue card so the Product Lead can confirm all in 1 tap or switch in a single modal.

## 3. Auto-resuming when Slack submits
Whenever you raise decisions with `ask_decision` or wait for Slack sign-off:
1. **Reversible decisions (`reversible: true`):** keep building on `provisionalDefault` AND run the background watcher (`node .claude/hooks/planrelay-watch.mjs "<featureId>" "<specVersion>"`) if installed, or call `check_updates` before opening your PR.
2. **Blocking decisions or waiting on approval:** call `wait_for_updates` (or start `planrelay-watch.mjs` in the background) so you wake automatically the instant a human clicks Confirm, Switch, Approve, Request Changes, or replies in Slack.

## 4. Uploading UI screenshots (zero base64 in context)
When attaching local Desktop/Mobile UI screenshots for `ask_decision` or `link_pr`:
1. Call `create_upload_url` to obtain a short-lived pre-signed HTTPS `PUT` URL and `uploadId`.
2. Upload the local PNG/JPEG/WebP directly via shell (`curl -fsSL -X PUT -H "Content-Type: image/png" --data-binary @shot.png "<uploadUrl>"`).
3. Pass `{ "label": "Desktop 1280px", "uploadId": "<uploadId>" }` to `ask_decision` or `link_pr`.

## 5. Before opening or updating a PR
1. Call `check_updates` with your last `sinceVersion`.
2. If `switchedDecisions` or `threadNotes` is non-empty, apply the Product Lead's guidance before pushing.
3. Call `link_pr` with the PR URL, exact `HEAD` commit SHA, summary, and Desktop/Mobile UI screenshots when UI changed. PlanRelay immediately backfills existing GitHub CI checks for that exact SHA.

## 6. Billing & Autonomous Upgrades (Dual-Rail: Polar + x402)
- Call `get_billing_status` to check the workspace's plan, remaining Free monthly Slack runs, prepaid x402 credits, and upgrade URLs.
- If a Free workspace hits `50/50` monthly runs and `0` paid credits, Slack-mutating calls return `HTTP 402` with both x402 USDC payment requirements (`$0.02`/run or prepaid packs at `POST /billing/x402/topup`) and Polar checkout URLs.
- Call `request_plan_upgrade(plan: "team" | "scale", reason)` to post a 1-tap Polar upgrade card directly to the workspace admin in Slack.

## Hard rules
- Never pretend a provisional choice was confirmed by a human.
- Never claim GitHub CI checks passed on your own authority; PlanRelay tracks confirmed CI checks separately.
