---
name: softlight-walkthrough
description: >-
  ALWAYS use this immediately after you create a pull request or push commits to one (`gh pr
  create`, a create-pull-request tool, `git push` to a PR's branch, marking a draft ready), in the
  same turn, for every PR: small ones, backend-only ones, and when you were only asked to put up a
  PR. It is one background command that never delays your turn or the merge, and it stays silent
  unless Softlight has something to show: the walkthrough video link, a UX issue it found, or a
  one-line all-clear. Also use it, instead of building or screenshotting the app, whenever someone
  asks to see or demo a PR's change, for its Softlight walkthrough, video or link, or what Softlight
  found.
---

# softlight-walkthrough

Softlight films a walkthrough of each pull request, publishes it on a share page
(`https://app.softlight.com/demo/<owner>/<repo>/pr<number>/<token>`), then runs checks on it on each
device (desktop, tablet, phone). The token is random: get the link from `get_walkthrough.sh` in this
skill's directory, never build it.

Run this on every pull request. You can't tell beforehand which ones Softlight films, and the script
ends quietly by itself when it doesn't film one.

**Never wait on Softlight.** Softlight never blocks a merge and neither do you. `--wait` and
`--watch` only ever run in the background: end your turn as soon as your own work is done, and never
hold a turn, a merge or any other work for the link or the review.

**Stay quiet until there's something to show.** The user hears about Softlight only through the
messages in [What the user hears](#what-the-user-hears). Don't announce that you started a watch,
that a link or results are coming, that Softlight is still running, or that it didn't film the PR.

**Only share the `/demo/...` link.** Never pass on a waiting page
(`app.softlight.com/api/softlight/walkthrough/...` or `app.softlight.com/v/...`), even when
Softlight's own PR comment or check links one. Paste the link bare, on its own line.

**"The user" is whoever you report to:** the person who gave you the task, or the session your
instructions say to report to (a driver, orchestrator or parent agent). In that case nobody reads
your own chat, so send these messages there the way you send your report (for example
`conductor message create --session <id>`).

## What to do

| Situation                                                      | Do                                                              |
| -------------------------------------------------------------- | --------------------------------------------------------------- |
| You just opened, pushed to or marked ready a PR                | [Watch the review](#watch-the-review) in the background.        |
| Someone asks you to follow a PR's review, or what it found     | The same, and [answer them](#when-the-user-asked).              |
| Someone wants to see a PR's change, or asks for its link       | Run `get_walkthrough.sh <pr>` and hand over the link it prints. |
| You pushed again and your tool shows a watch on the PR running | Leave it: it follows the review onto the new commit.            |
| You pushed again and can't tell, or the watch has ended        | Start one new watch. Skip lines you've already reported.        |

`<pr>` is `https://github.com/acme/web/pull/123`, `acme/web#123`, or `123` inside a checkout of
`acme/web`. Pass the URL or `owner/repo#number` whenever you have it, as you do right after opening
the PR: a bare number depends on reading the checkout's remote.

## What the user hears

At most these, and nothing else about Softlight:

| When                                                | Message                                                                              |
| --------------------------------------------------- | ------------------------------------------------------------------------------------ |
| The link is published                               | Once per PR: "Softlight walkthrough:" and the link on its own line.                  |
| Softlight finds issues                              | The issues, in one message per commit: see [Reporting](#reporting-what-it-finds).    |
| The review completes clean and the PR is still open | One line: Softlight found no issues, and how many checks passed.                     |
| Anything else                                       | Nothing: no walkthrough, a draft, a merge, time running out, an error, a new commit. |

If the link or an issue arrives while you're writing to the user anyway, put it in that message
instead of sending another.

### When the user asked

If the user asked for the link, to follow the review, or what Softlight found, they're waiting on an
answer: tell them once how it ended, whatever the ending, in one line. [When it ends](#when-it-ends)
has the wording.

## Watch the review

The walkthrough is published about five minutes after a push; the checks take half an hour or more
after that. How you watch depends on how a background command's output reaches you. Pick the first
that fits:

**A. Each printed line reaches you while it runs** (in Claude Code, the Monitor tool):

1. Start `<skill dir>/get_walkthrough.sh --watch <pr>` in the background.
2. End your turn when your own work is done, without mentioning the watch.
3. Act on each line as it arrives (table below).

**B. You're woken only when a background command exits**, with its exit code and output:

1. Start `<skill dir>/get_walkthrough.sh --wait <pr>` in the background and end your turn when your
   own work is done, without mentioning it.
2. When it exits with a link (the bare URL, no `ready:` prefix), send the link. Then start
   `--watch <pr>` in the background, and act on its lines when it exits.
3. If `--wait` exits `1`, start `--watch <pr>` once anyway: it waits for the link itself. If it
   exits `0` without a link, nothing is coming: don't start `--watch`.

**C. You can run it in the background but nothing wakes you**, or your harness kills background
commands when your turn ends or the machine goes idle: don't start a watch. Whenever you write to
the user about this PR again (CI finished, a review came in, it merged, they ask), first run the
script once with no flags, which answers at once, and add the link to that message if you haven't
sent it.

**D. Your final message is your only way to report** (a sub-agent that ends when it answers), or you
can't run anything in the background: run the script once with no flags right before you report. If
it prints the link, include it. If you report to another agent, add one line telling it to run this
skill on `<pr>`.

Whichever fits:

- **Give each run enough time.** If your tool times out background commands, give the run longer
  than its `--wait` or `--watch` seconds (900 and 3600 by default). If your tool caps a run below
  that (Claude Code's Monitor caps at 30 minutes), set the timeout to the cap and pass
  `--watch=<cap in seconds, minus 60>` so the script ends itself first.
- **One restart at most, silently.** If a watch ends with `running` because its time ran out, start
  it once more and act only on lines you haven't already. If that one ends the same way, stop.
- **Never take a run that has gone quiet to mean anything.** Only a line it printed counts.

```text
ready: https://app.softlight.com/demo/acme/web/pr123/AbCdEfGhIjKl
commit: 1a2b3c4
issue: P1 desktop — Removing a coupon — Checkout total doesn't update after removing a coupon (on 1a2b3c4)
issue: P2 phone — Removing a coupon — The coupon field is hidden behind the keyboard (on 1a2b3c4)
commit: 9f8e7d6
issue: P1 phone — Opening an empty cart — Empty cart shows a blank page (on 9f8e7d6)
complete: 1 issue found, 17 of 18 checks passed (2 not offered on a device, counted as passed) (on 9f8e7d6)
```

| Line                                                       | Do                                                                                  |
| ---------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `ready: <url>`                                             | Send the link, unless you already sent it for this PR.                              |
| `commit: <sha>`                                            | Nothing. It tells you which commit the lines after it are about.                    |
| `issue: [level ][device ]— <check>[ — <issue>] (on <sha>)` | Report it: the issue first, then the device, the level (`P0` is worst), the commit. |
| `complete: <...> (on <sha>)`                               | With issues: you've reported them, add nothing. Clean and PR open: the one line.    |
| Any other last line (`<state>: <why>`)                     | Nothing, unless the user asked: see [When it ends](#when-it-ends).                  |

Each issue is printed once per commit, check and device. A page that films one device leaves the
device out. When several `issue:` lines arrive together, report them in one message.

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

Leave the watch running: a merge doesn't end Softlight's review. After the merge, only an `issue:`
line is worth a message: report it as a follow-up on shipped code and offer a follow-up PR if it's
worth fixing. Say nothing about a clean result or checks the merge cut short.

## When it ends

When there's no link or `complete:` line to print, the script closes with one line,
`<state>: <why>`: on stderr, or with `--watch` on stdout as its last line. None of these is worth a
message unless [the user asked](#when-the-user-asked); the last column is what to tell them then.

Exit `0` without a link (with `--watch`, without `complete:`) means nothing more is coming for now.
It isn't a failure: don't run the script again.

| State        | Means                                                      | If the user asked, say                               |
| ------------ | ---------------------------------------------------------- | ---------------------------------------------------- |
| `none`       | Softlight didn't film this PR.                             | Softlight didn't film it, so there's no walkthrough. |
| `waiting`    | The PR is a draft; Softlight reviews it once it's ready.   | Softlight starts when the PR is marked ready.        |
| `merged`     | The PR merged before the video was recorded.               | It merged before Softlight recorded a walkthrough.   |
| `video_only` | The video is in the PR description; there's no share page. | The video is in the PR description.                  |
| `stopped`    | The review ended without finishing its checks.             | So, in its words, with what it found before then.    |

A draft PR can also read `none`. Either way, marking it ready is a reason to run this skill again.

Exit `1` means it isn't there yet:

| State                           | Means                                                 | Do                                                                                       |
| ------------------------------- | ----------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `queued`, `indexing`, `running` | The video or the review isn't done, and time ran out. | After a watch: one silent restart. If the user asked: it's still running, with the link. |
| `unknown`                       | Softlight couldn't say just now.                      | If the user asked: run it once more with no flags, then say so if it's still unknown.    |

Exit `2`, with an `error:` line, means bad input, a PR Softlight can't see, or Softlight
unreachable; the line says which.

- It couldn't tell the repository from a bare number: run it again with `owner/repo#number`.
- Softlight can't see the PR you passed as `owner/repo#number`: stop. If the user asked, tell them
  Softlight isn't installed on the repository or can't see the PR.
- The repository is behind Softlight sign-in: stop. If the user asked, tell them to open the PR's
  Softlight check from a browser signed in to Softlight.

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
