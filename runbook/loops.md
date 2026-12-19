---
project: projects-page
reviewed: 2026-12-20
loops: []
kill_switch: "none needed: no model runs on a schedule here"
---

# Agent loops

No loop runs in this project: nothing here starts a model on a timer. The page is rendered and
pushed by a script on the management tick, not by a model. Agents act on the repo from outside,
as the management operator or in a session a person starts, and this page says how far each may
go. [escalation.md](escalation.md) turns the levels into what Byron is told, asked or handed.

## Calibration

This project's pairing, read before any shared-state or irreversible action (management
`docs/standard.md` "Calibration"). Only departures from the default have a row.

Default pairing: G0 at O0-O1, G1 at O1-O2, G2 at O3-O4, G3 at O4-O5, or O6 when a person could
not catch the mistake in time. An action with no row below takes the default. A request from
Byron that names the action is the yes for that action only.

| Action | Grade | Default | Here | Direction | Enforced by | Why | Granted |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Open a PR here and merge it once green; the merge starts a Pages build (`pages-build-deployment`). Not for what the page says or how it looks (held below) | G2 | O3-O4 | O2 | looser | instruction only: no CI workflow, `main` is not protected; H4 shows the build | reverting the commit is the undo ([deploy.md](deploy.md#rollback)); nothing stored here | Byron, 2026-10-08, "you can merge freely" |
| Restore the page to its committed state: re-run `pages-build-deployment`, run `bin/fleet page --push` again, or revert the management commit that broke it ([diagnose.md](diagnose.md#the-page-is-behind-the-committed-render)) | G2 | O3-O4 | O2 | looser | instruction only; the `projects-page` probe and H3 show the result | the runbook rows are the pre-approval; the page is regenerated from the registry | Byron, 2026-08-31, "do whatever it takes to get them back up and running" (management D12) |
| Create, rotate, revoke or delete a credential | G3 | O4-O5 | O6 | tighter | instruction only: a session's shell reaches the Doppler admin keys | irreversible; may be in use elsewhere | house rule; floor |
| Change the DNS for `byronxlg.com` (`byronxlg/pdw` `infra/main.tf`) | G3 | O4-O5 | O6: through a PR and the apply workflow, never by hand in Cloudflare | tighter | instruction only | no audit trail, no rollback | house rule; floor |

Held at the default, not loosened: changing what the profile says about Byron, which projects
are shown or what a blurb says, and how the page looks or is laid out. Visitors see it at once and
no words of Byron's are recorded for doing it unasked, so it is asked first.
