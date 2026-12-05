# Northstar PPMS

A responsive, static Product Portfolio Management System starter for GitHub Pages.

## Run locally
Open `index.html` in a modern browser. No build step or package installation is required.

## Publish with GitHub Pages
1. Keep `index.html`, `README.md`, and `.nojekyll` in the repository root.
2. In GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and `/ (root)`, then Save.
5. Wait for the Pages deployment to finish before sharing the site.

## Current capabilities
- Responsive desktop, tablet and mobile workspace
- Sidebar navigation, mobile navigation drawer and Ctrl/Cmd + K command palette
- Portfolio registry, idea inbox, product cards, roadmap milestones and Kanban work board
- People and team directory, budget tracking, decision register, risk register and activity log
- Create, edit and duplicate products, ideas, tasks, people, decisions, risks and milestones
- Stable product-ID links for tasks, milestones, decisions, risks and budgets, including migration of older name-based references
- Product rename propagation to linked records
- Archive, restore and permanent deletion through a recycle bin; linked records are preserved when a product is archived
- Calculated portfolio counts and portfolio-health percentage based on the share of products marked **On track**
- Deadline intelligence for open tasks and milestones, including overdue, due-today and upcoming states
- Record-level version snapshots with restore, undo-last-edit and redo controls
- Import validation for record structure, duplicate IDs and numeric ranges
- JSON export and validated import for backup and portability (schema version 4)
- Local browser persistence, same-profile tab refresh through storage events and persistent workspace preferences
- Device-local greeting and date, based on the system clock and locale

## Important limitations
This remains a single-browser MVP. Data is stored locally in the browser using `localStorage`; storage events can refresh other tabs in the same browser profile, but there is no synchronization across devices or users. It has no authentication, server database, role-based access control, automated backups, or shared audit trail. Browser-local storage is not a substitute for a shared database or reliable backup strategy. Those capabilities are required before using PPMS as a real company-wide system.

Version history and undo/redo are also local to the current browser. They cover record edits, not permanent deletion or every possible workspace action. Export a backup before importing another workspace, resetting sample data or making a major data change.

The initial product, task, milestone, risk and idea records are editable starter examples. Replace sample owners, budgets, progress, dates and statuses with verified portfolio information before relying on the metrics for operational decisions.
