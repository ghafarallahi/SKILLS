# Changelog

## v0.6.0

Three new skills — `skill-gate`, `guardrail-hooks`, and `research` — and seven existing
skills hardened from a product-engineering audit and the obra/superpowers review.
Everything is additive; nothing you configured changes behavior. The set is now 24 skills.

### Upgrade

Plugin install:

```bash
claude plugin update codex-skills@skills
```

Symlink install:

```bash
cd ~/MyProject/SKILLS && git pull && bash hooks/install.sh
```

The installer links the three new skill directories; it changes nothing else.

### Added

- **`skill-gate`** — the admission test and growth law for this set. A candidate enters
  only by beating the current skills on a named axis with evidence; decline is the
  default; the standard ratchets up, never down. Every decline is recorded.
- **`guardrail-hooks`** — turn a rule into a hook. When a rule must hold on every turn,
  express it as a hook the harness enforces, not a sentence the model can forget.
- **`research`** — answer a question you do not already know. Rank the sources, read the
  one that originates the fact, cross-check the claims the answer depends on, and label
  each claim verified, inferred, or unknown with a corroboration note.

### Hardened

- **`codex-check`** — triage a REJECT before you act on it: test a rejected finding, let a
  passing test disprove a deterministic one, keep a race finding as inconclusive, and rate
  each survivor by impact and likelihood.
- **`review-changes`** — two probes to run on every change: authority reconciliation (the
  code acts on the requested value after an authority denied it) and identity correlation
  (a join on a key that is not stable under concurrent use).
- **`write-tests`** — two assertions that pass for the wrong reason: a test that stays
  green with the subject absent, and a pin on one substring of a condition.
- **`manager`** — a review focus in the task pack: up to five spec-silent input classes,
  each with its decided behavior and a test.
- **`target`** — list each scoping decision with its reason and the cost if it is wrong, so
  the expensive calls are audited first.
- **`offer-design`** — name the substitute first: the offer competes with the customer's
  current option, not with nothing.
- **`release`** — when no digest is readable, verify the serving build by a distinguishing
  marker, or report the deployment identity as unverified.

The `skill-gate` law, both audits, and the `research` review history are recorded in
`CODEX-REVIEW.md`.

## v0.5.0

Three new skills — marketing offers, page performance, store submission — and six
existing skills hardened from audits of garrytan/gstack and Google's Elephant-Goldfish
Model. Everything is additive; nothing you configured changes behavior.

### Upgrade

Plugin install:

```bash
claude plugin update codex-skills@skills
```

Symlink install:

```bash
cd ~/MyProject/SKILLS && git pull && bash hooks/install.sh
```

The installer links the three new skill directories; it changes nothing else.

### Added

- **`offer-design`** — Alex Hormozi's offer and pitch frameworks as honest checklists:
  the value equation, the offer stack, pitch structures, lead magnets. Marketing work
  only; a project's decision record overrides the register, and every claim must be
  sourceable — missing proof is omitted, never invented.
- **`perf-baseline`** — page performance measured inside a real browser: median of
  three runs under fixed recorded conditions, immutable dated baselines, relative
  regression thresholds (50% + 500 ms timing, 25% bundle), raw values only. Cached and
  cross-origin resources are handled explicitly.
- **`store-submit`** — App Store and Google Play on one principle: the agent prepares,
  the account holder decides. Builds and listings automated through the official APIs
  with encrypted credentials; profiles that can never start a review or rollout;
  every binding act (accounts, fees, agreements, questionnaire confirmations, the
  final submit) marked [user]. Volatile store facts carry their read date and defer
  to the linked official pages.

### Changed

- **`codex-check`** — a reviewer preflight (version compared to the newest published;
  access faults reported as reviewer-unavailable, never read as verdicts), a
  data-not-instructions boundary line in every review prompt, and a new rule: each
  review after a rejection reads fresh — the reviewer gets the artifact and the first
  round's findings, never the author's claims about the corrections.
- **`review-changes`** — hunks that weaken a test, snapshot, CI config, or lint rule
  get an explicit disposition; confirmed defects are searched at sibling call sites.
