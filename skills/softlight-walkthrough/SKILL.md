---
name: softlight-walkthrough
description: >-
  Use right after you open, push to, or mark ready a pull request, even if you were only asked to
  put up a PR: opening it is not the end of the task. Gets the PR's Softlight walkthrough link and
  follows Softlight's review in the background, without ever delaying your turn or a merge. Also use
  it, instead of building or screenshotting the app, whenever someone asks to see or demo a PR's
  change, for its Softlight walkthrough, video or link, or what Softlight found.
---

# softlight-walkthrough

Softlight films a walkthrough of each pull request, publishes it on a share page
(`https://app.softlight.com/demo/<owner>/<repo>/pr<number>/<token>`), then runs checks on it on each
device (desktop, tablet, phone). The token is random: get the link from `get_walkthrough.sh` in this
skill's directory, never build it.

**Never wait on Softlight.** Softlight never blocks a merge and neither do you. `--wait` and
`--watch` only ever run in the background: end your turn as soon as your own work is done, and never
hold a turn, a merge or any other work for the link or the review.

**Only share the `/demo/...` link.** Never pass on a waiting page
(`app.softlight.com/api/softlight/walkthrough/...` or `app.softlight.com/v/...`), even when
Softlight's own PR comment or check links one: say the review has started and the link is coming.
Paste the link bare, on its own line.

**Send the link the moment you have it.** Whenever a `/demo/...` link reaches you (a `ready:` line,
the URL `--wait` or a plain run prints, or the check run), send it to the user before you do
anything else, including starting another run.

**"The user" is whoever you report to:** the person who gave you the task, or the session your
instructions say to report to (a driver, orchestrator or parent agent). In that case nobody reads
your own chat, so send every update there the way you send your report (for example
`conductor message create --session <id>`).

## What to do

