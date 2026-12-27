---
id: "001-governed-harness"
title: "The governed harness (spec-spine self-governance and the session kit)"
status: approved
created: "2026-09-08"
authors: ["canonical-keysort-json"]
kind: tooling
implementation: complete
risk: medium
summary: >
  This repository's own governance surface: the spec-spine gate chain, the
  committed .derived shard trees it compares against, the merge driver that
  keeps those shards mergeable, and the Claude Code session kit that constrains
  what an agent may do here. Spec 000 governs what the crate emits; this spec
  governs what the repository does to keep 000 honest. It exists because 000
  section 4 became a normative cross-language contract while nothing
  mechanically checked that the corpus stating it stayed coherent with the code
  implementing it.
depends_on:
  - "000-canonical-keysort-json-bootstrap"
establishes:
  - { kind: file, path: ".github/CODEOWNERS" }
  - { kind: file, path: ".github/workflows/statecraft-ai-review.yml" }
  - { kind: file, path: ".github/workflows/statecraft-ci.yml" }
  - { kind: directory, path: ".statecraft/" }
  - { kind: directory, path: "scripts/statecraft/" }
  - { kind: file, path: "Makefile" }
  - { kind: file, path: "AGENTS.md" }
  - { kind: file, path: "CLAUDE.md" }
  - { kind: file, path: ".mcp.json" }
  - { kind: file, path: "spec-spine.toml" }
  - { kind: file, path: "deny.toml" }
  - { kind: file, path: ".gitleaks.toml" }
  - { kind: file, path: ".gitattributes" }
  - { kind: file, path: ".claude/settings.json" }
  - { kind: directory, path: ".claude/skills/" }
  - { kind: directory, path: ".claude/agents/" }
  - { kind: directory, path: ".claude/rules/" }
  - { kind: directory, path: ".githooks/" }
  - { kind: directory, path: "standards/spec/" }
  - { kind: file, path: ".github/workflows/govern.yml" }
  - { kind: file, path: ".github/workflows/ci.yml" }
---

# 001: The governed harness

## 1. Purpose

Spec 000 section 4 states this family's canonical form normatively, for ports in
other languages as much as for the crate here. A contract stated in a corpus
that nothing checks against its implementation is prose. This spec installs the
checking.

The trigger was concrete. A second implementation of 000 section 4 exists in
`claude-observatory`'s `journal.ts`, and it defined a different canonical form
for two classes of input for months without anything noticing, because the only
fixture both sides tested was one where they could not disagree. That defect was
invisible to everything except a second implementation. The corresponding risk
on this side is an edit to `src/lib.rs` that drifts from what spec 000 says,
with nothing to catch it.

## 2. Territory

The gate chain, in the order the chain requires, read-only throughout:

```
spec-spine check --fail-on-unresolved --fail-on-warn
spec-spine lint --fail-on-warn
spec-spine index coverage --fail-on-untraced
spec-spine couple --base <base> --head HEAD
```

`check` reads both committed trees without writing. Under the adopted
0.31.0 contract, exits are 0 ok, 1 finding (including stale), 2 refused,
3 usage, and 4 failed. The exact [meta] required_version pin is =0.31.0.
The rendered `scripts/statecraft/gate.sh governance` defines the read-only
chain used by `make gate` and managed CI; the local gate retains its explicit
coupling check. The legacy govern.yml also invokes make gate. `make refresh`
is the writing half, committing regenerated shards with the authored change.

`.claude/` carries the session harness: the skills that drive the governed loop,
the agents, and the rules that constrain what an agent may do. `AGENTS.md` is
the cross-agent protocol; `CLAUDE.md` is the repository guide. `.githooks/`
carries the opt-in merge driver for the committed shard trees, registered on the
shard globs by `.gitattributes`. `spec-spine.toml` configures the compiler this
chain runs, including the `[meta]` binary floor section 2 depends on, and
`.github/workflows/ci.yml` runs the stack half of the gate that `govern.yml`
deliberately does not duplicate.

`standards/spec/` is claimed too: the constitution and the contract are the
normative baseline every spec in this corpus defers to, and the templates are
what `/spec` copies from. They arrive from `spec-spine init` rather than being
authored here, which is the argument for leaving them alone, and it loses to
the simpler one: a document the whole corpus defers to should not be editable
without the gate noticing.

