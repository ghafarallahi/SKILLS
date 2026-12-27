# Codex review of the skills

Every skill in `skills/` was submitted to Codex (`gpt-5.6-sol` via `codex exec`) for an
independent verdict, revised against the findings, and resubmitted. This records what it
found, what changed, and what was declined — including where Codex was wrong.

Reproduce a single verdict with:

```bash
codex exec --skip-git-repo-check "Read $PWD/skills/<name>/SKILL.md. It is a workflow skill
for an AI coding agent. Judge it hard on three things: (1) would following it measurably
improve the code or the process, (2) is any instruction wrong, harmful, vague, or
unfalsifiable, (3) what single thing is missing that would matter most. End with exactly one
line: SKILL_VERDICT: SOUND or SKILL_VERDICT: NEEDS-WORK"
```

## Result

| Skill | Round 1 | Round 2 | Round 3 |
|---|---|---|---|
| `commit-message` | NEEDS-WORK | **SOUND** | — |
| `review-changes` | NEEDS-WORK | **SOUND** | — |
| `pr-description` | NEEDS-WORK | NEEDS-WORK | **SOUND** |
| `write-docs` | NEEDS-WORK | NEEDS-WORK | **SOUND** |
| `target` | NEEDS-WORK | NEEDS-WORK | held |
| `root-cause` | NEEDS-WORK | NEEDS-WORK | held |
| `refactor` | NEEDS-WORK | NEEDS-WORK | held |
| `write-tests` | NEEDS-WORK | held | — |
| `codex-check` | NEEDS-WORK | contested | — |

**On round 1 being 9/9 NEEDS-WORK:** the prompt asked "what single thing is missing", and
any missing thing forces the negative verdict. A unanimous first round says more about the
question than about the skills. The findings inside it were still worth having.

