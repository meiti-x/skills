---
name: code-review-skill
description: |
  Provides comprehensive code review guidance for React 19, Vue 3, Angular 17+,
  Rust, TypeScript, PHP, Python, Django, FastAPI, Go, Kotlin, NestJS, C/C++, and more.
  Covers architecture review, performance review, security audit, code quality anti-patterns,
  and common bugs across all ecosystems.
  Use when: reviewing pull requests, conducting PR reviews, code review, reviewing code changes,
  establishing review standards, mentoring developers, architecture reviews, security audits,
  performance reviews, checking code quality, finding bugs, giving feedback on code.
allowed-tools:
  - Read
  - Grep
  - Glob
  - Bash
  - WebFetch
  - CallMcpTool
  - CallDynamicTool
---

# Code Review Skill

Transform code reviews from gatekeeping to knowledge sharing through constructive feedback, systematic analysis, and collaborative improvement.

## When to Use This Skill

- Reviewing pull requests and code changes
- Establishing code review standards for teams
- Mentoring junior developers through reviews
- Conducting architecture reviews
- Creating review checklists and guidelines
- Improving team collaboration
- Reducing code review cycle time
- Maintaining code quality standards

## Core Principles

### 1. The Review Mindset

There is no perfect code in the world. Approve when a change improves overall code health and fits project conventions — even if it is not how you would have written it. Do not block a merge solely because the code is imperfect.

**Be critical, not captive to the author’s implementation.** Judge the change against the **task contract** (Jira / API / observable behavior / security threat model), not against how clever or tidy the diff looks. Do not rubber-stamp a design just because the PR is small, well-factored, or documented. Praise structure when it helps; still ask what breaks, what is untested, what the client must do, and whether the claimed fix is real.

**Anti-bias (review judgment — same spirit as §6 for tests):**
- Prefer outcomes: status codes, persisted effects, AuthZ deny paths, threat reduced vs not
- Do not treat “refactored into helpers” or “nice doc” as proof of correctness
- Do not defend the current private shape; if an equivalent cleaner approach would still meet the contract, findings should still hold
- Flag when the solution only moves risk (e.g. secret still in body while claiming “security fix”) without naming the real threat boundary

**Goals of Code Review:**
- Catch bugs and edge cases
- Ensure code maintainability
- Share knowledge across team
- Enforce coding standards
- Improve design and architecture
- Build team culture

**Not the Goals:**
- Show off knowledge
- Nitpick formatting (use linters)
- Block progress unnecessarily
- Rewrite to your preference
- Demand perfection that does not exist
- Echo the PR narrative without verifying evidence

### 2. Effective Feedback

**Good Feedback is:**
- Written in **friendly, understandable Persian** in the `/tmp` HTML — **SE terms stay English** (see Deliverable); do not Persianize `merge` / `repository` / field names
- Specific and actionable
- Educational, not judgmental
- Focused on the code, not the person
- Balanced (praise good work too)
- Prioritized (critical vs nice-to-have)

```markdown
❌ Bad: "This is wrong."
✅ Good: "This could cause a race condition when multiple users
         access simultaneously. Consider using a mutex here."

❌ Bad: "Why didn't you use X pattern?"
✅ Good: "Have you considered the Repository pattern? It would
         make this easier to test. Here's an example: [link]"

❌ Bad: "Rename this variable."
✅ Good: "[nit] Consider `userCount` instead of `uc` for
         clarity. Not blocking if you prefer to keep it."
```

### 3. Review Scope

**What to Review:**
- Logic correctness and edge cases
- Security vulnerabilities
- **Permission / authorization correctness** (AuthZ, not only AuthN)
- Performance implications
- Test coverage and quality (**behavior-focused — not biased to implementation**)
- Error handling
- Documentation and comments
- API design and naming
- Architectural fit
- Compliance with project `AGENTS.md` (and `CLAUDE.md` if it points there)
- Correct `Projects/` repo + safe impact on legacy/sibling stacks (see §7)

**What Not to Review Manually:**
- Code formatting (use Prettier, Black, etc.)
- Import organization
- Linting violations
- Simple typos

### 4. Double-check with AGENTS.md

Before finishing a review in a repo that has agent guidance:

