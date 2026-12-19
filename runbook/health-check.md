---
project: projects-page
reviewed: 2026-12-19
---

# How to tell it's working

| id | check | healthy | where |
| --- | --- | --- | --- |
| H1 | `curl -sI https://byronxlg.com/` | 200, `content-type: text/html` | anywhere |
| H2 | `curl -sI https://byronxlg.com/portfolio/` | 200, `content-type: text/html` | anywhere |
| H3 | `curl -s https://byronxlg.com/portfolio/ \| cmp - <(gh api repos/byronxlg/byronxlg.github.io/contents/portfolio/index.html -H 'Accept: application/vnd.github.raw') && echo same` | `same`: the live page is the one committed on `main` | anywhere, `gh` |
| H4 | `gh run list -R byronxlg/byronxlg.github.io --limit 1` | last `pages-build-deployment` run `success` | GitHub |
| H5 | `gh api repos/byronxlg/byronxlg.github.io/pages -q '.status, .cname, .https_enforced, .https_certificate.state'` | `built`, `byronxlg.com`, `true`, `approved` | GitHub |
| H6 | `dig +short byronxlg.com A` | the four GitHub Pages IPs 185.199.108-111.153 | anywhere |

Healthy is silent. `bin/fleet health` in `byronxlg/management` runs H1 to H3 every tick as the
`projects-page` probe. A page that serves an earlier render is up, and the probe says so
(`N render(s) behind for 1h35m (Pages deploy pending)`, green): H3 differing for less than 6 h
is a deploy on its way. Red means one of three things, and the reason on the probe's line says
which: unreachable or not 200; serving bytes that were never committed here; or behind the
committed page for more than 6 h. The steps for each are in [diagnose.md](diagnose.md).
