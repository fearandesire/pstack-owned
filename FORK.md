# pstack-owned: fenix's fork

This is fenix's fork of [michael-denyer/pstack-claude](https://github.com/michael-denyer/pstack-claude), the Claude Code port of Lauren Tan's pstack. It follows upstream and carries a short list of changes of its own. Every forked skill file is declared in [`tools/forks.json`](tools/forks.json), as [CONTRIBUTING.md](CONTRIBUTING.md#the-sync-boundary) describes.

## What the fork changes

- **Owner-led landing in Autopilot-full** (pull request 1, released as 0.9.134). Upstream stops Autopilot-full at merge-ready and leaves every merge to the operator. The fork lets the owner agent land authorized ordinary work itself, once independent verification, current-head checks, a service-enforced head guard and a confirmed merge readback all hold. Explicit holds, Autopilot-stack and deployment or promotion still stop short of landing. Three `fenix` rules in `tests/skill-rules.test.mjs` fail if a sync loses the change.
- **OpenCode plugin activation** (pull requests 2 and 3, released as 0.9.135). `opencode/index.js` awaited a skill transform inside `setup()`, which OpenCode only applies after `setup()` resolves, so activation never finished and every model-catalog request failed with HTTP 503. Setup no longer waits for the transform, and a rejected transform is logged and skips routing instead of failing the turn. `tests/opencode.test.mjs` covers both paths.
- **Fork branding.** The Claude and Codex manifests and the Codex marketplace show the name `fenix pstack`, and the Codex manifest uses the fork's icons from `plugins/pstack/assets/fenix-pstack-icon-{64,256,512}.png`. The plugin name stays `pstack`, so skills keep their `pstack:<skill>` names, and the marketplace id stays `pstack-claude`. Upstream's own icon file, names, descriptions, authors and URLs are untouched. `fork/brand.test.mjs` fails if a sync drops the display names or the icon files.

## Syncing from upstream

`fork/upstream.json` records the upstream remote, its branch and `base`, the upstream commit the fork last merged. The tool merges with that explicit base, so the result is right whether a sync pull request lands as a merge commit or as a squash. It needs git 2.40 or newer.

| Command | What it does |
| --- | --- |
| `npm run skills:check` | Fetches upstream into `refs/fork-sync/upstream` and reports whether the fork is current. When it is behind, it prints the fork and upstream versions, the version the fork would take, the commits behind, the upstream release notes added since `base`, and the conflicted files split into "resolved by the tool" and "needs a person". It writes no tracked file. |
| `npm run skills:update` | Merges upstream into the working tree, resolves what the rules below cover, runs the install, generator and checks, and commits a merge with upstream as its second parent. |

Flags:

- `check --json` prints the report as JSON. `check --exit-code` exits 1 when the fork is behind and 2 when a person is needed, and 0 otherwise.
- `update --allow-conflicts` commits even when files need a person, with the conflict markers in them, and lists the files in the summary. The weekly workflow uses it.
- `update --no-check` skips `bun tools/generate.mjs --check` and `bun test tests/`.
- `update --summary <file>` writes the result as JSON.
- `update --continue` finishes a merge after a person has fixed the marked files.
- `pr-body --summary <file> [--automerge <text>]` prints the sync pull request's description.

`update` exits 2 and changes nothing on a dirty tree or while a merge is unfinished. With nothing behind it reports `changed: false` and exits 0, so a second run does nothing. When real conflicts remain and `--allow-conflicts` is off, it leaves the merge uncommitted, lists the files and exits 2. Other exit codes: 3 when a command or git call fails.

`FORK_SYNC_INSTALL`, `FORK_SYNC_GENERATE` and `FORK_SYNC_CHECK` replace the install, generator and check commands. The tests use them on small fixture repositories.

### What the tool resolves itself

- **`VERSION`.** Upstream's version when it is higher than the fork's, else the fork's version with the patch number raised by one. The generator then stamps the version into every manifest.
- **`CHANGES.md`.** Always upstream's file, because the generator requires its newest heading to match `VERSION` and the fork would otherwise conflict on every release. When the chosen version is not upstream's, the tool adds a `## <version> - fork sync of upstream <upstream version>` entry above upstream's first one. Each section the fork's file has that neither upstream's nor the base's file has is a fork release note: it moves to the **Fork release notes** section below, newest first, and is skipped when its heading is already there.
- **Version-stamped `.json` files.** The three-way merge runs again with every `"version"` value replaced by one placeholder, so only real edits conflict. A clean result is written with the chosen version in place; an unclean one stays a conflict for a person.

Every other conflicted file needs a person. The tool never picks a side for skill text.

## Weekly sync workflow

`.github/workflows/fork-upstream-sync.yml` ("Sync from upstream") runs on Mondays at 07:41 UTC and on demand. It starts from `main`, runs `update --allow-conflicts` on the branch `automation/upstream-sync`, force-pushes that branch and opens or updates the pull request. It stops early while an open sync pull request carries the `upstream-conflict` label.

- **No conflicts.** Without the App, the workflow starts the "Fork gate" workflow on the branch, because a pull request opened with `GITHUB_TOKEN` does not start `pull_request` workflows. It enables auto-merge (a merge commit) only when the `main` branch rules include a required status check and the pull request's head branch is `automation/upstream-sync` in this repository. Otherwise the pull request stays open, and its description and the job summary say why.
- **Conflicts.** The branch holds a commit with conflict markers in the files the tool could not resolve. The workflow labels the pull request `upstream-conflict`, lists the files in its description and leaves auto-merge off. The "Fork gate" check fails on those markers, so the pull request cannot merge by accident.

With the FENIX-WORKSPACE GitHub App configured (the secrets `FENIX_HOMEBREW_APP_ID` and `FENIX_HOMEBREW_APP_PRIVATE_KEY`, with Contents, Pull requests and Workflows write on this repository), the workflow pushes and opens the pull request with an App token. That token can push changes to `.github/workflows/`, and the pull request it opens starts its own checks, so the workflow does not dispatch "Fork gate" by hand. Without the App it uses `GITHUB_TOKEN` and works until an upstream range touches a workflow file, which `GITHUB_TOKEN` may not push. The run then fails at the push step and names the files. Either install the App and add the secrets, or run `npm run skills:update` locally and push the branch. A pull request that changes the workflow file runs "App token check", which proves the App can mint the token the sync job requests.

`.github/workflows/fork-gate.yml` ("Fork gate", job `fork-gate`) is the check the branch rule requires. It runs the generated-files job's steps from `ci.yml`, fails on a conflict-marker line in any tracked file outside `fork/`, and runs the sync tool's tests. It also runs `fork/mirror-limits.test.mjs`, which fails when a folder under `plugins/pstack/skills/` has a name outside `^[a-z0-9-]{1,64}$`, has no `SKILL.md` description or one over 1,024 characters, or when `plugins/pstack` holds a symlink, so a sync cannot bring in a skill that a downstream skills mirror would skip.

## Workflows that differ from upstream

- `dependency-review.yml` is skipped on the fork (`if: github.event.repository.fork == false`). The action calls the dependency graph API, which answers 403 on a fork until the dependency graph is enabled in the repository settings. Remove the condition once it is.

## Resolving a conflict pull request

1. Check out the branch: `git fetch origin automation/upstream-sync && git switch automation/upstream-sync`.
2. Fix every file the pull request lists. Remove every marker line.
3. Run `npm run skills:update -- --continue`. It refuses while a marker remains, then installs, regenerates, checks and commits.
4. Push the branch with `git push`.
5. Remove the `upstream-conflict` label, so the next weekly run can update the branch again.

## Fork release notes

### 0.9.157 - the tour section is Guided tour, and Screenshots and Docs are optional

The repository's pull request template now names its tour section `Guided tour` in place of `Tour`, and holds Screenshots and the one-line Docs entry as commented snippets. A pull request that applies neither renders neither, so no template shows an empty heading. The same template states that the visible sections are Summary, Guided tour, Verified, and Risk, followed by the two collapsed toggles.

The skills say the same. Opening a PR lists those four visible sections and the two toggles, with Screenshots and Docs included only when they apply. `worker.md` carries the same list for a delegated run, and `make-pr-easy-to-review` names `Guided tour` when it points a description at the template's sections.

### 0.9.156 - make-pr-easy-to-review points at the template sections

When `make-pr-easy-to-review` improves a description without touching code, it now names the sections to fill instead of restating a body shape of its own. The summary carries what changed and who it is for and matches the actual diff, the tour lists where to look in review order and names generated or mechanical files in place, the risk line carries a behavior change along with its rollout and rollback, and the verified list gives each check with its result. Issue links, dashboards, and design docs go in the summary and the `Evidence` toggle. The file is the port's first fork of it, so `tools/forks.json` records it.

### 0.9.155 - guided-tour PR template and the body shape the skills state

The repository's pull request template now asks for a guided tour instead of a report. A visible Summary, Tour, Screenshots, Verified, Risk, and Docs run in that order at two or three short sentences each, and the length goes into two collapsed toggles: Evidence holds the issue, the spec or decision, related PRs, what was not verified, and the command log, while Scope and rollout holds what the change covers, leaves out, the tradeoff taken, and the rollout and rollback. The old What and why, Linked issue, Test run, and Checklist sections are gone, so the sections a reviewer reads first are the ones that answer what is different and where to look.

The skills state the same shape. The Opening a PR playbook asks for the template's sections and a title of one clause in the present tense under 72 characters, with no issue key and no trailing period, and it names the eleven types a title may start with, from `feat` to `revert`, in place of upstream's six-heading briefing. `worker.md` carries the same title rule and section list for a delegated run, `technical-writing` says a PR body fills the template's sections and keeps anything longer in the toggles, and poteto-mode opens a PR `## Summary` with the goal rather than `## Why`.

### 0.9.135 - OpenCode plugin activation stall

`opencode/index.js` awaited `ctx.skill.transform()` inside `setup()`, but OpenCode applies a plugin's skill transforms only after `setup()` resolves. Activation never finished, so every v2 catalog request failed with HTTP 503 "Location plugins did not finish activating", and a client that loaded the plugin, PandaCode included, listed no models. On OpenCode 2.2.7 the request failed after 13.5 s with 0.9.134 and returned 521 models across 7 providers in 4.2 s once `setup()` stopped waiting. A rejected transform now logs and skips routing instead of failing the turn, and `tests/opencode.test.mjs` covers both paths ([#2](https://github.com/fearandesire/pstack-owned/pull/2)).

### 0.9.134 - authorized owner-led landing

This fork of Michael Denyer's 0.9.133 restores owner-agent landing for authorized ordinary Autopilot-full work. Independent verification, current-head checks, service-enforced head guards and confirmed merge readback remain mandatory. Explicit holds and Autopilot-stack still stop before landing; deployment and promotion require separate authorization. Runtime adapters and unrelated workflows remain upstream-owned.