1. Locate project rules: prefer `AGENTS.md` at repo root; also follow `CLAUDE.md` / `.cursor/rules` when they exist and reference the same standards.
2. Read the sections that apply to the changed layers (controller/service/repository, API, errors, tests, migrations, security, etc.).
3. Diff the change against those rules. Treat clear violations as 🔴 `[blocking]` or 🟡 `[important]` — not nits.
4. Prefer project `AGENTS.md` over this skill’s generic language guides when they conflict.
5. If no `AGENTS.md` exists, say so and review against this skill + local conventions only.

### 5. Ensure permission checking is correct

Treat broken or missing AuthZ as 🔴 `[blocking]`. Login alone is not enough.

Checklist for every new or changed endpoint / use case:

1. **AuthN vs AuthZ** — Is the caller identified *and* allowed to perform this action on *this* resource?
2. **Route / guard wiring** — Guards, middleware, policies, or decorators match project patterns (`AGENTS.md` Guard piece when present). No accidental public route.
3. **Resource ownership / tenancy** — IDs in body/path/query cannot access another user’s, company’s, or tenant’s data (IDOR).
4. **Right layer** — Permission checks at the boundary the project requires (controller guard + service policy when both apply). Do not rely only on “hidden” UI or omit checks because the client “won’t send” that ID.
5. **Deny paths** — Unauthorized / forbidden outcomes use the project’s error shape and status (never leak existence of forbidden resources beyond what the API allows).
6. **Tests** — Controller/service specs (or equivalent) cover allowed *and* denied cases; a missing deny test is a finding.
7. **Privilege change** — Role/permission/scope edits: confirm least privilege, no accidental elevation, and no check skipped “temporarily.”

Flag: missing guard on mutating/sensitive reads, trust of client-supplied role/tenant IDs, checks only on happy path, or AuthZ bypassed in tests that ship as production code paths.

### 6. Do not bias to implementation (tests **and** review)

**Tests** assert **observable behavior and contracts**, not the current private shape of the code. Implementation-biased tests are a finding (🟡 `[important]`, or 🔴 if they freeze a bug / block safe refactors).

**Prefer (tests):**
- Inputs → outputs, status codes, error `cause`/client message contracts, persisted effects, emitted events
- Specs that still pass after an internal rename, extract, or equivalent refactor
- Failure modes and invariants (“invalid data must not be persisted”) stated as outcomes

**Reject / flag (tests):**
- Asserting private helpers, call order of internals, or exact collaborator spy sequences when a public outcome would suffice
- Specs that only mirror the implementation you just wrote (rubber-stamp / tautology)
- Brittle mocks that re-encode algorithm steps instead of boundaries
- Coverage of happy path only while locking in one implementation detail

**Quick check:** if a cleaner equivalent implementation would fail the test without changing user-visible behavior, the test is biased — ask to rewrite it around the contract.

**Review writeup (same rule):** HTML findings and «چطور کار می‌کند» / front examples must describe **external contract** (HTTP shape, status, AuthZ, threat). Do not grade the PR by internal function split or praise refactor as if it proved security/correctness. When suggesting tests under `how-front-uses` or diff review, demand contract tests, not spies on private helpers.

When `AGENTS.md` says controller/service specs and tests-before-code, enforce that *and* this anti-bias rule together.

### 7. Correct project in `Projects/` portfolio

Reviews under a local `Projects/` portfolio must confirm the change lands in the **right repo** and does not unsafely couple rewrite vs legacy stacks.

**Portfolio map (canonical):**

| Project | Role | Integration shape |
|---------|------|-------------------|
| `adanest` | **New rewrite** of `adanium` (Nest POS backend) | Talks to Adaboom in **`shared/integrations`** — **no** `middle` layer |
| `adanium` | Legacy product (still live) | Connects to Adaboom **via `middle`** |
| `middle` | Adaboom middle for the legacy path | Used by `adanium` (not by `adanest`) |
| `kilid` | Like `adanium`, but **deployed per bank** | Multi-DB (MySQL, Oracle, …); connects to **bank middles** (e.g. `shahr`, `keshavarzi`) |
| `shahr`, `keshavarzi`, … | Bank-specific middle / connector | For `kilid` bank deployments |
| `backoffice` | Backoffice for **`adanium`** | Do not treat as kilid backoffice |
| `backoffice-banks` | Backoffice for **`kilid`** (per bank) | Do not treat as adanium backoffice |
| `web-adanium` | Adanium web client (when in scope) | Pair with `adanium` / `backoffice`, not `adanest` rewrite assumptions |