Every one of those paths is claimed, not merely referenced. The list in
`[index] extra_hashed_inputs` already says an edit to any of them should stale
the ledger; ownership is the other half of that statement, and without it the
coupling gate has nothing to refuse. Section 6 records what this cost.

## 3. Behavior

**The gate never writes.** `check` compiles in memory and compares against the
committed shards without writing, so a stale tree is reported rather than
repaired; it carries the same never-writes contract as the two primitives it
composes. A gate that writes repairs what it exists to judge, and if it
were sequenced after a writing `compile` it would compare the committed shards
against files the same run had just overwritten and pass forever.

**`.derived/` is committed.** The shard trees under `.derived/spec-registry/`
and `.derived/codebase-index/` are the artifacts the staleness gate compares
against, which is only sane because compilation is deterministic.
`build-meta.json` is the one exception, carrying a wall-clock `builtAt`, and is
gitignored.

**The crate source is in the content hash.** `src/**/*.rs` is listed in
`[index] extra_hashed_inputs`, so an edit to `src/lib.rs` stales the index until
the corpus is recompiled and committed. Without it the claim spec 000 makes on
`src/lib.rs` is a bare file unit, which carries no span and therefore enters no
content hash, and the implementation of the normative section could change
freely while the ledger reported everything fresh. That is `L-008`, and this
repository does not take the allowlist exemption for it.

**The merge driver is opt-in per clone** and never replaces the staleness gate.
It resolves a textual conflict between two branches that both regenerated shards
by regenerating from the merged tree; what proves the result correct is
`check` on the merge commit, which runs whether or not the driver is
registered.

**The local hooks are Statecraft's own (2026-12-27).** `.claude/settings.json`
holds permissions and no hooks. `statecraft-cli home apply` installs the hooks
once per machine, for every repository that has `.statecraft/environment.json`.
A machine or cloud session without `home apply` has no local gate, only CI.

## 4. Out of scope

Cross-triple determinism of the shard trees, which spec-spine proves for its own
corpus over four target triples. The equivalent gate here would prove a
different and more valuable claim, the byte-stability of the crate's canonical
output across platforms, and it is a separate spec.

Release and publication, which `.github/workflows/release.yml` owns under spec
000. Ratification of spec 000 itself, which is a human act and not something
this harness performs.

## 5. Verification

The harness's acceptance is that the gate it installs actually runs and passes,
and that the three surfaces which must state the same chain still do. The first
command is the chain itself; the rest are the structural claims sections 2 and 3
make, each one a thing that would silently rot if the kit were updated by hand.

```verify:cli
make gate
test "$(ls .claude/skills | wc -l | tr -d ' ')" = 10
test -f .claude/settings.json
jq -e 'has("hooks") | not' .claude/settings.json
test -f .mcp.json
test -f .githooks/merge-derived-index.sh
grep -q 'gate.sh governance' Makefile
grep -q 'index coverage --fail-on-untraced' scripts/statecraft/gate.sh
grep -q 'couple --base' Makefile
grep -q 'gate.sh governance' .github/workflows/govern.yml
spec-spine registry show 001-governed-harness --json | jq -e '[.establishes[].path] | index("spec-spine.toml")'
spec-spine registry show 001-governed-harness --json | jq -e '[.establishes[].path] | index(".claude/rules/")'
spec-spine registry show 001-governed-harness --json | jq -e '[.establishes[].path] | index(".github/workflows/ci.yml")'
spec-spine registry show 000-canonical-keysort-json-bootstrap --json | jq -e '[.establishes[].path] | index(".github/workflows/release.yml")'
spec-spine registry show 001-governed-harness --json | jq -e '[.establishes[].path] | index("standards/spec/")'
```

`make gate` covers freshness of both committed trees, the conformance lint,
ownership coverage and the coupling gate, so a failure in any of them fails
this spec's acceptance. The `grep` assertions are deliberately narrow: they
pin the verb, not the whole line, because `Makefile` reaches it through
`$(SPEC_SPINE)` while `govern.yml` names the binary outright.

The four `registry show` assertions hold the ownership this spec claims. They
read through the CLI and pipe its `--json` answer to `jq`, which
`.claude/rules/governed-artifact-reads.md` allows explicitly: the shard files
are never parsed, only the tool's typed reply. Without them, a future edit could
drop a unit from `establishes` and every other check here would still pass.

## 6. Resolved decisions

