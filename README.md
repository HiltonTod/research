# research

An unlisted personal archive of research write-ups — the kind of thing that used to
live as one-off Claude Artifacts. Plain static HTML, no build step, no Jekyll
(`.nojekyll` keeps GitHub Pages from touching it). Not linked from
[todhilton.com](https://todhilton.com) and blocked from search indexing via
`robots.txt` and per-page `noindex` — unlisted, not access-controlled.

Published at [todhilton.com/research](https://todhilton.com/research/).

## Adding a new research note

New pages are built with the `research-page` Claude Code skill
(`~/GitHub/claude-skills/research-page/`). Each change arrives as a pull request on a
`research/<slug>` branch. Review it, and merge it yourself to publish.

To add one by hand:

1. Write the page body, everything from `<body>` to `</html>`, starting from the skill's
   `templates/body.html`. It must include the back-link
   `<a class="back-link" href="/research/">&larr; Research</a>`.
2. Run `python3 ~/GitHub/claude-skills/research-page/scripts/new_page.py --slug <slug>
   --title "<Title>" --meta "<Month YYYY>" --desc "<summary>" --body <file>`. It adds the
   shared `<head>` and CSS (copied from `leaving-lightroom/index.html`, including the
   `noindex` meta tag), checks the HTML, and lists the page at the top of the root
   `index.html`. Links use the `/research/<slug>/` prefix because this is a project page
   under todhilton.com, not its own host.
3. Commit `<slug>/index.html` and `index.html` on a branch, then open a PR.

To bring in an old Claude Artifact instead, strip the claude.ai iframe/frame-runtime
wrapper, keep the raw `<title>`, `<style>` and body, and add the back-link, the `noindex`
meta tag and the landing-page entry as above.