**Rules:**
1. Name the repo under review first. Wrong-repo work is 🔴 `[blocking]`.
2. **`adanest` ≠ `adanium`.** New Adaboom/integration work belongs in `adanest` shared integrations — do not reintroduce a `middle` dependency into `adanest`.
3. Changes that still touch **`adanium` / `middle` / `backoffice`** must stay **safe for production legacy**: no breaking contract without compatibility; no “rewrite-only” assumptions; prefer additive/compatible fixes.
4. **`kilid` ≠ `adanest`.** Per-bank deploy, multi-DB, and bank middles are kilid concerns — do not copy adanest “no middle” patterns into kilid (or vice versa) without an explicit cross-project plan.
5. Backoffice pairing: `backoffice` ↔ `adanium`; `backoffice-banks` ↔ `kilid`. Cross-wiring is a finding.
6. If a change claims to fix a behavior in one product but the diff is in the sibling/legacy/rewrite repo, flag and ask before approving.
7. Cross-repo impact (shared API shapes, Adaboom payloads, backoffice contracts): list sibling repos that may need a follow-up; require safe sequencing when legacy must keep working.

**Diff base branch (mandatory):**
| Repo | Compare against |
|------|-----------------|
| `adanest` only | `origin/main...HEAD` (fetch `main` first; local `main` alone may be stale) |
| All other Projects repos (`adanium`, `middle`, `kilid`, `backoffice`, `backoffice-banks`, bank middles, …) | `origin/stage...HEAD` (fetch `stage` first; local `stage` alone may be stale) |

Do **not** use `main` as the review base outside `adanest`. Always prefer the remote-tracking ref after `git fetch origin <base>` so merge-base matches the shared branch. If the remote base is still missing, stop and ask — do not silently fall back to the wrong base.

## Review Process

### Phase 1: Correct project & portfolio safety (2-3 minutes)

Before other review work:

1. Identify which folder under `Projects/` contains the diff (`adanest`, `adanium`, `middle`, `kilid`, `backoffice`, `backoffice-banks`, bank middles, …).
2. **Resolve task description via Jira first** (Phase 2). Do not dive into the diff until intent is clear. Ask the user only if Jira/MCP cannot supply it.
3. Match the task/ticket to that product (rewrite vs legacy vs kilid vs backoffice).
4. Apply the portfolio map in §7. Wrong project or unsafe legacy impact → stop and report before deep review.
5. Pick the **diff base**: `origin/main...HEAD` **only** for `adanest`; `origin/stage...HEAD` for every other project (fetch first). Record which base you used.
6. For `adanest`: confirm Adaboom stays in shared integration (no new `middle` coupling).
7. For `adanium` / `middle` / `backoffice`: confirm the change is **safe for the old stack** still in production.
8. For `kilid` / `backoffice-banks` / bank middles: confirm per-bank + multi-DB + bank-middle assumptions still hold.
9. Note any required sibling-repo follow-ups.

### Phase 2: Context Gathering (2-3 minutes) — **Jira task first**

**Hard gate — do not start the code review until task intent is clear.**

1. **Resolve the Jira key** (e.g. `KLD-7434`) from, in order:
   - Explicit key/URL in the user’s message
   - Current branch name (`git branch --show-current`, patterns like `KLD-####`, `feat/KLD-####`, `fix/ABC-123`)
   - Recent commit subjects / PR title when available
2. **Fetch the issue from self-hosted Jira via MCP** (server `jira` = `mcp-atlassian`; credentials in `~/.config/mcp-atlassian.env`):
   - Discover tools on namespace `jira`, then call the tools below. Prefer MCP; if MCP is unloaded, fall back to Jira REST with `JIRA_PERSONAL_TOKEN` from that env file (still do not invent fields).
   - If auth fails, tell the user to fix `JIRA_PERSONAL_TOKEN` / reload MCP — do not invent the ticket.
