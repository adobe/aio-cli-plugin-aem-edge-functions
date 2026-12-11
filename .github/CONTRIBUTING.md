# Contributing

Thanks for choosing to contribute!

The following are a set of guidelines to follow when contributing to this project.

## Code Of Conduct

This project adheres to the Adobe [code of conduct](../CODE_OF_CONDUCT.md). By participating,
you are expected to uphold this code. Please report unacceptable behavior to
[Grp-opensourceoffice@adobe.com](mailto:Grp-opensourceoffice@adobe.com).

## Have A Question?

Start by filing an issue. The existing committers on this project work to reach
consensus around project direction and issue solutions within issue threads
(when appropriate).

## Contributor License Agreement

All third-party contributions to this project must be accompanied by a signed contributor
license agreement. This gives Adobe permission to redistribute your contributions
as part of the project. [Sign our CLA](https://opensource.adobe.com/cla.html). You
only need to submit an Adobe CLA one time, so if you have submitted one previously,
you are good to go!

## Code Reviews

All submissions should come in the form of pull requests and need to be reviewed
by project committers. Read [GitHub's pull request documentation](https://help.github.com/articles/about-pull-requests/)
for more information on sending pull requests.

Lastly, please follow the [pull request template](PULL_REQUEST_TEMPLATE.md) when
submitting a pull request!

## Releases

Every normal merge to `main`, including documentation and CI changes, creates or
refreshes one rolling PR from `automation/release`. Leave that PR open to collect
changes; merging it is the maintainer's decision to publish. Do not bump the
package version or add a new version heading in ordinary feature PRs.

GitHub Agentic Workflows, using its Copilot engine, proposes a patch or minor bump
and changelog entries from concise evidence since the last successful release:
commit subjects (8 KB), PR descriptions (1.5 KB each, 12 KB total), and diff
excerpts (6 KB per file, 40 KB total). Merge commit bodies and PR HTML comments
are omitted, and shortened text is explicitly marked. Every changed file remains
in a complete added/deleted-line summary, but test, package lockfile, and generated
`*.lock.yml` workflow patches are omitted. Dependency changes remain visible in
`package.json` and workflow behavior in its Markdown source. The final 180,000
UTF-8 byte safety limit remains; invalid AI output fails visibly.
Docs/CI-only releases default to patch. Breaking
changes make the release PR a draft and fail its readiness check until explicitly
approved by a maintainer.

The automation recalculates from the published version on every refresh: multiple
fixes after `1.1.0` still propose `1.1.1`; a feature changes that proposal to
`1.2.0`. It only changes the package version, lockfile version metadata, and one
new changelog section. Historical changelog entries and dependency resolutions
are preserved.

### Merging the release PR

Do not use auto-merge or a merge queue for the rolling release PR; review its
final, current-main snapshot. Use a normal merge, squash merge, or single-commit
rebase merge. Do not use GitHub's **Update branch** button: refresh through the
preparation workflow instead, which keeps the release branch to one generated
commit.

### Maintainer overrides

Use **Actions > Prepare release PR > Run workflow**, selecting `main`:

- `bump`: `auto`, `patch`, `minor`, or an explicitly chosen `major`.
- `notes`: optional curated Markdown sections, such as `### Fixed` followed by
  bullet points. Omit the `## [version] - date` heading.
- `approve_breaking`: explicitly approve detected breaking changes for this
  snapshot; normally combine this with a deliberate version-bump choice.

Overrides and breaking-change approval apply only to the current main snapshot.
New merges clear bump/approval overrides. If curated notes would become stale,
the workflow stops and preserves them until a maintainer supplies refreshed
notes. Direct edits to the bot-owned branch are never silently overwritten:
preserve them separately and restore the branch to its recorded generated head
before rerunning. Edits to the PR's displayed prose do not alter the generated
changelog.

The agent runs in the Agentic Workflows firewall sandbox without a repository
checkout, shell, file-editing tools, GitHub tools, or custom repository
instructions. It reads the collected evidence and submits one JSON proposal
through a custom safe-output tool. Network egress is denied apart from
framework-managed inference. The deterministic proposal job runs separately,
requires successful agent execution and threat detection, validates the JSON,
then edits the three release files. AI output is never executed. Missing,
duplicate, invalid, or blocked proposals fail the workflow rather than silently
leaving the release PR unchanged. Diagnostic reports stay in the run logs and
summaries rather than opening issues.

### Editing the agentic workflow

The source is `.github/workflows/on-push-create-release-pr.md`; Actions executes
the generated `on-push-create-release-pr.lock.yml`. The compiler and runtime
actions are pinned to **gh-aw v0.92.0**, with action commit and container digest
pins recorded in the generated workflow. Use the same compiler when regenerating:

```bash
gh extension install github/gh-aw --pin v0.92.0
gh aw compile on-push-create-release-pr --validate --shellcheck
```

Install ShellCheck locally for the second command. Format the source before
compiling. Commit both workflow files, `.github/aw/actions-lock.json`, and the
generated `.gitattributes` rule. Do not hand-edit the lock file. Set an optional
`engine.model` in the source and recompile to select a model allowed by Adobe's
Copilot policy. Review compiler/runtime dependency updates before adopting them.

For preview-only execution, set `safe-outputs.staged: true` in the source and
recompile, or compile with `--staged`. The custom proposal job checks the
activation job's immutable `info` artifact, including its staging and dry-run
flags, before writing the release branch or PR. Missing or inconsistent run
metadata fails closed. Preview runs still perform inference and validation, but
do not update the release branch or PR. Restore the production configuration and
recompile before committing the production lock file.

### Publication and recovery

Merging the labeled release PR triggers `on-push-publish-to-npm.yml`. It verifies
the exact approved snapshot and checks out the merge SHA, not the latest main.
After installation, lint, and tests, it packs an archive of that commit, creates
the immutable `vX.Y.Z` tag and a draft GitHub Release, attaches the npm tarball,
publishes that same tarball to npm, and finally makes the GitHub Release public.
New normal merges do not publish merely because `package.json` changed.

For publication-only testing, invoke `node .github/scripts/release.js publish --dry-run`
instead. It validates and packs the release but skips all tag, GitHub Release,
asset, and npm writes, logging each skipped operation. A dry run does not advance
the published baseline, so a merged but unpublished release blocks preparation
of the next version until publication is completed.

If publication fails, fix the external cause and rerun the failed job, or run
**on-push-publish-to-npm > Run workflow** on `main` with the merged release PR
number. Existing tags must point to the same commit, existing release assets
must match the tarball, and existing npm versions must have the same SHA-512
integrity. A retry after npm succeeds only finalizes the draft release; it does
not republish the version or overwrite conflicting artifacts.

The workflow preserves its publisher script before selecting the release commit,
so manual retries use the current workflow's release tooling, not an older copy
in the release snapshot. npm provenance retains GitHub's original workflow SHA
to match its signed OIDC identity; it is not overridden with the release SHA.
The package still comes exclusively from the validated release commit.

Preparation and publication share a non-canceling concurrency group with queued
runs, so another preparation cannot replace a pending publication. If a newer
merge arrives during preparation, the outdated proposal fails instead of
overwriting newer state. A pending/failed publication blocks another version
proposal. Once recovered, rerun **Prepare release PR** if newer main changes
already arrived. Neither publication nor a release PR is identified by a commit
title alone.

## From Contributor To Committer

We love contributions from our community! If you'd like to go a step beyond contributor
and become a committer with full write access and a say in the project, you must
be invited to the project. The existing committers employ an internal nomination
process that must reach lazy consensus (silence is approval) before invitations
are issued. If you feel you are qualified and want to get more deeply involved,
feel free to reach out to existing committers to have a conversation about that.

## Security Issues

Security issues shouldn't be reported on this issue tracker. Instead, [file an issue to our security experts](https://helpx.adobe.com/security/alertus.html).
