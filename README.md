# strata

Deterministic codebase index. What depends on what, what breaks when you change it, and, later, what the docs get wrong.

No dashboard. No hooks. No build step. No LLM in the index path.

```
strata index      # 0 tokens, writes .strata/index.json + MAP.md
strata blast      # 0 tokens, reverse dependency closure of your changes
strata status     # 0 tokens, staleness
```

## Why this exists

`strata` builds a list of which file imports which file, and then answers the question a file listing cannot: if I change this file, what else is affected?

Say you edit `src/lib/git.mjs` here. Nothing in the folder structure tells you that all three commands and the CLI entry point import it, so a change that looks local is not. `strata blast` prints those four importers, the tests that cover them, and how many commits touched the file in the last 90 days.

It does this by reading every `import` and `require` statement in the repository and resolving the path in each one to a file that actually exists. The result is a list of edges, where an edge is one file importing another. Nothing is guessed: an import that cannot be matched to a file is reported rather than dropped, and an import of a package you did not write is counted separately.

## The words this README uses

| term | meaning |
|---|---|
| **edge** | one file importing another. `bin/strata.mjs → src/commands/index.mjs` is one edge |
| **importer** | a file that imports the file you are looking at. Following edges backwards |
| **fan-in** | how many importers a file has. High fan-in means many files break when it changes |
| **churn** | commits touching the file in the last 90 days. High churn means it is still moving |
| **risk** | `LOW` / `MEDIUM` / `HIGH`, from fan-in and churn together. Just an ordering hint |
| **unresolved** | an import whose target strata could not find. Listed in `QUESTIONS.md` with a reason |
| **external** | an import of something outside the repository, like `node:fs`. Counted, never graphed |
| **tier** | how precisely an edge was found. `regex` (pattern matching) today; `tree-sitter` and `compiler` later |
| **closure** | the importers, plus their importers, and so on. `--depth 2` goes two levels out |

## Use

```bash
node bin/strata.mjs index                 # or: npm link && strata index
strata index [--root <dir>] [--quiet]     # the full signature, same as --help
strata blast [--since <rev>] [--depth N] [--json] [--sketch]
strata status

strata blast --since HEAD~1               # what imports what changed
strata blast --depth 2 --json             # transitive, machine-readable
strata blast --sketch                     # importer tree instead of a table
strata index --root ~/code/other-repo
```

Exit codes: `0` ok, `2` usage or refused.

| Command | Exits `2` when |
|---|---|
| `index` | not a git repository, another run holds the lock, an unknown flag |
| `status` | not a git repository, no usable index, an unknown flag |
| `blast` | an unknown flag, an unknown revision, or a `--depth` that is not a positive integer |

A missing index is a notice and exits `0` for `blast`: it is a report, so it never fails a build. A malformed invocation still fails, because a typo must not be mistaken for an empty result.

## When it earns its keep

Indexing costs nothing, so run it whenever. What it buys you is the count of things a change touches. On this repository, after appending one comment line to `src/lib/git.mjs`:

```
strata blast — 1 changed file(s), working tree · tier regex
direct importers     4
tests touched        1
owners               afshinator@users.noreply.github.com (5)

risk    file                                                 fan-in  churn
LOW     src/lib/git.mjs                                           4      5

affected tests
  test/index.test.mjs

direct importers (first 12 of 4)
  bin/strata.mjs
  src/commands/blast.mjs
  src/commands/index.mjs
  src/commands/status.mjs
```

The four importers are not obvious from the directory names, and `rg "lib/git"` over these 69 files finds them plus nine Markdown files that merely mention the path in prose. Strata separates those two things, because it resolves each import to a file rather than matching a string.

Use it when:

- **Changing a file other code imports.** `blast` names the importers, the tests that will notice, and who last edited it. Run it before the edit rather than after the failure.
- **A branch is ready for review.** `blast --since origin/main --json` orders the change set by risk; the `MEDIUM` and `HIGH` rows are what a reviewer reads first, and `tests[]` is the set to run.
- **Opening a repository you do not know.** `MAP.md` ranks files by how many import them and how often they change, so the first hour goes to the files that matter instead of the alphabet.
- **Nothing else can run.** Offline, no model, no network, no build step, bare Node.