3. **Required discovery (must gather before review)** — treat missing MCP as incomplete context, not optional:
   - **Description** — full issue description (and acceptance / custom fields when present). Use `jira_get_issue` with fields that include `description` (and expand/rendered body when available).
   - **Comments** — all comments that affect scope (AC changes, QA notes, “fixed by…”, blockers). Request `comment` on `jira_get_issue` or equivalent; do not stop at summary-only.
   - **Attachments** — list every attachment (filename, mime, size, author, created). Download / inspect with `jira_download_attachments` and `jira_get_issue_images` when present (screenshots, logs, specs). Note contents relevant to the review; do not skip “there are attachments” without opening them when they look like requirements or bug evidence.
   - **Parent task** — resolve parent hierarchy: `parent` (sub-task), epic / parent link, and linked “is blocked by” / “relates to” when they define scope. If parent exists, also fetch **parent summary + description** via `jira_get_issue` on the parent key. Review correctness against child + parent intent.
   - Also record: summary, status, issue type, priority, assignee, linked issues.
4. **Use that data in the review** — correctness-vs-spec must check the diff against description + comments + attachment evidence + parent scope (not summary alone). Flag 🟡/🔴 when the change ignores an AC/comment/attachment requirement or contradicts the parent.
5. **Triage attachment / security-report items** (when present) — do **not** treat “developer replied in Jira” as “fixed in code”. For each material finding, classify explicitly:
   - **fixed in diff** — code on this branch addresses it
   - **reply only** — explained / accepted risk / out of scope; no code change here
   - **report positive (good move)** — the document itself lists it as a security improvement (e.g. log `cleanse`, MIME sniffing). These are **not** leaks and must not appear as open vulnerabilities
   - **false / weak claim** — claim does not match this repo’s code (wrong path, already guarded); say so with evidence
   - **open sibling** — needs another client/repo/ticket (e.g. web must call a new API)
   Put this map in the HTML when the review is **full** mode (see Review modes). Skip the long table in **diff-only** mode unless the user asks.
6. **Ask the user only when needed**: no key found, Jira empty/vague after fetch, MCP/REST unavailable, or user paste conflicts with Jira (confirm which wins).
7. Do **not** invent the requirement only from the diff. Diff shows *what changed*; Jira (desc/comments/attachments/parent) defines *what should be true*.
8. After you have the desc, continue:
   - Check PR size (>400 lines? Ask to split)
   - Review CI/CD status (tests passing?)
   - Note architectural decisions relevant to the task
   - Open and skim project `AGENTS.md` for conventions that apply

In the HTML «شرح task» section include: Jira key, summary, **parent** (key + summary), **description** (or excerpt), **comments** (bullets with author/date when material), **attachments** (names + what you learned), and source (Jira MCP / REST / user paste / missing). If Jira was unavailable and the user declined a desc, record that and treat correctness-vs-spec findings as limited / FYI.

> For large diffs, pipe the diff through [`scripts/pr-analyzer.py`](scripts/pr-analyzer.py) using the correct base (`git diff origin/main...HEAD` in `adanest` only; `git diff origin/stage...HEAD` elsewhere) to triage complexity before reading.

### Review modes & user prompts

Default is **full** (Jira + attachments triage + diff). Honor explicit user narrowing or **lens** chips (can combine, e.g. `lens: diff-only, how-it-works`).

| Prompt / ask | Mode / lens | HTML / behavior |
|--------------|-------------|-----------------|
| (default) / full review | **full** | Task + findings-vs-status (if security attachments) + diff findings |
| “only review the code diff” / `diff-only` | **diff-only** | Short task blurb; **no** long security-report reconciliation; findings only from the diff |
| `/review answered-vs-fixed` or “was it fixed or only replied?” | **answered-vs-fixed** | Mandatory table: each Jira/attachment finding → `fixed in diff` \| `reply only` \| `report positive` \| `false/weak` \| `open sibling`. Comment ≠ fix. Stay critical; do not bias toward the developer’s story. |
| `/review how-it-works` | **how-it-works** | Section «چطور کار می‌کند؟»: mount/config gates, request flow, auth/signature, honest **threat model** (what improves vs what stays visible). Criticize overclaiming. |
| `/review how-front-uses` | **how-front-uses** | Section «فرانت / client چطور استفاده کند؟»: copy-pasteable `fetch`/helper examples, auth headers, signature-over-outer rules, multipart, don’ts. Contract-level, not internal helper names. |
| `lens: …` one-liner chips | combine | Parse chips from the user message; apply each. Supported chips: `diff-only`, `security`, `answered-vs-fixed`, `how-it-works`, `front` (alias `how-front-uses`), `syntax`, `full`. |
| “update HTML with …” | patch | Keep current mode; add/fix only the named section; reopen Chrome. |