**Added later under the skill-gate law:** the `research` skill, taken to Codex APPROVE over a
much longer run with a clean-prompt loop and a four-lens panel. Its story is in
[The research skill](#the-research-skill) at the end of this file.

## What changed

- `codex-check` — a redaction rule (`.env`, key material, tokens, customer data never leave
  the machine) and a requirement to send test results alongside the diff.
- `commit-message` — don't invent a rationale; if the why isn't in the history, ask or omit.
- `pr-description` — discover the base branch instead of assuming `main`; use the repo's PR
  template if it has one; keep secrets out of pasted output.
- `review-changes` — a defect you can argue mechanically but not reproduce (a race, a TOCTOU
  window) is reportable as *reasoned rather than reproduced*; separate what the diff broke
  from what was already red.
- `refactor` — behavior means everything observable from outside, including API
  compatibility and performance; removing a public export is a behavior change, not a
  deletion.
- `root-cause` — a flaky bug gets measured, not wished away: same trial count before and
  after, quoted as a fraction.
- `target` — verification before reporting, with the command and its result line kept as
  evidence.
- `write-docs` — three exceptions to "run every command" (destructive, credentialed,
  privileged), and state the prerequisites.
- `write-tests` — revert the fix *reversibly* (stash, worktree, copy) rather than hand-editing
  the live file; baseline the full suite so a new green isn't hiding three new reds.

## Declined, with reasons

- **"Fail-first testing and deliberate code-breaking are overbroad"** (`write-tests`). That
  rule is the skill. It's now reversible, which was the legitimate half of the objection.
- **"Rule of three is too absolute"** (`refactor`), **"harmful absolutes"** (`root-cause`),
  **"smallest possible steps"** (`target`). These are deliberately sharp heuristics. Hedging
  every rule into "consider possibly" produces a document that can't be followed or
  violated, which is worse than one that's occasionally too strict.
- **"Platform-specific tool names"** (`target`). `TaskCreate` and `AskUserQuestion` are the
  actual tools in this harness. Naming them is correct here.
- **`codex-check` "still lacks redaction guidance and test-result requirements."** Both were
  added before that round; the file contains them at lines 39 and 43. Verified rather than
  accepted — which is what `review-changes` asks of any finding.

## Gaps Codex identified in the set

1. **CI/build verification** — tests, lint, type checks and build in a reproducible
   environment before merge. *Since added: [`ci-verify`](skills/ci-verify/SKILL.md), SOUND on
   the second round — its first draft told you to `git stash -u` before running checks, which
   would have verified the base instead of the candidate.*
2. **Security and dependency auditing** — vulnerabilities, exposed secrets, supply-chain
   risk. *Since added: [`security-audit`](skills/security-audit/SKILL.md), SOUND on the second
   round — Codex corrected "any unvalidated path is a finding" (safety comes from how the
   sink is called, not from an upstream filter) and supplied the business-logic abuse
   section the first draft lacked entirely.*
3. **Release and deployment** — versioning, changelogs, migrations, rollout and rollback.
   *Since added: [`release`](skills/release/SKILL.md), SOUND on the second round — Codex
   caught that "steps 1–4 are individually reversible" overclaims (a backfill that overwrites
   is a one-way door in reversible clothing) and supplied build-once/promote-the-same-digest,
   which the draft omitted.*

All three gaps are now closed. Each new skill went through the same loop: draft → Codex
verdict → revision → confirmation. All three were NEEDS-WORK on the first pass, and in every
case the finding was a real defect rather than a matter of taste — an unsafe `git stash`,
a wrong claim about what makes a sink safe, and an overstated reversibility guarantee.

## The manager skill

`manager` (added 2026-08-15) went through the same loop. Round 1: NEEDS-WORK — the
smaller-tier-first rule invited predictable failures, and there was no cost ceiling; both
were corrected (tier matched to task type first; a budget with a stop-and-ask threshold at
twice the estimate). Round 2: SOUND.

The Stop hook later rejected it for naming a "nonexistent Workflow tool". That finding is
incorrect for this machine — the Workflow feature's accepted-usage marker sits in the local
settings, and the tool is in the live session schema — but it is correct for harnesses
where the plan-gated tool is absent. The skill now conditions on availability and gives the
Agent-tool fallback, so it is correct on both kinds of harness. Verified rather than
accepted, in both directions.

The context-pack additions (2026-08-23) went through the loop again. Round 1: NEEDS-WORK —
a digest without provenance goes stale; the pack now names its commit, the manager
refreshes it after interface changes, and workers verify pack facts with `grep`. Round 2:
SOUND. A month later a newer Codex model re-reviewed the same commit and found a P2 the
older model missed: workers were permitted to read only the files they change, so a stale
pack fact about a dependency's signature was unverifiable. The fix permits a targeted
`grep` of a fact's defining source, including files the worker must not change. Verdict on
the fix: APPROVE. Two lessons: a reviewer upgrade is a reason to re-review, and a read
restriction must never forbid the check that another rule requires.

## The minimal-code skill

`minimal-code` (added 2026-10-03) is a rewrite of the third-party "ponytail" plugin for
this system: the solution ladder, the over-engineering review tags, the ceiling-marker
debt convention, and the report discipline — without the persona, the intensity levels,
or the benchmark scoreboard, and in STE. Codex compared it against the original.
Round 1: NEEDS-WORK, five real losses — review/design/library triggers, the shared-cause
correction rule, the marker's required replacement, the trivial-one-liner test exemption,
and an ambiguous "read each file" that contradicted `context-budget`. All five were
restored or disambiguated. Round 2: SOUND, no new contradiction. The STE lesson held a
second time: a rewrite loses content, and only a comparison against the source finds it.

Field test (2026-10-03), on `hooks/` — 7 scripts, 776 lines. Claude's audit: nothing to
cut, two intentional limits lacking proper markers (both now carry `ceiling:` comments).
Codex's cross-audit of the same files disputed the "nothing to cut": one `shrink` in
`relnotes.sh` — the awk trim buffer duplicated what `$()` substitution already does.
Verified on edge cases, applied, suite green. Countable result: six logic lines removed,
two markers added, one reviewer disagreement — which is the system working.

## The reliability round

Six additions from a three-survey research pass (repo failure audit, community skill
collections, engineering literature), ranked by one rule: does it prevent a failure this
repo actually hit? New skills: `verify-api` (interfaces read from the installed system,
never memory — three repo-hit failures) and `design-decision` (the empty design slot in
the lifecycle; every downstream skill passes on correctly-built wrong code). Extended:
`write-tests` (deterministic tests; test placement against the build graph),
`write-docs` (a bulk rewrite is lossy until compared), `minimal-code` (every failure
path ends visibly). Declined with reasons: worktree isolation, tool-call budgets,
parse-don't-validate, mutation testing, and five more — no repo-hit evidence, or already
owned by an existing skill.

Codex: round 1 NEEDS-WORK (three P2s — retry rule vs declared error types, logged
fallback vs silent success, build checks unconditional); round 2 NEEDS-WORK (stored
facts vs the check-at-the-defining-source rule); round 3 SOUND, after the lock file was
defined as an interface fact's defining source.

Field tests, same day: `verify-api` retrieved `dismissTo` from the installed
expo-router 57.0.15 declarations and confirmed all three codex CLI flags the hook uses
survive 0.156.1; the fact is recorded with its version in the project's facts file.
`write-tests`' alone-and-in-suite rule held on a real suite (278 tests). The
`minimal-code` failure-path audit of our own hooks found one real silent failure: a
swallowed `cd` error let the Stop hook review whatever directory it ran from. The test
was written first and failed against the unfixed hook; the fix is one guarded exit, by
stated decision. Codex: APPROVE. Suite: 20 passed, 0 failed.

Chain test (2026-10-03), one real feature on the Foobia app: `design-decision` wrote
row #14 (an in-app due card; notifications rejected because they cannot be verified on
this machine), `verify-api` grounded the pack in installed interfaces, the manager
proved the baseline and briefed two workers off one context pack, `minimal-code` kept
the change to a pure selector plus one card with zero new dependencies, and the
`write-tests` rules held (fixed clocks, mutation-proven tests, placement outside the
routes directory). Codex rejected round 1 with two real integration defects —
stale-on-foreground and a card outside the scroll container — and approved round 2.
Worker tokens: ≈186K for the feature; the pack held and neither worker re-read sources
the pack already carried.