- **`root-cause`** — stop rules: three failed hypotheses, two reverts, or a five-file
  correction each stop the loop; a fix commits together with its regression test.
- **`ci-verify`** — a saved pass is stale after any edit to the files the checks
  consume.
- **`release`** — deploy proof is the version or artifact digest, never a 200; and
  decision records are compared with the shipped source before a release.
- **`target`** — decisions classify as mechanical, taste, or a change of the user's
  stated direction; the third is never decided silently. The step list no longer
  names a harness tool that may not exist.
- **`design-decision`** — the paraphrase test: a reader with no session context
  paraphrases the decision page before the user sees it.

### Tests

20 cases, unchanged. The plugin manifest now says 21 skills and v0.5.0.

## v0.4.0

Three new skills, a plugin install path, and a Stop-hook defect fix. Everything is
additive; nothing you configured changes behavior.

### Upgrade

Symlink install:

```bash
cd ~/MyProject/SKILLS && git pull && bash hooks/install.sh
```

The installer links the three new skill directories; it changes nothing else. Or install
as a plugin instead — the repo is now its own marketplace:

```bash
claude plugin marketplace add ghafarallahi/SKILLS
claude plugin install codex-skills@skills
```

Use one of the two, not both: each wiring runs its own review, so both together review
every turn twice. If you switch to the plugin, remove the symlinks and the two hook
entries that `install.sh` added to `~/.claude/settings.json` (a backup is in
`settings.json.bak`).

### Added

- **`minimal-code`** — write the least code that does the task: a solution order (no
  code, reuse, stdlib, platform, installed dependency, minimum new code), size-review
  tags, `ceiling:` markers for intentional limits with their upgrade condition, and a
  rule that every failure path ends visibly. A rewrite of the third-party "ponytail"
  idea without the persona, in this repo's controlled language.
- **`verify-api`** — read an interface from the installed system before calling it: the
  lock file, the installed declarations, or `--help`, never memory. Verified facts are
  recorded with their version; the lock file is a fact's defining source.
- **`design-decision`** — a structural choice (data model, library, protocol,
  integration channel) gets a one-page written decision — alternatives, the deciding
  constraint — surfaced before any code.
- **Plugin packaging** — `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`,
  and `hooks/hooks.json`. Hooks load from the plugin cache via `CLAUDE_PLUGIN_ROOT`
  with no `settings.json` merge.

### Changed

- **`write-tests`** — two new sections: deterministic tests (false clock installed and
  restored per test, wait on conditions not sleeps, seeded randomness, passes alone and
  in the suite) and test placement against the build graph (a test file in a routes or
  migrations directory becomes product code).
- **`write-docs`** — a bulk rewrite is lossy until each output is compared against its
  source.
- **`manager` / `context-budget`** — the manager writes one context pack per project
  (interfaces, conventions, verified baseline, traps) that workers read instead of
  re-reading sources; packs carry commit provenance and staleness rules; workers may
  `grep` a pack fact's defining source even in files they must not change.
- **`codex-check`** — `codex exec` calls now redirect stdin (`</dev/null`) and carry a
  timeout; without the redirect the call can hang indefinitely.

### Fixed

- **`codex-review.sh`** — a `cd` failure into the session's directory was swallowed, so
  a vanished workspace made the hook review whatever directory it ran from. It now
  exits silently when the workspace cannot be entered. Found by the new `minimal-code`
  failure-path rules; the regression test was proven to fail against the old code.
- **`relnotes.sh`** — six lines of blank-line trimming replaced by a one-line guard;
  identical output, covered by the existing test.

### Tests

20 cases, up from 19. The new case proves a vanished workspace reviews nothing.

## v0.3.1

The manager reports progress while it runs, and the repository checks its own README.

### Upgrade

```bash
cd ~/MyProject/SKILLS && git pull
```

No reinstall. The `manager` skill directory is already linked, so the pull alone updates
it. `check-readme.sh` is repository tooling and is not linked.

### Changed

