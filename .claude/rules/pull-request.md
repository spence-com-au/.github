# Pull Requests

- **Open a pull request; `master` is protected.** A direct push is rejected rather than queued, so branch, push the
  branch and open the PR with `gh pr create`. What the protection requires is deliberately not restated here, read it
  from `gh api repos/{owner}/{repo}/branches/master/protection` and `gh api repos/{owner}/{repo}/rulesets`, either of
  which may be the one in force. The approval comes from Claude, which the organization's
  [Common workflows ruleset](https://github.com/organizations/spence-com-au/settings/rules/25534190) runs on a pull
  request into `master` — nobody here can approve their own. So open it ready for review rather than as a draft: a draft
  gets no review, and marking it ready starts none, so the approval it needs waits for its next push.
- **A pull request is not done when it is opened.** It is reviewed automatically, and again on every push, so each fix
  can draw new feedback. Watch it after submitting, and keep addressing the reviews and failing checks until it merges.
- **Ask whether a pull request should merge itself.** `gh pr merge --auto --squash` hands it to GitHub, which merges the
  moment the checks pass and the review approves — with nobody looking at it again. That is the user's call rather than
  a default to assume either way, so when they have not said, ask before opening it, and leave auto-merge off until they
  answer.
- **Delete the branch after the PR merges.** `git branch -d` refuses a squash-merged branch whose tip differs from the
  squash commit. Check the PR with `gh pr view <n> --json headRefName,state` and reach for `-D` only once it shows
  `MERGED`.
- **Show a change to a user interface in screenshots.** A pull request that changes anything a UI draws — a web page, an
  app, a game — carries screenshots of it, so a reviewer can judge it without checking the branch out. One with no UI to
  draw, such as a change to workflows or configuration, has nothing to show and carries none.
  - **Where they come from.** The branch's come from a real build of it, served locally the way the repository's own
    instructions say, and `master`'s from wherever it is deployed, or a build of `master` where nothing serves it.
  - **What to show.** Show each state the change adds, and at phone width where the layout differs there. A change that
    reshapes something the UI already drew — a bug fix, a redesign, a restyle — shows the old state beside the new one,
    so a reviewer sees what changed without having to imagine either. A pure addition, where nothing was there before,
    shows the new state alone.
  - **Where to put them.** Upload them rather than committing them, and into the PR body rather than a comment, because
    the body is what a reviewer reads first and the one place that can always show the current state: when a later push
    changes what the UI draws, take the screenshots again and replace them there, rather than leaving the old set in
    place or posting a new set in a comment. Where they upload to depends on whether `gh repo view --json visibility`
    shows the repository public:
    - **A public repository** hosts them on [uploads.sh](https://uploads.sh/docs/mcp), through its MCP server at
      `https://agents.uploads.sh/mcp`. Once the PR is open, call `sign_upload_url` with `repo`, `pr` and the filenames,
      run the `curl` line it returns for each file and put each result's `embedUrl` in the body as an image, with
      `gh pr edit --body-file`. Skip the follow-up `comment` call the tool asks for, which would post them in a comment
      as well. An upload under the same filename replaces the image at the same URL, so the body changes only when the
      set does.
    - **A private repository** keeps them on GitHub, since anyone holding an uploads.sh URL can open it however private
      the repository. Reference each image in the body by its local path, as `![Before](./before.png)`, and pass the
      file to `gh pr create --attach`, which uploads it and rewrites the reference to the uploaded URL. A later set goes
      through `gh pr edit --body-file` with the whole body alongside `--attach`, since `--attach` on its own appends it
      below the old one.
