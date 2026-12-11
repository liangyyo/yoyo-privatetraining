# YOYO TRAINING PROGRAM

A responsive, single-file HYROX × CrossFit training log designed for GitHub Pages.

## Publish with GitHub Pages

1. Create a GitHub repository (for example, `yoyo-training-program`).
2. Upload `index.html` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Wait for GitHub Pages to publish. The site URL will be shown in the Pages settings.

## Included

- Dashboard: weekly training days, minutes, internal load (session RPE × minutes), recent sessions, load chart.
- Training entry: session type, duration, RPE, running distance/time/pace/heart rate, strength details, fatigue, sleep, pain and notes.
- Next-day plan suggestions based on the latest submitted session and recovery signals.
- Training history with delete controls.
- JSON export/import and a copyable training summary for ChatGPT.
- Responsive layout and sakura-pink theme.

## Data storage note

This static site stores records in the current browser's `localStorage`. GitHub Pages hosts the website but does **not** sync records between devices or browsers. Export JSON backups regularly. For cross-device syncing, add a secure backend/database; never put private API keys in public front-end code.