**2026-09-09: `standards/spec/` joins the claim.** The sweep that closed the
ownership gaps left one file class hashed but unowned, and an edit to
`standards/spec/contract.md` still passed `couple` with exit 0. These files come
from `spec-spine init` rather than being authored here, and a future refresh of
the constitution or the contract now needs a spec 001 edit in the same change.
That cost is accepted: the constitution and the contract are the baseline every
spec in this corpus defers to, and `/spec` reads the template on every new spec,
so a silent edit to any of them changes what the corpus means. A directory unit
covers the templates too, which is deliberate rather than incidental.

With this, every path in `[index] extra_hashed_inputs` is owned by exactly one
spec, which is the property that makes the coupling gate total rather than
partial.

**2026-09-09: the harness claims every file it is judged by.** An audit on the
merge of the 0.18.0 upgrade found that `couple` passed a commit editing
`.github/workflows/ci.yml` and `.claude/rules/orchestrator-rules.md` with no
spec touched at all: it reported "1 path(s) checked" and exited 0. Both files
sit in `[index] extra_hashed_inputs`, so an edit staled the ledger, but nothing
owned them and the coupling gate therefore had nothing to refuse. The rules file
is the one that constrains what an agent may do here, which makes it the worst
possible thing to leave ungoverned.

Four units joined `establishes` (`spec-spine.toml`, `.gitattributes`,
`.claude/rules/`, `.github/workflows/ci.yml`), and `spec-spine.toml` and
`.gitattributes` were promoted out of `references`, where `role: context` had
recorded that the spec knew about them without holding them. Spec 000 took
`.github/workflows/release.yml`, which section 4 of this spec had already
assigned to it in prose.

Two costs are accepted deliberately:

- **`.gitattributes` is over-claimed.** Most of that file is line-ending
  normalization that has nothing to do with this spec, so a future `*.rs text
  eol=lf` line will now require editing spec 001. The alternative was a
  `{ kind: section, ... }` unit, which names a Makefile target, a Markdown
  heading or a mapping keypath; a flat glob list is none of those, so it would
  not resolve. A rarely-edited file held whole beats a merge-driver stanza that
  can be deleted silently. Claiming it also forced a second edit: `lint` refused
  the bare claim as `L-008`, because a `file` unit carries no span and the
  contents therefore entered no content hash, so `.gitattributes` joined
  `[index] extra_hashed_inputs`. That is section 3's `src/lib.rs` argument
  arriving a second time, on a file section 3 did not anticipate.
- **The upstream corpus does not do this.** spec-spine references its own
  `spec-spine.toml` and `ci.yml` as `exemplar` and its rules as `context`
  without establishing any of them, so this repository is deliberately stricter
  than the tool it adopts. With two specs and one crate there is no cost to
  strictness, and the whole reason spec 001 exists is that a contract nothing
  checks is prose.

**2026-09-09: the harness tracks the spec-spine kit at 0.18.0.** The session
kit under `.claude/` was refreshed from the kit the 0.18.0 release ships, and
the gate chain in section 2 was restated onto `spec-spine check` with it. Three
consequences are worth recording, because none is recoverable from the diff
alone:

- **The chain is not weaker.** `check` composes the two reads it replaces; the
  gain is `--fail-on-warn` on the compile half, which no chain could reach
  before. Both flags the kit ships commented out are enabled here, because this
  corpus passes them today: `index coverage` reports 3/3 source files claimed
  and the compile emits no warnings.
- **The skill set shrank from fifteen to ten.** `init` became `/prime`, and
  `cleanup`, `implement-plan`, `refactor-claude-md`, `research` and
  `validate-and-fix` were dropped upstream (spec 081) because nothing in the
  loop referenced them. The ten that remain are byte-identical to the kit, so a
  future kit update stays a copy rather than a merge.
- **`govern.yml` keeps one deliberate deviation from the kit.** The kit's
  `probe` and `build` jobs are omitted, because `.github/workflows/ci.yml`
  already runs the cargo stack gate with `--locked` on the same triggers and
  keeping both would run every cargo command twice per pull request. The
  workflow comment carries the reason and the `hashFiles` finding the probe job
  exists to hold, so neither is rediscovered.

## Managed governance enrollment (2026-10-02)

