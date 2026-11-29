# byronxlg.github.io

Byron's profile at https://byronxlg.com/ and the public projects page at
https://byronxlg.com/portfolio/ (management D99, 2026-11-30). **Generated, never hand-edited.**
`bin/fleet page --push` in [`byronxlg/management`](https://github.com/byronxlg/management)
renders `index.html` (the profile, static), `portfolio/index.html`, `avatar.jpg`, `CNAME` and `assets/<project>/` from `projects.yaml`,
`state/status.json` and each project's `brag/`, and pushes here every operator tick.
An edit made here is gone at the next tick.

To change the page, change it in management:

| What you want to change | Where it lives (management) |
| --- | --- |
| The profile (who Byron is, links, stack) | `templates/site/index.html`, `templates/site/avatar.jpg` |
| The portfolio's layout, styling, header | `templates/site/portfolio.html` |
| A project's blurb, site link, video | its `page:` block in `projects.yaml` |
| Which projects appear | `status: live` in `projects.yaml` and a public repo on GitHub, asked every render (`page.listed: false` opts out; a private repo is never listed, D51) |
| The renderer | `bin/fleet` `cmd_page` |

Operating this repo (who watches it, how a change reaches the live site, how to roll back):
[runbook/](runbook/). It is a tier 3 project in the fleet registry under the name
`projects-page`.
