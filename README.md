# Northstar PPMS

A responsive, static Product Portfolio Management System starter for GitHub Pages.

## Run locally
Open `index.html` in a modern browser. No build step or package installation is required.

## Publish with GitHub Pages
1. Create a GitHub repository (for example, `northstar-ppms`).
2. Upload `index.html`, `README.md`, and `.nojekyll` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then Save.
6. Wait for the Pages deployment and open the published URL.

## Current capabilities
- Responsive desktop, tablet and mobile shell
- Sidebar navigation and mobile hamburger drawer
- Ctrl/Cmd + K command palette
- Portfolio registry, idea inbox, product cards, roadmap milestones, kanban work board
- People and team directory, budget tracking, decision register, risk register, activity log
- Create records through modal forms
- Local browser persistence with `localStorage`
- JSON export and import for backup and portability

## Important limitations
This is a single-browser MVP. Data is stored locally in the browser that is using the site; it does not synchronize across devices or users. It has no authentication, server database, role-based access control, automated backups, or secure multi-user audit trail. Those are required before using it as a real company-wide system.

The initial product records are editable starter examples based on the product concepts discussed with the owner. Replace sample budgets, owners, progress, and task data with verified information.
