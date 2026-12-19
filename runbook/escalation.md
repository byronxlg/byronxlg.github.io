---
project: projects-page
reviewed: 2026-12-20
---

# Who to tell

Byron, over Telegram, through the fleet operator in `byronxlg/management`, and nobody else.
Whether he is told nothing, told after, asked first or handed the thing depends on how bad a
mistake in the next action would be, not on how alarming the symptom looks. The graded rows for
this repo are in [loops.md](loops.md#calibration).

## Who

| Who | For what | How | How soon |
| --- | --- | --- | --- |
| Byron | Steps 2 to 4 of the ladder below; what the profile says about him; which projects are shown; a page the operator cannot bring back | Telegram, through the operator (`management/bin/tg`); the `projects-page` probe puts its own `DOWN page` line on the board | by step and severity, below |
| Nobody else | DNS for `byronxlg.com` is Byron's own, Terraform in `byronxlg/pdw` `infra/main.tf`: a PR there | - | - |

## The ladder

Grade the next action, not the symptom: the worst of undo, reach and stakes decides (G0 to G3).

| Step | The action is | Here that means | What Byron gets |
| --- | --- | --- | --- |
| 1. Act | G0 or G1: nothing outside changes, or it is cheap to undo; or a grant that says unasked | run H1 to H6 by hand, read `gh run list` and the Pages state ([unreachable](diagnose.md#the-page-is-unreachable-or-not-200)), check `dig`, read `bin/fleet health -v` | nothing; the run history and `state/status.json` are the record |
| 2. Act, then tell | G2, or G3 with a grant in [Calibration](loops.md#calibration) | re-run a failed `pages-build-deployment` or run `bin/fleet page --push` again ([behind](diagnose.md#the-page-is-behind-the-committed-render), [no CNAME](diagnose.md#the-page-is-unreachable-or-not-200)); push the render that landed only locally ([differ](diagnose.md#the-live-page-and-this-checkout-differ-and-the-deploys-are-green)); revert the management commit that broke the page, then render ([deploy.md](deploy.md#rollback)); merge a green runbook PR here | one line after: what broke, what was done, how to undo it |
| 3. Ask first | G2 or G3 with no grant | a restore step that is not in [diagnose.md](diagnose.md); a DNS change (a PR in `byronxlg/pdw`, applied by its workflow); a layout or styling change to the page that Byron did not ask for | one ask, shaped as below; work that does not hang on the answer carries on |
| 4. His alone | the floor | what the profile at `/` says about him; which projects are shown or what a blurb says; any credential; money, data and spending: nothing here | evidence and the one decision; the operator never does it, reply or no reply |

## What moves an action up a step

- The cause is not known, or the runbook step was tried and did not work.
- The fix is not written in [diagnose.md](diagnose.md).
- The same failure for the third time in 30 days: step 2 at least, even when step 1 fixed it.
- Many small actions adding up: a fourth re-run, re-render or revert in one incident is asked,
  not done. Pushing by hand to hurry a queued deploy cancels the one before it
  ([diagnose.md](diagnose.md#the-page-is-behind-the-committed-render)): wait instead.

## What an ask says

One decision per message, in this order:

1. The decision, answerable in a word.
2. What happens on yes and on no, and whether each can be undone.
3. How sure the operator is of the cause, and what it has not checked.
4. How it got here: what was seen and what was already tried.
5. One link to check it without trusting the operator (the run, the page, the PR).
6. What happens with no reply. That is always the safe side: nothing at step 3 or 4 is done
   because time ran out.

> NEED page https://byronxlg.com/ has been unreachable for 2 h: the certificate shows expired
> and Pages says it cannot renew because the apex DNS records changed. Fix the four apex A
> records in a PR to pdw `infra/main.tf`, applied by its workflow? Yes: the page is back within
> the hour, the PR reverts it. No or no reply: the page stays down, nothing else is affected.
> Sure of the cause (the Pages state says so); not checked: whether GitHub changed its
> addresses. Tried: re-rendering and re-running the deploy, no change. Pages state:
> https://github.com/byronxlg/byronxlg.github.io/actions

## How loud, and how often again

Tier 3. Each row is one of the checks in [health-check.md](health-check.md); the re-ask cadence
is the fleet's (management `docs/authority.md` "Escalation").

| What happened | Severity | First line | Again |
| --- | --- | --- | --- |
| `https://byronxlg.com/` or `/portfolio/` is unreachable or not 200 ([diagnose](diagnose.md#the-page-is-unreachable-or-not-200)) | SEV3 | once: `DOWN page` on the board, by the probe | the daily board; an ask is parked after 48 h |
| The page serves bytes that were never committed here ([diagnose](diagnose.md#the-live-page-and-this-checkout-differ-and-the-deploys-are-green)) | SEV3 | once, by the probe | the daily board; an ask is parked after 48 h |
| The page is more than 6 h behind the committed render ([diagnose](diagnose.md#the-page-is-behind-the-committed-render)) | SEV3 | once, by the probe | the daily board; an ask is parked after 48 h |

## What is not a reason to tell anyone

- Anything at step 1.
- A page that serves an earlier render for less than 6 h (a Pages deploy still on its way; the
  probe stays green).
- One failing probe: the project is suspect and only a second failing tick turns it red.
- Everything is fine.

## Is it working

Read at the weekly fleet review, from the Telegram outbox and the Pages run history:

| Count | Acts when |
| --- | --- |
| Asks sent, and how many got a yes | the same ask answered yes three times: propose the looser row |
| Step 2 actions that had to be undone | one: tighten the row to step 3 |
| `DOWN page` lines that were not an outage | any: fix the probe |
| Time from the failure to the first line, against time to harm | longer than two ticks plus the 6 h allowance and a visitor saw it: the failure needs its own signal |
