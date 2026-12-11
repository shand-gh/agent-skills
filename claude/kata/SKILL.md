---
name: kata
description: >-
  Manage software development work with kata, an agent-first ticket tracker. Use
  this whenever you start, plan, implement, or finish non-trivial software work
  in a kata-tracked workspace. SETUP: `/kata init` binds the workspace to a kata
  project (and loads this workflow). PLAN: decompose any feature request, bug report,
  or non-trivial task into kata tickets — top-level tickets are Mike Cohn user
  stories with Gherkin acceptance criteria; search existing tickets first.
  WORK: `/kata work ID [ID ...]` works explicit tickets in order.
  IMPLEMENT: `/kata goal` works the ready backlog, using bounded fresh workers
  and durable ticket handoffs by default; `--inline` keeps work in the current session. FINISH:
  commit (Conventional Commits)
  or merge, footer the kata ticket IDs, capture context as ticket comments, and
  file follow-up tickets for newly discovered work. Reach for this on essentially
  any non-trivial coding task.
---

# kata workflow

kata is a lightweight, agent-first issue tracker that acts as the shared issue
ledger for a workspace. This skill is the standard operating procedure for using
it across the full lifecycle of software work: **plan → implement → finish**.

Run `kata quickstart` any time you need a refresher on kata's own conventions;
the rules there (close asserts completion, search before create, eager closes,
typed evidence) always take precedence over anything summarized here.

Repository instructions and explicit user requests override this skill's generic
workflow, including its branch, commit, PR, merge, and verification defaults.

## Prerequisites (check once per workspace)

- Check `kata --version` and probe with `kata list --limit 1 --agent`. For an
  unregistered alias or missing binding, use Phase 0 when setup is requested.
  For connection errors, run `kata daemon diagnose --json`. Preserve workspace
  overrides and use `kata daemon recover` for a stopped local profile.
- Run from the workspace or pass `--workspace <path>`. Without a binding,
  target a known project with `--project <name>` or a qualified issue ref
  (`project#abc4`). Short IDs and full ULIDs work. Legacy numbers don't.
- Prefer `--agent` for ordinary reads and writes. Use `--json` for scripts and
  complete structured records. Check `kata cli search "<task>"` and command
  help for version-specific flags.
- Check `kata whoami --agent`. A daemon-authenticated actor can override
  `--as`, `KATA_AUTHOR`, `USER`, and Git identity. In a swarm, preserve
  launcher-provided `KATA_TEAMMATE` for attribution. It doesn't confer ownership.

---

## Phase 0 — Setup (`/kata init`)

When the user invokes **`/kata init`**, get this workspace ready to track work
with kata. Invoking it also pulls this whole skill into context, so it doubles
as "load the kata workflow for this session."

1. **Ensure a git repo exists.** The workflow bottoms out in git — `kata init`
   writes a trackable `.kata.toml` and edits `.gitignore`, kata auto-names the
   project from a git remote, and Phase 3 finishes work with commits/branch
   merges. Check with `git rev-parse --is-inside-work-tree`:
   - **Already inside a repo** (including a parent directory) → leave it as is.
     If it has a remote, kata can auto-name the project from it.
   - **Not a repo** → confirm with the user, then `git init` at the workspace
     root. Never create a repo silently, and never nest a new repo inside an
     existing one. A fresh repo has no remote, so kata can't auto-derive a name —
     you'll pass `--project` in step 3.
2. **Check existing bindings.** Inspect any ancestor `.kata.toml` and the
   probe result. A successful lookup can use a Git alias alone. Report the
   resolved project and stop if already linked. Resolve conflicting bindings
   before proceeding. Reserve `--replace` and alias `--reassign` for explicit
   requests to change an existing binding.
3. **Initialize** with `kata init --agent` to derive the name from a Git remote.
   Use `kata init --project <name> --agent` for an explicit name. Ask for the
   name if none can be derived. Review the resulting trackable `.kata.toml`
   and the `.gitignore` entry for private `.kata.local.toml`.
