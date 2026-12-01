---
name: softlight-walkthrough
description: >-
  Use right after you open a pull request that changes what users see, in a repository Softlight
  reviews (softlight[bot] comments on its PRs): fetches the walkthrough link in the background and
  passes it on, without waiting on the review. Also use it, instead of building or screenshotting
  the app, whenever someone asks to see or demo a PR's change, for its Softlight walkthrough, video
  or link, or what Softlight found.
---

# softlight-walkthrough

Softlight films a walkthrough of each pull request that changes what users see, publishes it on a
share page (`https://app.softlight.com/demo/<owner>/<repo>/pr<number>/<token>`), then runs checks on
it on each device (desktop, tablet, phone). The token is random: get the link from
`get_walkthrough.sh` in this skill's directory, never build it.

**Never wait on Softlight.** Softlight never blocks a merge and neither do you: don't hold your
turn, a merge or any other work for the link or the review. Everything here runs in the background
or returns at once. If a background run doesn't outlive your turn, let it go.

**Only share the `/demo/...` link.** Never pass on a waiting page
(`app.softlight.com/api/softlight/walkthrough/...` or `app.softlight.com/v/...`), even when
Softlight's own PR comment or check links one. Paste the link bare, on its own line.

**Speak only when you have something.** Don't tell the user you're waiting on Softlight, that a link
is coming or that a review is still running, and don't repeat any of that in later messages. The
link, an issue, or the answer to a question they asked are worth a message; nothing else is.

**"The user" is whoever you report to:** the person who gave you the task, or the session your
instructions say to report to (a driver, orchestrator or parent agent). In that case nobody reads
your own chat, so send the link there the way you send your report (for example
`conductor message create --session <id>`).

## What to do

