# Medium Route: Git Command Line

**Goal:** Understand and perform everyday Git operations from a terminal.

## 1. Configure Git

```bash
git --version
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
```

Use the email associated with your GitHub account or a verified GitHub no-reply address.

## 2. Create or clone a repository

```bash
# Create a new local repository
mkdir git-practice
cd git-practice
git init

# Or clone an existing repository
git clone https://github.com/USERNAME/REPOSITORY.git
cd REPOSITORY
```

## 3. Check and commit changes

```bash
git status
git add README.md
git add .
git diff --staged
git commit -m "Add project documentation"
```

Review staged changes before committing. Do not stage secrets, credentials, private keys, or local environment files.

## 4. Connect to GitHub and push

For a new local repository, create an empty remote repository on GitHub, then connect it:

```bash
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git remote -v
git push -u origin main
```

For an existing cloned repository:

```bash
git pull
git push
```

Authenticate using Git Credential Manager, GitHub CLI, or another supported secure authentication method. Do not place access tokens directly in command strings or repository files.

## 5. Branches and merging

```bash
git branch
git switch -c feature/update-readme
# Make and save a change
git add .
git commit -m "Update README"
git push -u origin feature/update-readme
```

Open a pull request on GitHub to review the change. After it is merged, update your local main branch:

```bash
git switch main
git pull
```

## 6. Learn to resolve merge conflicts

1. Create a practice branch.
2. Edit the same line in two branches.
3. Merge one branch into the other.
4. Open the conflicted file and review the conflict markers.
5. Choose the intended content and remove the markers.
6. Run the project's tests, then stage and commit the resolution.

## Useful Command Reference

| Command | Purpose |
| --- | --- |
| `git status` | Show working-tree status |
| `git log --oneline` | Show concise commit history |
| `git diff` | Show unstaged changes |
| `git diff --staged` | Show staged changes |
| `git restore FILE` | Discard unstaged changes in a file |
| `git fetch` | Download remote updates without merging |
| `git pull` | Fetch and integrate remote updates |
| `git push` | Send local commits to a remote |
| `git switch BRANCH` | Switch branches |
| `git merge BRANCH` | Merge a branch into the current branch |
| `git remote -v` | Show configured remotes |

Be careful with destructive commands such as `git reset --hard`, `git clean`, and force-push. Learn their effects in a disposable practice repository before using them.

## Practice Challenge

Complete the Easy route using only terminal commands: clone a repository, create a branch, add a file, inspect the diff, commit, push, and open a pull request.

Next: [Hard Route — Advanced DevOps Workflow](../03-Hard-DevOps-Workflow/README.md).