4. **Confirm** with `kata list --limit 1 --agent` and report the binding.
   If project hooks are requested, preview the contract and attention hooks
   with `kata agent-hook install claude --local --dry`. Omit `--dry` to apply.

---

## Phase 1 — Planning & ticket creation

Trigger this for **every feature request, bug report, or other non-trivial
task.** Trivial one-liners don't need a ticket; anything you'd want a future
session to understand does.

**Clarify before you write tickets.** When a feature's requirements are
ambiguous or underspecified, ask clarifying questions rather than guessing at
anything that affects ticket scope or acceptance criteria. Two rules:

- **One question at a time.** Don't batch a list of questions — ask the single
  most decision-relevant one, incorporate the answer, then ask the next only if
  still needed.
- **Always include a recommendation.** Pair each question with your suggested
  answer (and a one-line why), so the user can simply confirm or redirect.

### 1. Decompose into work items

Think about what work items must be completed to satisfy the request. Size each
one so it maps to roughly:

- **one git commit** for a small item, or
- **one feature branch** for a larger feature.

If a work item is usefully broken down further, track the smaller pieces as
**child tickets** (`--parent <ref>`) rather than inflating the parent.

### Verification design

**Ticket boundaries are not test-suite boundaries.** Do not create a test file,
end-to-end scenario, or full-suite gate merely because a ticket needs closure
evidence. Acceptance criteria describe behavior; Gherkin does not prescribe a
test layer or require every precondition to be established through UI gestures.

Before finalizing a non-trivial ticket's verification plan:

- Map its claims to existing coverage; identify the distinct gap before adding
  tests. Extend or consolidate existing scenarios when they cover the same
  behavior. Existing relevant tests can provide closure evidence without a new
  test dedicated to the ticket.
- Choose the lowest layer that proves each claim. Keep real integration checks
  where the claim depends on control wiring, rendering, lifecycle, persistence,
  or external effects. A model assertion alone does not prove a user flow or
  actual output works. Follow repository-specific evidence requirements.
- Distinguish prerequisites from interactions under test. Prepare unrelated
  state directly with deterministic, isolated fixtures; drive the real controls
  or external boundary when that interaction is the subject of the test. For
  persistence claims, verify durable state without reseeding it on relaunch.
- Specify affected checks, broader regression triggers, and expected cost when
  material. Use repository-defined smoke, feature, and full-regression gates.
  If none exist, select checks from the change's risks; do not make every ticket
  run the full suite by default. Honor explicit required gates; propose changes
  to an expensive policy rather than silently bypassing it.

Keep this proportional: a short verification note usually suffices. Do not add
planning ceremonies, fixed runtime budgets, or another approval step. More test
execution is not automatically stronger evidence.

### 2. Search before creating

Always search existing tickets first — both to avoid duplicates and to recover
context that previous implementation cycles left behind:

```bash
kata search "login race" --agent
kata search --project foo "auth refactor" --status open --agent
```

Search open and closed work by default. Try fewer distinctive terms if a
lexical search misses, since every word must match. Read promising hits with
`kata show <ref> --agent`. Reuse a matching issue. Link distinct related hits
via `--parent` or `--related`. Inspect look-alike refusals before using
`--force-new` for genuinely different work.

### 3. Create one ticket per work item

```bash
kata create "<title>" --body-file story.md \
  --idempotency-key "<stable-unique-key>" --agent
```

- Reuse the key and identical fields on retries within seven days.
- Use `--priority 0..4` (0 highest), or `--priority none` to override a client
  default. Use `--label` at creation and `kata label add` or `kata label rm` afterward.
  Set `--owner` only for an intended assignment.

