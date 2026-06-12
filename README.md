# Global Review Rotator v3.0 Production

Routes:

- `/` — Simple user page with Current Text Suggestion, Current Link, Submitted Link, and action buttons only.
- `/premium/operator1` — Operator 1 personal dashboard.
- `/premium/operator2` — Operator 2 personal dashboard.
- `/premium/operator3` — Operator 3 personal dashboard.
- `/premium/operator4` — Operator 4 personal dashboard.
- `/admin` — Admin dashboard with operators, business-tab analytics, upload, undo, export, and history.

## New v3 Features

- Generic premium operators: Operator 1–4.
- Premium dashboards only show the current operator's own stats and history.
- Operator menu exists only in the Admin dashboard.
- Simple user page includes Submitted Link / Proof Link field.
- Reminder popup if Submitted Link is empty before Mark Done.
- Multi-sheet Excel upload:
  - `Texts` sheet = text suggestions.
  - Every other sheet = link/business tab.
- Fair distribution engine:
  - The system rotates fairly between business tabs.
  - It chooses a random remaining link inside the selected tab.
- Admin business-tab analytics.
- Admin operator leaderboard.
- Undo Last Done.
- Excel report download.

## Deploy on Render

Build Command:
```bash
npm install
```

Start Command:
```bash
npm start
```

Environment Variables:
```bash
ADMIN_PASSWORD=your-secret-password
DATA_DIR=/opt/render/project/src/data
```

Persistent Disk:
```text
Mount Path: /opt/render/project/src/data
Size: 1 GB
```

## Excel Format

Use one sheet named:

```text
Texts
```

Column A contains text suggestions.

Every other sheet is treated as a link/business tab:

```text
Business A
Business B
Business C
```

Column A contains links.

The system will balance usage across these sheets.