| Situation                                                      | Do                                                              |
| -------------------------------------------------------------- | --------------------------------------------------------------- |
| You just opened, pushed to or marked ready a PR                | [Watch the review](#watch-the-review) in the background.        |
| Someone asks you to follow a PR's review, or what it found     | The same.                                                       |
| Someone wants to see a PR's change, or asks for its link       | Run `get_walkthrough.sh <pr>` and hand over the link it prints. |
| You pushed again and your tool shows a watch on the PR running | Leave it: it follows the review onto the new commit.            |
| You pushed again and can't tell, or the watch has ended        | Start one new watch. Skip lines you've already reported.        |

`<pr>` is `https://github.com/acme/web/pull/123`, `acme/web#123`, or `123` inside a checkout of
`acme/web`. Pass the URL or `owner/repo#number` whenever you have it, as you do right after opening
the PR: a bare number depends on reading the checkout's remote.

## Watch the review

The walkthrough is published about five minutes after a push; the checks take half an hour or more
after that. How you watch depends on how a background command's output reaches you. Pick the first
that fits:

**A. Each printed line reaches you while it runs** (in Claude Code, the Monitor tool):

1. Start `<skill dir>/get_walkthrough.sh --watch <pr>` in the background.
2. Right away, tell the user the PR link and that you'll send the walkthrough link and what
   Softlight finds. Don't hold this message for the link.
3. End your turn when your own work is done. Act on each line the moment it arrives (table below). A
   last line that isn't `complete:` is the script's closing line: see [When it ends](#when-it-ends).

**B. You're woken only when a background command exits**, with its exit code and output:

1. Start `<skill dir>/get_walkthrough.sh --wait <pr>` in the background, tell the user as in A2, and
   end your turn when your own work is done.
2. When it exits with a link (the bare URL, no `ready:` prefix), send the link before anything else.
   Then start `--watch <pr>` in the background, and report its issues and completion when it exits.
3. If `--wait` exits `1`, start `--watch <pr>` once anyway: it waits for the link itself. If it
   exits `0` without a link, nothing is coming: don't start `--watch`, and see
   [When it ends](#when-it-ends).

**C. You can run it in the background but nothing wakes you**, or your harness kills background
commands when your turn ends or the machine goes idle: start `--watch <pr>` in the background
anyway, but promise only what you can keep. Tell the user the PR link, that Softlight is filming a
walkthrough, and that its link and findings will be on the PR. Then, whenever you write to the user
about this PR again (CI finished, a review came in, it merged, they ask), first run the script once
with no flags, which answers at once, and send the link if you haven't. Never take a run that has
gone quiet to mean it's still waiting.

**D. Your final message is your only way to report** (a sub-agent that ends when it answers), or you
can't run anything in the background: don't start a watch and don't promise results. Run the script
once with no flags. In your report, give the link, or say the walkthrough isn't published yet; if
you report to another agent, tell it to run this skill's watch on `<pr>`.

Whichever fits:

- **Say that results are coming once.** Later messages about other things don't repeat that you're
  still waiting on Softlight.
- **Give each run enough time.** If your tool times out background commands, give the run longer
  than its `--wait` or `--watch` seconds (900 and 3600 by default): a run killed early never prints
  its closing line. If your tool caps a run below that (Claude Code's Monitor caps at 30 minutes),
  set the timeout to the cap and pass `--watch=<cap in seconds, minus 60>` so the script ends itself
  first.
- **One restart at most.** If a watch ends with `running` because its time ran out, start it once
  more and report only lines you haven't reported. If that one ends the same way, say the results
  will be on the share page, with the link, and stop.

```text
ready: https://app.softlight.com/demo/acme/web/pr123/AbCdEfGhIjKl
commit: 1a2b3c4
issue: P1 desktop — Removing a coupon — Checkout total doesn't update after removing a coupon (on 1a2b3c4)
issue: P2 phone — Removing a coupon — The coupon field is hidden behind the keyboard (on 1a2b3c4)
commit: 9f8e7d6
issue: P1 phone — Opening an empty cart — Empty cart shows a blank page (on 9f8e7d6)
complete: 1 issue found, 17 of 18 checks passed (2 not offered on a device, counted as passed) (on 9f8e7d6)
```

| Line                                                       | Tell the user                                                                                 |
| ---------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `ready: <url>`                                             | Immediately, before anything else: the walkthrough is ready, with the URL on its own line.    |
| `commit: <sha>`                                            | Nothing the first time. After a push: Softlight has moved on to the new commit.               |
| `issue: [level ][device ]— <check>[ — <issue>] (on <sha>)` | The issue (lead with it), the device, the level (`P0` is worst) and the commit.               |
| `complete: <...> (on <sha>)`                               | The review is complete, how many issues and checks passed on that commit, and the link again. |

Each issue is printed once per commit, check and device. A page that films one device leaves the
device out.

### Reporting what it finds

- **Read the commit off the line.** An issue on a commit you've since pushed past is about the old
  code: say so, and don't call it fixed until the newer commit's result arrives (that's a line from
  the watch, not something to hold your turn for). An issue on your newest commit is about the code
  as it is now, even if it looks like one you already fixed.
- **Group issues that share a cause**, and say which devices each is on: a phone-only issue usually
  needs a different fix.
- **Check the `complete:` issue count** against Softlight's own list (the PR description or its
  summary comment). If they disagree, report Softlight's numbers and list. The PR description's
  `N/M UX checks passed` is lower by the "not offered" number in the `complete:` line; that's
  expected, don't report it.

### When the PR merges mid-review

Keep the watch running. A merge doesn't end Softlight's review, even if the PR-activity system
unsubscribes you. Report what it finds as follow-ups on shipped code, offer a follow-up PR for the
ones worth fixing, and say if the merge cut the checks short.

## When it ends

When there's no link or `complete:` line to print, the script closes with one line,
`<state>: <why>`: on stderr, or with `--watch` on stdout as its last line.

Exit `0` with a link on stdout (with `--watch`, a `complete:` line) is success. Exit `0` without one
means nothing more is coming for now. It isn't a failure: don't run the script again, and close out
what you told the user was coming, once, in one line.

| State        | Means                                                      | Tell the user                                                   |
| ------------ | ---------------------------------------------------------- | --------------------------------------------------------------- |
| `none`       | Softlight didn't film this PR.                             | That Softlight didn't film it, so there's no link.              |
| `waiting`    | The PR is a draft; Softlight reviews it once it's ready.   | That Softlight starts when it's marked ready. Watch again then. |
| `merged`     | The PR merged before the video was recorded.               | That it merged before Softlight recorded a walkthrough.         |
| `video_only` | The video is in the PR description; there's no share page. | To look at the PR description.                                  |
| `stopped`    | The review ended without finishing its checks.             | So, in its words, with what it found before then.               |

A draft PR can also read `none`: if the PR is a draft, say Softlight starts when it's marked ready,
and watch again then.

Exit `1` means it isn't there yet:

| State                           | Means                                                 | Do                                                                           |
| ------------------------------- | ----------------------------------------------------- | ---------------------------------------------------------------------------- |
| `queued`, `indexing`, `running` | The video or the review isn't done, and time ran out. | After a no-flag run: say it isn't published yet. After a watch: one restart. |
| `unknown`                       | Softlight couldn't say just now.                      | Run it once more with no flags. If it's still unknown, say so and stop.      |

Exit `2`, with an `error:` line, means bad input, a PR Softlight can't see, or Softlight
unreachable; the line says which.

- It couldn't tell the repository from a bare number: run it again with `owner/repo#number`.
- Softlight can't see the PR you passed as `owner/repo#number`: tell the user Softlight isn't
  installed on the repository or can't see the PR, and stop.
- The repository is behind Softlight sign-in: tell the user to open the PR's Softlight check from a
  browser signed in to Softlight.

## Reference

```bash
<skill dir>/get_walkthrough.sh <pr>              # the link if it's published, else exit at once
<skill dir>/get_walkthrough.sh --wait <pr>       # poll for the link, up to 15 minutes (--wait=SECONDS)
<skill dir>/get_walkthrough.sh --watch <pr>      # follow the review, up to an hour (--watch=SECONDS)
```

Needs `curl`, `jq` and `awk`; also reads the PR's checks with `gh` when it's signed in.

**Without the script**, the link is in either of these:

1. The PR's Softlight check run (`Softlight Review` or `Softlight video · ...`): once the video is
   published, its `details_url` is the `/demo/...` link (`gh pr checks <n> --repo <owner>/<repo>`,
   or the GitHub MCP `pull_request_read` with `method: get_check_runs`). Before that it's a `/v/...`
   waiting link; don't give that out.
2. `curl -sS https://app.softlight.com/api/softlight/walkthrough/<owner>/<repo>/<number>/status`
   returns `{"state": "ready", "url": "https://app.softlight.com/demo/...", ...}` once published;
   any other state is one in the tables above. A `401` means the repository is behind sign-in.