**Top-level tickets are feature-oriented user stories, not dev tasks.** Each
top-level ticket body uses a Mike Cohn user story plus Gherkin acceptance
criteria (see template below). Development/implementation tasks belong **either**
as child tickets **or** inside the ticket body — never as the top-level story
itself.

### 4. Use relationships deliberately

Relationships are flags on `create`/`edit`, framed from the operating issue's POV:

- `--parent <ref>` — this issue is a sub-task of `<ref>`.
- `--blocks <ref>` — this must finish before `<ref>` can proceed.
- `--blocked-by <ref>` — `<ref>` must finish before this can proceed.
- `--related <ref>` — useful context, no ordering.

`kata ready` depends on `blocked-by` being accurate, so wire up dependencies as
you create tickets. Read the current parent before using `--remove-parent <ref>`
because the reference must match.

For requested deferrals, `kata schedule <ref> <date-or-time>` parks work until
then. `kata deadline <ref> <date-or-time>` sets a due date without parking it.
Pass `-` to clear either. For indefinite deferral use
`kata meta set <ref> someday true --json-value` and resume with
`kata meta unset <ref> someday`.

### 5. Write tickets that onboard a fresh session

Every ticket must contain enough context that a brand-new session can pick it up
cold: the why, the relevant files/components, constraints, and how "done" is
verified. Use this body template for top-level tickets:

```markdown
## User story
As a <role>, I want <action>, so that <business value>.

## Acceptance criteria
Scenario: <short name>
  Given <preconditions>
  When <event that triggers the action>
  Then <expected outcome>

(add more Scenario blocks as needed)

## Verification plan
<existing coverage and distinct gaps; affected checks and relevant real flows;
triggers for broader regression, with expected cost when material>

## Context / notes for implementers
<key files, components, prior decisions, links to related tickets [kata#ref],
gotchas, and any out-of-scope notes>

## Dev tasks (optional)
- [ ] <task>   (or split these out as child tickets)
```

### 6. Large context → a spec file

When a ticket needs more context than fits comfortably in its body, write a spec
file and reference it from the ticket body instead of inlining everything.

- **Location:** `./design/specs/` (create it with `mkdir -p ./design/specs` if
  missing).
- **Filename:** `YYYYMMDD_SCOPE-###_DESCRIPTION.md`
  - `YYYYMMDD` — today's date.
  - `SCOPE` — the work area / component in UPPERCASE (e.g. `BACKEND`, `API`,
    or the kata project name). It is *not* a kata ticket ref.
  - `###` — a per-day sequence number that **resets to `001` each day**. Pick
    the next value by listing `./design/specs/<YYYYMMDD>_*` and incrementing the
    highest (zero-padded to 3 digits).
  - `DESCRIPTION` — short kebab-case summary.
  - Examples: `./design/specs/20260616_BACKEND-001_db-refactor.md`, then
    `./design/specs/20260616_API-002_token-rotation.md` for that day's 2nd spec.
- In the ticket body, link the spec: `See ./design/specs/<file>.md for details.`

---

## Phase 2 — Implementing tickets

Choose `medium` effort for straightforward tickets and `high` effort when the
work needs deeper reasoning, such as ambiguous behavior, complex debugging, or
significant design decisions. Set the chosen effort when dispatching a worker if
the harness supports per-invocation effort; otherwise use the available session
setting. Respect a user-specified effort level.

`--inline` is a skill option, not a kata CLI flag. With it, perform ticket work
in the current conversation. Without it, use a fresh subagent for each ticket.
The ticket procedure and completion rules are the same in both modes.

### Explicit tickets (`/kata work <ref> [<ref> ...] [--inline]`)

When the user invokes **`/kata work <ref> [<ref> ...] [--inline]`**, work only
the named tickets, in the order given. This is an instruction through the skill,
not a `kata work` CLI subcommand. Accept short IDs or qualified references such
as `kata#abc4`; accept `--inline` anywhere among the arguments. Do not start a
`/goal` loop or select additional work from `kata ready`. If no reference is
given, ask which ticket to work.

