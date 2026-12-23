# CI/CD Pipeline — Automated Portfolio Sync

Automatically syncs completed GitHub projects to [my portfolio website](https://saiganesh-dinavahi.netlify.app) using GitHub Actions.

## How It Works

```
┌─────────────────┐     ┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│  Push code to   │────▶│  GitHub Actions   │────▶│  projects.json   │────▶│  Netlify auto-   │
│  any repo       │     │  reads READMEs    │     │  updated in repo │     │  deploys site    │
└─────────────────┘     └──────────────────┘     └──────────────────┘     └──────────────────┘
```

## The 3-State Indicator System

Every project repo's `README.md` includes an HTML comment that acts as a lifecycle indicator:

```html
<!-- portfolio-status: started -->     ← just created, initial commit
<!-- portfolio-status: in-progress --> ← actively being built
<!-- portfolio-status: done -->        ← completed, ready for portfolio
```

**Only repos marked `done` are synced to the portfolio.**

### Where to Add the Indicator

Add it anywhere in your project's `README.md`. The sync script uses regex to find it:

```markdown
# My Cool Project

<!-- portfolio-status: started -->

Description of the project...
```

### Lifecycle Flow

1. **Create repo** → add `<!-- portfolio-status: started -->` in README
2. **While building** → change to `<!-- portfolio-status: in-progress -->`
3. **Project complete** → change to `<!-- portfolio-status: done -->`
4. **Next workflow run** → project card auto-appears on portfolio

## Files

| File | Location in Portfolio Repo | Purpose |
|------|---------------------------|---------|
| `sync-projects.js` | `my-portfolio/sync-projects.js` | Node.js script that fetches repos, reads READMEs, extracts metadata, writes `projects.json` |
| `sync-projects.yml` | `my-portfolio/.github/workflows/sync-projects.yml` | GitHub Actions workflow that runs the sync on schedule + manual trigger |

## sync-projects.js — What It Does

1. **Fetches all public repos** for `SaiGaneshhtml` via GitHub API (paginated)
2. **Skips** forks, the portfolio repo itself, and the profile README repo
3. **Reads each README** and checks for the `portfolio-status` comment
4. **Extracts metadata** for `done` repos:
   - `display_name` — from README's `# Heading` (strips subtitles after em-dash)
   - `description` — from GitHub repo description
   - `homepage` — live demo URL (set in repo settings)
   - `github_url` — link to the repo
   - `topics` — GitHub topics (shown as skill tags)
   - `language` — primary programming language
5. **Writes `projects.json`** sorted by most recently updated

### Key Code — Display Name Extraction

```javascript
// Extracts title from README heading, strips subtitle
const headingMatch = readme.match(/^#\s+(.+)$/m);
const displayName = headingMatch
  ? headingMatch[1].replace(/\s*[—–-]\s*.+$/, '').trim()
  : repo.name.replace(/-/g, ' ').replace(/\b\w/g, c => c.toUpperCase());
```

### Key Code — Status Detection

```javascript
const STATUS_REGEX = /<!--\s*portfolio-status:\s*(started|in-progress|done)\s*-->/i;
const match = readme.match(STATUS_REGEX);
```

## sync-projects.yml — Workflow Config

```yaml
Schedule: Daily at 6:30 AM IST (cron: '0 1 * * *')
Trigger:  Manual via workflow_dispatch
Runner:   ubuntu-latest
Node:     v20
Auth:     GITHUB_TOKEN (automatic, no PAT needed)
```

### Manual Trigger

Run the workflow manually via GitHub REST API:

```bash
gh api repos/SaiGaneshhtml/my-portfolio/actions/workflows/sync-projects.yml/dispatches \
  -f ref=main
```

Or go to **Actions** tab → **Sync Portfolio Projects** → **Run workflow**.

## Portfolio Side — Auto-Inject JS

The portfolio's `index.html` has JavaScript (lines ~3206-3254) that:

1. Fetches `projects.json` on page load
2. Creates project cards dynamically
3. Inserts them into the `.proj-scroll` container
4. Each card shows: name, description, topic tags, language badge, GitHub link, and Live Demo link

## Setup for New Projects

When you create a new project:

1. Add `<!-- portfolio-status: started -->` to your README
2. Set GitHub repo **Topics** (shown as skill tags on portfolio)
3. Set repo **Description** (shown on the card)
4. When done, deploy to Netlify and set the **Homepage URL** in repo settings
5. Change status to `<!-- portfolio-status: done -->`
6. Wait for the next sync run (or trigger manually)

## Architecture Diagram

```
GitHub Repos (source of truth)
│
├── repo-1/README.md  →  <!-- portfolio-status: done -->    ✅ Synced
├── repo-2/README.md  →  <!-- portfolio-status: started --> ❌ Skipped
├── repo-3/README.md  →  <!-- portfolio-status: done -->    ✅ Synced
├── repo-4/README.md  →  (no status)                       ❌ Skipped
│
▼
GitHub Actions (sync-projects.yml)
│  Runs: daily 6:30 AM IST + manual trigger
│  Uses: sync-projects.js with GITHUB_TOKEN
│
▼
projects.json (auto-committed to my-portfolio)
│
▼
Netlify (auto-deploys my-portfolio on push)
│
▼
Portfolio Website (saiganesh-dinavahi.netlify.app)
   └── JS reads projects.json → renders project cards
```

## Tech Stack

- **GitHub Actions** — CI/CD workflow automation
- **GitHub REST API** — fetch repos and README content
- **Node.js** — sync script runtime
- **Netlify** — auto-deploy on git push
- **HTML/CSS/JS** — dynamic card rendering on portfolio
