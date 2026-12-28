# Automated Deployment, Scheduled Backups & Uptime Monitoring

**Author:** Satadru Nayak | **Date:** December 28, 2026  
**Live Site:** https://satadrunayak.github.io/auto-deploy-backup-uptime/  
**Tools Used:** GitHub Actions, GitHub Pages, UptimeRobot

---

## 1. System Overview
This project implements a zero-cost production automation pipeline for a static website:
1. **Automatic Deployment (CI/CD):** Every commit pushed to `main` automatically deploys to GitHub Pages.
2. **Scheduled Backups:** A daily cron job packages the site into a timestamped `.zip` archive and stores it as a downloadable artifact for 30 days.
3. **Uptime Monitoring & Alerts:** An external monitor pings the live URL every 5 minutes and sends an email alert if the site becomes unreachable.

---

## 2. How Automatic Deployment Works
- **Workflow File:** `.github/workflows/deploy.yml`
- **Trigger:** Runs automatically on `push` to the `main` branch (and manually via `workflow_dispatch`).
- **Process:**
  1. Checks out the latest repository code (`actions/checkout@v4`).
  2. Configures GitHub Pages and packages the site files (`actions/upload-pages-artifact@v3`).
  3. Publishes the build to GitHub Pages (`actions/deploy-pages@v4`) with zero manual uploads.

---

## 3. How Scheduled Backups Work
- **Workflow File:** `.github/workflows/backup.yml`
- **Trigger:** Runs daily at **00:00 UTC (5:30 AM IST)** via `cron: "0 0 * * *"`, plus manual on-demand runs via `workflow_dispatch`.
- **Process:**
  1. Checks out the repository files.
  2. Compresses all site files into a timestamped archive (`site-backup-YYYY-MM-DD_HH-MM-UTC.zip`), excluding `.git` metadata.
  3. Uploads the archive to GitHub Actions Artifacts with a **30-day retention policy**.
- **How to Restore from a Backup:**
  1. Open the **Actions** tab → **Scheduled Site Backup** → select the last known good run.
  2. Download the `site-backup-*.zip` artifact and extract the files.
  3. Commit and push the restored files to `main`—the auto-deploy workflow will republish the clean site within ~1 minute.

---

## 4. How Uptime Monitoring & Alerts Work
- **Service:** UptimeRobot (Free Tier)
- **Target URL:** `https://satadrunayak.github.io/auto-deploy-backup-uptime/`
- **Check Frequency:** Every **5 minutes** via HTTP(S) `GET` requests.
- **Alerting:** If the site returns a non-200 status code or times out, UptimeRobot sends an immediate email notification to the configured alert contact, followed by a recovery email once the site is back online.

### Uptime Alert Proof
![UptimeRobot Alert Email](uptime-alert.png.jpeg)