By default, dispatch each ticket to a fresh foreground `kata-ticket-worker`
subagent and wait before starting the next. Give it only the ticket reference
and workspace path. This installed agent preloads the kata skill and has a
`maxTurns` limit; its partial result is a handoff, not a reason to resume that
agent. If actionable work remains, inspect the latest ticket handoff, then
start a **new** worker for the same ticket. If there is no handoff, have that
worker inspect the working tree. Never pass an old worker's transcript to its
replacement. If the agent is unavailable, use a fresh general-purpose subagent
with the same handoff rules and report that the turn limit was not enforced.
With `--inline`, follow the procedure yourself. After
each ticket, check its recorded state. Proceed to the next explicit reference
only when this one is closed, blocked on user input, or cannot make further
progress; report any unfinished ticket. If Claude reports a usage limit, stop
dispatching and leave remaining refs for a later invocation. Stop after the
last reference.

### Ticket procedure (one assigned reference)

This procedure applies in a dispatched worker or the current conversation when
`--inline` is selected. Work only the assigned ticket before returning to the
caller or moving to the next explicit reference. Do not dispatch again from
inside a worker.

1. Read `kata show <ref> --json`, including the full body, comments,
   relationships, referenced guidance, and repository instructions. If already
   closed, report its status rather than reopening it automatically. If it is
   a parent with open children, report that it is not yet ready for parent
   completion; do not expand the assignment to its children.
2. Check blockers, deferrals, and `kata status <ref> --agent` for the owner,
   hold, and effective actor. Skip other workers' claims and unmet prerequisites.
   For unowned work run `kata claim <ref> --if-unowned --ttl 2h --agent`.
   Recheck status on conflict. Never force a takeover. A shared actor alone
   doesn't prove this session owns the work. Resume a confirmed handoff or
   assignment and renew your timed claim before expiry with
   `kata claim <ref> --ttl 2h --agent`. Recheck ownership after interruption.
   An expired timed claim can surface as `needs-human`. Inspect the handoff
   and working tree before reclaiming available work.
   On watched work set `work.attention` to `ok` while active and record
   `work.branch` for branch work. Only update your own open ticket's work
   metadata. Follow repository branch and PR rules.
3. Complete the implementation and the ticket's verification plan. Favor simple
   designs, remove superseded code and tests while preserving still-required
   assertions, and avoid unrelated changes. Verify actual behavior at the
   appropriate layer; a test of the suspected cause alone does not establish
   that the user's reported flow works. Reuse relevant evidence and broaden
   testing only as required by the ticket, repository, or changed risks.
   During long work, add concise progress comments at meaningful milestones so
   a fresh worker can continue without the current transcript. Include the
   branch, commit or uncommitted files, verification run and results, decisions,
   and exact next action. Refresh the handoff before a long test or planned stop.
4. Before declaring a blocker, finish all implementation and verification that
   can proceed independently of the missing input. If hardware verification,
   user acceptance, or another prerequisite remains, leave the ticket open,
   record completed work and evidence, and follow Phase 3's handoff steps.
   Do not claim an unverified outcome.
5. If stopping before completion for a worker limit, usage interruption, or
   other recoverable reason, leave the ticket open. Record or update the
   handoff per Phase 3 and release ownership unless another active worker
   is taking over immediately. This is partial work, not a user blocker; do
   not add the `blocked` label merely to remove it from `kata ready`.
6. Otherwise, finish the repository's delivery workflow and close with typed
   evidence per Phase 3. Record a concise outcome with the ticket reference,
   status, changes, verification, PR or commit reference, and anything requiring
   the user's attention. Follow-up tickets may capture discoveries per Phase 3,
   but are not authorization to implement additional work.

Example user message:

```text
/kata work 9dff 7b2a
/kata work 9dff 7b2a --inline
```

### Backlog loop (`/kata goal [--inline]`)

