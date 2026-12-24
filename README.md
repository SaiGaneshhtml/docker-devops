# Docker and DevOps

<!-- portfolio-status: started -->

The automation behind my [portfolio](https://saiganesh-dinavahi.netlify.app): when a project on GitHub is finished, it appears on the website by itself.

## How the pipeline works

```mermaid
flowchart LR
  A[Finish a project<br/>and mark its README] --> B[GitHub Actions<br/>every day at 6:30 AM IST, or by hand]
  B --> C[sync-projects.js<br/>reads my public repos]
  C --> D[projects.json<br/>is updated]
  D --> E[Netlify<br/>publishes the site]
```

A project is marked with one hidden line in its README:

| Marker | Meaning |
|---|---|
| `portfolio-status: started` | Just begun, not shown |
| `portfolio-status: in-progress` | Being built, not shown |
| `portfolio-status: done` | Finished, added to the portfolio |

## Files

| File | What it does |
|---|---|
| [`ci-cd/sync-projects.js`](ci-cd/sync-projects.js) | Reads the repos and READMEs through the GitHub API and writes `projects.json` |
| [`ci-cd/sync-projects.yml`](ci-cd/sync-projects.yml) | The GitHub Actions workflow: a daily run and a manual button |
| [`ci-cd/README.md`](ci-cd/README.md) | The full guide, with every step explained |

Made with GitHub Actions, the GitHub REST API, Node.js and Netlify.

## Use it for your own site

1. Copy `sync-projects.js` to your website repo, and `sync-projects.yml` to `.github/workflows/`.
2. Change the username at the top of the script.
3. Add the marker to the README of a finished project and press *Run workflow*.

## Next

Docker Compose for local setups, then the basics of Kubernetes. My first notes on Docker are in [docker](https://github.com/SaiGaneshhtml/docker).

Built by [Sai Ganesh Dinavahi](https://saiganesh-dinavahi.netlify.app). More projects: [github.com/SaiGaneshhtml](https://github.com/SaiGaneshhtml).
