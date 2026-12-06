---
name: release
description: >-
  Cut a new versioned release of terraform-provider-liff: check that everything
  merged since the last tag is green, pick the next SemVer, push the vX.Y.Z tag that
  triggers the GoReleaser workflow, then verify the GitHub Release and Terraform
  Registry ingestion.
disable-model-invocation: true
---

# Release terraform-provider-liff

User argument (may be empty): $ARGUMENTS

A bump keyword (`patch` / `minor` / `major`) or an explicit version (`vX.Y.Z`).
Empty means: infer the bump from what is shipping and propose it.

## How a release happens

Pushing a `vX.Y.Z` tag is the release. `.github/workflows/release.yml` (on tag push
`v*`) runs a `Test` job (build + unit tests), then a `Release` job: GoReleaser builds the
per-os/arch zips, `SHA256SUMS`, its GPG `.sig` and the manifest, and creates the GitHub
Release with GitHub-generated release notes. The Terraform Registry (`sugarshin/liff`)
then ingests the GitHub Release on its own via webhook; nothing in the workflow calls
it. Registry setup (repo claim, GPG key) is done and is not part of a release.

Two facts drive everything below:

- **Registry versions are immutable.** Once ingested, a version number can never be
  published again. A mistake that reaches the Registry costs a version number, which is
  why the gates come before the tag and the user approves the tag push.
- **Nothing on `main` is CI-tested as it stands.** `test.yml` (lint, generate, unit,
  acceptance) runs only on `pull_request`, never on push to `main`, so `main` commits
  have no runs of their own. CI evidence lives on the merged PRs; the merged result on
  `main` is covered only by the local gates.

## 1. Preconditions

After `git fetch origin --tags`: on `main`, clean tree, `HEAD` equal to `origin/main`.
Otherwise stop and say why; never tag a dirty or out-of-sync tree.

## 2. What is shipping, and is it green

- The latest release is the highest SemVer `v*` tag
  (`git tag --list 'v*' --sort=-v:refname`), not `git describe`, which only sees tags
  reachable from `HEAD`.
- The shipping set is `<latest tag>..origin/main`. PRs land as merge commits titled
  `Merge pull request #N ...`; every one of those PRs must have all checks passing
  (`gh pr checks N`).
- A first-parent commit that is not a merge was pushed to `main` directly and never ran
  CI: list those for the user.
- If nothing has shipped since the latest tag, there is nothing to release: say so and
  stop.

## 3. Local gates on HEAD

They exist because the combination on `main` was never tested (see above).

- `make test` must pass.
- `make generate` must leave the tree clean. A diff means `docs/` is stale: it needs a
  commit on `main` first, then start over.
- `make lint`: tell a lint *finding* apart from the *tool* failing. Findings stop the
  release. If golangci-lint itself crashes — e.g. it panics with
  `file requires newer Go version`, meaning the local binary was built with an older Go
  than the local toolchain — that is the environment, not the code: rely on the lint
  step of the latest merged PR's `Build` check (CI runs golangci-lint `latest`), report
  the substitution in the confirmation, and suggest reinstalling golangci-lint with the
  current Go without doing it unasked. Never use "environment problem" to wave away
  actual findings.

## 4. Pick the version

- With an argument: an explicit version is used as-is (it must be greater than the
  latest tag); a bump keyword is applied to the latest tag.
- Without one, propose a bump from the shipping set and say why:
  - **patch** — fixes, dependency updates, CI/docs only (the common case: mostly
    Renovate).
  - **minor** — new resource / data source / schema field. While still `0.x`, breaking
    changes go here too.
  - **major** — breaking changes once at `1.0.0` or later.
- The version must not exist yet: no such tag on `origin`
  (`git ls-remote --tags origin vX.Y.Z`), and the Registry must return 404 for
  `https://registry.terraform.io/v1/providers/sugarshin/liff/X.Y.Z`.

## 5. Confirm with the user

The confirmation is what the user approves on, so it carries everything they need:

- the version and the full target commit SHA
- what is shipping: PR numbers, briefly grouped (security updates, dependencies,
  features, fixes), plus any direct pushes from step 2
- every gate's result: passed / substituted (with what, and why) / skipped. Never
  present a substituted or skipped gate as passed.
- that the tag publishes immediately and the number cannot be reused once the Registry
  has it

Do not push without an explicit yes.

## 6. Tag and push

Tag the confirmed SHA explicitly, so the tag cannot drift if `HEAD` moved. Use an
annotated tag:

```bash
git tag -a vX.Y.Z <confirmed-sha> -m "vX.Y.Z"
git push origin vX.Y.Z
```

## 7. Watch the workflow

- A tag-push run carries the tag name as its branch:
  `gh run list --workflow release.yml --branch vX.Y.Z`. It can take a few seconds to
  appear. Do not take the latest release run without that filter — it may be the
  previous release.
- Run `gh run watch <id> --exit-status` in the background (`run_in_background`) and
  tell the user it is running and roughly how long it takes (usually 5–6 min: `Test`
  ~1 min, `Release` ~4–5 min). Do not block silently in the foreground.
- Both jobs must succeed.

## 8. Verify and report

- `gh release view vX.Y.Z`: the assets include the per-os/arch
  `terraform-provider-liff_X.Y.Z_{os}_{arch}.zip` files,
  `terraform-provider-liff_X.Y.Z_SHA256SUMS`, its `.sig`, and
  `terraform-provider-liff_X.Y.Z_manifest.json` — the Registry requires all of them.
  The release notes should list the shipped PRs.
- Registry: `https://registry.terraform.io/v1/providers/sugarshin/liff/X.Y.Z` returns
  200 once live, 404 until then. Ingestion usually lags a few minutes, so poll in the
  background (every ~30 s, giving up after ~20 min) instead of checking once.
- Report the workflow result, the release URL and the Registry status. If the Registry
  still returns 404 when polling gives up, say so plainly and ask the user to check the
  provider on registry.terraform.io; do not re-tag.

## If something goes wrong

If the workflow failed or the tag points at the wrong commit, **and the Registry still
returns 404** for that version, the tag can be withdrawn. These commands delete public
state, so confirm with the user first:

```bash
git push origin :refs/tags/vX.Y.Z
git tag -d vX.Y.Z
gh release delete vX.Y.Z --yes   # only if a GitHub Release was created
```

Then fix the cause and release again.

If the version already reached the Registry, do not reuse the number: fix forward with
the next patch version.