When the user invokes **`/kata goal [--inline]`**, work the ready backlog to
completion. This is an instruction through the skill, not a `kata goal` CLI
subcommand. The `/goal` continuation runs in the parent. By default, the parent
dispatches each ticket to a fresh worker; with `--inline`, it performs the
ticket procedure itself.

An agent cannot set `/goal` mid-turn. Present the command below for the user
to run after substituting the selected mode. Once active, Claude iterates until
its goal evaluator confirms the condition.

**Command to present to the user (replace `[MODE]` with the selected mode):**

```
/goal Work the ready kata backlog. Each turn, follow the skill’s backlog iteration to choose one actionable ticket, descending to a ready child when needed. [MODE] After the ticket, inspect its recorded state and repeat with the latest `kata ready --json`. Audit the unfiltered ready list before stopping. Finish only when the ready list is empty or only user-blocked work and its waiting parents remain. Report other holds as a pause. Print the final `kata ready --json` output.

For each ticket, read its full body, comments, referenced guidance, and repository instructions; follow the kata skill's Ticket procedure, satisfy acceptance criteria, verify, and close with typed evidence. If my input is needed, complete independent work first and follow the skill’s handoff steps for blocked work. In worker mode, resume partial work from the ticket handoff with a new worker on the same ticket; never resume a large worker session. If Claude reports a usage limit, stop dispatching until it resets. Do not treat a worker summary alone as proof of completion.
```

Use one of these exact substitutions for `[MODE]`:

- Default: `Dispatch it to a fresh foreground kata-ticket-worker subagent with no inherited conversation history. Pass the reference and workspace path and wait for its concise result. If unavailable, use a fresh general-purpose subagent with the same handoff rules. Keep implementation and test logs in the worker's context.`
- `--inline`: `Follow the kata skill's Ticket procedure for this ticket in the current conversation. Do not dispatch a subagent.`

**Backlog iteration:**

1. Use `kata next --unowned --no-label blocked --agent` for the highest-priority
   candidate. For alternatives use `kata ready --unowned --no-label blocked --json`
   (recently updated first). Open blockers, future schedules, and `someday`
   exclude work from both commands. A deadline or label alone doesn't.
2. Check for pending review, open PRs and unresolved handoffs before dispatch.
   In default mode filter `kata show <ref> --json` to selection fields including
   status, labels, work metadata, and children. Leave full context to the worker.
3. Parent links don't gate readiness. If a parent has open children, choose a
   ready, available child or move to another candidate. The daemon refuses
   parent closure until all children close. Then review child evidence against
   the combined behavior and verify remaining integration risks. Rerun checks
   when later changes invalidate evidence or a required gate calls for it.
4. In default mode, dispatch the selected ticket to a new foreground
   `kata-ticket-worker` subagent; give it the reference and workspace path.
   Wait for its result before dispatching another worker. With `--inline`, follow **Ticket
   procedure** in this conversation. Workers sharing a checkout must not edit
   in parallel.
5. Check the recorded status with `kata show <ref> --json`, filtered in default
   mode. If the worker returned actionable partial work, read its latest handoff comment
   and dispatch a fresh worker for the **same** ticket; never resume its session.
   If it stopped abruptly without a handoff, have the fresh worker reconstruct
   progress from the ticket and working tree before changing code. If Claude
   reports a usage limit, stop launching workers until usage resets; then start
   a fresh worker from the handoff. If work repeatedly fails without progress,
   report the obstacle and leave the ticket open; do not claim goal completion.
   Keep only a short outcome in the parent transcript. Re-run `kata ready
   --json` after each completed or blocked ticket.
6. Audit `kata ready --json` without filters, including owned tickets and
   blocked labels. Resume confirmed handoffs and recheck stale holds. Remove
   a resolved blocker with `kata label rm <ref> blocked --agent` when appropriate.
   Finish when empty or only user-blocked work and its waiting parents remain.
   If only other workers' claims or external waits remain, report a pause.