It is a poor fit for runtime behaviour, type errors, or anything inside a file rather than between files. A repository where nothing imports anything gains nothing: these 69 files produce 18 edges, and 53 of them have no import extractor at all (mostly Markdown), so they are listed as files and never connected. See [Status](#status) for what the extractor does cover.

## What to do with the output

**The `blast` table** is a work list, not a report. Touching `src/lib/git.mjs`, as above, gives `fan-in 4` and `churn 5`: four files import it, and five commits in the last 90 days touched it, so it is worth reading those four before pushing.

- `risk` orders the review, and both inputs to it are printed beside it.
- `direct importers` is every file that imports the changed one, whether it imports a value, a type, or calls the module dynamically with `import()`. `--depth 2` adds their importers too.
- `affected tests` is the set worth running. Nothing outside it needs to run.
- `owners`, from `git log`, is who to ask when the change is not obviously safe.

**`--json`** is a stable schema, so a script or an agent can consume it without parsing prose:

```bash
strata blast --since origin/main --json | jq -r '.tests[]'          # the tests to run
strata blast --since origin/main --json | jq -r '.affected.all[]'   # the whole closure
strata blast --since origin/main --json | jq -r '.seeds[] | select(.risk!="LOW") | .path'
```

**`.strata/index.json`** is the artifact itself, queryable without rebuilding:

```bash
jq -r '.edges[] | select(.to=="src/lib/git.mjs") | .from' .strata/index.json
jq -r '.files | sort_by(-.churn) | .[:10][] | "\(.churn)\t\(.path)"' .strata/index.json
jq -r '.files[] | select(.tests|length>0) | "\(.path) -> \(.tests[0])"' .strata/index.json
```

**`MAP.md`** is the human briefing. The fan-in table is the do-not-move list, hotspots (churn × (fan-in + 1)) is the fix-first list, and `QUESTIONS.md` holds every specifier that could not be resolved, one `file:line` each. An empty `QUESTIONS.md` means the resolver understood the repository; a long one is worth reading before trusting the edges.

**`status`** says whether any of it is still true: index time, HEAD drift, dirty paths, and how many indexed files changed since the build.

## What it does not do

- **Reading order is not an onboarding guide yet.** A known bug ([`findings/T05-reading-order-inverted.md`](findings/T05-reading-order-inverted.md)) lists it backwards. It also starts with files that import nothing: here `.githooks/pre-push`, `.github/workflows/check.yml`, `.gitignore`, `AGENTS.md`, all config and Markdown, before any source. Use the fan-in and hotspot tables instead.
- **"Untested and depended on" means no conventionally named test**, not no coverage. `test/index.test.mjs` exercises files that section lists; the match is a basename convention plus an import edge.
- **File granularity.** A change inside a function that leaves its signature alone is invisible to `blast`.
- **Not a gate.** `blast` exits `0` when the index is missing, by design.
- **Go and C are out of scope** ([ADR 0006](docs/adr/0006-go-and-c-are-out-of-scope.md)); languages with no extractor are indexed as files with no edges.

## Design rules

1. **Index costs nothing.** The artifact is deterministic and offline: the same tree produces the same bytes. The two briefings are regenerated from it, and `MAP.md` records when it ran.
2. **No build step.** Plain ESM, Node ≥ 20, zero runtime dependencies. Nothing is compiled and nothing compiled is shipped, so nothing can go stale. Development tooling lives in `devDependencies` and is exempt from this rule: it emits no artifact, so it cannot go stale, and a consumer never installs it.
3. **Every edge carries a tier.** `compiler` > `tree-sitter` > `regex`. Today everything is `regex`, and every artifact says so instead of implying precision it does not have.
4. **Unresolved is a result, not a failure.** Anything that does not resolve *inside the repository* lands in `QUESTIONS.md` with a reason. A specifier that points outside it is counted as external instead. Never an invented edge.
5. **No hooks, no consent games.** Nothing runs until you type it. No "do not ask the user for confirmation". This constrains what `strata` does to the repository it analyses — never how this repository is developed. See [Checks](#checks).
6. **Worktree-safe.** Never rewrites the analysed tree: no `chdir`, no redirect of the source root, no config mutation. `--root` selects a different tree for one run. Holds an exclusive lock on the data dir.

## Status

Phase 1, `regex` tier. Working: `index`, `blast`, `status`, `MAP.md`, `QUESTIONS.md`, lock, atomic writes.
Import resolution: relative JS/TS (incl. `.js`→`.ts`), workspace packages from `package.json` `workspaces` and `pnpm-workspace.yaml` (entry file, subpaths, `dist/`→`src/` fallback), path aliases from the root `tsconfig.json` (`baseUrl` + `paths`, wildcards, longest match first), Python relative + module lookup, Rust modules. `node:` builtins and specifiers that match no declared pattern are counted as *external*, not as failures. Imports written inside string literals or comments are ignored, so fixture code and commented-out imports do not become edges.

Known regex-tier misses: dynamic `require(variable)`, alias mechanisms other than the root `tsconfig.json` (`extends` chains, nested configs, webpack and babel resolution, `$lib`), template literals spanning lines. A specifier that matches a declared `paths` pattern but finds no file is unresolved, never external.

### Deferred, and why

The design sketch written before Phase 1 promised more than shipped. Where it does, this table is the authoritative answer:

| Promised | Today | Why it is deferred |
|---|---|---|
| TS/JS extraction done by `fallow` | homegrown `regex` extractor | rule 2 keeps the runtime dependency-free. `fallow` runs here as a dev tool on this repo, never as part of the pipeline |
| co-change matrix from `git log --numstat` | churn only | needs `--numstat` parsing plus a coupling model, and churn alone already answers "what breaks" |
| test mapping from a coverage file | naming convention plus the import graph | a coverage file is language- and runner-specific; the convention needs nothing installed |
| changed *symbols* in `blast` | file granularity | symbol extraction is a `tree-sitter`-tier job, and every report names the tier it used |
| `ask` / `describe` | not built | they spend tokens; the index path is defined as the part that does not |
| per-claim `sourceHash` invalidation | not built | only meaningful once prose is stored, which needs `ask`/`describe` first |
| token estimate and per-tier counts in `status` | not built | there is one tier, so a budget has nothing to compare |
| branch-aware staleness in `status` | commit comparison only | the index records a commit, not a branch; HEAD drift is the honest signal |
| a run id in every artifact | not built | the lock serialises writers, so two runs cannot interleave artifacts |
| `tree-sitter` and `compiler` tiers | `regex` only | each is a separate resolver, and the artifacts already name the tier in use |

Not started at all: the docs layer. Its tooling is already chosen and measured in [`research/strata-docs-layer-tooling.md`](research/strata-docs-layer-tooling.md) — lychee, vale, typos, ast-grep, mdast.

## What it writes

| Path | Content |
|---|---|
| `.strata/index.json` | files with language/churn/owners/tests, import edges (each with `from`, `to`, `spec`, `line`, `tier`), unresolved list, reading order, cycles |
| `.strata/MAP.md` | generated briefing: numbers, entry points, fan-in table, reading order, hotspots (churn × (fan-in + 1)), untested-and-depended-on, unresolved summary |
| `.strata/QUESTIONS.md` | everything the tool could not determine inside the repository, one line each with `file:line` and a reason |

`.strata/` writes its own `.gitignore`, so the working tree stays clean and no index is needed. Committing the data dir is optional, and now takes an explicit `git add -f .strata`: that is the cost of it not polluting every status and blast you run without it.

## Checks

```bash
npm test           # node:test, real temp git repos, no mocks
npm run check      # tsc --noEmit --checkJs; emits nothing
npm run dead-code  # fallow: unused exports, files, dependencies
npm run health     # fallow: complexity, duplication, maintainability (report only)
```

The type check and the analysers are separate from `npm test` on purpose: the suite runs on bare Node, so it never depends on the toolchain being installed.

A `pre-push` hook and a GitHub Actions workflow run the same gates. The hook is opt-in per clone, so nothing runs until you ask for it:

```bash
git config core.hooksPath .githooks
```

Bypass it with `git push --no-verify`; CI runs the same commands either way. The hook skips itself when no dev toolchain is installed, since this repo ships zero runtime dependencies and `npm install` is optional.

## Landing changes

`main` is protected: it takes a pull request, and all three `check` jobs must pass before the merge. `enforce_admins` is on, so this applies to maintainers too — the branch cannot be pushed to directly.

```bash
git switch -c <topic>
# ... commit ...
git push -u origin <topic>
gh pr create --fill
gh pr merge --squash    # once the checks are green
```
