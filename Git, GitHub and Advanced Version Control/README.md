# Project 02: Git Version Control and Advanced Collaboration Workflows

## Table of Contents

- [Project Overview](#project-overview)
- [Project Objectives](#project-objectives)
- [Project Architecture](#project-architecture)
- [Tools and Technologies](#tools-and-technologies)
- [Prerequisites](#prerequisites)
- [Project Implementation](#project-implementation)
- [Final Repository Structure](#final-repository-structure)
- [Project Validation](#project-validation)
- [Troubleshooting](#troubleshooting)
- [Project Deliverables](#project-deliverables)
- [Learning Outcomes](#learning-outcomes)
- [Official References](#official-references)

---

## Project Overview

This project covers advanced Git and GitHub workflows used in professional software development and DevOps environments, including branching strategies, pull requests, repository management, team collaboration, merge conflict resolution, release management, hotfix workflows, and repository security.

The project simulates an enterprise development environment where multiple developers collaborate on a shared codebase while maintaining code quality, security, traceability, and controlled software releases.

## Project Objectives

- Implement enterprise-level Git version control workflows.
- Configure secure GitHub repository authentication.
- Implement professional branching strategies.
- Establish multi-developer collaboration workflows.
- Configure pull requests and code reviews.
- Implement branch protection and repository access management.
- Resolve merge conflicts and manage commit history.
- Implement release management and semantic versioning.
- Perform production hotfix operations.
- Implement Git recovery and debugging techniques.
- Configure repository security and commit validation.

## Project Architecture

```mermaid
flowchart TD
    A[Developer A - Local Repository]
    B[Developer B - Local Repository]
    C[GitHub Remote Repository]
    D[Feature Branches]
    E[Pull Requests]
    F[Code Review and Approval]
    G[Develop Branch]
    H[Release Branch]
    I[Main Branch]
    J[Version Tags and GitHub Releases]
    K[Hotfix Branch]

    A --> C
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    I --> K
    K --> E
```

## Tools and Technologies

| Tool | Purpose |
|------|---------|
| Git | Distributed version control |
| GitHub | Remote repository management |
| Git Bash | Git command-line operations |
| Linux | Command-line environment |
| Visual Studio Code | Source code editing |
| Python | Sample application and debugging |
| SSH | Secure repository authentication |
| GitHub CLI | Optional GitHub command-line management |

## Prerequisites

- Basic knowledge of Linux commands.
- Basic understanding of Git and GitHub.
- GitHub account.
- Git installed on the local machine.
- Python 3 installed.
- Visual Studio Code or another text editor.
- Two GitHub accounts for independent collaboration and code review.

---

## Project Implementation

### Step 1: Install and Configure Git

#### Install Git on Ubuntu

```bash
sudo apt update
sudo apt install git python3 -y
```

#### Install Git on Windows

```powershell
winget install --id Git.Git -e
```

#### Verify Installation

```bash
git --version
```

#### Configure Git

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
git config --global init.defaultBranch main
git config --global core.editor "code --wait"
```

#### Verify Configuration

```bash
git config --list
```

---

### Step 2: Configure SSH Authentication

Generate an SSH key.

```bash
ssh-keygen -t ed25519 -C "your-email@example.com"
```

Start the SSH agent.

```bash
eval "$(ssh-agent -s)"
```

Add the private key.

```bash
ssh-add ~/.ssh/id_ed25519
```

Display the public key.

```bash
cat ~/.ssh/id_ed25519.pub
```

Navigate to:

```text
GitHub → Settings → SSH and GPG keys → New SSH key
```

Copy the public key and add it to your GitHub account.

Verify SSH authentication.

```bash
ssh -T git@github.com
```

Expected output:

```text
Hi USERNAME! You've successfully authenticated,
but GitHub does not provide shell access.
```

---

### Step 3: Initialize the Local Repository

Create the project directory.

```bash
mkdir git-collaboration-project
cd git-collaboration-project
git init
```

Create the project structure.

```bash
mkdir src docs config scripts

touch README.md
touch src/app.py
touch docs/architecture.md
touch config/app.conf
touch scripts/start.sh
touch .gitignore
```

Create a sample Python application.

```bash
echo 'print("Application Version 1.0")' > src/app.py
```

Configure the application port.

```bash
echo "PORT=8000" > config/app.conf
```

Create the README file.

```bash
echo "# Git Collaboration Project" > README.md
```

Create the initial commit.

```bash
git add .
git commit -m "Initial project structure"
```

Verify the repository.

```bash
git status
git log --oneline
```

---

### Step 4: Create and Configure the GitHub Repository

Navigate to GitHub and create a new repository.

| Configuration | Value |
|---------------|-------|
| Repository Name | git-collaboration-project |
| Visibility | Public or Private |
| Initialize README | No |
| Add .gitignore | No |
| License | Optional |

Connect the local repository to GitHub.

```bash
git remote add origin git@github.com:USERNAME/git-collaboration-project.git
```

Push the local repository.

```bash
git push -u origin main
```

Verify the remote configuration.

```bash
git remote -v
git branch -a
```

> Replace `USERNAME` with your GitHub username.

---

### Step 5: Implement Git Flow Branching Strategy

Git Flow provides a structured branching model for managing application development, releases, and production fixes.

| Branch | Purpose |
|--------|---------|
| main | Stable production-ready code |
| develop | Development and integration |
| feature/* | New feature development |
| release/* | Release preparation |
| hotfix/* | Critical production fixes |

Create the development branch.

```bash
git switch -c develop
git push -u origin develop
```

Create a feature branch.

```bash
git switch -c feature/user-authentication
```

Verify the branches.

```bash
git branch -a
```

---

### Step 6: Implement Feature Branch Workflow

Create a sample authentication module.

```bash
echo 'print("User authentication module")' > src/auth.py
```

Stage and commit the changes.

```bash
git add src/auth.py
git commit -m "feat: add user authentication module"
```

Push the feature branch.

```bash
git push -u origin feature/user-authentication
```

---

### Step 7: Configure Repository Access Management

Navigate to:

```text
GitHub Repository → Settings → Collaborators → Add people
```

Invite Developer B to the repository and accept the invitation using the second GitHub account.

For organization-owned repositories, configure appropriate repository roles.

| Role | Permission |
|------|------------|
| Read | View repository contents |
| Triage | Manage issues and pull requests |
| Write | Push code and contribute |
| Maintain | Manage repository operations |
| Admin | Full administrative access |

Follow the principle of least privilege when assigning repository permissions.

---

### Step 8: Implement Pull Requests and Code Reviews

Navigate to:

```text
GitHub Repository → Pull Requests → New Pull Request
```

Configure the pull request.

| Configuration | Value |
|---------------|-------|
| Base Branch | develop |
| Compare Branch | feature/user-authentication |
| Title | Add user authentication module |
| Reviewer | Developer B |

The reviewer should:

1. Inspect the modified files.
2. Review the application changes.
3. Add review comments if required.
4. Request changes or approve the pull request.
5. Merge the approved pull request using a merge commit.

Synchronize the local repository.

```bash
git switch develop
git pull --ff-only origin develop
```

Delete the completed local feature branch.

```bash
git branch -d feature/user-authentication
```

Delete the remote feature branch if it still exists.

```bash
git push origin --delete feature/user-authentication
```

---

### Step 9: Configure Branch Protection Rules

Navigate to:

```text
GitHub Repository → Settings → Branches
```

Alternatively, use repository rulesets.

Configure protection rules for the `main` and `develop` branches.

Enable the following settings where available:

- Require a pull request before merging.
- Require at least one approval.
- Require conversation resolution before merging.
- Dismiss stale pull request approvals.
- Prevent force pushes.
- Prevent branch deletion.
- Restrict bypass permissions.

#### Test Branch Protection

```bash
git switch main
git pull --ff-only origin main

git commit --allow-empty -m "Test branch protection"

git push origin main
```

Expected result:

```text
Push rejected due to branch protection rules.
```

If the push is rejected, remove the local test commit.

```bash
git reset --hard origin/main
```

> Perform this test only in the dedicated lab repository. Branch protection availability depends on the GitHub plan and repository visibility.

---

### Step 10: Simulate Multi-Developer Collaboration

Create a second local repository.

```bash
cd ..

git clone git@github.com:USERNAME/git-collaboration-project.git developer-b

cd developer-b
```

Configure Developer B's commit identity.

```bash
git config user.name "Developer B"
git config user.email "developer-b@example.com"
```

Switch to the development branch.

```bash
git switch develop
```

Create a feature branch.

```bash
git switch -c feature/payment-module
```

Create a sample payment module.

```bash
echo 'print("Payment module")' > src/payment.py
```

Commit and push the changes.

```bash
git add src/payment.py
git commit -m "feat: add payment module"

git push -u origin feature/payment-module
```

Create a pull request.

```text
feature/payment-module → develop
```

Review, approve, and merge the pull request.

> Separate local clones simulate independent working directories. Separate GitHub accounts and authentication credentials are required to simulate independent developer access and approvals.

---

### Step 11: Implement Merge Conflict Resolution

#### Developer A

```bash
cd ../git-collaboration-project

git switch develop
git pull --ff-only origin develop

git switch -c feature/config-update-a
```

Modify the application configuration.

```bash
echo "PORT=8080" > config/app.conf

git add config/app.conf
git commit -m "Update application port to 8080"

git push -u origin feature/config-update-a
```

#### Developer B

Before merging Developer A's pull request, execute the following commands.

```bash
cd ../developer-b

git switch develop
git pull --ff-only origin develop

git switch -c feature/config-update-b
```

Modify the same configuration file.

```bash
echo "PORT=9090" > config/app.conf

git add config/app.conf
git commit -m "Update application port to 9090"

git push -u origin feature/config-update-b
```

Merge Developer A's pull request into `develop`.

From Developer B's repository, fetch and merge the latest development branch.

```bash
git fetch origin
git merge origin/develop
```

Inspect the conflict.

```bash
cat config/app.conf
```

Expected conflict:

```text
<<<<<<< HEAD
PORT=9090
=======
PORT=8080
>>>>>>> origin/develop
```

Resolve the conflict using the agreed configuration.

```bash
echo "PORT=8080" > config/app.conf
```

Complete the merge.

```bash
git add config/app.conf
git commit -m "Resolve application configuration conflict"

git push origin feature/config-update-b
```

Create and merge Developer B's pull request.

Return to Developer A's repository.

```bash
cd ../git-collaboration-project

git switch develop
git pull --ff-only origin develop
```

---

### Step 12: Implement Git Merge and Rebase

#### Git Merge

Create an experimental branch.

```bash
git switch develop
git switch -c lab/merge-demo

echo "Merge demonstration" > docs/merge.md

git add docs/merge.md
git commit -m "Add merge demonstration"
```

Create a temporary integration branch.

```bash
git switch -c lab/integration develop

git merge --no-ff lab/merge-demo
```

Inspect the commit history.

```bash
git log --oneline --graph --all
```

#### Git Rebase

```bash
git switch develop
git switch -c lab/rebase-demo

echo "Rebase demonstration" > docs/rebase.md

git add docs/rebase.md
git commit -m "Add rebase demonstration"

git rebase lab/integration
```

Verify the commit history.

```bash
git log --oneline --graph --all
```

#### Merge vs Rebase

| Git Merge | Git Rebase |
|-----------|------------|
| Preserves existing commit history | Rewrites rebased commits |
| Can create a merge commit | Produces linear history |
| Suitable for shared branches | Suitable for private feature branches |
| Non-linear history is possible | Cleaner linear history |

> Avoid rebasing shared branches without coordinating with other developers.

---

### Step 13: Implement Git Stash

Simulate incomplete development work.

```bash
git switch develop

echo "# Work in progress" >> src/app.py
```

Temporarily save the changes.

```bash
git stash push -m "Incomplete application changes"
```

List saved changes.

```bash
git stash list
```

Inspect the saved changes.

```bash
git stash show -p
```

Restore the changes.

```bash
git stash pop
```

Discard the demonstration changes.

```bash
git restore src/app.py
```

#### Additional Stash Commands

| Command | Purpose |
|---------|---------|
| git stash | Temporarily save changes |
| git stash -u | Include untracked files |
| git stash list | List saved changes |
| git stash show | Inspect saved changes |
| git stash apply | Restore without removing stash |
| git stash pop | Restore and remove stash |
| git stash drop | Delete a stash |
| git stash clear | Delete all stashes |

---

### Step 14: Implement Git Cherry-Pick

Create an experimental bug-fix branch.

```bash
git switch develop
git switch -c lab/bug-fix

echo 'print("Bug fixed")' > src/fix.py

git add src/fix.py
git commit -m "fix: resolve application bug"
```

Retrieve the commit ID.

```bash
git log --oneline -1
```

Create another branch from `develop`.

```bash
git switch -c feature/selected-fix develop
```

Apply only the required commit.

```bash
git cherry-pick COMMIT_ID
```

Verify the commit history.

```bash
git log --oneline
```

Push the branch.

```bash
git push -u origin feature/selected-fix
```

Create and merge a pull request into `develop`.

---

### Step 15: Implement Release Management

Synchronize the development branch.

```bash
git switch develop
git pull --ff-only origin develop
```

Create a release branch.

```bash
git switch -c release/v1.0.0
```

Create a version file.

```bash
echo "1.0.0" > VERSION
```

Create a changelog.

```bash
cat > CHANGELOG.md <<'EOF'
# Changelog

## Version 1.0.0

- Initial application release
- User authentication module
- Payment module
- Application configuration
- Bug fixes
EOF
```

Commit and push the release branch.

```bash
git add VERSION CHANGELOG.md

git commit -m "release: prepare version 1.0.0"

git push -u origin release/v1.0.0
```

Create a pull request.

```text
release/v1.0.0 → main
```

Review and merge the release using a merge commit.

Synchronize the production branch.

```bash
git switch main
git pull --ff-only origin main
```

Create an annotated Git tag.

```bash
git tag -a v1.0.0 -m "Production release v1.0.0"

git push origin v1.0.0
```

Verify the release tag.

```bash
git tag
git show v1.0.0
```

Create and merge another pull request.

```text
main → develop
```

This synchronizes the release changes with the development branch.

---

### Step 16: Create a GitHub Release

Navigate to:

```text
GitHub Repository → Releases → Draft a new release
```

Configure the release.

| Configuration | Value |
|---------------|-------|
| Tag | v1.0.0 |
| Release Title | Version 1.0.0 |
| Release Type | Stable Release |

Add release notes and publish the release.

#### Semantic Versioning

Semantic versioning follows the format:

```text
MAJOR.MINOR.PATCH
```

| Version | Description |
|---------|-------------|
| v1.0.0 | Initial stable release |
| v1.1.0 | Backward-compatible feature |
| v1.1.1 | Backward-compatible bug fix |
| v2.0.0 | Breaking changes |

---

### Step 17: Implement Production Hotfix Workflow

Simulate a critical production application issue.

```bash
git switch main
git pull --ff-only origin main

git switch -c hotfix/v1.0.1
```

Apply the fix.

```bash
echo 'print("Application Version 1.0.1")' > src/app.py

echo "1.0.1" > VERSION
```

Update the changelog.

```bash
cat >> CHANGELOG.md <<'EOF'

## Version 1.0.1

- Fixed critical production application issue
EOF
```

Commit and push the hotfix branch.

```bash
git add src/app.py VERSION CHANGELOG.md

git commit -m "fix: resolve critical production issue"

git push -u origin hotfix/v1.0.1
```

Create and merge a pull request.

```text
hotfix/v1.0.1 → main
```

Create a new release tag.

```bash
git switch main
git pull --ff-only origin main

git tag -a v1.0.1 -m "Production hotfix v1.0.1"

git push origin v1.0.1
```

Create and merge another pull request.

```text
main → develop
```

Publish the `v1.0.1` GitHub release.

---

### Step 18: Implement Git Recovery Operations

Create an isolated branch.

```bash
git switch develop
git pull --ff-only origin develop

git switch -c lab/recovery
```

#### Git Restore

```bash
echo "Incorrect configuration" > config/app.conf

git restore config/app.conf
```

#### Git Reset --soft

```bash
echo "Temporary file" > temp.txt

git add temp.txt
git commit -m "Temporary commit"

git reset --soft HEAD~1
```

The commit is removed from the current branch history, but its changes remain staged.

#### Git Reset --mixed

```bash
git reset --mixed HEAD
```

The changes remain in the working directory but become unstaged.

#### Git Reset --hard

```bash
git add temp.txt
git commit -m "Test hard reset"

git reset --hard HEAD~1
```

The commit and its tracked file changes are discarded from the current branch and working directory.

#### Git Revert

```bash
echo "Incorrect application update" > incorrect.txt

git add incorrect.txt
git commit -m "Incorrect application update"

git revert --no-edit HEAD
```

Git creates a new commit that reverses the previous commit.

#### Recovery Command Comparison

| Command | Purpose |
|---------|---------|
| git restore | Restore file changes |
| git reset --soft | Move HEAD while preserving staged changes |
| git reset --mixed | Move HEAD and reset the staging area |
| git reset --hard | Move HEAD and discard tracked changes |
| git revert | Reverse a commit using a new commit |

> Use `git revert` when undoing changes on shared branches. Perform destructive reset operations only in isolated lab branches.

---

### Step 19: Recover Lost Commits Using Git Reflog

Create a temporary commit.

```bash
echo "Recovery test" > recovery.txt

git add recovery.txt
git commit -m "Commit for recovery testing"
```

Remove the commit from the current branch.

```bash
git reset --hard HEAD~1
```

Inspect the reference history.

```bash
git reflog
```

Identify the removed commit ID and recover it.

```bash
git switch -c recovered-branch COMMIT_ID
```

Verify the recovered file.

```bash
cat recovery.txt
git log --oneline
```

---

### Step 20: Identify Faulty Commits Using Git Bisect

Create an isolated debugging branch.

```bash
git switch develop
git switch -c lab/bisect
```

Create a working application.

```bash
echo 'print("Application running")' > src/test_app.py

git add src/test_app.py
git commit -m "Add working application"

GOOD=$(git rev-parse HEAD)
```

Create an additional commit.

```bash
echo "# Documentation update" >> README.md

git add README.md
git commit -m "Update documentation"
```

Introduce an application bug.

```bash
echo 'raise RuntimeError("Application failure")' > src/test_app.py

git add src/test_app.py
git commit -m "Modify application logic"
```

Create another commit.

```bash
echo "# Additional documentation" >> README.md

git add README.md
git commit -m "Update project documentation"
```

Start Git Bisect.

```bash
git bisect start
git bisect bad HEAD
git bisect good "$GOOD"
```

Automatically test the commits.

```bash
git bisect run python3 src/test_app.py
```

Git identifies the first faulty commit.

Exit bisect mode.

```bash
git bisect reset
```

> Python 3 must be installed. On Windows, use `python` instead of `python3` if required.

---

### Step 21: Implement Git Hooks and Pre-Commit Validation

Create a feature branch.

```bash
git switch develop
git pull --ff-only origin develop

git switch -c feature/repository-validation
```

Create a version-controlled hooks directory.

```bash
mkdir -p .githooks
```

Create a pre-commit hook.

```bash
cat > .githooks/pre-commit <<'EOF'
#!/bin/sh

echo "Running pre-commit validation..."

if ! git diff --cached --check; then
    echo "Commit rejected: whitespace errors detected."
    exit 1
fi

echo "Pre-commit validation passed."
exit 0
EOF
```

Configure the hooks directory.

```bash
chmod +x .githooks/pre-commit

git config core.hooksPath .githooks
```

Stage and commit the hook.

```bash
git add .githooks/pre-commit

git update-index --chmod=+x .githooks/pre-commit

git commit -m "Add pre-commit validation hook"
```

Test validation failure.

```bash
printf 'Invalid whitespace   \n' > validation-test.txt

git add validation-test.txt

git commit -m "Test invalid whitespace"
```

Expected output:

```text
Running pre-commit validation...
Commit rejected: whitespace errors detected.
```

Remove the test file.

```bash
git restore --staged validation-test.txt

rm validation-test.txt
```

Push the feature branch.

```bash
git push -u origin feature/repository-validation
```

> Git hooks must be enabled in each local clone. Local hooks can be bypassed and are not a replacement for server-side repository policies.

---

### Step 22: Configure Repository Security

Configure the `.gitignore` file.

```gitignore
# Environment variables
.env
.env.*
!.env.example

# Credentials
*.pem
*.key
credentials.json
secrets.json

# Logs
*.log
logs/

# Python
__pycache__/
*.pyc
venv/
.venv/

# IDE configuration
.vscode/
.idea/

# Operating system files
.DS_Store
Thumbs.db
```

Test the configuration using dummy credentials.

```bash
echo "API_KEY=dummy-test-value" > .env
```

Verify that the file is ignored.

```bash
git status
git check-ignore -v .env
```

Commit the security configuration.

```bash
git add .gitignore

git commit -m "security: exclude sensitive files from version control"

git push origin feature/repository-validation
```

#### Configure GitHub Security Features

Navigate to:

```text
GitHub Repository → Settings → Code security
```

Enable the following features where available:

- Secret scanning
- Push protection
- Dependabot alerts
- Dependabot security updates
- Private vulnerability reporting

#### Repository Security Best Practices

- Never commit passwords or API keys.
- Use SSH keys or scoped personal access tokens.
- Apply least-privilege access permissions.
- Protect production branches.
- Review repository access regularly.
- Enable available security alerts.
- Rotate compromised credentials immediately.

> Adding a sensitive file to `.gitignore` does not remove it from existing Git history. Never use real credentials for testing.

---

### Step 23: Configure CODEOWNERS and Pull Request Templates

Create the GitHub configuration directory.

```bash
mkdir -p .github
```

Create the CODEOWNERS file.

```bash
cat > .github/CODEOWNERS <<'EOF'
* @YOUR-GITHUB-USERNAME

/src/ @YOUR-GITHUB-USERNAME
/config/ @YOUR-GITHUB-USERNAME
/scripts/ @YOUR-GITHUB-USERNAME
EOF
```

Replace the placeholder with an authorized collaborator who has write access to the repository.

Create a pull request template.

```bash
cat > .github/pull_request_template.md <<'EOF'
## Description

Describe the changes introduced in this pull request.

## Type of Change

- [ ] New feature
- [ ] Bug fix
- [ ] Documentation
- [ ] Security improvement

## Validation

- [ ] Changes tested locally
- [ ] No sensitive information committed
- [ ] Documentation updated
- [ ] Code reviewed
EOF
```

Commit and push the changes.

```bash
git add .github

git commit -m "Configure code ownership and pull request template"

git push origin feature/repository-validation
```

Create and merge a pull request into `develop`.

Create another pull request from `develop` to `main` to integrate the repository configuration.

Enable required code-owner reviews in the branch protection settings if appropriate.

---

### Step 24: Implement Git Worktrees

Git worktrees allow developers to work on multiple branches simultaneously without creating separate repository clones.

```bash
git switch develop
git pull --ff-only origin develop
```

Create a separate working directory.

```bash
git worktree add -b lab/worktree-demo ../git-worktree-demo main
```

List the available worktrees.

```bash
git worktree list
```

Access the new working directory.

```bash
cd ../git-worktree-demo

git branch
git status
```

Return to the original repository.

```bash
cd ../git-collaboration-project
```

Remove the worktree.

```bash
git worktree remove ../git-worktree-demo
```

---

### Step 25: Implement GitHub Flow

GitHub Flow is a lightweight branching strategy where developers create short-lived feature branches directly from the main branch.

```mermaid
flowchart LR
    A[Main Branch] --> B[Feature Branch]
    B --> C[Development]
    C --> D[Pull Request]
    D --> E[Code Review]
    E --> F[Merge to Main]
```

Create a feature branch.

```bash
git switch main
git pull --ff-only origin main

git switch -c feature/github-flow-demo
```

Implement a change.

```bash
echo "# GitHub Flow demonstration" > docs/github-flow.md

git add docs/github-flow.md

git commit -m "docs: demonstrate GitHub Flow"

git push -u origin feature/github-flow-demo
```

Create a pull request.

```text
feature/github-flow-demo → main
```

Review, approve, and merge the pull request.

Synchronize the local repository.

```bash
git switch main
git pull --ff-only origin main
```

---

### Step 26: Implement Trunk-Based Development

Trunk-Based Development focuses on frequent integration into a central branch using small changes and short-lived branches.

```mermaid
flowchart LR
    A[Main Branch] --> B[Short-lived Branch]
    B --> C[Small Change]
    C --> D[Code Review]
    D --> E[Merge to Main]
```

Create a short-lived branch.

```bash
git switch main
git pull --ff-only origin main

git switch -c feature/small-update
```

Implement a small change.

```bash
echo "# Application documentation" > docs/application.md

git add docs/application.md

git commit -m "docs: add application documentation"

git push -u origin feature/small-update
```

Create and merge a pull request into `main`.

Synchronize the local repository.

```bash
git switch main
git pull --ff-only origin main
```

Repeat this process with small, independent changes to simulate frequent integration.

#### Branching Strategy Comparison

| Feature | Git Flow | GitHub Flow | Trunk-Based Development |
|---------|----------|-------------|-------------------------|
| Primary Branch | main and develop | main | main |
| Feature Branches | Supported | Supported | Short-lived |
| Release Branches | Dedicated | Not required | Optional |
| Integration Frequency | Structured | Frequent | Very frequent |
| Complexity | High | Low | Low branching complexity |
| Suitable For | Structured releases | Web applications | Frequent software delivery |

> These strategies are demonstrated for comparison. In production, select a branching strategy based on the team's development and release requirements.

---

### Step 27: Implement Remote Repository Synchronization

Fetch remote changes.

```bash
git fetch origin
```

Synchronize the current branch.

```bash
git pull --ff-only
```

Remove stale remote-tracking references.

```bash
git fetch --prune
```

Inspect remote branches.

```bash
git branch -r
```

Inspect local and remote tracking relationships.

```bash
git branch -vv
```

Inspect the remote repository.

```bash
git remote show origin
```

#### Remote Repository Commands

| Command | Purpose |
|---------|---------|
| git fetch | Download remote changes |
| git pull | Fetch and integrate changes |
| git push | Upload local commits |
| git remote -v | Display remote URLs |
| git fetch --prune | Remove stale remote references |
| git branch -vv | Display branch tracking information |

---

### Step 28: Perform Git History Analysis and Auditing

Display commit history.

```bash
git log --oneline
```

Display graphical branch history.

```bash
git log --oneline --graph --all --decorate
```

Inspect a specific commit.

```bash
git show COMMIT_ID
```

Identify who modified each line.

```bash
git blame src/app.py
```

Compare two branches.

```bash
git diff main develop
```

Compare two application releases.

```bash
git diff v1.0.0 v1.0.1
```

Inspect file-specific history.

```bash
git log --follow -- src/app.py
```

Inspect contributor statistics.

```bash
git shortlog -sn --all
```

Inspect commits between releases.

```bash
git log v1.0.0..v1.0.1 --oneline
```

---

## Final Repository Structure

```text
git-collaboration-project/
│
├── .github/
│   ├── CODEOWNERS
│   └── pull_request_template.md
│
├── .githooks/
│   └── pre-commit
│
├── src/
│   ├── app.py
│   ├── auth.py
│   ├── payment.py
│   └── fix.py
│
├── config/
│   └── app.conf
│
├── docs/
│   ├── architecture.md
│   ├── github-flow.md
│   └── application.md
│
├── scripts/
│   └── start.sh
│
├── .gitignore
├── CHANGELOG.md
├── VERSION
└── README.md
```

---

## Project Validation

| Validation | Expected Result |
|------------|-----------------|
| SSH Authentication | Successful GitHub authentication |
| Remote Repository | Source code available on GitHub |
| Feature Branches | Isolated feature development |
| Pull Requests | Controlled code integration |
| Code Reviews | Independent reviewer approval |
| Branch Protection | Unauthorized direct pushes rejected |
| Merge Conflicts | Successfully resolved |
| Git Rebase | Linear commit history |
| Git Stash | Temporary changes restored |
| Cherry-Pick | Selected commit applied |
| Release Management | Version v1.0.0 published |
| Hotfix Management | Version v1.0.1 published |
| Git Reflog | Removed commit recovered |
| Git Bisect | Faulty commit identified |
| Git Hooks | Invalid commits rejected locally |
| Repository Security | Sensitive files excluded |
| CODEOWNERS | Code ownership configured |
| Git Worktrees | Multiple working directories available |
| GitHub Flow | Feature integrated through pull request |
| Trunk-Based Development | Small changes integrated frequently |

---

## Troubleshooting

| Issue | Possible Solution |
|-------|-------------------|
| Permission denied (publickey) | Verify SSH key configuration |
| Remote origin already exists | Use `git remote set-url origin URL` |
| Non-fast-forward push rejected | Fetch and integrate remote changes |
| Merge conflict | Resolve conflicts and complete the merge |
| Branch protection rejection | Create a pull request |
| Detached HEAD | Switch to an existing or new branch |
| Lost commit | Recover using `git reflog` |
| Incorrect commit | Use `git revert` |
| Pre-commit hook not executing | Verify permissions and `core.hooksPath` |
| Cannot delete branch | Check merge status and protection rules |
| Pull request approval unavailable | Use another authorized GitHub account |
| Sensitive file already tracked | Remove it from tracking and rotate exposed credentials |
| Rebase conflict | Resolve conflicts and execute `git rebase --continue` |
| Git worktree already exists | Inspect existing worktrees using `git worktree list` |

---

## Project Deliverables

- Configured GitHub repository.
- Secure SSH authentication.
- Git Flow branching strategy.
- GitHub Flow implementation.
- Trunk-Based Development demonstration.
- Multi-developer collaboration workflow.
- Pull request and code review history.
- Repository access management.
- Branch protection configuration.
- Merge conflict resolution demonstration.
- Release and hotfix version tags.
- GitHub release documentation.
- Git recovery and debugging demonstrations.
- Version-controlled Git hooks.
- Repository security configuration.
- CODEOWNERS and pull request templates.
- Project architecture and implementation documentation.

---

## Learning Outcomes

After completing this project, you will be able to:

- Manage Git repositories in enterprise development environments.
- Implement professional Git branching strategies.
- Configure secure GitHub repository authentication.
- Establish multi-developer collaboration workflows.
- Configure pull requests and code reviews.
- Implement branch protection and repository access management.
- Resolve complex merge conflicts.
- Perform advanced Git history and recovery operations.
- Manage application releases using semantic versioning.
- Implement production hotfix workflows.
- Configure repository security and commit validation.
- Identify faulty commits using Git Bisect.
- Maintain structured and auditable source code repositories.

---

## Official References

- [Git Official Documentation](https://git-scm.com/docs)
- [GitHub Official Documentation](https://docs.github.com/)
- [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow)
- [GitHub Branch Protection](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches)
- [Git Hooks](https://git-scm.com/docs/githooks)
- [Git Worktree](https://git-scm.com/docs/git-worktree)
- [Git Bisect](https://git-scm.com/docs/git-bisect)
- [Git Reflog](https://git-scm.com/docs/git-reflog)
- [Git Rebase](https://git-scm.com/docs/git-rebase)
- [Semantic Versioning](https://semver.org/)
- [Trunk-Based Development](https://trunkbaseddevelopment.com/)

---
