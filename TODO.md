# To do when this handout is next taken up

Written 2026-12-10, when the Choice course (JHU 180.603) wound down for the year. This repository is
public for now. It is to become a private repository whose web version is public, in this order:

1. **Build a web version with MyST and publish it on GitHub Pages,** from the `gh-pages` branch, as close as
   possible to its chapter: <https://intertemporal-choice.github.io/content/growth/ramseycasskoopmans/>. Name the page `RamseyCassKoopmans.md`, not `index.md`. Worked
   examples: <https://llorracc.github.io/TractableBufferStock/>,
   <https://llorracc.github.io/ConsAndLaborSupply/> and <https://llorracc.github.io/PerfForesightCRRA/>. The
   how-to is myst-kit's README in the course workspace (llorracc/workspace-course-choice, private),
   `artifacts/handout-revivals/myst-kit/README.md`.

2. **Only then, make this repository private.** Check first that the site serves. On this account's plan the
   site stays public after the repository goes private. Never privatize before the site is up.

3. **At the next compile, update `@resources` first,** to econ-ark-tools master 5c9a6b67 or later: turn on
   `\usepackage[handoutheadings]{llorracc-handouts}`, rebuild, run every check, and see that every heading
   fits on one line (myst-kit's `check-heading-lines.py`); and update the link text to the chapters the book renamed on 2026-12-10. The steps and cautions are in the course
   workspace's memory `handouts-update-resources-at-next-compile`.