The owner requested enrollment on spec-spine =0.28.0 and the Statecraft
github-actions-rust profile revision 13. The adopted pin remains the single
version authority. The managed profile installs .bin/spec-spine, preserves
signed commits, checks every commit, enforces source coverage and ratified
path ownership, and requires owner review for authority changes.

The constitution template uses section authority claims for amendments, matching
the managed constitution. The `amends` relationship continues to target spec ids.

## Managed governance refresh (2026-10-02)

The owner approved Statecraft profile revision 14 and fleet convergence after
the revision-13 enrollment. This amendment adopts revision 14 with the
existing exact spec-spine =0.28.0 pin and preserves the actual Rust code
checks, all current governance parameters, and protected owner review.
The revision-13 enrollment above remains the historical adoption record.
The managed installer remains at .bin/spec-spine.

## Managed governance refresh (2026-10-25)

The owner directed the Statecraft profile revision 20 and spec-spine 0.31.0
fleet rollout. This amendment adopts revision 20, rendered by statecraft-cli
`21ee6bc`, and moves the exact spec-spine pin to =0.31.0 in the same change,
because revision 20 withholds the whole profile while the pin does not admit
its linked producer (spec-spine-core 0.31.0). It adds a required preflight
job, job-level concurrency, failure summaries, the AI review stall watchdog
and the rendered remote desired-state document. It preserves the actual Rust
code checks, all current governance parameters, and protected owner review.
The exit family is unchanged. The revision-14 refresh above remains the
historical record.

## Managed governance refresh (2026-10-28)

Before the revision-20 refresh above merged, the owner moved the rollout to
Statecraft profile revision 21 (renderer identity 29183723d833, plan
659946e2f8fc53f11d94600f259581d680a3f6dca3e43d254774873dbabe0b5d), rendered
by statecraft-cli `167a02f3ce69472c029bdd64d0bcd04421e3df75`. This amendment
adopts revision 21 in the same change; the linked producer is still
spec-spine-core 0.31.0, so the exact =0.31.0 pin is unchanged. Revision 21
additionally publishes each AI review verdict as a `statecraft-ai-review`
check run. All governance parameters, the actual Rust code checks, protected
owner review and the adopted governance documents are preserved. The exit
family is unchanged.

## Revision 29 prerequisites: spec-spine 0.32.0 and deny.toml (2026-11-26)

The owner directed on 2026-11-26 that every Statecraft-governed repository
adopt Statecraft profile revision 29, rendered by statecraft-cli
`68832a2a97b9b53151a1f2e365a13ef65a5a6d39`, which links spec-spine-core
0.32.0. Its plan withholds the whole profile here for two unmet
prerequisites: the exact `=0.31.0` pin does not admit the linked producer,
and revision 22 requires a committed `deny.toml`, which Statecraft never
writes. Revision 22's policy-isolation guard refuses either beside other
paths, so this amendment lands them first and alone; the render follows.
The pin moves to `=0.32.0`. `deny.toml` denies yanked crates, unknown
registries and git sources, and wildcard registry requirements (a path dependency is exempt, `allow-wildcard-paths`), and allows the two
licenses the dependency graph uses (Apache-2.0 and MIT); the lockfile passes
it. This spec claims it, and it joins the hashed inputs. No managed file
changes, and the exit family is unchanged.
Appending this section changes the recorded digest of the section above it,
because spec-spine 0.31.0 and later count a heading's preceding blank line
in the previous section; that section's prose is unchanged.

## Zlib for `foldhash` alone (2026-12-23)

`serde_json` 1.0.157 is the first version without RUSTSEC-2026-0649,
RUSTSEC-2026-0650 and RUSTSEC-2026-0659. For `preserve_order`, which only this
crate's tests turn on, it needs `foldhash`, whose licence is Zlib, a permissive
one. `deny.toml` admits Zlib for that crate by name. It stays refused for every
other dependency, and what a consumer of this library links is unchanged.

## One allowlist for the secret scan (2026-12-25)

Statecraft profile revision 22 and later scan every commit of a pull request
with gitleaks, and revision 49 reads the scan's configuration from the base
commit, so it has to be here before the revision is adopted. The generated
registry shards map each section anchor to the SHA-256 of its text, and the
generic-api-key rule reads such a line as a key when the anchor contains the
word "key", as this repository's own name does. `.gitleaks.toml` keeps every
default rule and allows one shape for that one rule: a line that holds only an
anchor and 64 lowercase hex digits, in a registry shard. The same line anywhere
else still fails, and so does any other secret in a shard.