**Prompt text to recognize (paste-friendly):**

```text
/review answered-vs-fixed
برای هر یافتهٔ Jira/attachment بگو: fixed in diff | reply only | report positive |
false claim | open sibling — جواب comment را با fix قاطی نکن. انتقادی باش؛
narrative نویسنده را بدون evidence نپذیر.

/review how-it-works
برای middleware/protocol مبهم: در HTML بگو چطور کار می‌کند +
threat model صادقانه (مثلاً URL wrap ≠ body encrypt).

/review how-front-uses
مثال request برای front/client + signature/auth notes + چه کار نکند.
روی contract بیرونی بنویس، نه شکل private implementation.

lens: diff-only | security | answered-vs-fixed | how-it-works | front | syntax | full
```

Still resolve Jira enough to know intent in **diff-only**; do not pretend attachment findings were fixed by silence.

In every mode: stay **critical** and **not biased to implementation** (§1 + §6) — findings cite observable contract / threat / AuthZ, not “looks clean.”

### Phase 3: High-Level Review (5-10 minutes)

1. **Architecture & Design** - Does the solution fit the problem?
   - For significant changes, consult [Architecture Review Guide](reference/architecture-review-guide.md)
   - Check: SOLID principles, coupling/cohesion, anti-patterns
   - Check: matches module/layer rules in `AGENTS.md` when present
   - Check: fits this project's integration model (shared integration vs `middle` vs bank middle)
2. **Performance Assessment** - Are there performance concerns?
   - For performance-critical code, consult [Performance Review Guide](reference/performance-review-guide.md)
   - Check: Algorithm complexity, N+1 queries, memory usage
3. **File Organization** - Are new files in the right places?
4. **Testing Strategy** - Edge cases covered? Tests assert behavior/contracts, **not** implementation details (§6)?
5. **AGENTS.md fit** - Does the approach violate stated stack, layer, API, error, or test rules?
6. **Permissions** - New/changed surfaces: who may call them, on which resources, and are deny paths tested?
7. **Legacy / sibling safety** - If rewrite work could affect `adanium`/`middle`/`backoffice` (or kilid bank stack), is the old path still safe?

### Phase 4: Line-by-Line Review (10-20 minutes)

For each file, check:
- **Logic & Correctness** - Edge cases, off-by-one, null checks, race conditions
- **Security** - Input validation, injection risks, XSS, sensitive data
- **Permissions** - AuthZ present and correct for this action/resource; no IDOR; guards match `AGENTS.md` patterns
- **Performance** - N+1 queries, unnecessary loops, memory leaks
- **Maintainability** - Clear names, single responsibility, comments
- **AGENTS.md** - Naming, layering, DTO/error/response shapes, and "what not to do" lists that apply to this file
- **Portfolio** - No wrong-stack imports (e.g. `adanest` → `middle`, kilid patterns in adanest, backoffice mismatch)
- **Tests** - Specs cover behavior/contracts; not biased to implementation (§6)
- **Reuse** - Before accepting new code, search for existing utilities/helpers that could replace it. Check adjacent files and shared modules for similar patterns. See [Universal Quality Guide](reference/code-quality-universal.md) for anti-patterns like parameter sprawl, leaky abstractions, nested conditionals, stringly-typed code, TOCTOU, and no-op updates.

### Phase 5: Summary & Decision (2-3 minutes)

1. Summarize key concerns
2. Highlight what you liked
3. Confirm correct-project / portfolio check (Phase 1) — name the repo, diff base (`origin/main` vs `origin/stage`), and any sibling impact
4. Confirm `AGENTS.md` double-check was done (or note that none exists)
5. Confirm permission checking was verified (or N/A with reason)
6. Confirm tests are behavior-focused, not implementation-biased (§6) — or N/A
7. For opaque protocol / middleware / gateway-style changes: confirm the HTML briefly explains **how it works** and **how clients/front call it** (see Deliverable)
8. Make clear decision:
   - ✅ Approve
   - 💬 Comment (minor suggestions)
   - 🔄 Request Changes (must address)