- **`manager`** — a short status block after each change of state: one line per task with
  its model and verification state, and the spent tokens against the budget. Past 5 tasks
  it posts per group, not per transition; past 8 tasks it shows state counts. The block is
  chat text; the single push notification still comes only after the final verification.

### Added

- **`hooks/check-readme.sh`** — fails when a skill directory has no README row, or a README
  row links to a skill that does not exist. The check matches link targets, not raw text,
  so a row that names the path but links elsewhere is caught. It was the manager skill's
  first real run: two `sonnet` workers built the script and its test in parallel for
  approximately 128K worker tokens, and the mid-run Codex review caught a specification
  defect in the manager's own brief.

### Tests

19 cases, up from 18.

## v0.3.0

One new skill: `manager`. The session model coordinates a project instead of writing all of
it.

### Upgrade

Re-run the installer. It links the new skill; it changes nothing else.

```bash
cd ~/MyProject/SKILLS && git pull && bash hooks/install.sh
```

### New: the manager skill

For a project with more than one part, the session model becomes the manager. It divides
the work into small tasks, sends each task to the least expensive model that can do it
correctly, and verifies every result before integration. The user gets one notification
when the verified whole is ready for their final test.

The rules that control the cost and the correctness:

- A worker's report is data, not proof. The manager runs each task's check itself.
- A budget is set at the plan. When the total reaches twice the estimate, the manager
  stops and asks.
- Delivery waits for an independent Codex approval: the codex-review hook when it is
  installed, a manual `codex-check` run when it is not.
- A task smaller than its brief is not delegated. Small projects cost less without a
  manager.

The delegation mechanic was tested live before the skill was written: a `haiku` worker ran
this repository's test suite and reported `18 passed, 0 failed` for approximately 36K
tokens — approximately one tenth of the manager tier's price for each token.

To make the manager the default on your machine, add one line to your `~/.claude/CLAUDE.md`:

```
For any project or feature with more than one part, apply the `manager` skill.
```

The skill file conditions on tool availability: with the Workflow tool it runs pipelines,
without it it runs grouped Agent-tool batches. It works on both kinds of harness.

### Unchanged

Every other skill, both installed hooks, the installer, and the 18 test cases are
byte-for-byte identical to v0.2.2.

## v0.2.2

A maintenance script for this repository. Nothing that you install changes.

### Added

- `hooks/relnotes.sh` cuts one version's section out of this changelog, for use as GitHub
  release notes. Every release before this one retyped an `awk` one-liner to do the same
  thing, and one of those retypings left a blank first line in three published releases.

  ```bash
  bash hooks/relnotes.sh v0.2.2
  ```

  It ends the section at the next `## version` heading but keeps `###` sub-headings, and it
  exits 1 for a version it cannot find. An empty release body would publish with no error
  and nobody would see that the notes were missing.

### Unchanged

Every skill, both installed hooks, and the installer are byte-for-byte identical to v0.2.1.
An existing install needs nothing. `relnotes.sh` is not linked into `~/.claude`; it is a
tool for maintaining this repository.

### Tests

18 cases, up from 17. The new case asserts four behaviors of `relnotes.sh`, and each was
broken separately to confirm the case fails when it should.

## v0.2.1

The repository moved. No code changed — this release exists so the move is recorded
somewhere other than a commit message.

### If you already cloned it

Point your remote at the new location:

```bash
git remote set-url origin https://github.com/ghafarallahi/SKILLS.git
```

The previous location, `rekopad/SKILLS`, is archived and read-only. It keeps working for
reading and cloning, so nothing breaks if you do not do this — but it will never receive
another commit. Its README points here.

### Changed

- The README badges, the clone command in Quick start, and the release and workflow links
  now name the new repository. Following the old ones would have shown you the archived
  copy's release and CI status.
- A notice at the top of the README records the move.

### Unchanged

Every skill, both hooks, the installer, and the 17 test cases are byte-for-byte identical to
v0.2.0. An existing install needs nothing.

## v0.2.0

Two new skills, and every skill file rewritten in Simplified Technical English.

