# Changelog

Kept in the shape of [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), dated rather than numbered, and with no `Unreleased` section — a skill is read at whatever revision you have checked out, so whatever is on the default branch is what every reader already has, and a section for work that has landed but not shipped would never close. The rule lives in the [versioning](https://github.com/rokokol/versioning-skill) skill, which owns what has no version

## 2026-11-17

### Fixed

- `references/ops.md` names the build sandbox as the second half of "where you are watching from": NixOS supplies `/bin/sh` in the sandbox and a runner's Nix does not, so a fixture script written with `#!/bin/sh` is green locally and `bad interpreter` in CI, and `--option sandbox-paths ''` reproduces the runner's side
- `references/ops.md` also asks for `-L` on `nix flake check` in `build.yml`, because without it a failed derivation reports its last eight log lines, which are the teardown rather than the cause

## 2026-10-24

### Fixed

- **`ci.sh watch`** no longer treats an empty run list as a verdict: a push races GitHub's listing of its own runs, so an empty answer is now retried every 15 seconds, and the command gives up with an error after four checks in a row instead of failing at once as if the commit had nothing to check

## 2026-10-20

### Added

- the bump cascade reference says that a run executes the vendored `vendor-sync.sh` it already holds, so a fix to the tool acts one run later, and a red cascade right after such a fix is the old copy

## 2026-10-13

### Added

- `vendor-sync.sh update` runs an optional post-update hook after changed copies and their lock are written, so derived files enter the same cascade commit
- `vendor-sync.sh add-url` records file or archive URLs with SHA-256 pins. It verifies downloads before replacement and refuses archive links and unsafe paths
- `vendor-sync.sh sync` restores copies from recorded Git commits and URL pins without advancing sources or changing the lock

### Fixed

- Temporary fetch repositories disable automatic Git maintenance, so detached processes cannot race with later fetches or exit cleanup

## 2026-10-11

### Added

- `templates/github/workflows/flakehub-publish.yml`: publish every `v*` tag to FlakeHub, and an existing tag by name through the dispatch input. A tag is the only event that may release, because the workflow token cannot mint one; `workflow_dispatch` exists so a previously tagged release can be published without retagging. The flake name comes from the repository itself, so the template has no repo-specific part and every flake repository takes this same copy through the cascade, with `--manual`, since the cascade token cannot push a workflow file. Consumers: claude-account, ddlc.nvim, ddlc-palette and the rest of the `rokokol/*` flake family

## 2026-09-23

### Added

- `templates/github/workflows/vendor-sync-macos.yml`, a variant of `vendor-sync.yml` for a repository that also carries `macos.yml`. `verify-macos` reaches it the same way `verify` reaches `build.yml`: a plain job under the same `needs: bump` / `if: needs.bump.outputs.moved == '1'` guard, no conditional logic in `build.yml` itself. A single shared template cannot name `macos.yml` unconditionally — `uses:` to a file that does not exist refuses the run before any `if:` is read, measured against a live workflow — so a repository with no `macos.yml` keeps taking `vendor-sync.yml`
- `check-comments.allow` at the root excuses the rejected parse on `templates/check-pins.sh`, where the alternation is built with a bare `|` inside a `${x:+word}`. The line is correct bash and tree-sitter's grammar refuses it, which is upstream [tree-sitter-bash#267](https://github.com/tree-sitter/tree-sitter-bash/issues/267); every spelling the grammar does accept either changes the value or moves the bar into a variable declared away from the line that uses it

## 2026-09-18

### Added

- the dev shell carries `jq`, ahead of the checker that will need it: the vendored `check-sh.sh` is moving off its awk lexer to reading the script it is given as a tree, out of `shfmt --to-json`, with jq flattening that tree into the rows its rules read. It lands before the cascade delivers that checker, so a new copy does not arrive to a missing tool and a red verify
- `references/bump-cascade.md`: a checkout being behind is not the repository being behind, and only a `fetch` tells them apart — `vendor-sync.sh check` holds a copy to the blob its own lock line records rather than to its source, so a checkout that missed two cascade runs passes it and reads as current. A claim that a consumer is stale is made after fetching it

### Fixed

- every paragraph of `templates/no-secrets.sh`'s header ended with a full stop, where the house rule leaves the last line bare. It was the one travelling checker the 2026-09-15 round never touched, so all four of its paragraphs still carried one

## 2026-09-17

### Fixed

- `templates/vendor-sync.sh`, `templates/check-interface.sh` and `templates/check-pins.sh` ended a paragraph of their help or header with a full stop, where the house rule leaves the last line of a paragraph bare: `vendor-sync.sh` in four places, its bash claim among them, and `check-interface.sh` on the network line a caller acts on. `check-pins.sh` also carried a half-width header line, left when the network sentence was cut from its front and the paragraph was not re-flowed. A consumer takes the new revisions through the cascade's weekly `update`; `check` keeps passing until it does, since a copy is held to the blob its own lock line records and not to its source

### Added

- `references/bump-cascade.md`: a vendored copy that falsifies itself does so once per run and on every run. Calls after the first in one run, and copies of the gate run to watch a planted defect, set the variable the copy's help names; the first call is never skipped between runs, since its inputs — the consumer's repository, the runner's tools — move without an event to wait for, and a self-test too slow for every push is made faster at its source

## 2026-09-16

### Fixed

- `templates/no-secrets.sh`, `templates/check-interface.sh`, `templates/vendor-sync.sh` and `check-templates.sh` fed a reader that stops early — `grep -q` at its match, `awk` at its `exit` — through a pipe, which kills the producer with SIGPIPE and makes 141 the status of a check that found exactly what it was looking for: the secret gate, the interface checker and the vendoring guard could each fail on a repository with nothing wrong with it. Each text is now read from `<<<` or scanned to the end — the mechanism is measured in the [bash-best-practices](https://github.com/rokokol/bash-best-practices-skill) skill's `references/pitfalls.md`

## 2026-09-15

### Removed

- `templates/check-skill.sh`: the gate a skill repository needs lives in the [skill-authoring](https://github.com/rokokol/skill-authoring-skill) skill now, beside the rules it checks, and every consumer's `.github/vendor.lock` names that repository as its source; the section describing it in `references/checks.md` went with it

### Changed

- `check-pins.sh`, `check-interface.sh`, `vendor-sync.sh` and `ci.sh` print their help from a heredoc instead of reading their own header back, which under `bash <(…)` is the pipe bash reads the script from and printed nothing; the network and bash claims and the note on where a file comes from stay in the header comment and are no longer part of `--help`
- `check-pins.sh` and `check-interface.sh`'s `--help` now carries what a caller needs, the network line included — `Nothing here reaches the network` — which the entry above said stayed in the header; the header keeps only the bash floor and the note on where the file comes from, which an editor needs and a caller does not. `check-templates.sh`, this repository's own gate, now answers `-h`, `--help` and `help` too
- `check-interface.sh` takes the excuses for the wrong calls a document shows on purpose from a file named by `-x`, one `ID PATH [TEXT]` entry per line, and no longer reads a `check-interface: allow` marker on the line, which sat in the runtime an agent loads on every invocation. Each finding carries its id, `FILE:LINE: ID: what`, and an entry that excuses nothing is the finding `stale-allow`. A consumer moves its markers into `check-interface.allow` beside the checker and passes `-x check-interface.allow` in the commit that takes this revision
- this repository takes `check-skill.sh` through the cascade like every other consumer, and runs it on its own docs; the checker reports the rules a skill can break without breaking as warnings on stdout, the exit code unchanged
- `references/bump-cascade.md` says how a copy changes its source: its lock line deleted by hand and the path added again from the new source, with the old source keeping its file until every consumer has moved. It also says that `update` can take more copies than the one aimed at, so every copy it names is staged with the lock
- `references/bump-cascade.md` says when GitHub registers a vendored workflow, only on a push to the default branch that changes the file, and how to register one that never appeared under Actions

## 2026-09-14

### Added

- `references/workflows.md`, Token permissions: a job-level `permissions:` block replaces the workflow-level one rather than extending it, one `contents: write` per act, and an action spending the token it is handed, with the first scheduled run after the watched data grows tripping an under-scoped job on `Resource not accessible by integration`

## 2026-09-12

### Added

- `check-interface.sh -r FILE` takes the names a tool declared before: one that is no longer declared was renamed or removed, and a claim opening with it is a finding in every notation. A span that merely opens with a declared name had let a renamed command through, since an undeclared first word there is taken for prose; the planted cases now include a dropped name in each notation the run reads

### Changed

- `references/ops.md` names one more wrong observer: in a fork with an `upstream` remote, `gh` and `ci.sh` report on the parent repository without a warning, so a verdict counts only when the run's `headSha` is the local `HEAD`
- `references/bump-cascade.md` says what "the cascade" means in this skill: the bump→verify→land shape, for a lockfile or a vendored file, and not dependabot, a reusable workflow pinned at `@v1` or a composite action

## 2026-09-11

### Added

- **`templates/check-interface.sh`**: a travelling checker that holds a skill's documents to the interface a foreign tool declares — a CLI's commands and parameters as its own help lists them, an MCP server's tools and arguments as its handshake advertises them — so a renamed command or argument reddens the gate instead of leaving the documents teaching a call that is gone. The calling gate makes the declared list in one line; the checker reads claims only in notations the document marks (a prefix, call notation, a span wholly a name), holds arguments per name, expands a placeholder such as `read_<source>_paper` into every name it fits, refuses an empty list or documents with no claim, and plants its own defects on every run in documents built from the list it was given. Generalised from the papers skill's `doc-args.py`; `references/checks.md` describes it

### Changed

- `references/ops.md` no longer restates the subcommand table that `ci.sh help` and the readme already carry, and sends the reader to the help; the defaults only that table stated — which run `failed` and `log` take without an id, and when `log` needs no job — are in the help now, and the gate holds `ops.md` to the dispatcher backwards only
- `ci.sh dispatch` without a workflow exits 2 with its own message; a `${1:?}` there still answered with 1 and bash's text after the rest of the script had moved to 2
- `ci.sh` exits 2 on a usage error, like every other script in the family, where it exited 1; its help is the whole header, extracted up to the first line that is not a comment, where a fixed line range had it printing `set -euo pipefail` as its last line; `-R` is written with its long form `--repo` in the help, which never mentioned it; and the help no longer needs `gh` or `jq` to be printed
- the gate holds `ci.sh` and the travelling checkers to their own help with the [bash-best-practices](https://github.com/rokokol/bash-best-practices-skill) skill's `check-sh.sh`, vendored: every subcommand, flag and exit code in the help, every `ci.sh …` mention in `README.md`, `references/ops.md` and `SKILL.md` a real one, both ways. It replaces the awk over the dispatcher and the last-line probe that lived here, and it found the three drifts above on its first run
- this repository takes its own `vendor-sync.sh` and `vendor-sync.yml` through the cascade it hands out, with a `.github/vendor.lock` like any other repository's, so the copy that vendors `check-sh.sh` here is kept current by the same mechanism
- `templates/vendor-sync.sh` answers `help` as well as `-h` and `--help`, the arm every script of the family spells the same way

## 2026-09-10

### Added

- a section in `check-templates.sh` that reads the subcommands from `ci.sh`'s own dispatch and fails when the README's table, `references/ops.md`'s table or either layout line leaves one out, so the omission below cannot recur in silence. It proves itself on every run against a copy of `ops.md` with its `log` row removed, and it refuses to pass when it reads no subcommand at all — which is how its first draft, matching the wrong indentation, was caught before it could pass on nothing
- **`templates/vendor-sync.sh` and `templates/github/workflows/vendor-sync.yml`**: the vendoring cascade. A file another repository needs stays there as a verbatim copy, listed in `.github/vendor.lock` with the commit it came from and the blob it must still be; `check` is offline and fails the gate on a copy edited in place, `update` takes each source's current content, and the weekly workflow lands it through the repository's own build workflow only on green. Workflow files are taken with `--manual`, because the token a workflow runs with cannot push one. The tool vendors itself, and replaces a copy rather than rewriting it, since bash would carry on into the new text of a script rewritten while it runs. `references/bump-cascade.md` describes it once, in "Vendored files", and every file that travels says so in its header

### Changed

- the description sat at exactly the 1024 characters an agent reads, so any trigger added to it would have been cut; a trigger listed twice is gone, leaving room
- `check-pins.sh` and `check-skill.sh` are no longer "copied verbatim": their headers, `SKILL.md`, the readme, `references/pinning.md` and `references/checks.md` send a repository to the vendoring cascade instead
- `references/workflows.md` no longer calls the runner "nobody's production environment". It is two layers: the platform — the operating system and its own userland — is exactly what a user of that system has and the cheapest portability check there is, while the tools GitHub preinstalls on top are nobody's machine. A dependency the product declares may come from the image when the job prints its version; one it never declared still may not. `references/badges.md` says that a job on a supported platform's runner is a gate, since what turns it red is nearly always the change
- `references/bump-cascade.md` says the cascade's own workflow is taken as a manual line of the lock, and that a repository whose build workflow goes by another name renames it to `build.yml` rather than keeping a hand-edited `vendor-sync.yml`: `uses:` takes only a literal, and the first rollout had left eleven such copies one line apart
- this repository's own workflow is `build.yml`, and declares `workflow_call` with a `ref`, as its template asks of everyone else; the readme points at `references/pinning.md` and `references/checks.md` for what the two checkers catch instead of retelling it

### Fixed

- **`vendor-sync.sh update --manual` took every line, not only the manual ones**, so a person refreshing a workflow copy by hand also landed every other copy's new content without the verify step. It takes the manual lines and only those now, and `update` without it names each manual copy whose source has moved — as a `::warning::` inside Actions — where it used to skip them in silence, so a manual copy could fall behind forever
- `vendor-sync.sh add` let a workflow file in as an ordinary line when its path began with `./`, or when the copy was a directory holding `.github/workflows/`; either way the weekly push would have been refused
- a vendored directory with a name git quotes read as edited in place right after it was taken, and one holding a symlink could never match its lock. Names are compared raw on both sides, and a symlink is refused when the copy is taken
- the templates had fallen behind the cascade: `vendor-sync.yml` kept its `uses:` line inside an `EXAMPLE` marker, inviting the one edit its consumers' gates refuse; `build.yml` had no `vendor-sync.sh check` step and still called `check-pins.sh` copied; `bump-cascade.yml` landed on a hardcoded `master`, so a repository whose default branch is `main` would have grown a `master` branch instead
- `templates/github/workflows/vendor-sync.yml` opens with the `---` document start, since a consumer that runs `yamllint --strict` over its tree failed on the copy it could not edit; `references/bump-cascade.md` says a copy has to pass its strictest consumer
- **`ci.sh log`, added on 2026-09-08, was missing from every place that lists the harness**: the layout in `SKILL.md`, the README's table and layout, and the table in `references/ops.md`, whose introduction called the list "the same six questions". An agent learning the harness from its documentation had no way to find it
- counts written into prose beside the list they count — "Three reusable checkers", "the four workflow files", "the other two below", and the pin guard's and the secret gate's shape counts in the README — each a second copy of a length that lives in the list or the script, one of them already wrong
- a trailing full stop on every rule in `SKILL.md` and on 58 paragraphs and list items of the references, against the rule every readme in the family is held to
- **`check-pins.sh` proved fewer shapes than it claimed.** Four alternatives of its pattern — `pip3 install`, `pipx install`, `npx --yes` and an action at `@main` or `@latest` — had no planted example, so narrowing any of them left the self-test green; a lone planted line going red only proved that something matched it. The shapes are now a list of pairs, each shape written once beside the line it must catch, every example must match its own shape, and the scan pattern is that list joined
- `check-skill.sh -n` with no name exited 1 with bash's own message, where its header promises 2 for a usage error; and `--help` in both checkers printed a fixed line range the header had outgrown, dropping the exit codes from one and the `# check-pins: allow` marker from the other. Both are now held by `check-templates.sh`, and the planted-defect count in `check-skill.sh` is kept by the one function every planted case goes through

## 2026-09-08

### Fixed

- **`ci.sh failed` could not see the run that mattered.** It selected on `conclusion == "failure"`, and GitHub does not use that word for a job killed by `timeout-minutes`: such a job concludes `cancelled`, a runner that never came up `startup_failure`, and `timed_out` exists as well. A gate cancelled at its job timeout therefore printed nothing here — and exited nonzero while printing it, because the empty log went through a `grep -v` under `pipefail`, which reads as a broken reader rather than as a blind one. `failed` now takes anything that concluded and was not a success, names the job with its conclusion and the steps that went wrong, and falls back from `--log-failed`, which has nothing to give for a cancelled job, to the whole log of each job that went wrong. A run where nothing went wrong is said out loud, because silence there was indistinguishable from the bug

### Added

- **`ci.sh log [RUN_ID] [JOB]`**, the whole log of one job whatever it concluded. `failed` cannot give it: a job that passed has no failing step, and the first green run of a job that has never run before — a new macOS matrix leg, say — is exactly the one worth reading rather than trusting. The job is named, or inferred when the run has only one, and a wrong name is answered with the names the run does have
- **`ci.sh` is checked, not only linted.** The tool this skill hands out for reading CI had nothing behind it but `shellcheck` and `shfmt`, and both of the entries above were found by using it rather than by testing it. `check-templates.sh` now drives it against a stub `gh` that answers from real captures of two runs of another repository, one cancelled at its job timeout and one green, so the subject is `ci.sh`'s own logic and no network is involved. The stub errors on any call `ci.sh` does not make, so a check cannot pass because the fake quietly returned nothing

## 2026-09-07

### Added

- `templates/no-secrets.sh` now rejects tracked paths matched by `.gitignore`, catching artifacts admitted with `git add -f` without objecting to `.gitignore` itself; `check-templates.sh` proves it on `user/preferences.md` in a throwaway repository and requires the finding to name that path

- the rule that a push is not done until its runs conclude: run the gate locally with the workflow's own command first, push, `ci.sh watch` to a verdict, report the verdict rather than the push, and on red `ci.sh failed` and a fix — with `ci.sh rerun` reserved for an external cause that has been named. The harness had the commands and ops.md called `watch` "the after-push command", but nothing said that a push without it is unfinished; ops.md now carries the ritual in full

- `templates/check-pins.sh`, the pin guard as one file that travels, replacing the inline grep every build workflow re-typed. The grep had already drifted: the repository the rule came from carried only the `nix run` alternative, two others the full pattern, `pinning.md` a third spelling, and a dozen more repositories a copy each — so widening it meant editing all of them, and it was not widened. The script scans a directory of workflows, exits 2 when it finds none to scan, skips comments and lines marked `# check-pins: allow`, and covers `nix run`/`shell nixpkgs#`, `npx` (with `--no-install` pinned), `pip`/`pip3`/`-m pip install`, `pipx`, `uvx` and `uv tool run`, `go install @latest`, `cargo install` without `--locked`, `curl`/`wget | sh`, and `uses: @main`/`@master`/`@latest`. On every run it plants each of those fourteen shapes alone in a throwaway workflow and requires a finding quoting it, then six pinned spellings together and requires quiet, then an empty directory and requires a refusal. The build template's guard step calls it; this repository's `ci.yml` drops its inline copy, since `check-templates.sh` runs the guard on `.github/workflows` and the workflow templates; `tests/fixtures/unpinned-workflow.yml` goes, its shapes now living in the script

### Changed

- the skill's description names the moments it was missing: checking CI rather than only writing or reviewing it, pushing to a repository that has CI and following the runs afterwards, and asking whether a run passed or why it went red — with the Russian phrasings beside the English ones. A skill is loaded by its description, and one that only mentions writing CI is not reached for when the question is whether the last push went green
- `templates/check-skill.sh` is one self-contained gate rather than a skeleton, and is now actually runnable: the previous version called a `tests/check-links.sh` and a `broken-links.md` fixture that were never shipped, so a copy died on its first run — and nothing here caught that, because the template was linted but never executed. The new file takes the repository as an argument (`check-skill.sh [-n NAME] [DIR]`), so it is copied verbatim and called from a repo's own gate, and it needs bash 3.2 and POSIX tools only. Its reachability check is now a real walk: only a link counts, not a mention of a basename in prose; reachability is transitive from SKILL.md through the references, and README.md and CHANGELOG.md are not hops, since an agent does not load them. Its frontmatter check now enforces what the loader enforces — a name of lowercase letters, digits and single hyphens up to 64 characters, a description up to 1024 characters counted as characters, a closed frontmatter block. Its anchor check slugs headings the way GitHub does, Unicode dashes and quotes dropped and duplicates suffixed, and ignores links inside code fences and code spans. And it falsifies itself on every run: nine planted defects, each required to go red for its own reason, plus two controls
- `check-templates.sh` runs the skill gate on this repository's own docs, which is at once the gate on them and the proof that the template works; requires the pin guard's pattern to match every step of `tests/fixtures/unpinned-workflow.yml` on its own, since one live alternative kept the fixture red while the others could have been dead; and requires the secret gate to report each planted shape under that shape's own name, which the old "it went red" check did not — `tests/fixtures/planted-secrets.sh` now emits the name beside the value

## 2026-09-05

### Removed

- the version-and-changelog rules, to the [versioning](https://github.com/rokokol/versioning-skill) skill, which owns that question whole: where a version lives, which repositories have one at all, what a changelog looks like in either case, what earns an entry, and how a release is cut. This skill had grown a presentation topic inside a section about lists, which is both the wrong home and impossible to find. What stays here is the CI fact — the check is a gate on pull requests for repos that ship a version — plus a pointer in the build template, spelled inline because a workflow cannot assume another repository is checked out
- `templates/falsify.py`, and the account of falsification in `references/checks.md`. Asking whether a *test suite* would notice the code breaking is the [tests](https://github.com/rokokol/tests-skill) skill's subject, and its `t.sh falsify` does the same job across languages rather than only in Python — build and test as separate phases, so an edit the compiler rejects is reported `unusable` instead of being credited to the suite. What stays here is one link: two accounts of one thing disagree within a month. The flake's toolbox loses `pyflakes` with it

### Added

- the rule that a versionless repository's changelog carries no `Unreleased` section either — written here first, then moved to the versioning skill along with the rest of the topic the same day

## 2026-09-04

### Added

- `templates/check-skill.sh`, the gate a skill repository needs, taken from one where each of its checks had to catch something real. A skill fails in ways no test in the repository it documents would notice: malformed frontmatter and the agent never loads the file at all, a reference nothing links to rots unread while looking maintained, a moved heading leaves a link that resolves to nothing for a reader who is not there to complain. Each half is then made to fail on purpose in a throwaway copy

## 2026-09-02

### Added

- `templates/falsify.py` and `templates/no-secrets.sh`, the two reusable checkers, generalized from 3x-ui-admin-skill and skibidi-vpn where both found real bugs — mechanism only, with the defect list and the secret shapes left as `EXAMPLE` markers, and a header on each saying that a copy must be falsified in its own repository
- checks reference: a section on both checkers — why the falsifier restores from memory rather than git, why an exactly-once `find` reports `stale` instead of guessing, why a suite already red aborts it, and why the secret gate greps tracked files only
- `tests/fixtures/unpinned-workflow.yml` and a check-templates step proving the pin guard can fail: the pattern is read out of the build template (never spelled twice), must match the fixture, and must not match the template carrying it — both halves watched failing
- the secret gate template covers the shapes worth catching anywhere: PEM private keys of any algorithm, forge and registry tokens, model-provider keys (Anthropic, OpenAI project and service accounts, OpenRouter, Google, Groq, Replicate), cloud and SaaS credentials (AWS key ids, Slack tokens and webhooks, Stripe, SendGrid, Mailgun, Twilio, DigitalOcean, Doppler, Linear, Telegram) and anything JWT-shaped, under a widened catch-all for keys with no distinctive prefix
- `tests/fixtures/planted-secrets.sh` and the check-templates step that runs the gate end to end in a throwaway repository — clean on its own source, then red on each of 31 planted shapes in turn, one tracked file at a time so an over-broad pattern cannot cover for a dead one. The planted bodies are generated rather than committed: a literal key-shaped string in a fixture is a real finding for every scanner reading the repo

### Changed

- the skill is `ci` and its repository `ci-skill`, following the family's `<name>` / `<name>-skill` split
- the pin guard now covers `npx`, `pip install` and `go install …@latest` beside the nix lookups, in self-match-safe form (`pip +install `, `npx +[a-z@.-]`) — the template and pinning.md had drifted apart, and the reference's own example was the unsafe spelling
- the flake's toolbox gained pyflakes, and check-templates lints both checker templates

### Removed

- the `VERSION` file and the self-applied VERSION↔CHANGELOG step: a skill is read at whatever revision is checked out, so it has no version to be wrong about — checks.md now says which repos the gate is for, and this changelog is dated rather than numbered

## 2026-09-01

### Added

- `ci.sh`, the operational harness: status, runs, watch, failed, dispatch, rerun

### Changed

- bump-cascade reference: what to do when the bot lands a bump under you — rebase, re-verify on the fresh lock, never force-push over it; and ops reference: when local and CI disagree, suspect the observer's network (a container bridge bypassing a VPN, a geo-blocking CDN) before the check
- workflows reference: "the runner is not a target environment" — a job exercising the install/deploy path supplies its own pinned dependencies, and a preflight refusing the runner is working as designed; plus "anything that can wait for input gets a timeout", after a provider-selection menu rejected a script's `y` and hung until the platform killed it

## 2026-08-31

Extracted from [huix-standard](https://github.com/rokokol/huix-standard-skill)'s CI conventions, generalized past the Nix family

### Added

- the rules: gate-or-detector separation with detectors off pull requests, everything pinned with a registry-lookup guard, a callable build workflow (`workflow_call` + `ref`) so bots verify with the real checks, the weekly bump→verify→land cascade, one badge per workflow file via reusable-plus-wrappers, falsifiable checks with self-tested checkers, one source of truth per list, and the VERSION↔CHANGELOG gate
- references for each rule and GitHub Actions templates (`build.yml`, `bump-cascade.yml`, `detector.yml` + wrapper) with `EXAMPLE` markers
- `check-templates.sh`: actionlint over the templates, proven able to fail against a known-bad fixture; the repo's own flake pins the toolbox
- `ci.sh`, the operational harness: `status`/`runs`/`watch`/`failed`/`dispatch`/`rerun` over gh — `failed` names the failing steps and strips the runner's teardown noise that buries the real error in a raw log tail