9. **Write all review comments to an HTML file under `/tmp`** (see Deliverable below) — do not leave them only in chat
10. **Open that HTML in Chrome** (see Deliverable) — do this after the file is written, before ending the review
11. Offer to pair if complex

### Deliverable: review HTML in `/tmp` (friendly Persian, Vazirmatn, syntax highlight)

Always write the review as a single HTML file:

`/tmp/code-review-<repo>-<branch-or-short-sha>.html`

(If the user names another path under `/tmp`, use that.)

**Language — friendly spoken Persian, SE words stay English:**
- Write like a teammate on chat: short, warm, clear ask. Colloquial OK (`خوبه`, `درست کن`, `بیاد بالا`).
- **Never Persianize SE concepts.** Keep the English word (Latin). Forbidden examples: نگاشت→`mapping`, بیلدر→`builder`, ریپازیتوری→`repository`, اکشن→`action`, اندپوینت→`endpoint`, گارد→`guard`, پارسistence-style calques, academic reviewese.
- Leave as English: `merge`, `builder`, `mapping`, `JSON`, `upload`, `persist`, `repository`, `holders`, `receivers`, `action`, `issue`, `endpoint`, `guard`, `DTO`, `service`, `diff`, `PR`, `spec`, `payload`, symbols like `depositOwner`.
- Persian only for human glue: خوبه، باید، قبل از، پیشنهاد، مشکل اینه که، …
- Paths, severity tags, code: verbatim.

❌ Bad (translated SE / stiff):
«قبل از merge باید نگاشت holders / receivers برای اکشن‌های انتقال اصلاح شود.»

✅ Good (friendly + English SE):
«قبل از merge، `mapping` مربوط به `holders` / `receivers` برای actionهای transfer و return رو درست کن.»

**Tone:** همکارانه — مشکل + دلیل کوتاه + پیشنهاد مشخص. کار خوب را هم بگو اگر هست.

**Required presentation:**
1. **Vazirmatn** for all Persian/UI text — load from a public CDN (e.g. Google Fonts or jsDelivr `vazirmatn`).
2. **Syntax highlighting** for every code sample — use Highlight.js or Prism from CDN; call `hljs.highlightAll()` (or equivalent) on load. Prefer `lang-typescript` / `lang-ts` / matching language class on `<pre><code>`.
3. `dir="rtl"` on `<html>` or main article; keep `<code>` / `<pre>` as `dir="ltr"`.
4. Self-contained HTML (CDN links OK). No repo commit of this file unless the user asks.

**Minimal document shape:**