## Statecraft profile revision 49 (2026-12-25)

This entry adopts `github-actions-rust` revision 49, from revision 21, rendered
by the released statecraft-cli 0.3.0 with `env upgrade` and not by hand
(renderer identity `041f78eff1cd5794d5bdc76c38729de217c49cee2599f75d19d9070392a6c7bb`,
plan `setup-upgrade:7c829044ee10fc869ccfd35a4d857d57f4e1792b3b4d39142b33aaac77515ec5`).
Under it the judging jobs take their tools and the tools' configuration from
the base commit or from a verified release, install the pinned spec-spine from
its attested release without a cache, and give their verdicts before anything
of the change runs. A waiver that covers more than dependency manifests and
lock files asks for the owner. `governance.owner_signers` is recorded, which
every revision since 37 requires: a reserved act is then the owner's signature
over the pull request's head, beside the environment approval.
The exact pin in `spec-spine.toml` stays `=0.32.0`, and the
environment record, which still named 0.31.0, now agrees with it. Four required
jobs are new here, all from revision 22: `supply-chain`, `workflow-lint`,
`sg-scan` and `secret-scan`. The policy also records the later revisions'
parameters at their defaults (`freeDisk` false, `runner` `ubuntu-latest`,
`supplyChain` `cargo`). The AI review now leaves out
`.derived/`, where this repository keeps its compiled files, and no longer
`.statecraft/derived/`, which it does not have. Apart from `governance.owner_signers`, no parameter this
repository declared changes, every job it required stays required, and neither
product behavior nor the exit family changes.

The profile's `workflow-lint` job, new here, reads every workflow, so the ones
this repository wrote (`ci.yml`, `govern.yml` and `release.yml`) change with it: each action is pinned to the
commit its tag names today, the checkout leaves no credentials behind, and the
token starts read-only. `govern.yml` reads the base branch
name from its environment and not from text placed in the script. What a release publishes, and how, is unchanged.

## spec-spine 0.33.0 ahead of profile revision 51 (2026-12-26)

The released statecraft-cli 0.4.0 registers `github-actions-rust` revision 51
and links spec-spine-core 0.33.0. Its `env upgrade` withholds the whole profile
while the exact pin differs from that, and the policy-isolation guard refuses
`spec-spine.toml` beside other paths. So the pin moves to `=0.33.0` first and
alone, with this entry and the regenerated records, and the profile upgrade
follows. No managed file changes, and `check` and `lint` pass
under 0.33.0 with no corpus edit.

## Statecraft profile revision 51 (2026-12-26)

This entry adopts `github-actions-rust` revision 51, from revision 49, rendered
by the released statecraft-cli 0.4.0 with `env upgrade` and not by hand
(renderer identity `832b33119b0193d584c5188042b8fa203e8303e9aee2353ce95b60fe66b5b723`,
plan `setup-upgrade:e8acd4a401d6d49db0dae063c5447043daee757bb760192bd1051fb5fefea672`).
Under it the owner's signature may name the content of a change, so a rebase
that keeps the change keeps the signature; a signature over one head stays
valid. The gate job may also read checks. Revision 51 adds
`review.bump_labels`, an optional setting that this repository does not
declare. No recorded parameter and no required check changes, and neither do
product behavior and the exit family.

## The engine version is named once (2026-12-26)

`AGENTS.md` and `CLAUDE.md` repeated the exact spec-spine version. The
policy-isolation guard refuses `spec-spine.toml` beside either file, so every
move of the pin left both naming the old version until a later change. They now
point to `[meta] required_version` in `spec-spine.toml` and name no version. The
pin itself does not change here.

## Statecraft's own hooks (2026-12-27)

The owner decided that Statecraft's own hooks replace the four that
`.claude/settings.json` carried, a copy of the spec-spine kit's. spec-spine
removed the kit in its release 0.23.0, so the copy received no fixes, and it
chose the engine without reading the pin. Permissions stay. The owner accepted
the consequence that section 3 states: without `home apply` there is no local
gate, only CI. CI judges the same tree and is unchanged.

Statecraft's pull-request hook refuses when no engine matches the pin; `make
tools` installs the pinned one. `AGENTS.md` and the `/setup` skill no longer
describe a kit to copy from or hooks in this repository.
