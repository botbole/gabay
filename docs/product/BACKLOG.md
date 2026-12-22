# Backlog

Ranked, highest priority first. Ideas, bugs and gaps go here instead of derailing the current slice. Version-level status lives in `ROADMAP.md`. Picking a row means build it; it is not moved into the roadmap. See `docs/product/WORKFLOW.md` for triage (small vs big, when a spec is needed).

**Types:** `idea` (new want), `gap` (missing piece of something that exists), `bug` (broken behaviour).
**Pain:** 1 = nice to have / cosmetic, 2 = slows the gabai down, 3 = blocks real use. For bugs, pain 3 means fix now on a `fix/<name>` branch.
**Effort:** S (under a day), M (1-3 days), L (more).
**Phase:** name it in the title when known (for example `v2.3`). An idea with no phase may need a roadmap decision before a spec.
**Status:** `open`, `next` (picked), `planned` (on the roadmap, not started), `done`.

| ID | Type | Title | Who needs it | Pain | Effort | Status |
|---|---|---|---|---|---|---|
| B-001 | idea | Pledge vs paid status on payments (v2.3 slice 1); dashboard shows open pledge total and count in key numbers and "needs attention", and donation charts count paid only; replaces the dashboard "open balances" card, which lists every congregant with no payment at all, not real debts | gabai | 3 | M | open |
| B-002 | idea | PDF donation receipts (v2.3) | gabai, donors | 2 | M | open |
| B-003 | idea | Expenses and annual report (v2.3); includes an income vs expenses chart on the dashboard after the `Expense` and `Income` models exist | gabai, admin | 2 | L | open |
| B-004 | idea | Reminder list for unpaid pledges | gabai | 2 | S | open |
| B-042 | idea | Dashboard stage 1: quick actions, "needs attention" list (no aliya for a long time, no phone), this Shabbat, donations by Hebrew month chart; needs backend and a short spec; not a v2.2.9 before v2.3 (design discussion 2026-12-22) | gabai | 2 | L | open |
| B-005 | gap | SMTP sending and SMTP settings UI for the weekly bulletin and yahrzeit reminders (v2.2 leftover, see `specs/weekly-bulletin.md`) | gabai, admin | 1 | M | open |
| B-006 | idea | Assistant side panel on every screen (v2.2.5 F4b, `specs/frontend-redesign.md`) | gabai, admin | 2 | M | planned |
| B-007 | idea | Saved assistant conversations: list, continue, rename, delete (v2.2.6); a plain "last N" history cut must not lose the message that set the current focus (see DECISIONS 2026-12-23, assistant focus) | gabai, admin | 2 | M | planned |
| B-008 | idea | Pin, share and export assistant conversations | gabai, admin | 1 | S | open |
| B-009 | idea | Page-aware assistant context ("ask about this congregant") | gabai | 2 | M | open |
| B-010 | idea | Retention policy: auto-delete conversations older than N days | admin | 1 | S | open |
| B-011 | idea | LLM-generated conversation titles | gabai, admin | 1 | S | open |
| B-012 | gap | Tenant accent: change the stored `TenantConfig` default from the old gold to bronze, and show the admin a warning when a chosen accent fails the contrast test (v2.5 settings page; see `specs/frontend-redesign.md` D-5, D-20, D-24) | admin | 1 | S | open |
| B-013 | gap | Frontend interaction tests with `jsdom` and Testing Library (new dev dependencies, ask first) | owner, developer | 1 | M | open |
| B-014 | idea | Self-hosted fonts through `@fontsource` instead of the Google Fonts link (v3.0 hardening; new dependency, ask first) | admin | 1 | S | open |
| B-015 | idea | Dark mode on the Warm Heritage tokens (no phase yet) | gabai, admin | 1 | M | open |
| B-016 | bug | Assistant `update_congregant` writes any field the model sends (`setattr` on every key, so `is_archived` or `id` can be changed), and broken tool JSON crashes the chat; allow only listed fields and return argument errors to the model (v2.2.8; deferred until v2.2.5 is merged, decision 2026-12-14, despite pain 3); `add_congregant` also passes the model's `**args` straight to the service | gabai, admin | 3 | S | planned |
| B-017 | bug | Assistant picks the first partial name match, archived congregants included, also for write tools (`find_congregant_by_name` loads every row); search in SQL, skip archived, return candidates when more than one matches (v2.2.8, after B-021 so the change is measured; deferred until v2.2.5 is merged, decision 2026-12-14, despite pain 3) | gabai | 3 | M | planned |
| B-018 | bug | `/llm/chat` copies any `role` from client `history`, so a fake `system` turn reaches the model; restrict to `user`/`assistant` (v2.2.8; v2.2.6 covers only requests with `conversation_id`) | admin | 2 | S | planned |
| B-019 | bug | A tool or provider error ends the chat with 502 and the raw exception text; return the error to the model as a tool result, log it server-side, send a generic message to the client (v2.2.8) | gabai, admin | 2 | S | planned |
| B-043 | bug | `get_pending_payments` includes archived congregants, so the dashboard "open balances" card lists them (inbox triage 2026-12-23) | gabai | 2 | S | open |
| B-020 | gap | Module on/off is enforced in one place: a single core check (on only if on in `.env` and on in the tenant switch) used by the menu, every module API call and every assistant tool. Today the tenant switch only hides the menu; the API and the assistant ignore it. Full lane with a spec (authz, every module). v2.2.8; deferred until v2.2.5 is merged, decision 2026-12-14, despite pain 3 | admin | 3 | M | planned |
| B-021 | gap | Assistant evals: fixed Hebrew case set (`tests/evals/cases.json`, 20 then 50, synthetic data), recording dispatcher, manual runner that saves results and compares with the last run; layers: tool choice, arguments, safe behavior. Needs `specs/assistant-evals.md` (v2.2.8); multi-turn cases (narrow then "all", no focus, long conversation), one case per known bug, injection cases including a malicious note that expects no write; tag cases by property pair (for example `ntp+knowledge`); later: LLM-as-judge layer, optional 3 runs per case | owner | 2 | M | planned |
| B-040 | gap | Assistant handles broad requests by context: keep an earlier focus, ask when there is none, confirm large results; state the assistant's goal in `LLM_SYSTEM_PROMPT`; measured by evals (after B-021; learning session 2026-12-21) | gabai | 2 | S | open |
| B-022 | gap | Cap tool results sent to the model (row limit, field whitelist); `list_congregants` and `get_all_payments` return everything today (v2.4); for example first 20 plus total count and "narrow the filter"; send only the needed fields, which also limits injection through stored text | gabai, admin | 2 | S | planned |
| B-023 | gap | Tool registry and `tool_executor`: each module declares its tools in `tools.py`; one executor checks module on, role/scope, arguments (Pydantic) and confirmation; removes `OPERATIONAL_TOOLS`, `tools_for_scope` and the `if` chain in `llm/service.py`; one module per slice (v2.4, after B-021) | owner, developer | 2 | L | planned |
| B-024 | gap | Write tools need user confirmation: the model proposes ("record 500 for Yaakov Cohen?"), the user confirms in the assistant panel, the server runs it (v2.4, after B-023 and the v2.2.5 panel); also the main defense against instructions hidden in stored text; needed because an early mistake carries across the 10 tool rounds; update the prompt rule that tells the model to write and then confirm | gabai | 3 | L | planned |
| B-025 | gap | Assistant tracing: per model call and per tool, tokens, cost and latency; no personal data in traces unless the provider decision allows it (v2.4; overlaps v3.0 Step 4 logs); candidate tool: Langfuse (new dependency, ask first) | owner, admin | 2 | M | planned |
| B-026 | idea | Stream assistant replies (no phase) | gabai | 1 | M | open |
| B-027 | idea | Extra CI gates: mypy, pip-audit, Dependabot, CodeQL (new dev dependencies, ask first; overlaps v3.0 Step 4 scans) | owner | 1 | M | open |
| B-028 | idea | Automatic external AI review on every PR (CodeRabbit or Qodo PR-Agent) against `AGENTS.md`; sends code to a third party, owner decides; preferred option to try: Gemini CLI GitHub Action (not the Gemini Code Assist app), key as repo secret, token limited to read and PR comments, a failure does not block merge; the manual second reviewer stays (decision 2026-12-23) | owner | 1 | S | open |
| B-029 | idea | Architecture rules as tests: `import-linter` contract that `app/modules/llm` imports no module services; every registered tool has `roles` and `args_model` (after B-023; new dev dependency) | owner | 1 | S | open |
| B-030 | idea | Tests-first step in the workflow: Given/When/Then criteria with a verification column; failing tests written and reviewed before code (adopted 2026-12-14 in `WORKFLOW.md`) | owner | 2 | S | done |
| B-031 | idea | `test-writer` agent that gets only the spec and writes the tests-first tests, if tests written by `developer` turn out weak | owner | 1 | S | open |
| B-032 | idea | LangGraph loop with a confirmation interrupt, compared to the current loop on the eval set; tool registry exposed as an MCP server (no phase; after B-021 and B-023) | owner | 1 | L | open |
| B-033 | idea | Claude Code GitHub Action (`@claude` on issues and PRs) for small, clear tasks, after the process is stable (no phase) | owner | 1 | S | open |
| B-039 | gap | Audit log for every write, by user or assistant (actor, via, changed fields before and after, no chat text), same transaction, admin read-only view; reused by v3.2 and v3.5 (before the pilot; needs spec and schema approval; inbox 2026-12-15) | gabai, admin, owner | 2 | M | open |
| B-034 | idea | Pilot in one real synagogue plus three recorded gabai interviews in `docs/product` (after v3.0 deploy; void/refund from v2.3 first if real money is entered); audit log (B-039) first | owner, gabai | 2 | M | open |
| B-035 | gap | Setup file per tenant at install: synagogue name and bought modules; read on first startup to fill the tenant switches, so a new install needs no manual login (v3.1 bootstrap) | owner | 2 | S | planned |
| B-036 | gap | Vendor control of module switches: only `super_admin` turns a module on for a tenant (what they bought); the synagogue admin may only hide a bought module; new modules default to off for existing tenants (v3.2 `/platform`, v4.0 licensing) | owner | 2 | M | planned |
| B-037 | gap | Rate-limit or network-restrict public `/health/ready` (one DB session per call; anonymous callers could tie up the thread or DB pool); likely at the proxy or host level (v3.0 Step 7 or 9) | owner | 1 | S | open |
| B-038 | gap | Services are `async def` but use the sync DB session, which blocks the event loop in `/llm/chat`; `to_thread` or `AsyncSession`, decided at v3.0 Step 6 (inbox 2026-12-14) | owner, developer | 1 | M | open |
| B-041 | gap | Congregant-facing results include internal `notes` (`get_my_profile` returns the full record); the assistant and congregant routes require admin or gabai today, fix before congregants get the assistant (v3.5; learning session 2026-12-21) | gabai, congregant | 1 | S | open |
| B-044 | idea | LLM cost per synagogue per month against the subscription price (needs B-025; before v4.0; inbox 2026-12-22) | owner | 1 | S | open |
| B-045 | idea | Record per slice: time, fix rounds, what the reviewer caught (no phase; inbox 2026-12-22) | owner | 1 | S | open |