```html
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
  <meta charset="utf-8" />
  <title>بررسی کد — …</title>
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/vazirmatn@33/Vazirmatn-font-face.css" />
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/highlightjs/cdn-release@11/build/styles/github-dark.min.css" />
  <style>
    body { font-family: Vazirmatn, sans-serif; line-height: 1.8; max-width: 52rem; margin: 2rem auto; padding: 0 1rem; }
    pre, code { font-family: ui-monospace, monospace; dir: ltr; text-align: left; }
    pre { overflow: auto; border-radius: 8px; padding: 1rem; }
    .blocking { color: #c62828; } .important { color: #ef6c00; } .nit { color: #2e7d32; }
  </style>
  <script src="https://cdn.jsdelivr.net/gh/highlightjs/cdn-release@11/build/highlight.min.js"></script>
</head>
<body>
  <article>
    <h1>بررسی کد: …</h1>
    <h2>نتیجه</h2>
    <p>…</p>
    <h2>شرح task</h2>
    <p>… (Jira KEY — summary؛ منبع: Jira MCP / REST / paste)</p>
    <h3>Parent</h3>
    <p>… (KEY — summary / desc؛ یا «ندارد»)</p>
    <h3>Description</h3>
    <p>…</p>
    <h3>Comments</h3>
    <ul>…</ul>
    <h3>Attachments</h3>
    <ul>… (نام فایل + یافته)</ul>
    <h2>پروژه صحیح در Projects</h2>
    <ul>…</ul>
    <!-- full mode + security/attachments: optional table -->
    <h2>یافته‌های گزارش vs وضعیت واقعی</h2>
    <!-- rows: fixed in diff | reply only | report positive | false/weak | open sibling -->
    <h2>موارد مثبت داخل خودِ گزارش (leak نیستند)</h2>
    <!-- only when the attachment lists improvements as good moves -->
    <!-- opaque protocol / gateway / middleware: explain mechanism + client usage -->
    <h2>… چطور کار می‌کند؟</h2>
    <h2>فرانت / client چطور استفاده کند؟</h2>
    <h2>نکات مثبت</h2>
    <ul>…</ul>
    <h2>یافته‌ها</h2>
    <h3 class="blocking">🔴 [blocking]</h3>
    <ul><li><code dir="ltr">path:line</code> — توضیح فارسی. پیشنهاد: …
      <pre><code class="language-typescript">// snippet</code></pre>
    </li></ul>
    <h3 class="important">🟡 [important]</h3>
    <h3 class="nit">🟢 [nit] / 💡 [suggestion]</h3>
    <h2>دسترسی و مجوزها</h2>
    <h2>تست‌ها (بدون bias به implementation)</h2>
    <h2>AGENTS.md</h2>
    <h2>شکاف‌های تأیید</h2>
  </article>
  <script>hljs.highlightAll();</script>
</body>
</html>
```

**HTML extras (when applicable):**
- **Security / audit attachments (full mode):** table «یافته‌های گزارش vs وضعیت واقعی» with the triage labels above; separate «موارد مثبت…» so report good-moves (log cleanse, etc.) are never listed as open leaks.
- **Opaque transport / gateway / wrap middleware:** short «چطور کار می‌کند؟» (mount conditions, unwrap flow, auth/signature implications) plus «فرانت / client چطور استفاده کند؟» with copy-pasteable request shapes. Be honest about threat model (e.g. moving secrets off the URL line ≠ encrypting the body).
- **diff-only mode:** omit the long report-triage tables; keep mechanism/client sections if they help understand the diff.

**After the file is written, open it in Chrome** (required):

```bash
google-chrome-stable "/tmp/code-review-<repo>-<branch-or-short-sha>.html"
# fallbacks: google-chrome, then chromium
```

Prefer `google-chrome-stable` or `google-chrome`. On failure, try `chromium` then report the path. Do not skip opening when Chrome/Chromium is available.

Chat: give the `/tmp/...html` path. That HTML file is the source of truth for comments — not chat-only prose.

## Review Techniques

### Technique 1: The Checklist Method

Use checklists for consistent reviews. See [Security Review Guide](reference/security-review-guide.md) for comprehensive security checklist.

### Technique 2: The Question Approach

Instead of stating problems, ask questions:

```markdown
❌ "This will fail if the list is empty."
✅ "What happens if `items` is an empty array?"

❌ "You need error handling here."
✅ "How should this behave if the API call fails?"
```

### Technique 3: Suggest, Don't Command

Use collaborative language:

```markdown
❌ "You must change this to use async/await"
✅ "Suggestion: async/await might make this more readable. What do you think?"

❌ "Extract this into a function"
✅ "This logic appears in 3 places. Would it make sense to extract it?"
```

### Technique 4: Differentiate Severity

Use labels to indicate priority:

- 🔴 `[blocking]` - Must fix before merge
- 🟡 `[important]` - Should fix, discuss if disagree
- 🟢 `[nit]` - Nice to have, not blocking
- 💡 `[suggestion]` - Alternative approach to consider
- 📚 `[learning]` - Educational comment, no action needed
- 🎉 `[praise]` - Good work, keep it up!

**Severity levels:** 🔴 / 🟡 / 🟢 are the three severity tiers used as the standard across all guides in this skill — 🔴 blocks the merge, 🟡 should be addressed, 🟢 is optional. The remaining markers (💡 / 📚 / 🎉) are non-blocking annotations.

## Language-Specific Guides

Load the guide that matches the code under review:

