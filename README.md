# byronxlg.com

https://byronxlg.com/ is Byron's profile. https://byronxlg.com/portfolio/ is the projects page: every live project in the fleet registry whose repo is public, its 20-second
launch video and its current state. Private repos are on no public page (D51). Generated, not hand-edited: `bin/fleet page --push` in `byronxlg/management`
renders `portfolio/index.html` from `projects.yaml`, `state/status.json` and each project's `brag/`, and
pushes here when something changed (the operator tick runs it). Served by GitHub Pages at
https://byronxlg.com/ (DNS in `byronxlg/pdw` `infra/main.tf`).

To change the profile: `templates/site/index.html`. To change the projects page: the template is `templates/site/portfolio.html` and the per-project text is the
`page:` block in `projects.yaml`, both in the management repo.
