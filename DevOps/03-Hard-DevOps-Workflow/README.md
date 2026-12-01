# Hard Route: Advanced DevOps Workflow

**Goal:** Build a small but realistic CI/CD workflow that validates code automatically and packages an application for repeatable deployment.

This route combines Git collaboration, automated testing, GitHub Actions, Docker, and deployment planning. Use a repository you own or are authorized to administer.

## 1. Use a feature-branch workflow

- Keep `main` as the protected integration branch.
- Create a short-lived feature branch for each change.
- Open a pull request instead of pushing unreviewed changes directly to `main`.
- Require successful checks before merging.
- Use meaningful commit messages and review the complete diff.

## 2. Add automated tests

Choose a small Code & Coffee application and add tests that can run without production credentials or real customer data. The test command should return a non-zero exit code when a test fails.

Example for a Python project:

```bash
python -m pip install -r requirements.txt
python -m pytest
```

Adapt the commands to the language and test framework used by the project.

## 3. Create a GitHub Actions workflow

Create `.github/workflows/ci.yml`:

```yaml
name: CI

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Check out source
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          if [ -f requirements.txt ]; then
            pip install -r requirements.txt
          fi
          pip install pytest

      - name: Run tests
        run: python -m pytest
```

This example assumes a Python project with tests discoverable by pytest. Pin action versions to reviewed releases or commit SHAs in production workflows, and update them deliberately.

## 4. Containerize the application

Create a Dockerfile appropriate for the selected application. Build and test the image locally:

```bash
docker build -t devops-practice:local .
docker run --rm devops-practice:local
```

Do not bake secrets into Docker images. Use environment variables or an approved secrets manager at runtime, and avoid printing secret values in logs.

## 5. Plan deployment environments

Use separate development, staging, and production environments. Start with a local or disposable test environment. A custom domain is optional: use the temporary URL supplied by your hosting platform while learning, and register a domain only if you want a stable public address. If you choose to register one, compare [Cloudflare Registrar](https://www.cloudflare.com/products/registrar/) and [Namecheap](https://www.namecheap.com/domains/), including renewal costs and account requirements. Configure DNS using the host's documented records, and use an account owner or parent/guardian where required.

Before a deployment, define:

- Required configuration and secret references.
- Health checks and smoke tests.
- Least-privilege deployment permissions.
- Approval requirements for production.
- A rollback procedure and a known-good release.

Never deploy to a production account or service unless you are explicitly authorized.

## 6. Infrastructure as Code extension

Extend the project with Terraform or another Infrastructure as Code tool:

- Define resources in version-controlled configuration.
- Review plans before applying changes.
- Keep state protected and out of Git.
- Use scoped identities and secure state storage.
- Destroy only disposable lab resources after validation.
- Check provider billing and confirm cleanup.

## Capstone Challenge

Create a small application from Code & Coffee and complete this workflow:

1. Create a feature branch.
2. Add a feature and automated tests.
3. Open a pull request.
4. Run CI checks with GitHub Actions.
5. Build a Docker image.
6. Deploy to a disposable test environment using its temporary URL, or connect a custom domain if you have registered one.
7. Configure and verify the required DNS records when using a custom domain.
8. Run a smoke test.
9. Document a rollback plan.
10. Remove lab resources and verify cleanup.

## Completion Checklist

- [ ] Feature-branch workflow used
- [ ] Pull request reviewed
- [ ] Automated tests run in CI
- [ ] Docker image builds successfully
- [ ] Secrets kept out of source and logs
- [ ] Deployment and rollback documented
- [ ] Disposable lab resources cleaned up

## Further Reading

- [GitHub Actions documentation](https://docs.github.com/actions)
- [Docker documentation](https://docs.docker.com/)
- [Git documentation](https://git-scm.com/doc)
- [GitHub pull request documentation](https://docs.github.com/pull-requests)