| Language/Framework | Reference File | Key Topics |
|-------------------|----------------|------------|
| **React** | [React Guide](reference/react.md) | Hooks, useEffect, React 19 Actions, RSC, Suspense, TanStack Query v5 |
| **Vue 3** | [Vue Guide](reference/vue.md) | Composition API, reactivity, Props/Emits, Watchers, Composables |
| **Angular 17+** | [Angular Guide](reference/angular.md) | Signals, Standalone, RxJS, Zoneless, templates, testing, route guards, HttpInterceptor |
| **Rust** | [Rust Guide](reference/rust.md) | Ownership/borrowing, unsafe review, async, cancellation safety, errors |
| **TypeScript** | [TypeScript Guide](reference/typescript.md) | Type safety, async/await, immutability, testing, module resolution, TS 5.x |
| **Python** | [Python Guide](reference/python.md) | Mutable defaults, exceptions, class attributes |
| **Django / DRF** | [Django Guide](reference/django.md) | Security, N+1 queries, Serializer anti-patterns, ViewSet, async views |
| **FastAPI** | [FastAPI Guide](reference/fastapi.md) | Depends, Pydantic v2, async correctness, sessions/N+1, auth vs authorization, tests |
| **PHP** | [PHP Guide](reference/php.md) | PHP 8.x types, PDO, security, Composer, PHPUnit/PHPStan |
| **Go** | [Go Guide](reference/go.md) | Errors, goroutine/channel, context, interface design |
| **Kotlin / Android** | [Kotlin Guide](reference/kotlin.md) | Coroutines, Flow, Jetpack Compose, null safety, leaks, architecture |
| **NestJS** | [NestJS Guide](reference/nestjs.md) | DI, layered architecture, DTO validation, Guard/Interceptor, circular deps |
| **C** | [C Guide](reference/c.md) | Pointers/buffers, memory safety, UB, secure coding, portability, tests |
| **C++** | [C++ Guide](reference/cpp.md) | RAII, smart pointers, C++20/23, constexpr, tests |

## Cross-Cutting Guides

Language-agnostic patterns applicable to all code reviews:

| Topic | Reference File | Key Topics |
|-------|----------------|------------|
| **Architecture Review** | [Architecture Review Guide](reference/architecture-review-guide.md) | SOLID, anti-patterns, coupling/cohesion, dependency direction |
| **Performance Review** | [Performance Review Guide](reference/performance-review-guide.md) | Web Vitals, N+1, algorithm complexity, memory leaks, caching |
| **Security Review** | [Security Review Guide](reference/security-review-guide.md) | SQLi, XSS, CSRF, SSRF, IDOR, command injection, cross-language examples |
| **Universal Quality** | [Universal Quality Guide](reference/code-quality-universal.md) | Reuse audit, parameter sprawl, leaky abstractions, nested conditionals, stringly-typed code, TOCTOU, no-op updates, redundant state |
| **Common Bugs** | [Common Bugs Checklist](reference/common-bugs-checklist.md) | Language-specific bug patterns, common pitfalls |
| **SQL Injection Prevention** | [SQL Injection Guide](reference/cross-cutting/sql-injection-prevention.md) | Parameterized queries, ORM safety, 6 languages, dynamic identifiers, detection |
| **XSS Prevention** | [XSS Prevention Guide](reference/cross-cutting/xss-prevention.md) | Output encoding, CSP, 5 frameworks, input validation vs encoding, detection |
| **N+1 Queries** | [N+1 Queries Guide](reference/cross-cutting/n-plus-one-queries.md) | Eager loading, batch fetching, DataLoader, 5 languages, detection |
| **Error Handling** | [Error Handling Guide](reference/cross-cutting/error-handling-principles.md) | Fail fast, error hierarchy, 7 languages, anti-patterns, logging |
| **Async & Concurrency** | [Concurrency Guide](reference/cross-cutting/async-concurrency-patterns.md) | Goroutines, async/await, actors, structured concurrency, 7 languages |
| **Review Best Practices** | [Code Review Best Practices](reference/code-review-best-practices.md) | Communication, reviewer mindset, giving feedback, severity labels |

## Additional Resources

- [PR Review Template](assets/pr-review-template.md) — PR review comment template
- [Review Checklist](assets/review-checklist.md) — quick reference checklist