## The offer-design skill

`offer-design` (added 2026-10-08) encodes Alex Hormozi's published offer and pitch
frameworks as STE checklists — no persona, a scope guard that keeps it out of
application copy and defers to a project's decision record in regulated registers, and
an honesty rule: empirical claims need a measurement, business terms need the approving
record, and missing proof is omitted, never invented. Codex round 1: NEEDS-WORK with
eight findings, each cited against Hormozi's own published checklists — an invented
lever ranking, a wrong strongest-guarantee claim, a narrowed naming formula, an
unlabeled adaptation of the ad structure, "free" excluding low-cost magnets, an
overbroad measurement rule, a trigger/body mismatch, and two over-long sentences.
Round 2 caught the performance-guarantee definition still wrong. Round 3: SOUND. The
pattern held again: an author's compression of someone else's framework drifts, and
only a source-grounded comparison catches it.

## The gstack round

A six-agent audit read all 57 skills of garrytan/gstack (136K stars) against this
system. Verdict: one adoption, five one-rule extensions, the rest skipped — most of
gstack's surface is persona-heavy duplication of what the Stop hook and the 19 skills
already enforce, and several mechanisms (composite health scores, scrape-by-default,
per-skill telemetry) contradict this repo's rules outright. Adopted: `perf-baseline` —
in-page metrics, median of three under fixed conditions, immutable baselines, relative
thresholds, raw values only. Extended: `review-changes` (gate-integrity dispositions,
sibling sweep), `codex-check` (reviewer preflight, data-not-instructions boundary),
`root-cause` (stop rules), `ci-verify` (evidence staleness), `release` (deploy proof is
the source identity), `target` (mechanical / taste / user-direction decisions).

Codex: round 1 NEEDS-WORK, nine findings including a P1 — cached loads zero
`transferSize` and hide bundle growth; round 2 caught two residuals (cross-origin
hidden sizes, an overclaimed repair); round 3 SOUND. During round 1 the reviewer itself
failed — the Codex default model moved to one the account cannot use — and the
just-written preflight rule diagnosed and repaired it (CLI 0.156.1 → 0.163.0) within
minutes of existing.

Field test, same day: three warm-cache runs of a real page through the browser pane.
The skill's failure rules fired correctly — the cold run was excluded as
non-comparable, cached resources forced the recorded `decodedBodySize` fallback, two
cross-origin resources were counted as hidden, and the absent first-contentful-paint
was recorded as a failed metric instead of passed over. A measurement system is tested
by what it refuses to claim.

## The store-submit skill

`store-submit` (added 2026-10-26) takes an app to the App Store and Google Play on one
principle: the agent prepares, the account holder decides. Two web researchers grounded
it in the current official pages; every volatile fact carries its read date and defers
to the linked page. Maximum automation runs through the official APIs only — EAS
builds and submissions, `eas metadata:push` for listings, the Play Edits API — with
credentials held encrypted and an end state where the user checks a populated console
and presses submit. Codex round 1: NEEDS-WORK with eight findings, four P1 — the
automation as first written could push binding questionnaire answers, start a review
or rollout, accept an unencrypted credential file, and leak demo credentials into
tracked metadata; plus a false API ceiling (Data safety has one) and a misattributed
validation claim. All eight fixed; round 2: SOUND. The lesson of the round: in an
automation skill, the dangerous defects are not wrong facts but missing boundaries.

