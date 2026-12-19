---
project: projects-page
reviewed: 2026-12-19
---

# How to find what's wrong

Nothing here is fixed by editing this repo. If the content is wrong rather than missing, the
registry or the template is wrong: fix it in `byronxlg/management` and let the next tick
publish ([change.md](change.md)).

## The page is unreachable or not 200

H1 or H2 fails. That is Pages, DNS or the certificate, not content.

1. H5 in [health-check.md](health-check.md): `gh api repos/byronxlg/byronxlg.github.io/pages`
   shows `status`, `cname`, `https_enforced` and the certificate state.
2. A `cname` that has gone empty means a render pushed without the `CNAME` file: re-run
   `bin/fleet page --push` in management, which writes it every time.
3. DNS: H6. `dig +short byronxlg.com A` must be the four `185.199.10[8-11].153` addresses.
   They are Terraform in `byronxlg/pdw` `infra/main.tf`: fix there through the apply workflow,
   never by hand in Cloudflare.

## The page is behind the committed render

H3 differs and H4 is not `success`. Under 6 h the probe stays green; past that it is red.

1. `gh run list --repo byronxlg/byronxlg.github.io --limit 5`. A failed or missing
   `pages-build-deployment` is the deploy: re-run it (`gh run rerun <id>`), or run
   `bin/fleet page --push` in management again.
2. Runs queued for many minutes, or `cancelled` one after another, mean GitHub Actions is slow
   (https://www.githubstatus.com/). A push cancels the deploy in flight for the commit before
   it; on 2026-10-05 the tick's own 20-minute pushes kept doing that until the page was red
   (management G82). `bin/fleet page --push` now waits while a deploy is queued or running, up
   to 60 min, so the fix is to wait; do not push by hand to hurry it.
3. Red with "behind the committed page" means it has lasted more than 6 h: re-run the newest
   run once Actions is back.

## The live page and this checkout differ, and the deploys are green

The push failed while the commit landed locally.

1. `git -C ~/repos/byronxlg.github.io status` and
   `git -C ~/repos/byronxlg.github.io log --oneline -3 origin/main..HEAD`.
2. Push it, or let the next tick's `bin/fleet page --push` do so.
