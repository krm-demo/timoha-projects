# timoha-projects: notes for AI sessions

<!-- krm-demo-rules:begin. The same block is in every repository of krm-demo: change it in all of them at once. -->
## Rules for every AI session that commits here

These rules hold for every session: local, cloud or phone, in this repository or in any other repository of
krm-demo. Several sessions often work at the same time, sometimes in one repository. The full version is the
`krm-demo-workshop` skill on claude.ai.

**Tasks**
- Tasks arrive as GitHub issues labelled `claude-code`. A PR references its issue (`Part of #N` or `Closes #N`).
  Tick the checklist of the issue as you go, and comment on the issue when something blocks you.
- Close the issue when everything is merged and CI is green; afterwards look for new `claude-code` issues.

**Branches and pull requests**
- Work on a branch, never directly on the default branch. Commit as `krm-demo <krm-demo@users.noreply.github.com>`.
- Merge only with `gh pr merge <N> --merge --delete-branch`. **Never squash or rebase**: the history stays as it is.
- Never force-push.
- No stale pull requests or branches: when the work ends, everything is merged (and released when that is due) or
  deleted. Do not leave a PR "for later".
- Parallel sessions: before you start, run `gh pr list`. Do not touch branches or PRs of another session. When the
  work overlaps, agree in a comment on the other PR who merges first; the second one merges the default branch
  into its own branch with a plain merge.
- Pass long PR and issue texts with `--body-file`, not on the command line.

**Releases and publishing**
- **Ask the owner before anything that publishes**: Maven Central, the Gradle Plugin Portal, krm-demo.org (tags `v*`),
  or a release of this repository that others download. Pushing to the default branch and previews are ordinary work.
- The native binaries of th-tool and their channels (th-tool-native, homebrew-native, scoop-native, linux-native) are
  updated by the GitHub App `krm-demo-release-bot`: do not run or edit their release workflows by hand.

**Safety**
- Never print secrets (tokens, keys, passwords): not in output, logs, commits or PRs.
- Do not publish the owner's email address or send it to external services.
- On the owner's machine, never run `jbang app install` or `jbang app setup`: they append PATH lines to `~/.zshrc`
  and `~/.bash_profile`.
- AWS: read-only commands only; ask the owner before changing IAM, S3, CloudFront, ACM or Route 53.
<!-- krm-demo-rules:end -->