> The user's original framing for this loop: *"Iterate over new kata tickets
> ready for work using `kata ready` and perform work necessary to close them
> according to their acceptance criteria. Continue to do this until all tickets
> are either completed or have been blocked on actions that require actions from
> me."*

---

## Phase 3 — Finishing tickets

Close each ticket as soon as delivery and verification are complete. If the
daemon enforces optional sibling-close throttling, respect the refusal and
retry when eligible.

### 1. Land the code

Pick the unit of delivery by the ticket's size:

- **Small standalone ticket → a single commit on the default branch.**
- **Larger feature (a top-level story, usually one with child tickets) → a
  feature branch.** Create it off the default branch *before* starting the
  feature's first child, land each child's commit on it, and merge it back only
  once the feature is done and **all its children are closed**:

  ```bash
  git switch -c feat/<parent-ref>-<short-slug>   # e.g. feat/96p3-moving-snake
  # ... land each child's commit on this branch ...
  git switch <default-branch>
  git merge --no-ff feat/<parent-ref>-<short-slug>
  git branch -d feat/<parent-ref>-<short-slug>
  ```

- Either way, use **Conventional Commits** (`feat:`, `fix:`, `refactor:`,
  `docs:`, …) with the relevant kata ticket IDs in the **commit footer**:

  ```
  feat(auth): guard against Safari double-submit on login

  <body explaining what and why>

  Refs: kata#abc4, kata#d4ex
  ```

### 2. Close the ticket with evidence

Closing asserts the work is complete. Only close work you've completed and
verified. Report what ran, its result, which claims it proves, and material
limits (including destination or external environment when relevant). Explain
non-obvious test selection briefly; never imply an unrun full suite passed.
Evidence from existing checks is valid when applicable to the delivered change;
reuse earlier results only when intervening changes have not invalidated them
and required gates allow it. Eager closure means closing once sufficient
verification is complete, not inventing a fresh full-regression gate per ticket.

```bash
kata close <ref> --done --message "<scope and verification, at least 40 characters>" \
  --commit <sha> --test "<command>" --idempotency-key "<stable-close-key>" --agent
```

If the PR is still open, follow the handoff below. For a merged PR include `--pr <url>`.
Repeat evidence flags as needed. Use `--dry` to validate and reuse the same key for an identical retry after a lost
response. For a completed audit requiring no changes use `--audit-no-change`
with a 40+ character message, `--reviewed <path>` and
`--evidence "no-change-audit:<finding>"`.

### 3. Hand off unfinished work and preserve findings

An open, unmerged PR keeps the ticket open. Store its URL with
`kata meta set <ref> work.pr_url <url> --agent`. Before stopping unfinished
work, record live status on the open ticket. Use `needs-human` for input or
review, `stuck` for an obstacle, and `ok` for an active continuation.

```bash
kata meta set <ref> work.attention needs-human --agent
kata meta set <ref> work.attention_msg "<what remains and who can act>" --agent
kata label add <ref> needs-review --agent
```

Add `kata label add <ref> blocked --agent` for a real blocker. Release your
claim with `kata unassign <ref> --expect-owner <your-actor> --agent` after
checking status, unless handing directly to a continuing worker. Bare
`unassign` can clear someone else's claim.

Comment only for durable findings, decisions, evidence or handoffs. Use a
quoted heredoc to preserve shell metacharacters. Add `--reply c:<id>` for a
specific thread. Correct your own comment with `kata comment edit`.

```bash
kata comment <ref> --body-stdin --agent <<'EOF'
<finding or checkpoint, verification results and next action>
EOF
```

### 4. File follow-up tickets

If the work uncovered **other major work outside this work item**, create new
tickets for it (go back to Phase 1 for those). Link them with `--related <ref>`
to the ticket that surfaced them. Don't silently scope-creep the current ticket.
