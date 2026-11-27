---
name: update-yume-codex
description: Check for or apply updates to the yume-codex CLI and its installed project harness. Use for requests such as "yume-codex 업데이트 확인해줘" or "yume-codex 업데이트 해줘".
---

# Update yume-codex

A check-only request ends after reporting what can be updated. For an update request, check first and apply available changes. In a consumer project, update the global CLI and refresh that project's harness by default. Honor requests that limit the target or specify a branch, tag, or commit. The default upstream is `main` at `https://github.com/mongchongguri/yume-codex.git`.

## Source checkout

If the request targets the yume-codex source checkout, or is unqualified and made in that checkout, fetch the requested ref from the verified upstream and compare it with `HEAD`. For a check-only request, report whether the branch is current, behind, ahead, or diverged. For an update, fast-forward the checked-out branch to the fetched commit when it is behind. Preserve local work and stop if Git cannot fast-forward safely. Use the source checkout's Git workflow here, since `rebase` would copy templates back over their source files.

## Consumer project

1. Resolve the requested upstream ref to a Git commit. With the default ref, use `git ls-remote --exit-code https://github.com/mongchongguri/yume-codex.git refs/heads/main`. Dereference annotated tags to their commit. If the ref cannot be verified, report the failure before changing the installation.
2. Check the global installation with `yume-codex --version` and locate its package under `npm root -g`. Compare the installed Git commit when npm exposes it, for example in the resolved package URL from `npm ls -g --depth=0 --long --json yume-codex`. If commit metadata is unavailable, fetch the resolved commit into a temporary checkout and compare the installed `package.json`, `bin/`, `AGENTS.md`, and bundled `.codex/` files. Compare contents with line endings normalized. A package version can be shared by multiple commits.
3. When checking or updating the project harness, compare the upstream templates against the target project's `AGENTS.md` and `.codex/`. Use the verified global package if it matches the resolved commit, or use a temporary checkout of that commit. Check for missing or changed templates and obsolete managed files listed in `.codex/yume-codex.manifest.json`. Exclude the manifest itself, project workflow records, and an existing `.codex/context/description.md`, which the CLI preserves. Inspect pending Git changes and known project customizations across paths that `rebase` would overwrite or delete. If applying the update would discard those edits, report the affected paths and get the user's decision first.
4. Install the global CLI only when needed and within the requested scope. Use `yume-codex update <commit>` for the commit that was checked. If the global CLI is missing, use `npm install -g github:mongchongguri/yume-codex#<commit>`. Verify the resulting CLI version and installed commit or files before refreshing the project.
5. Use the verified CLI for `yume-codex rebase <target>` when the project's managed files need updating. For a project-only request, use the CLI from the temporary checkout if the global CLI lacks the required templates. Check `rebase` output for failed deletions, then run `yume-codex doctor <target>` using the same CLI. Report the resolved commit, global and project update statuses, and verification result.