| Situation                                                 | Do                                                                    |
| --------------------------------------------------------- | --------------------------------------------------------------------- |
| You just opened a PR that changes what users see          | [Fetch the link](#fetch-the-link) in the background, once.            |
| You just opened a PR that changes nothing users see       | Nothing. Softlight doesn't film it.                                   |
| You pushed again to a PR                                  | Nothing. The link stays the same and the page follows the new commit. |
| Someone wants to see a PR's change, or asks for its link  | Run `get_walkthrough.sh <pr>` and hand over the link it prints.       |
| Someone asks what Softlight found, or to follow a review  | [Follow the review](#follow-the-review).                              |
| The PR merged or closed while something was still running | Nothing. It ends by itself; don't start anything new.                 |

A PR changes what users see when its diff touches the product's interface: pages, components,
styles, copy, or what an endpoint returns to them. Backend-only, infrastructure, test, CI and
documentation changes don't.

`<pr>` is `https://github.com/acme/web/pull/123`, `acme/web#123`, or `123` inside a checkout of
`acme/web`. Pass the URL or `owner/repo#number` whenever you have it, as you do right after opening
the PR: a bare number depends on reading the checkout's remote.

## Fetch the link

The walkthrough is published about five minutes after the PR opens.

1. Start `<skill dir>/get_walkthrough.sh --wait <pr>` in the background. If your tool times out
   background commands, give it more than the 900 seconds `--wait` polls for.
2. Finish your turn as you would have without it. Don't mention the run.
3. If it prints a link, send it: "Softlight walkthrough:" and the link on its own line.
4. If it ends any other way, say nothing and don't run it again. Softlight didn't film the PR, or
   the PR merged first, or the video is late. The user can ask for the link later.

Some harnesses kill a background command when your turn ends or the machine goes idle, and it then
looks pending forever. Don't hold your turn to keep it alive, and never take a quiet run to mean
Softlight is still working. Instead, if you haven't sent the link and you're writing to the user
about this PR again anyway (CI finished, a review came in, it merged), run the script once with no
flags first: it prints the link at once if it's published.

If you can't run anything in the background, run the script once with no flags right before you
report: send the link if it prints one, and move on if it doesn't.

## Follow the review

Only when someone asks what Softlight found or asks you to follow the review. The checks take half
an hour or more after the link is published, so run this in the background too.

How does a command's output reach you?

- **Each printed line, while it runs** (in Claude Code, the Monitor tool): start
  `<skill dir>/get_walkthrough.sh --watch <pr>` and act on each line as it arrives.
- **Only when a background command exits:** start the same command in the background and report what
  it printed when it exits.
- **You can't run anything in the background:** run the script once with no flags, give the link,
  and say the review's results are on that page.

Give the run a timeout longer than the 3600 seconds `--watch` follows for.

```text
ready: https://app.softlight.com/demo/acme/web/pr123/AbCdEfGhIjKl
commit: 1a2b3c4
issue: P1 desktop — Removing a coupon — Checkout total doesn't update after removing a coupon (on 1a2b3c4)
issue: P2 phone — Removing a coupon — The coupon field is hidden behind the keyboard (on 1a2b3c4)
commit: 9f8e7d6
issue: P1 phone — Opening an empty cart — Empty cart shows a blank page (on 9f8e7d6)
complete: 1 issue found, 17 of 18 checks passed (2 not offered on a device, counted as passed) (on 9f8e7d6)
```

| Line                                                       | Tell the user                                                                   |
| ---------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `ready: <url>`                                             | The link, on its own line, unless you already sent it.                          |
| `commit: <sha>`                                            | Nothing.                                                                        |
| `issue: [level ][device ]— <check>[ — <issue>] (on <sha>)` | The issue (lead with it), the device, the level (`P0` is worst) and the commit. |
| `complete: <...> (on <sha>)`                               | What they asked for: how many issues and checks passed on that commit.          |

Each issue is printed once per commit, check and device. A page that films one device leaves the
device out.

The watch ends by itself when the review completes, when the PR merges or closes, or when its time
runs out. Don't restart it, and don't keep it going past a merge: the code has shipped. If it ends
without a `complete:` line, tell the user once, in one line, what it found before then, since they
asked.

### Reporting what it finds

- **Read the commit off the line.** An issue on a commit you've since pushed past is about the old
  code: say so, and wait for the newer commit's result before calling it fixed. An issue on your
  newest commit is about the code as it is now, even if it looks like one you already fixed.
- **Group issues that share a cause**, and say which devices each is on: a phone-only issue usually
  needs a different fix.
- **Check the `complete:` issue count** against Softlight's own list (the PR description or its
  summary comment). If they disagree, report Softlight's numbers and list. The PR description's
  `N/M UX checks passed` is lower by the "not offered" number in the `complete:` line; that's
  expected, don't report it.

## When it ends

stderr is one line, `<state>: <why>`, whenever there's no link or `complete:` line to print.

Exit `0` with no link (or, with `--watch`, no `complete:` line) means nothing more is coming. It
isn't a failure: don't run it again.

| State        | Means                                                           | Do                                                               |
| ------------ | --------------------------------------------------------------- | ---------------------------------------------------------------- |
| `none`       | Softlight didn't film this PR.                                  | Nothing, unless the user asked: then say there's no walkthrough. |
| `merged`     | The PR merged before the video was recorded.                    | The same.                                                        |
| `video_only` | The video is in the PR description; there's no share page.      | If the user asked, point them to the PR description.             |
| `stopped`    | The review ended early, usually because the PR merged or closed | If the user asked what it found, say so in its words.            |

Exit `1` means it isn't there yet:

| State                           | Means                                               | Do                                                             |
| ------------------------------- | --------------------------------------------------- | -------------------------------------------------------------- |
| `queued`, `indexing`, `running` | The video or the review isn't done, or time ran out | Stop there. Run it again only if the user asks you to.         |
| `unknown`                       | Softlight couldn't say just now.                    | If the user is waiting on an answer, run it once more; else no |

Exit `2` means bad input, a PR Softlight can't see, or Softlight unreachable; stderr says which.
Mention it only if the user asked for the link or the review.

- It couldn't tell the repository from a bare number, or Softlight can't see the PR: run it again
  with `owner/repo#number`.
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