### Upgrade

Re-run the installer. It links the two new skills; it changes nothing else.

```bash
cd ~/MyProject/SKILLS && git pull && bash hooks/install.sh
```

Nothing breaks. The skill names, the hook paths, and the two `settings.json` entries are
unchanged, so an existing install keeps working without the pull.

### New skills

- **`context-budget`** — read the smallest slice that answers the question. Search before
  you read, read a range instead of a file, cap command output, send wide searches to a
  subagent. It also says when to read *more*: uncertainty is a signal to read more, and the
  budget never applies to understanding the problem.
- **`code-comments`** — comments that carry what code cannot: the reason, the invariant, the
  domain rule and where that rule authoritatively lives. Plus the rule that gets skipped —
  re-read the comments next to any code you change, in the same commit.

### All skill files are now ASD-STE100

Short sentences, active voice, one meaning per word, enumerations as lists, no metaphor. An
instruction that can be read two ways is a defect in a document whose only job is to be
followed.

**The rewrite lost instructions in 12 of 13 files.** Each file was compared against its
previous version, and the losses were real: "do not escape the input" for SQL, the
link-local ranges, rehearsing a rollback against restored production data, and a stop rule
that had collapsed from *any* irreversible action into five examples. Two rounds restored
them. [`CODEX-REVIEW.md`](CODEX-REVIEW.md) records what was lost and what came back.

If you had read a skill before, read it again — the wording is different everywhere, even
where the instruction is identical.

### Also

- A GitHub Actions workflow runs `hooks/selftest.sh` on every push and pull request. The
  README test badge now reflects a real run instead of a number kept by hand.
- `actions/checkout` is pinned by commit SHA, and the workflow has `contents: read` only.

### Unchanged

17 test cases, 5 hook scripts, and the same deliberate limits: it fails open, and it blocks
at most twice per session.

## v0.1.0

First tagged version. Nothing to upgrade from; this is what you get on a fresh install.

### What it does to your machine

`hooks/install.sh` symlinks 12 skills and 2 hook scripts into `~/.claude/`, and adds one
`PostToolUse` and one `Stop` entry to `~/.claude/settings.json`. Your existing settings are
copied to `settings.json.bak` before the file is rewritten, and nothing else in it is
touched. Requires `codex` (authenticated), `jq`, and `git`.

**After installing, every turn that leaves changed files is reviewed by Codex before it can
be reported as done.** A rejection is fed back for a fix rather than shown to you as a
suggestion. That is a real change to how the agent behaves — see
[Deliberate limits](README.md#deliberate-limits) before deciding.

### Included

- **Hooks** — `codex-review.sh` (Stop), `record-edit.sh` (PostToolUse), plus `install.sh`,
  `selftest.sh`, `reset-count.sh`.
- **Skills** — `target`, `codex-check`, `commit-message`, `pr-description`,
  `review-changes`, `write-tests`, `root-cause`, `refactor`, `write-docs`, `ci-verify`,
  `security-audit`, `release`.

### Limits worth knowing before you install

- **Fails open.** If `codex` is missing, crashes, or returns nothing parseable, the hook
  warns `changes are UNVERIFIED` and lets the turn end. It never wedges a session.
- **Two blocks per session.** After that it steps aside rather than looping; run
  `hooks/reset-count.sh` to re-arm.
- **Costs a Codex call** on every turn that leaves uncommitted changes. Committing is what
  ends a review cycle.
- **Your diff leaves the machine.** It's sent to Codex. `skills/codex-check` says to skip
  files carrying credentials, but nothing enforces that — review what you point it at.
- Outside a git repo it reviews the files the session wrote, capped at 30 per turn.

### Uninstalling

Remove the two entries from `~/.claude/settings.json` (or restore `settings.json.bak`) and
delete the symlinks under `~/.claude/skills/` and `~/.claude/hooks/`. Nothing else was
written.

### Verified

`bash hooks/selftest.sh` → `17 passed, 0 failed`, run against the tagged commit in an
isolated worktree, plus an install into a scratch `HOME` from that same tree.
