# DevOps Learning Path

This learning path introduces the tools and practices used to build, test, package, and deliver software reliably. It starts with basic GitHub workflows and progresses toward automated CI/CD.

## Choose Your Route

| Level | Route | Outcome |
| --- | --- | --- |
| Easy | [Git + GitHub Desktop](01-Easy-GitHub-Desktop/README.md) | Manage a GitHub project using a graphical interface. |
| Medium | [Git Command Line](02-Medium-Git-Commands/README.md) | Perform everyday version-control tasks from a terminal. |
| Hard | [Advanced DevOps Workflow](03-Hard-DevOps-Workflow/README.md) | Build an automated workflow using pull requests, CI, containers, and deployment concepts. |

## Recommended Tools

- Git: version control.
- GitHub: remote repositories and collaboration.
- GitHub Desktop: graphical Git client.
- Visual Studio Code or another code editor.
- Docker: package applications and their dependencies.
- GitHub Actions: automate tests and workflows.

Use official downloads and documentation:

- [Git](https://git-scm.com/downloads)
- [GitHub Desktop](https://desktop.github.com/)
- [GitHub Docs](https://docs.github.com/)
- [GitHub Actions](https://docs.github.com/actions)
- [Docker](https://docs.docker.com/)

## Custom Domain for a Public Deployment (Optional)

A registered domain is useful when you want to publish a website or application at a memorable address, but it is **not a prerequisite** for learning Git, GitHub, CI/CD, Docker, or deploying to a temporary provider URL.

If your project needs its own domain, you can compare registration options such as:

- [Cloudflare Registrar](https://www.cloudflare.com/products/registrar/) — domain registration with Cloudflare DNS services.
- [Namecheap](https://www.namecheap.com/domains/) — domain search and registration with DNS management options.

Before registering, check that the name is available, compare the initial and renewal prices, review privacy and DNS features, and confirm the registrar's account and age requirements. Domains normally require renewal to remain registered. Use an account owner or parent/guardian where required. After registration, configure DNS records according to your hosting provider's instructions; do not change nameservers or records blindly. Never publish account credentials or private information in the repository.

## Practice Repository

Use a personal practice repository or a dedicated branch. Start with a small project from [Code & Coffee](../CodeAndCoffee/README.md). Do not practice by force-pushing to shared branches or committing secrets.

## Learning Rule

Complete each route in order. The Easy and Medium routes should both teach the same basic lifecycle—clone, edit, commit, and push—so learners understand what GitHub Desktop is doing behind the scenes before moving into automation.
