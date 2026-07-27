# Personal Site — Plan & Scaffolding Brief

Use this as the starting prompt/brief for Claude Code. Paste it in and ask Claude Code to scaffold the repo from here.

## Goal
Static personal site built with Hugo, hosted on GitHub Pages, showcasing CV/experience and project write-ups for engineering/R&D job applications (defense, robotics, comms, quant/finance).

## Stack
- **Generator:** Hugo (extended version, for SCSS support if the theme needs it)
- **Hosting:** GitHub Pages via GitHub Actions (auto-build on push to `main`)
- **Theme:** pick something clean/minimal, portfolio- or CV-oriented. Good candidates to evaluate:
  - `hugo-profile` (built for CV/portfolio sites, has sections for experience/projects/education out of the box)
  - `hugo-coder` (minimal, blog-capable, easy to extend)
  - `PaperMod` (very popular, clean, fast — more blog-first but adaptable)
- Repo name should be `<username>.github.io` for the simplest GitHub Pages setup (serves at root domain, no `/reponame/` path).

## Site Structure / Pages

**Scope for v1: three pages only — Bio, CV, and one Project page.** Everything else (Skills page, additional project pages) is deferred until these are live.

### Bio page
- Short intro (name, current role, focus area — state estimation / signal processing / ML)
- Links to CV page, project page, contact/LinkedIn/GitHub
- Serves as the landing page

### CV / Experience page
Pull from resume, but can be slightly more expansive than the one-pager since there's no page limit:
- **Education:** WashU MS EE (Control focus), BS Systems Science & Engineering + CS minor, Dean's Select Fellowship
- **Experience:**
  - Systems Engineer II, Raytheon (Woburn, MA) — approximate EKF for high-dim systems, feature-based OOD detection for radar classification, regression testing, server/network provisioning, FMS deployment acceleration
  - Electrical Team Member, WashU Satellite — 2-DOF telescope pointing, sensor fusion, link budget analysis
  - Teaching Assistant, Washington University — problem sets/office hours, SDR-enabled optical comm literature review
- **Publication:** co-authored paper on ensemble control, IEEE CDC 2026 (link to it once available — arXiv/IEEE Xplore)

### Project page (v1: one page, placeholder content)
**IEKF vs. BRUF vs. Particle Filter for Range/Bearing/Doppler Radar Tracking** — a toy comparison of three estimators on a radar tracking problem, with a graphical interface and image/plot output. Project is not yet complete.

- This is a standalone project with its own GUI — it won't be built/embedded in Hugo. The Hugo page should be a placeholder: problem statement, approach outline, and a link out to wherever the project ends up hosted (its own repo, a demo, etc.) once it exists.
- Structure to reuse for this and future project pages: problem/motivation, approach, technical details, results/metrics, code link.
- Additional project pages (OOD detection, EKF, ensemble control paper, thermostat scheduling, VLC, other toy problems) are out of scope for v1 — revisit once the site skeleton is live.

## Setup Steps (for Claude Code to execute)
1. `hugo new site <sitename>` (or scaffold repo named `<username>.github.io` directly)
2. Add chosen theme as a Hugo module or git submodule
3. Configure `hugo.toml` (site title, base URL, theme params, menu structure)
4. Build out content files under `content/` per the structure above
5. Add `.github/workflows/hugo.yml` for GitHub Actions auto-deploy (Hugo's official docs have a standard workflow file for this — use the current recommended version)
6. Set repo's GitHub Pages source to "GitHub Actions" in repo settings
7. Test locally with `hugo server -D` before pushing

## Content Notes
- Be careful with the OOD detection and EKF project write-ups — these are described as "internal R&D" on the resume, so check with Raytheon (or just use judgment) on what level of technical detail is appropriate to publish publicly before writing those pages in depth. Safer default: describe the problem space and general approach at a level similar to the resume bullet, without proprietary specifics (exact architectures, performance numbers tied to program data, etc.).
- Link the IEEE CDC 2026 paper once it has a DOI/arXiv link.
- Keep tone consistent with resume/CV — factual, specific, quantified where possible, no overselling (e.g., same care taken with the "spot award" framing should apply to any site copy).