## The goldfish round

Three rules adapted from Google's Elephant-Goldfish Model (Apache-2.0), after reading
its repo: `codex-check` — each review after a rejection reads fresh, with the artifact,
the first round's findings as written, and never the author's claims about the
corrections; `design-decision` — the paraphrase test, where a reader with no session
context paraphrases the decision page before the user sees it; `release` — decision
records compared with the shipped source. Declined from EGM: installing the plugin
itself (persona-styled, same-vendor reviewers, overlaps three of our skills) and its
ten-reviewer roster.

The loop itself proved the first rule. Rounds two to four ran fresh — files, prior
findings, the same question, no fix list — and the fresh rounds kept finding what
primed rounds had passed: modal verbs, metaphors, and a 21-word sentence from round one
that a "confirm the fixes" prompt would have waved through. Round four found no
contradiction and no ambiguity, and offered two formatting nits (bullet-listing
two-item inline alternatives) that the repo's own practice keeps as prose; both are
declined with that reason, matching the two-blocks-then-step-aside design of the hook.

## The store-submit field test

`store-submit` ran its agent half on the real Foobia app (2026-11-23). The skill's
checks found real defects before any store did: three template purpose strings for APIs
the app never uses — which Viro's config plugin silently re-injects, so the fix is a
local plugin verified on the generated Info.plist; a listing name four characters over
both stores' cap; a "no data collected" plan that ARCore's documented collection
contradicts; "nothing leaves the phone" claims that OS backups and ARCore made false in
the shipped legal screen; and a non-AR promise the session code does not keep. Six
fresh-handed review rounds (per the goldfish rule) drove the loop; the reviewer
escalated from config to resolved-config to generated-plist verification, and round six
returned APPROVE. Foobia commit 4bd0581. The [user] gap list — URLs, enrollment,
account type, credentials, device test, the prominent in-app ARCore notice — is in the
project's STORE-SUBMISSION.md. The lesson: a store-prep skill earns its place by what
it refuses to declare.

## The skill-gate skill

