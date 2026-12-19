---
project: projects-page
reviewed: 2026-12-19
---

# Who to tell

Byron, over Telegram, through the fleet operator in `byronxlg/management`. Nobody else. The
severity scale and the re-ping cadence are in management `docs/standard.md` and
`docs/authority.md`.

## Who

| Who | For what | How | How soon |
| --- | --- | --- | --- |
| Byron | What the profile says about him; which projects are shown; a page the operator cannot bring back | Telegram, through the operator (`management/bin/tg`) | by severity, below |
| Nobody else | DNS for `byronxlg.com` is Byron's own, Terraform in `byronxlg/pdw` `infra/main.tf`: a PR there | - | - |

## How loud

| What happened | Severity | Who is told |
| --- | --- | --- |
| `https://byronxlg.com/` or `/portfolio/` is unreachable or not 200 | SEV3 (tier 3) | Byron once (`DOWN page` on the board), then on the daily board |
| The page serves bytes that were never committed here | SEV3 | the same |
| The page is more than 6 h behind the committed render | SEV3 | the same |

## What is not a reason to tell anyone

A page that serves an earlier render for less than 6 h (a Pages deploy still on its way; the
probe stays green). One failing probe: the project is suspect and only a second failing tick
turns it red. The steps for a red probe are in [README.md](README.md#recovery).
