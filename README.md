# Docker & DevOps

<!-- portfolio-status: started -->

Learning repo for Docker, CI/CD pipelines, containerization, and DevOps automation workflows.

## What's Inside

### `/ci-cd` — Portfolio Auto-Sync Pipeline

A fully working CI/CD pipeline that automatically syncs completed GitHub projects to my portfolio website.

**Pipeline Flow:**
1. Push code to any GitHub repo
2. Mark project as `done` in README (`<!-- portfolio-status: done -->`)
3. GitHub Actions runs `sync-projects.js` daily (or on manual trigger)
4. `projects.json` is auto-generated with project metadata
5. Netlify auto-deploys the updated portfolio

**Key files:**
- [`ci-cd/sync-projects.js`](ci-cd/sync-projects.js) — Node.js sync script (GitHub API, README parsing, metadata extraction)
- [`ci-cd/sync-projects.yml`](ci-cd/sync-projects.yml) — GitHub Actions workflow (schedule + manual dispatch)
- [`ci-cd/README.md`](ci-cd/README.md) — Full documentation of the pipeline architecture

**Tech:** GitHub Actions, GitHub REST API, Node.js, Netlify

### Coming Soon

- **Docker** — Containerization of projects and services
- **Docker Compose** — Multi-container orchestration
- **Kubernetes basics** — Container orchestration at scale

## Related Projects

- [Portfolio Website](https://saiganesh-dinavahi.netlify.app) — where the CI/CD pipeline outputs
- [5G Decoded](https://github.com/SaiGaneshhtml/5g-decoded) — first project synced via this pipeline
- [NetPulse 5G](https://github.com/SaiGaneshhtml/netpulse-5g) — 5G monitoring dashboard

## Author

**Sai Ganesh Dinavahi** — Frontend/Full Stack Developer