`skill-gate` (added 2026-11-24, at the user's direction: "don't add anything lower
than our ability") turns the set's recorded practice into law: an addition must beat
the current system on a named axis with evidence, decline is the default, third-party
material is rewritten and never imported, nothing counts before a SOUND review plus a
recorded field test, the standard only increases, and the user's stated working style
overrides popularity. Codex: four rounds to SOUND — round 1 caught a rule that would
have rejected the extensions the set itself prefers, an unnamed re-audit trigger, and
style faults; rounds 2–4 ran fresh and polished the rest.

Field test, same day, on a live candidate: the aitmpl.com "Brainstorming" skill
(obra/superpowers adaptation, 11.8K downloads). The gate's verdict: DECLINED — it
prevents no failure this system met (its alternatives-first design page, approval
gate, and builder check are `design-decision` plus the paraphrase gate already here);
it is weaker on the only new axis it offers; and its one-question-per-message
interview contradicts the user's stated ask-once-run-to-end style, which section 5
names as a decline reason on its own. Download count noted and given no weight. The
decline matches the decision the user made before the gate existed, now with the
reasons on record.

## The product-engineering round

A five-agent audit read all 38 skills of phuryn/product-engineering (MIT, shipped from
three live products), the closest peer system to this one: same
decide/build/independent-review/release spine, its own rejected.md. The gate's verdict:
24 skipped (vendor-locked backends, GTM consulting needing customer interviews,
Windows, UI already covered), 12 converge, and the real surplus is one adopt and five
folds. `work-humanizer` was declined as the second adopt - a prose utility below the
engineering bar, and the session already carries social humanizer skills.

Adopted: `guardrail-hooks` - how to author an enforced guard, the one clear gap in a
system that runs enforced hooks and whose CLAUDE.md demands memory-rules become code;
distilled to the decision table and the writing discipline, the vendored scripts left
behind. Folded: `codex-check` (triage a REJECT - disprove a deterministic finding by a
sensitive test, keep a race inconclusive, rate by impact and likelihood),
`review-changes` (authority-reconciliation and identity-correlation probes),
`write-tests` (two assertion anti-patterns), `release` (a live-response marker probe
for store and CDN builds with no readable digest), `offer-design` (name the substitute
first).

Codex: six fresh rounds to SOUND. Round 1 caught a P1 in my triage fold - a passing
test cannot disprove a race, and the rule contradicted review-changes; later rounds
tightened severity, hook caveats, the no-marker release case, and the house style.
Field test: the skill's own checklist applied to this repo's two hooks. They pass it,
including `codex-review.sh`'s deliberate fail-open, which the skill's "decide the
failure direction on purpose" rule sanctions over a Stop hook that could wedge a
session. The field test changed no code because the subject already complied - a valid
result.

## The superpowers round

A three-agent audit read all 15 skills of obra/superpowers (MIT, 328K stars), the
prominent upstream whose Brainstorming this project already assessed as equal to
`design-decision`. The gate's verdict: 0 adopt, 3 adapt, 11 skip. No skill cleared the
admission bar, which is the honest result for a peer upstream: the set already owns
superpowers' process discipline - test-driven, root-cause-first, evidence-before-done,
parallel delegation, decision-first - usually sharper, because ours are domain-specific
and hook-enforced where theirs are prose iron-laws.

Folded: `skill-gate` gained section 4a (match a rule's form to the failure - a positive
recipe for an output-shape failure, where superpowers measured a prohibition doing
worse than no guidance; a prohibition for a discipline failure); `target` gained a
"cost if wrong" clause on each taste decision, so the user audits the expensive calls
first; `manager`'s context pack gained a "review focus" - up to five spec-silent input
classes, each with its decided behavior and a test. Declined as folds: a
compaction-recovery ledger (manager already keeps a record), and anti-sycophancy as a
rule (house style already suppresses it).

Codex: four fresh rounds to SOUND. Round 1 caught the important one: 4a first overstated
superpowers' measured claim as a universal law and gave an unproven cause; later rounds
narrowed it to superpowers' attributed finding, and reconciled it with the presentation
prohibitions that minimal-code and commit-message already carry. Noted on record, not
adopted: superpowers' empirical skill-authoring method - run the scenario without the
skill to capture the failure, then A/B the wording against a no-guidance control - is a
real axis where they lead this set's review-plus-field-test validation. It is where
skill-gate grows next if one authoring section proves too thin.

## The rewrite into Simplified Technical English

All 14 skill files were rewritten in ASD-STE100. Codex compared each file against its
previous version and answered one question: did the rewrite lose an instruction?

The first pass lost content in **12 of 13** files. The losses were real, not stylistic:

- `security-audit` — "do not escape the input" for SQL; the link-local ranges; the persons
  who decide about the corrections for previous versions.
- `target` — the stop rule became five examples instead of a rule about every action that
  you cannot reverse.
- `release` — the rehearsal of the reverse operation on a copy of the production data.
- `codex-check` — the trigger for `/codex-check`; the request in the words of the user.
- `write-tests`, `refactor`, `ci-verify`, `code-comments`, `write-docs`, `commit-message`,
  `root-cause`, `review-changes` — one or two instructions each.

Two rounds of correction put these back. A third comparison gave only differences of one
word, such as "recursion" for "reentrancy". Those were corrected, and the loop stopped.

**The lesson: a rewrite into a controlled language is lossy. A comparison against the
previous version is not optional.**

Asked which existing skill is most valuable, it named `target`: "disciplined scoping and
end-to-end execution make every specialized skill more effective."

## The research skill

The set had no skill for the most common task of all: answer a question you do not already
know, and do not state as fact what you only remember. `context-budget` governs the cost of
reading a source, `verify-api` confirms a symbol exists in the installed code, and
`design-decision` records a structural choice — but none of them rank sources, cross-check a
claim, or separate what you verified from what you inferred and what stays unknown. The
`skill-gate` law admits a candidate only when it beats the current set on a named axis with
evidence. The axis here is epistemic discipline for a current or version-specific fact; the
evidence is the failure it prevents — an answer from stale memory, stated with confidence and
no source. Boundary check: the three neighbors each own a different task, and the final file
delegates to all three without reproducing any.

Codex took this skill through far more rounds than any other, and the rounds taught the
review method as much as they corrected the skill.

**The corroboration note was the first hard part.** Early rounds — including two REJECTs from
the repository's own Stop-hook gate — kept finding the same class of gap: the note that
records how well a claim is corroborated did not cover every case. A claim with zero
supporting sources had no note. "Single source" was ambiguous when the single source was the
claim's own origin. The fix that held was to make the note a plain count of independent
supporting sources — two or more, one, or none — and to record a conflict or an interrupted
search separately, not inside the count.

**The asymptote was a prompt artifact.** For several rounds a manual review loop returned two
fresh defects per round and never converged. The cause was the prompt: it re-fed every prior
finding, which primed the reviewer to escalate — to flag a two-item pair as an unlisted
enumeration, to demand a numeric unit for a budget the skill deliberately leaves to judgment.
A clean, neutral prompt that judged the file as it stood, with no history, returned crisp real
defects instead. The lesson generalizes: a reviewer fed its own prior output reviews the
output, not the file.

**The central repair replaced edge cases with an ordered rule.** A four-lens panel —
classification, consistency, Simplified Technical English, sibling boundary — run in parallel,
surfaced the whole tail at once; the classification lens alone listed twenty-two boundary
cases where two labels or two notes could both apply. The repair was not twenty-two patches.
It was one ordered, mutually exclusive decision procedure: a claim is unknown when an
applicable source contradicts it unresolved, or it depends on overdue or unknown evidence, or
only secondary reporting supports it; otherwise verified if a primary source states it,
inferred if you reasoned it, unknown if neither. The corroboration note became a parallel
ordered rule. Ordered rules classify every case the twenty-two described, and the rest.

**A report line that grew a new case each round was a seam, not a series of defects.** The
instruction to record a check date for a changing fact was patched three times — add "no
check began", then "the check failed", then a third case — each patch spawning the next. The
fix was to stop enumerating the reasons: record the date or, failing that, the reason,
whatever it is. The same move unified every name for an interrupted search under one term, and
deleted a bridge paragraph that restated section 4.

**The last finding was a false positive, and correcting it meant correcting the prompt, not
the skill.** With the body clean, the reviewer flagged the skill's `description` as a
seven-item enumeration that broke the list rule. But the `description` is a trigger string the
skill loader matches on, not body prose; `store-submit` ships with eight trigger phrases
there, `offer-design` with seven, and a YAML scalar cannot hold a Markdown list. The review
prompt had exempted the `description` from the sentence-length rule only; it should have
exempted the field from every body prose rule, as the whole set already relies on. Corrected,
and run twice, the verdict was APPROVE both times. The skill was never changed to chase the
verdict.

### The research field test

The skill was then used on a real question — the one the false positive raised: does the
current Claude Code limit the length of a skill's `description`? Followed as written, the
skill produces a report that a naive answer would get wrong.

- The answer: there is no single limit. Two numbers apply, to two different things, from two
  different sources.
- Verified, single source: the combined `description` and `when_to_use` text is truncated at
  1,536 characters in the skill listing. Source: the Claude Code skills page
  (code.claude.com/docs/en/skills). The page states it as a listing-display cap.
- Verified, single source: the Agent Skills specification requires `description` to be 1–1024
  characters. Source: agentskills.io/specification. This is the open format the skills follow.
- The two do not conflict: one is a Claude Code listing cap on combined text, the other a
  format-validation limit on `description` alone. A source is primary for the claim it
  originates — the Claude Code page for the listing cap, the specification for the format
  limit.
- Unknown: whether Claude Code itself enforces the 1,024 limit on `description` alone. The
  Claude Code page does not state it; the specification is a separate source.
- Discarded: a search snippet claiming a 250-character truncation, not found in the primary
  page.
- Incomplete search, recorded: about 9,700 characters of the skills page, and the errors page,
  were not read under the question's budget.

The naive answer — "the limit is 1024" — states one source's format limit as Claude Code's
behavior, and hides the 1,536 listing cap entirely. The skill's discipline is what keeps the
two apart and marks the enforcement question unknown.

Reproduce the final verdict with:

```bash
codex exec --skip-git-repo-check "$(cat <<'EOF'
You are an independent reviewer. Review skills/research/SKILL.md against the repository
standard: Simplified Technical English in the BODY only (25-word sentences, active voice, no
metaphor, a list per genuine 3+ enumeration, one term per thing, one absolute word); internal
consistency; sibling-boundary discipline against context-budget, verify-api, design-decision;
no overclaim. The YAML frontmatter description is a trigger string, exempt from the body prose
rules. End with one line: CODEX_VERDICT: APPROVE, NEEDS-WORK, or REJECT.
EOF
)"
```
