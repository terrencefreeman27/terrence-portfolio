# Resume and projects update

## Goal
Put the December 9, 2026 Automation/AI resume on the portfolio, replace AWS Architecture Design Assistant with Project Status MCP Server, and commit + push the `look-update` branch so Vercel builds a preview.

## Who
Hiring managers and freelance clients reviewing the portfolio.

## Scope
- **Resume.** Replace `public/Terrence-Freeman-Resume.pdf` with `/tmp/terrence-resume-2026-12-09.pdf` (byte-for-byte copy). In `src/data/resume.js`, set `RESUME_UPDATED = 'December 2026'`; keep `RESUME_URL = '/Terrence-Freeman-Resume.pdf'`.
- **Projects.** In `src/data/projects.js`, remove the `aws-architecture-assistant` object and put a `project-status-mcp` object in its place (order: CloudMart, Belle Menti Montessori School, Project Status MCP Server, ResolveOps). Same shape as the other entries:
  - `slug: 'project-status-mcp'`, `name: 'Project Status MCP Server'`
  - `status: 'runs-locally'`, `links: { demo: null, repo: 'https://github.com/terrencefreeman27/project-status-mcp' }`
  - `stack: ['Python', 'MCP', 'Jira REST API', 'Google Sheets API', 'Slack API', 'SQLite']`
  - Tagline and summary from the Dec 9 resume only: lets AI assistants report Jira project status to Google Sheets and Slack, with a preview-and-approve safety model so no write happens without human sign-off; 151 offline tests; swappable Jira REST, Google Sheets, and Slack API adapters so tools like Asana or Teams plug in without core changes. No other claims.
  - `heroImage: '/projects/project-status-mcp.jpg'`
  - `caseStudy`: optional. If included, use only facts from the resume or the repo README (four tools: `list_projects`, `get_project_status`, `preview_status_update`, `confirm_action`; demo mode needs no keys).
- **Images.** Delete `public/projects/aws-architecture-assistant.jpg`. Make `public/projects/project-status-mcp.jpg` from `/tmp/project-status-mcp-still.png` (1920x1080 real terminal capture of `preview_status_update`, with a caption banner below the blue line at y≈902). Crop to the terminal only (rows 0–900), scale to 1440 px wide, and pad top and bottom with the terminal background (about #0b1016) to 1440x900. Do not side-crop: that cuts off the JSON text. No caption, title card, or mockup in the result.
- ResolveOps keeps `heroImage: null` unless a real screenshot comes from `terrencefreeman27/resolveops` `docs/screenshots/`. Never a placeholder.
- Follow `DESIGN.md`: existing tokens, square edges, hairline borders, no gradients, glows, rounded corners, or shadows.
- `npm run lint` and `npm run build` both pass.
- **Commit and push.** On `look-update`, stage the existing uncommitted look-update changes (`FeaturedProjects.jsx`, `Footer.jsx`, `SectionHeading.jsx`, `src/data/projects.js`, `public/projects/*.jpg`), `DESIGN.md`, `specs/`, and this update. Do not commit `hero-*.png`, `.claude/`, or `.lu-shots/`. Commit, then `git push -u origin look-update`.

## Out of scope
- Touching, merging, or pushing to `main`.
- Copy changes in `Now.jsx`, `About.jsx`, `Hero.jsx`, or Belle Menti's description.
- The Business Systems Analyst resume.

## Acceptance criteria
1. `/Terrence-Freeman-Resume.pdf` serves the Dec 9, 2026 Automation/AI resume: 1 page, with Modexus Solutions, the updated DasFlow bullets, Project Status MCP Server, and ResolveOps.
2. `src/data/resume.js` has `RESUME_UPDATED = 'December 2026'`, and About shows "Updated December 2026".
3. Featured projects shows exactly 4: CloudMart, Belle Menti Montessori School, Project Status MCP Server, ResolveOps. AWS Architecture Design Assistant is gone, and `public/projects/aws-architecture-assistant.jpg` is deleted. `/projects/aws-architecture-assistant` is no longer a project page.
4. Project Status MCP Server links to `https://github.com/terrencefreeman27/project-status-mcp`, shows no demo link, and shows its real terminal screenshot (full JSON lines readable, no caption banner) at 1440px and 390px, with no sideways scroll.
5. `npm run lint` and `npm run build` pass.
6. `git status` on `look-update` is clean apart from the scratch files above, `origin/look-update` matches local, and `main` / `origin/main` are unchanged.
