# VENDORED.md — vendored `ast-grep` fork

Working note for this fork's `full` branch — it lives **in the fork repo**, so it travels with the branch
`sqt` consumes. Paths below are relative to the `bottega-ai-mind` workspace root.

## Why this exists

`sqt` needs an outline model that **recurses nested declaration members** — a nested class / interface / enum /
record / struct keeps its own members instead of leaking them into the enclosing type. Upstream
`ast-grep-outline` 0.45.3 does not do that; the change is proposed as
[ast-grep/ast-grep#2958](https://github.com/ast-grep/ast-grep/pull/2958) (issue
[#2957](https://github.com/ast-grep/ast-grep/issues/2957)).

Until it is released — or if it is rejected — `vendored/ast-grep` is the source of truth and `skills/sqt`
consumes it through `[patch.crates-io]`.

**Goal:** always be able to rebuild **latest upstream + the full set of our changes**, without guessing which
PR was released, rejected or is still open.

## Where / how it is wired

| | |
|---|---|
| fork worktree | `vendored/ast-grep` (submodule of this workspace) |
| remotes | `origin` = `github.com/michal-michaluk/ast-grep` · `upstream` = `github.com/ast-grep/ast-grep` |
| branch with our work | **`full`** — what `sqt` actually consumes (see below); `nested-members` is the upstream-PR branch, pushed to `origin` |
| base | `upstream/main` = `origin/main` = `6175e07b` |
| workspace gitlink | pins `full` @ `d8720f9f` (bumped by the gitlink hook) |
| consumer wiring | `skills/sqt/Cargo.toml` → `[patch.crates-io]` for `ast-grep-outline` / `-core` / `-config` / `-language` → **git source**, `https://github.com/michal-michaluk/ast-grep` branch **`full`** (all four, or two `ast-grep-core` crates link) |

**Why git and not a path:** the path form (`../../vendored/ast-grep/…`) resolves only inside this workspace.
`skills-engineering` CI checks out that repo alone, so cargo could not load `ast-grep-config` and `sqt CI` failed on
every push (fixed in PR #107). A git source resolves in CI and in any other clone. Locally you can temporarily
switch to a path patch if you need to edit the fork while building sqt.

## Our changes in the fork — branch `nested-members`, 5 commits over `6175e07b`

| # | commit | what | files |
|---|---|---|---|
| 1 | `d728961f` | `OutlineMember.members` — additive serde field (`skip_serializing_if`) | `model.rs`, `extractor.rs`, `options.rs`, `cli/src/outline/output/tests.rs` |
| 2 | `1c4ec0b3` | the member walk recurses for declaration members; parent-id validation relaxed to existence-only | `combined_extractor.rs`, `extractor.rs`, tests (harness + Kotlin/Python/Ruby re-pins + new `nested_members.rs`) |
| 3 | `86ef61bd` | bundled `java-nested-*` rules — a nested Java type becomes a container | `default_rules/java.yml`, `jvm_swift_outline_rules.rs` |
| 4 | `6f6a6a80` | CLI owns nested member data (`own_member` recurses) | `cli/src/outline/extract.rs` |
| 5 | `e7ca89f5` | a declared child scope **extends** the enclosing one (it used to replace it) | `combined_extractor.rs`, `nested_members.rs` |

Gate:

```sh
cd vendored/ast-grep
cargo test -p ast-grep-outline
cargo fmt -p ast-grep-outline -- --check
cargo clippy -p ast-grep-outline --all-targets
```

## The `full` branch — what `sqt` consumes

`full` = the five `nested-members` commits **+ the rule data of all six open PR branches**, merged as commits:

| commit | origin |
|---|---|
| `351f2b5c` | #2948 `outline-java-wildcard-imports` |
| `c506675b` | #2950 `outline-java-field-visibility` |
| `b2e8f285` | #2954 `outline-java-enum-member` |
| `dcd2ac22` | #2955 `outline-java-annotation-types` |
| `7e34a062` | #2956 `outline-java-module` |
| `63ed70a0` | #2946 `fix/outline-c-declarator-name` |
| `d8720f9f` | re-pin of the nested-enum snapshot for `java-enum-member` |

Consequence: the bundled `java.yml` now carries **22 rules** including every id `sqt` used to add itself, so
**`skills/sqt/.../default_rules/java.yml` is deleted** and sqt's 11 extension rules are gone. Only `c.yml` and
`rust.yml` remain as sqt extensions.

Why this branch exists: the goal is *"latest upstream + the full set of our changes"*. Until the rule PRs merge,
`full` is the only place that combination exists.

### Extension rules deleted from sqt (11)

| was | superseded by |
|---|---|
| `java-record` | #2945, already bundled in the base |
| `java-record-member-method` / `-constructor` / `-field` | bundled `java-member-*` — parents already include `java-record` |
| `java-compact-constructor` | bundled `java-member-compact-constructor` |
| `java-import-wildcard`, `java-static-import-wildcard` | #2948 |
| `java-member-field-private` | #2950 (fixes the bundled `java-member-field` exclusion) |
| `java-enum-constant` | #2954 (`java-enum-member`) |
| `java-annotation-type`, `java-annotation-element` | #2955 |
| `java-module` | #2956 |

Gate on `full`: `cargo test -p ast-grep-outline` · `cargo fmt --check` · `cargo clippy --all-targets`.
Consumer gate: `cd skills/sqt && cargo test --workspace`. Corpus after the change: **94 files, `incomplete` 0,
Σ`classes_per_file` 93, Σ`functions_per_file` 135, Σ`methods_per_class` 135**.

## Our upstream PRs

| PR | title | state | files | rebase impact |
|---|---|---|---|---|
| [#2945](https://github.com/ast-grep/ast-grep/pull/2945) | feat(outline): add Java record_declaration rule | **MERGED** | `java.yml`, `jvm_swift` test | already in `6175e07b` — nothing to carry |
| [#2946](https://github.com/ast-grep/ast-grep/pull/2946) | fix(outline): capture C/C++ declarator identifier names | open | `c.yml`, `cpp.yml`, `c_family` test | conflicts only if upstream edits the C/C++ rule files |
| [#2948](https://github.com/ast-grep/ast-grep/pull/2948) | feat(outline): add Java wildcard-import outline rules | open | `java.yml` | **`java.yml`** |
| [#2950](https://github.com/ast-grep/ast-grep/pull/2950) | fix(outline): report Java private/protected fields | open | `java.yml` | **`java.yml`** |
| [#2954](https://github.com/ast-grep/ast-grep/pull/2954) | feat(outline): add Java enum member rule | open | `java.yml` | **`java.yml`** |
| [#2955](https://github.com/ast-grep/ast-grep/pull/2955) | feat(outline): add Java annotation type and element rules | open | `java.yml` | **`java.yml`** |
| [#2956](https://github.com/ast-grep/ast-grep/pull/2956) | feat(outline): add Java module declaration rule | open | `java.yml` | **`java.yml`** |
| [#2958](https://github.com/ast-grep/ast-grep/pull/2958) | feat(outline): recurse nested declaration members | open | `model.rs`, `extractor.rs`, `combined_extractor.rs`, `cli/src/outline/extract.rs`, `java.yml` + tests | the engine set; its `java.yml` part conflicts readily |

**One-line rebase rule:** six of the eight PRs append rules to the **same file**
(`crates/outline/src/default_rules/java.yml`) and its test — so **every upstream touch of `java.yml`
conflicts**, and the resolution is always *keep both rule blocks*: our rules are additive new ids, never
amendments or shadows of upstream ids. Note that `nested-members` (the PR branch) does **not** carry the six rule
PRs — `full` does; when the PRs merge upstream, prefer fast-forwarding `full` over re-merging them.

## Future rebase / re-apply

```sh
cd vendored/ast-grep
git fetch upstream
git checkout main && git merge --ff-only upstream/main   # move the base
```

Then rebuild the `nested-members` set:

1. **Ask the tracker what actually happened to each PR** — never guess:
   - merged / released → **drop** the local equivalent;
   - still open → **re-apply** it;
   - closed without merge → **keep it in the fork** (this is the fallback) and record the reason.
2. `git checkout nested-members && git rebase main`. Expected conflicts: `java.yml` and
   `jvm_swift_outline_rules.rs` (additive — keep both sides), and possibly `combined_extractor.rs`
   (re-apply the two hunks: the recursion, and the declared-scope union).
3. Fork gate (above), then the consumer gate:
   `cd skills/sqt && cargo build && cargo test --workspace`.
4. Bump the workspace gitlink to the new fork commit (`git add vendored/ast-grep` from the workspace root —
   the gitlink-bump hook does the parent commit).
5. Re-generate the three-corpus reports and compare with the recorded deltas
   (commands in `docs/specs/upstream/nested-members.cross-repo.md`).

## When upstream ships the nested-members change

- Remove the `[patch.crates-io]` block from `skills/sqt/Cargo.toml`, point `ast-grep-outline` at the released
  version, rebuild, re-run the three corpora. Do the same for each rule PR that lands (#2946/#2948/#2950/#2954/
  #2955/#2956) — once they are all in a release, the `full` branch has nothing unique left.
- Re-confirm the deltas in `docs/specs/upstream/nested-members.prove-of-done.md`:
  java-spring `incomplete` **22 → 0**, `classes_per_file` **49 → 93**,
  `methods_per_class(KnownDevicesProjection)` **6 → 3**, `sqt report` rows **197 → 437**.
- Rust is an expected non-change (`.rust-field` is item-scoped); mosquitto cannot evidence the C++ benefit
  (every nested type there is an empty forward declaration).

## References

- Spec + plan: `docs/specs/ast-grep-outline-nested-members.md`
- Cross-corpus proof: `docs/specs/upstream/nested-members.cross-repo.md`
- DoD execution: `docs/specs/upstream/nested-members.prove-of-done.md`
- Consumer spec: `docs/specs/sqt-nested-items.md`
- Re-generated reports: `.agents/tmp/report-{java,rust,c}.csv`
