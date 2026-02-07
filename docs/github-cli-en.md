# GitHub CLI (gh) Complete Reference

GitHub CLI (gh) is the official command-line tool from GitHub, enabling you to perform nearly all GitHub operations from your terminal.

**Version:** 2.85.0

## Table of Contents

- [Installation & Authentication](#installation--authentication)
- [Command Structure Overview](#command-structure-overview)
- [Configuration](#configuration)
- [Repository Operations (gh repo)](#repository-operations-gh-repo)
- [Issue Operations (gh issue)](#issue-operations-gh-issue)
- [Pull Request Operations (gh pr)](#pull-request-operations-gh-pr)
- [GitHub Actions](#github-actions)
- [Projects Operations (gh project)](#projects-operations-gh-project)
- [Releases Operations (gh release)](#releases-operations-gh-release)
- [Gist Operations (gh gist)](#gist-operations-gh-gist)
- [Codespaces Operations (gh codespace)](#codespaces-operations-gh-codespace)
- [Search (gh search)](#search-gh-search)
- [Other Common Commands](#other-common-commands)
- [API Requests (gh api)](#api-requests-gh-api)
- [Output Formatting](#output-formatting)
- [Common Workflows](#common-workflows)
- [Global Flags](#global-flags)

---

## Installation & Authentication

### Installation

```bash
# macOS
brew install gh

# Linux (Debian/Ubuntu)
curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null
sudo apt update && sudo apt install gh

# Windows
winget install --id GitHub.cli

# Verify installation
gh --version
```

### Login

```bash
# Interactive login (default: github.com)
gh auth login

# Browser-based authentication
gh auth login --web

# Login with token
gh auth login --with-token < mytoken.txt

# Specify GitHub Enterprise host
gh auth login --hostname enterprise.internal

# Specify git protocol
gh auth login --git-protocol ssh
```

### Authentication Management

```bash
# Check authentication status
gh auth status
gh auth status --show-token

# Switch accounts
gh auth switch
gh auth switch --hostname github.com --user username

# View current token
gh auth token

# Refresh authentication scopes
gh auth refresh --scopes write:org,read:public_key

# Configure git credential helper
gh auth setup-git

# Logout
gh auth logout --hostname github.com --user username
```

---

## Command Structure Overview

```
gh
├── auth          # Authentication management
├── browse        # Open in browser
├── repo          # Repository operations
├── issue         # Issue operations
├── pr            # Pull request operations
├── project       # Projects operations
├── release       # Release operations
├── gist          # Gist operations
├── codespace     # Codespaces operations
├── run           # Actions run history
├── workflow      # Actions workflows
├── cache         # Actions cache
├── secret        # Actions secrets
├── variable      # Actions variables
├── search        # Search
├── label         # Label management
├── org           # Organization management
├── api           # General API requests
├── alias         # Command aliases
├── config        # Configuration management
├── extension     # Extension management
├── ssh-key       # SSH keys
├── gpg-key       # GPG keys
├── ruleset       # Rulesets
├── attestation   # Artifact attestations
├── status        # Status overview
└── completion    # Shell completion
```

---

## Configuration

### Global Configuration

```bash
# List all configuration
gh config list

# Get/set specific configuration
gh config get editor
gh config set editor vim
gh config set git_protocol ssh
gh config set prompt disabled
gh config set pager "less -R"

# Clear cache
gh config clear-cache
```

### Environment Variables

| Variable | Description |
|----------|-------------|
| `GH_TOKEN` | GitHub token (for automation) |
| `GH_HOST` | GitHub hostname |
| `GH_REPO` | Override default repository (owner/repo) |
| `GH_EDITOR` | Custom editor |
| `GH_PAGER` | Custom pager |
| `GH_PROMPT_DISABLED` | Disable interactive prompts |
| `GH_ENTERPRISE_HOSTNAME` | Enterprise hostname |

---

## Repository Operations (gh repo)

### Create Repository

```bash
# Create new repository
gh repo create my-repo
gh repo create my-repo --public
gh repo create my-repo --private

# With description and configuration
gh repo create my-repo \
  --description "Project description" \
  --homepage https://example.com \
  --license mit \
  --gitignore python

# Create under an organization
gh repo create org/my-repo

# Create from current directory (no clone)
gh repo create my-repo --source=.

# Disable features
gh repo create my-repo --disable-issues --disable-wiki
```

### Clone Repository

```bash
gh repo clone owner/repo
gh repo clone owner/repo my-directory
gh repo clone owner/repo --branch develop
```

### View & List

```bash
# List repositories
gh repo list
gh repo list owner
gh repo list --public --limit 50
gh repo list --json name,visibility,owner

# View repository details
gh repo view
gh repo view owner/repo
gh repo view --json name,description,defaultBranchRef
gh repo view --web
```

### Edit Repository

```bash
gh repo edit --description "New description"
gh repo edit --homepage https://example.com
gh repo edit --visibility private
gh repo edit --default-branch main
gh repo edit --enable-issues
gh repo edit --disable-wiki

# Rename
gh repo rename new-name

# Archive/Unarchive
gh repo archive
gh repo unarchive
```

### Fork & Sync

```bash
# Fork repository
gh repo fork owner/repo
gh repo fork owner/repo --org org-name --clone

# Sync fork
gh repo sync
gh repo sync --branch feature --force
```

### Others

```bash
# Set default repository
gh repo set-default owner/repo
gh repo set-default --unset

# Delete repository
gh repo delete owner/repo --yes

# Deploy keys
gh repo deploy-key list
gh repo deploy-key add ~/.ssh/id_rsa.pub --title "Server" --read-only
gh repo deploy-key delete 12345

# Autolinks
gh repo autolink list
gh repo autolink add --key-prefix JIRA- --url-template https://jira.example.com/browse/<num>
```

---

## Issue Operations (gh issue)

### Create Issue

```bash
# Interactive creation
gh issue create

# Specify title and body
gh issue create --title "Bug: Login failed" --body "Steps to reproduce..."

# Read body from file
gh issue create --body-file issue.md

# Add labels and assignees
gh issue create --title "Fix bug" --labels bug,urgent --assignee user1,user2

# Create in specific repository
gh issue create --repo owner/repo --title "Title"
```

### List & View

```bash
# List issues
gh issue list
gh issue list --state all
gh issue list --state closed
gh issue list --assignee @me
gh issue list --labels bug,enhancement
gh issue list --milestone "v1.0"
gh issue list --search "is:open label:bug"
gh issue list --json number,title,state,author

# View details
gh issue view 123
gh issue view 123 --comments
gh issue view 123 --web
gh issue view 123 --json title,body,state,labels

# Status overview
gh issue status
```

### Edit & Manage

```bash
# Edit
gh issue edit 123 --title "New title"
gh issue edit 123 --body "New description"
gh issue edit 123 --add-label bug --remove-label stale
gh issue edit 123 --add-assignee user1 --remove-assignee user2
gh issue edit 123 --milestone "v1.0"

# Close/Reopen
gh issue close 123 --comment "Fixed in PR #456"
gh issue reopen 123

# Comment
gh issue comment 123 --body "Looks good!"

# Pin/Unpin
gh issue pin 123
gh issue unpin 123

# Lock/Unlock
gh issue lock 123 --reason off-topic
gh issue unlock 123

# Transfer to another repository
gh issue transfer 123 --repo owner/new-repo

# Delete
gh issue delete 123 --yes

# Create development branch from issue
gh issue develop 123 --branch fix/issue-123
```

---

## Pull Request Operations (gh pr)

### Create PR

```bash
# Interactive creation
gh pr create

# With title and body
gh pr create --title "Feature: Add new functionality" --body "This PR adds..."

# Read body from file
gh pr create --body-file .github/PULL_REQUEST_TEMPLATE.md

# Specify branches
gh pr create --base main --head feature-branch

# Create draft PR
gh pr create --draft

# Add reviewers and labels
gh pr create --reviewer user1,user2 --labels enhancement --assignee user1

# Link to issue
gh pr create --issue 123
```

### List & View

```bash
# List PRs
gh pr list
gh pr list --state all
gh pr list --state merged
gh pr list --author @me
gh pr list --labels bug
gh pr list --search "is:open review:required"
gh pr list --json number,title,state,author,headRefName

# View details
gh pr view 123
gh pr view 123 --comments
gh pr view 123 --web
gh pr view 123 --json title,body,state,commits,files

# View diff
gh pr diff 123
gh pr diff 123 --name-only

# Status overview
gh pr status
```

### Checkout & Review

```bash
# Checkout PR branch
gh pr checkout 123
gh pr checkout 123 --branch name-123

# Review
gh pr review 123 --approve --approve-body "LGTM!"
gh pr review 123 --request-changes --body "Please fix these issues"
gh pr review 123 --comment --body "Some thoughts..."

# View CI checks
gh pr checks 123
gh pr checks 123 --watch --interval 5
```

### Merge & Manage

```bash
# Merge
gh pr merge 123 --merge        # Regular merge
gh pr merge 123 --squash       # Squash merge
gh pr merge 123 --rebase       # Rebase merge
gh pr merge 123 --delete-branch

# Close/Reopen
gh pr close 123 --comment "Closing because..."
gh pr reopen 123

# Edit
gh pr edit 123 --title "New title"
gh pr edit 123 --add-label bug --remove-label stale
gh pr edit 123 --add-reviewer user1 --remove-reviewer user2

# Mark as ready for review
gh pr ready 123

# Update branch (sync latest base branch)
gh pr update-branch 123

# Comment
gh pr comment 123 --body "Looks good!"

# Lock/Unlock
gh pr lock 123 --reason off-topic
gh pr unlock 123

# Revert a merged PR
gh pr revert 123 --branch revert-pr-123
```

---

## GitHub Actions

### Workflow Runs (gh run)

```bash
# List runs
gh run list
gh run list --workflow "ci.yml" --branch main --limit 20

# View run details
gh run view 123456789
gh run view 123456789 --log
gh run view 123456789 --job 987654321
gh run view 123456789 --web

# Watch in real-time
gh run watch 123456789 --interval 5

# Rerun
gh run rerun 123456789
gh run rerun 123456789 --job 987654321

# Cancel/Delete
gh run cancel 123456789
gh run delete 123456789

# Download artifacts
gh run download 123456789
gh run download 123456789 --name build --dir ./artifacts
```

### Workflow Management (gh workflow)

```bash
# List workflows
gh workflow list

# View workflow
gh workflow view ci.yml
gh workflow view ci.yml --yaml

# Enable/Disable
gh workflow enable ci.yml
gh workflow disable ci.yml

# Manual trigger
gh workflow run ci.yml
gh workflow run ci.yml --raw-field version="1.0.0" environment="production"
gh workflow run ci.yml --ref develop
```

### Cache (gh cache)

```bash
gh cache list
gh cache list --branch main --limit 50
gh cache delete 123456789
gh cache delete --all
```

### Secrets (gh secret)

```bash
gh secret list
gh secret set MY_SECRET                    # Interactive input
echo "$MY_SECRET" | gh secret set MY_SECRET  # Pipe input
gh secret set MY_SECRET --env production    # Specific environment
gh secret set MY_SECRET --org orgname       # Organization level
gh secret delete MY_SECRET
```

### Variables (gh variable)

```bash
gh variable list
gh variable set MY_VAR "some-value"
gh variable set MY_VAR "value" --env production
gh variable get MY_VAR
gh variable delete MY_VAR
```

---

## Projects Operations (gh project)

```bash
# List/View projects
gh project list
gh project list --owner owner
gh project view 123
gh project view 123 --web

# Create/Edit/Delete
gh project create --title "My Project"
gh project create --title "Project" --org orgname --readme "Description"
gh project edit 123 --title "New Title"
gh project delete 123
gh project close 123

# Field management
gh project field-list 123
gh project field-create 123 --title "Status" --datatype single_select
gh project field-delete 123 --id 456

# Project items
gh project item-list 123
gh project item-create 123 --title "New item"
gh project item-add 123 --owner-owner --repo repo --issue 456
gh project item-edit 123 --id 456 --title "Updated title"
gh project item-delete 123 --id 456
gh project item-archive 123 --id 456

# Copy/Template
gh project copy 123 --owner target-owner --title "Copy"
gh project mark-template 123
```

---

## Releases Operations (gh release)

```bash
# List/View
gh release list
gh release view          # Latest release
gh release view v1.0.0
gh release view v1.0.0 --web

# Create
gh release create v1.0.0 --notes "Release notes"
gh release create v1.0.0 --notes-file notes.md
gh release create v1.0.0 --target main --title "Version 1.0.0"
gh release create v1.0.0 --draft       # Draft
gh release create v1.0.0 --prerelease  # Pre-release

# Upload assets
gh release upload v1.0.0 ./file.tar.gz
gh release upload v1.0.0 ./file1.tar.gz ./file2.tar.gz

# Download assets
gh release download v1.0.0
gh release download v1.0.0 --pattern "*.tar.gz" --dir ./downloads
gh release download v1.0.0 --archive zip

# Edit/Delete
gh release edit v1.0.0 --notes "Updated notes"
gh release delete v1.0.0 --yes
gh release delete-asset v1.0.0 file.tar.gz

# Verify signature
gh release verify v1.0.0
```

---

## Gist Operations (gh gist)

```bash
# List
gh gist list
gh gist list --public --limit 20

# Create
gh gist create script.py
gh gist create script.py --desc "My script" --public
gh gist create file1.py file2.py    # Multiple files
echo "print('hello')" | gh gist create  # From stdin

# View/Edit/Delete
gh gist view abc123
gh gist view abc123 --files
gh gist edit abc123
gh gist delete abc123

# Rename file
gh gist rename abc123 --filename old.py new.py

# Clone
gh gist clone abc123
```

---

## Codespaces Operations (gh codespace)

```bash
# List/Create
gh codespace list
gh codespace create --repo owner/repo --branch develop --machine premiumLinux

# Connect
gh codespace ssh
gh codespace code          # Open in browser
gh codespace code --codec  # Open in VS Code
gh codespace jupyter       # Jupyter support

# Manage
gh codespace stop
gh codespace delete
gh codespace rebuild
gh codespace edit --machine standardLinux

# Copy files
gh codespace cp file.txt :/workspaces/file.txt    # Upload
gh codespace cp :/workspaces/file.txt ./file.txt  # Download

# Logs/Ports
gh codespace logs
gh codespace ports
```

---

## Search (gh search)

```bash
# Search code
gh search code "TODO"
gh search code "TODO" --repo owner/repo
gh search code "import" --extension py

# Search commits
gh search commits "fix bug"

# Search issues
gh search issues "label:bug state:open"

# Search PRs
gh search prs "is:open review:required"

# Search repositories
gh search repos "stars:>1000 language:python"
gh search repos "topic:api" --limit 50 --order desc --sort stars

# JSON output
gh search repos "stars:>100" --json name,description,stargazers

# Open search in browser
gh search prs "is:open" --web
```

---

## Other Common Commands

### Open in Browser (gh browse)

```bash
gh browse                 # Open repository homepage
gh browse script/         # Open specific path
gh browse main.go:312     # Open specific file and line
gh browse 123             # Open issue or PR
gh browse --branch bug-fix
gh browse --actions       # Actions page
gh browse --projects      # Projects page
gh browse --releases      # Releases page
gh browse --settings      # Settings page
gh browse --no-browser    # Print URL only
```

### Label Management (gh label)

```bash
gh label list
gh label create bug --color "d73a4a" --description "Bug report"
gh label edit bug --name "bug-report" --color "ff0000"
gh label delete bug
gh label clone owner/repo  # Clone labels from another repository
```

### Organizations (gh org)

```bash
gh org list
gh org list --user username
gh org view orgname
```

### SSH / GPG Keys

```bash
# SSH keys
gh ssh-key list
gh ssh-key add ~/.ssh/id_ed25519.pub --title "My laptop"
gh ssh-key delete 12345

# GPG keys
gh gpg-key list
gh gpg-key add key.pub
gh gpg-key delete 12345
```

### Aliases (gh alias)

```bash
gh alias list
gh alias set prview 'pr view --web'
gh alias set co 'pr checkout' --shell
gh alias delete prview
```

### Extensions (gh extension)

```bash
gh extension list
gh extension search github
gh extension install owner/extension-repo
gh extension upgrade extension-name
gh extension remove extension-name
gh extension browse
```

### Status Overview

```bash
gh status
```

---

## API Requests (gh api)

```bash
# GET request
gh api /user
gh api /repos/owner/repo

# POST request
gh api --method POST /repos/owner/repo/issues \
  --field title="Issue title" \
  --field body="Issue body"

# With headers
gh api /user --header "Accept: application/vnd.github.v3+json"

# Pagination
gh api /user/repos --paginate

# jq query
gh api /user --jq '.login'
gh api /repos/owner/repo --jq '.stargazers_count'

# GraphQL query
gh api graphql -f query='
{
  viewer {
    login
    repositories(first: 5) {
      nodes { name }
    }
  }
}'

# Other options
gh api /user --raw       # Raw output
gh api /user --include   # Include response headers
gh api /user --silent    # Silent mode
gh api --input request.json  # Read request body from file
```

---

## Output Formatting

### JSON Output

```bash
# Basic JSON
gh repo view --json name,description

# jq filtering
gh repo view --json owner,name --jq '.owner.login + "/" + .name'
gh pr list --json number,title --jq '.[] | select(.number > 100)'
gh issue list --json number,title,labels \
  --jq '.[] | {number, title: .title, tags: [.labels[].name]}'
```

### Template Output

```bash
gh repo view --template '{{.name}}: {{.description}}'
gh pr view 123 --template 'Title: {{.title}}
Author: {{.author.login}}
State: {{.state}}'
```

---

## Common Workflows

### Create PR from Issue

```bash
gh issue develop 123 --branch feature/issue-123
# Make changes, commit, push
git add . && git commit -m "Fix issue #123" && git push
gh pr create --title "Fix #123" --body "Closes #123"
```

### Bulk Operations

```bash
# Close all stale issues
gh issue list --search "label:stale" --json number --jq '.[].number' | \
  xargs -I {} gh issue close {} --comment "Closing stale issue"

# Batch add labels
gh pr list --search "review:required" --json number --jq '.[].number' | \
  xargs -I {} gh pr edit {} --add-label needs-review
```

### Repository Setup Workflow

```bash
gh repo create my-project --public \
  --description "Project description" --clone --gitignore python --license mit
cd my-project
git checkout -b develop && git push -u origin develop
gh label create bug --color "d73a4a" --description "Bug report"
gh label create enhancement --color "a2eeef" --description "Feature request"
```

### CI/CD Workflow

```bash
# Trigger workflow and monitor
gh workflow run ci.yml --ref main
gh run watch "$RUN_ID"
gh run download "$RUN_ID" --dir ./artifacts
```

### Fork Sync Workflow

```bash
gh repo fork original/repo --clone
cd repo
gh repo sync
```

---

## Global Flags

| Flag | Description |
|------|-------------|
| `--help` / `-h` | Show help |
| `--version` | Show version |
| `--repo [HOST/]OWNER/REPO` | Specify repository |
| `--hostname HOST` | Specify hostname |
| `--jq EXPRESSION` | Filter JSON with jq |
| `--json FIELDS` | Output specified fields as JSON |
| `--template STRING` | Format with Go template |
| `--web` | Open in browser |
| `--paginate` | Paginate to get all results |
| `--verbose` | Verbose output |
| `--debug` | Debug output |

---

## References

- Official Manual: https://cli.github.com/manual/
- GitHub Docs: https://docs.github.com/en/github-cli
- REST API: https://docs.github.com/en/rest
- GraphQL API: https://docs.github.com/en/graphql
