
# GitGud — Git & GitHub Practical Learning Project

![Windows 11](https://img.shields.io/badge/Windows-11-0078D4?logo=windows)
![Git](https://img.shields.io/badge/Git-Version_Control-F05032?logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?logo=github)
![PowerShell](https://img.shields.io/badge/PowerShell-5.1-5391FE?logo=powershell)
![VS Code](https://img.shields.io/badge/Editor-VS_Code-007ACC)
![Copilot](https://img.shields.io/badge/AI-GitHub_Copilot-181717?logo=githubcopilot)
![Status](https://img.shields.io/badge/Project-Completed-success)

## Table of Contents

- [Project Overview](#project-overview)
- [Project Objectives](#project-objectives)
- [Technologies Used](#technologies-used)
- [Project Architecture](#project-architecture)
- [Prerequisites](#prerequisites)
- [Step-by-Step Walkthrough](#step-by-step-walkthrough)
- [Final Project Results](#final-project-results)
- [Troubleshooting](#troubleshooting)
- [Security Practices](#security-practices)
- [Git Command Reference](#git-command-reference)
- [Skills Demonstrated](#skills-demonstrated)
- [Lessons Learned](#lessons-learned)
- [References and Credits](#references-and-credits)
- [Author](#author)

---

## Project Overview

GitGud is a hands-on Git and GitHub learning project completed on Windows 11.

The purpose of this project was to develop practical experience with version control, repository management, collaborative software development, and AI-assisted coding workflows.

The project follows a Git and GitHub tutorial created by NetworkChuck, with adaptations for Windows PowerShell, Visual Studio Code, and GitHub Copilot.

Rather than simply watching the tutorial, I performed each exercise in a real local development environment, created a remote GitHub repository, and verified the results throughout the process.

The project uses a fictional zombie story and website as sample content to demonstrate how software projects evolve through commits, branches, issues, pull requests, merge conflicts, and reversions.

Two separate local repositories were used to simulate multiple developers collaborating on the same project.

---

## Project Objectives

The primary objectives of this project were to:

- Install and configure Git on Windows 11.
- Understand distributed version control.
- Create and manage local Git repositories.
- Track file changes using commits.
- Inspect and restore previous versions of files.
- Create, switch, merge, and delete branches.
- Configure GitHub authentication using GitHub CLI.
- Connect local repositories to remote repositories.
- Protect sensitive files using `.gitignore`.
- Simulate collaborative development using two local workspaces.
- Manage development tasks using GitHub Issues.
- Integrate GitHub Copilot into a development workflow.
- Create, review, and merge pull requests.
- Intentionally reproduce and resolve a merge conflict.
- Revert a merged pull request without destroying commit history.
- Synchronize multiple development environments.

---

## Technologies Used

| Technology | Version / Configuration | Purpose |
|---|---|---|
| Windows | Windows 11 | Operating system |
| PowerShell | 5.1 | Command-line environment |
| Git | 2.53.0.windows.2 | Distributed version control |
| GitHub | Remote repository | Repository hosting and collaboration |
| GitHub CLI | 2.106.0 | Command-line GitHub management |
| Visual Studio Code | Desktop application | Source code editing |
| GitHub Copilot | CLI coding agent | AI-assisted development |
| HTML | HTML5 | Sample website |
| CSS | Embedded CSS | Website styling |
| Markdown | GitHub Flavored Markdown | Documentation and sample stories |

The versions listed reflect the environment used when completing this project. Newer versions may be available.

---

## Project Architecture

Two independent local Git repositories were connected to the same remote GitHub repository.

```mermaid
flowchart TD
    A["GitHub Remote Repository<br/>pizza-toast/gitgud"]
    B["Primary Workspace<br/>Human Developer"]
    C["Secondary Workspace<br/>AI Coding Agent"]

    B <-->|Push / Pull / Fetch| A
    C <-->|Push / Pull / Fetch| A

    B --> D["Manual Development"]
    C --> E["GitHub Copilot"]
    E --> F["Feature Branches"]
    F --> G["Pull Requests"]
    G --> A
```

### Primary Workspace

Used for manual development, inspecting changes, reviewing pull requests, and testing Git commands.

### Secondary Workspace

Used to simulate a separate developer working independently through GitHub Copilot.

### Remote Repository

GitHub served as the shared repository responsible for coordinating changes between both workspaces.

### Directory Structure

My local development environment used the following structure:

```text
E:\UserData\Sal\Projects\Git\
│
├── gitgud\
│   ├── .git\
│   ├── .env
│   ├── .gitignore
│   ├── index.html
│   ├── zombiestory.md
│   └── zombiestory-ja.md
│
└── test-gitgud\
    └── gitgud\
        ├── .git\
        ├── .gitignore
        ├── index.html
        ├── zombiestory.md
        └── zombiestory-ja.md
```

The `.env` file exists only in the primary workspace and is intentionally excluded from version control.

---

## Prerequisites

To reproduce this project, you will need:

- A Windows 11 computer.
- Windows PowerShell or PowerShell 7.
- An internet connection.
- A GitHub account.
- Git for Windows.
- Visual Studio Code.
- GitHub CLI.
- Access to GitHub Copilot CLI for the AI-assisted exercises.

GitHub Copilot is optional if you prefer to complete the development tasks manually.

### Important Replication Notes

This walkthrough uses PowerShell commands instead of Linux or macOS terminal commands.

Replace example usernames, email addresses, repository URLs, and directory paths with your own information.

For portability, the walkthrough uses the following directory:

```text
%USERPROFILE%\Projects\Git
```

My original implementation used a separate E: drive.

Commit hashes are unique to each repository. Do not expect your commit hashes to match mine.

Issue and pull request numbers may also differ if you perform additional operations.

---

# Step-by-Step Walkthrough

## Section 1 — Install and Configure Git

### 1.1 Install Git for Windows

Open PowerShell and run:

```powershell
winget install --id Git.Git --exact --source winget
```

Restart PowerShell after installation.

Verify that Git is installed:

```powershell
git --version
```

Expected result:

```text
git version 2.x.x.windows.x
```

### 1.2 Install Visual Studio Code

```powershell
winget install --id Microsoft.VisualStudioCode --exact --source winget
```

Restart PowerShell and verify:

```powershell
code --version
```

### 1.3 Configure Your Git Identity

Git associates commits with an author name and email address.

```powershell
git config --global user.name "Your Name"
git config --global user.email "YOUR_GITHUB_NOREPLY_EMAIL"
```

Your GitHub-provided no-reply email address can be found under:

GitHub > Settings > Emails

Using a no-reply address prevents your personal email address from being unnecessarily exposed in commit metadata.

### 1.4 Configure the Default Editor

```powershell
git config --global core.editor "code --wait"
```

The `--wait` argument tells Git to wait until the editor is closed before continuing.

### 1.5 Configure the Default Branch

```powershell
git config --global init.defaultBranch main
```

Verify your configuration:

```powershell
git config --global --list
```

### 1.6 Create the Project Directory

```powershell
$GitRoot = Join-Path $HOME "Projects\Git"

New-Item -ItemType Directory -Path $GitRoot -Force

Set-Location $GitRoot

New-Item -ItemType Directory -Name "gitgud"

Set-Location .\gitgud
```

Initialize the repository:

```powershell
git init
```

Verify that the repository was initialized:

```powershell
Get-ChildItem -Force
git status
```

The `.git` directory contains the repository's internal metadata and version history.

**Result:** A local Git repository is initialized and ready for development.

---

## Section 2 — Create Files and Make the First Commit

### 2.1 Create the Sample Files

```powershell
Set-Content -Path index.html -Value "Hey, it's a website."

Set-Content -Path zombiestory.md -Value "Hey, it's a zombie story."
```

Inspect the files:

```powershell
Get-ChildItem
git status
```

Git should identify both files as untracked.

### 2.2 Stage the Files

```powershell
git add .
```

Verify the staging area:

```powershell
git status
git diff --staged
```

### 2.3 Create the First Commit

```powershell
git commit -m "My first commit"
```

Inspect the commit history:

```powershell
git log
git log --oneline
```

### Understanding the Git Workflow

```mermaid
flowchart LR
    A["Working Directory"] -->|git add| B["Staging Area"]
    B -->|git commit| C["Local Repository"]
    C -->|git push| D["Remote Repository"]
```

The working directory contains the files being edited.

The staging area contains the specific changes selected for the next commit.

The local repository contains committed project history.

The remote repository allows that history to be shared with other developers.

**Result:** The initial project files are successfully tracked and committed.

---

## Section 3 — Modify Files and Inspect Differences

Open the project in Visual Studio Code:

```powershell
code .
```

Modify `index.html` to contain:

```text
Hey it's a website.

This will be a document of why we love zombies.
```

Modify `zombiestory.md` to contain:

```text
Hey it's a zombie story.

It was a dark, stormy night in Resident Evil land.
```

Save both files.

Inspect the changes:

```powershell
git status
git diff
```

In Git's diff output:

- Lines beginning with `-` represent removed content.
- Lines beginning with `+` represent added content.

Stage the changes:

```powershell
git add .
```

Inspect the staged changes:

```powershell
git diff --staged
```

Commit the changes:

```powershell
git commit -m "Hey. It's our first change."
```

Verify:

```powershell
git log --oneline
git status
```

**Result:** File modifications are inspected, staged, and committed successfully.

---

## Section 4 — Restore Unwanted Changes

Open the zombie story:

```powershell
code --wait zombiestory.md
```

Remove the second sentence, save the file, and close the editor.

Inspect the modification:

```powershell
git diff
```

Restore the file to its staged or committed state:

```powershell
git restore zombiestory.md
```

Verify:

```powershell
Get-Content zombiestory.md
git status
```

Next, append an intentionally unwanted line to both files:

```powershell
Add-Content -Path index.html -Value "`nI hate this change"

Add-Content -Path zombiestory.md -Value "`nI hate this change"
```

Stage and commit:

```powershell
git add .
git diff --staged
git commit -m "I hate this change"
```

Verify:

```powershell
git log --oneline
```

This commit will be used in later exercises.

> Warning: `git restore` can discard uncommitted modifications. Always inspect your changes before restoring a file.

**Result:** Unwanted working-directory changes can be discarded without modifying existing commit history.

---

## Section 5 — Navigate Previous Commits

Git allows developers to inspect earlier versions of a project.

Display the commit history:

```powershell
git log --oneline
```

Identify the hash associated with the first commit.

My first commit was:

```text
de001b4 My first commit
```

Use your own first commit hash in the following command:

```powershell
git switch --detach FIRST_COMMIT_HASH
```

Inspect the historical files:

```powershell
Get-Content index.html
Get-Content zombiestory.md
git log --oneline
```

Git is now in a detached HEAD state.

This means HEAD references a specific commit rather than a branch.

Return to the latest version:

```powershell
git switch main
```

Verify:

```powershell
git status
git log --oneline
```

### Inspect Git's Internal References

```powershell
Get-ChildItem -Force .git
Get-Content .git\HEAD
```

In a newly initialized repository using loose references, the main branch reference can also be inspected with:

```powershell
Get-Content .git\refs\heads\main
```

Git may later pack its references, so the more reliable command is:

```powershell
git rev-parse main
```

Do not manually modify files inside the `.git` directory.

**Result:** Historical versions can be inspected without permanently removing newer commits.

---

## Section 6 — Create and Manage Branches

Branches allow developers to work independently without immediately modifying the main branch.

Create a branch:

```powershell
git branch zombie-attack
```

Switch to it:

```powershell
git switch zombie-attack
```

Open the zombie story:

```powershell
code --wait zombiestory.md
```

Replace the final line:

```text
I hate this change
```

With:

```text
Suddenly, a horde of zombies emerged from the darkness.
```

Save the file.

Inspect and commit:

```powershell
git diff
git add zombiestory.md
git commit -m "new story beat"
```

Compare the branches:

```powershell
git diff main zombie-attack
```

Switch between branches:

```powershell
git switch main
Get-Content zombiestory.md

git switch zombie-attack
Get-Content zombiestory.md
```

### Branch Concept

```mermaid
gitGraph
    commit id: "Initial files"
    commit id: "First changes"
    commit id: "Unwanted change"
    branch zombie-attack
    checkout zombie-attack
    commit id: "New story beat"
    checkout main
```

**Result:** A new feature is developed independently from the main branch.

---

## Section 7 — Merge and Delete a Branch

Switch back to the main branch:

```powershell
git switch main
```

Merge the feature branch:

```powershell
git merge zombie-attack
```

Because main has not diverged from the feature branch, Git can perform a fast-forward merge.

Verify:

```powershell
git log --oneline
git status
Get-Content zombiestory.md
```

Check which branches have been merged:

```powershell
git branch --merged
```

Delete the completed feature branch:

```powershell
git branch -d zombie-attack
```

Verify:

```powershell
git branch
```

Deleting a merged branch removes the branch reference, not the commits already integrated into main.

**Result:** Feature development is successfully integrated into the main branch.

---

## Section 8 — Install GitHub CLI and Create a Remote Repository

### 8.1 Install GitHub CLI

```powershell
winget install --id GitHub.cli --exact --source winget
```

Restart PowerShell.

Verify:

```powershell
gh --version
```

### 8.2 Authenticate With GitHub

```powershell
gh auth login
```

Select:

1. GitHub.com
2. HTTPS
3. Authenticate Git with GitHub credentials
4. Login using a web browser

Complete the authentication process.

Verify:

```powershell
gh auth status
```

If Git authentication needs to be configured separately:

```powershell
gh auth setup-git
```

Never share authentication tokens or one-time authorization codes.

### 8.3 Create a Remote Repository

```powershell
gh repo create gitgud --private
```

Replace `gitgud` with another repository name if necessary.

This creates an empty private repository on GitHub.

My repository:

```text
https://github.com/pizza-toast/gitgud
```

**Result:** GitHub authentication is configured and a remote repository is available.

---

## Section 9 — Protect Sensitive Files With .gitignore

Some files should never be committed to version control.

Examples include:

- Passwords
- API keys
- Authentication tokens
- Environment variables
- Private configuration files

Create a demonstration environment file containing a fake password:

```powershell
Set-Content -Path .env -Value "PASSWORD=Password123"
```

This is intentionally fake demonstration data.

Inspect Git status:

```powershell
git status
```

Create a `.gitignore` file:

```powershell
Set-Content -Path .gitignore -Value ".env" -Encoding ascii
```

Verify that Git ignores the environment file:

```powershell
git check-ignore -v .env
git status --ignored
```

Stage only the ignore configuration:

```powershell
git add .gitignore
git diff --staged
git commit -m "Add gitignore to protect environment files"
```

Verify tracked files:

```powershell
git ls-files
```

Check whether `.env` appears in the current repository history:

```powershell
git log --all --oneline -- .env
```

The final command should return no commits.

> Important: Adding a file to `.gitignore` does not remove it from existing commit history. If a real credential has already been committed, revoke or rotate it immediately.

**Result:** Sensitive environment files are excluded from version control.

---

## Section 10 — Connect the Local and Remote Repositories

Return to the local repository if necessary:

```powershell
Set-Location "$HOME\Projects\Git\gitgud"
```

Connect the remote repository.

Replace `YOUR_USERNAME` with your GitHub username:

```powershell
git remote add origin https://github.com/YOUR_USERNAME/gitgud.git
```

Verify the remote configuration:

```powershell
git remote -v
```

Push the main branch:

```powershell
git push -u origin main
```

The `-u` argument configures the upstream tracking branch.

Future pushes can use:

```powershell
git push
```

Verify:

```powershell
git branch -vv
git status
gh repo view --web
```

**Result:** The local repository is successfully connected and synchronized with GitHub.

---

## Section 11 — Clone the Repository and Simulate Collaboration

### 11.1 Create a Secondary Workspace

Navigate to the parent directory:

```powershell
Set-Location "$HOME\Projects\Git"

New-Item -ItemType Directory -Name "test-gitgud"

Set-Location .\test-gitgud
```

Clone the repository:

```powershell
git clone https://github.com/YOUR_USERNAME/gitgud.git

Set-Location .\gitgud
```

Verify:

```powershell
Get-ChildItem -Force
git log --oneline
git status
```

The cloned repository contains the tracked project files and commit history.

The ignored `.env` file is not included.

### 11.2 Make Changes in the Primary Workspace

```powershell
Set-Location "$HOME\Projects\Git\gitgud"

code --wait zombiestory.md
```

Append:

```text
Now Chuck reached into his beard and pulled out another cup of coffee.
```

Commit and push:

```powershell
git diff
git add zombiestory.md
git commit -m "Continue zombie story"
git push
```

### 11.3 Make a Change Directly on GitHub

Open the repository:

```powershell
gh repo view --web
```

Open `zombiestory.md` on GitHub.

Click the edit button and append:

```text
He sipped the coffee. It gave him zombie fighting powers.
```

Commit the change directly to main for this exercise.

Return to PowerShell:

```powershell
git pull
Get-Content zombiestory.md
git status
```

### 11.4 Synchronize the Secondary Workspace

```powershell
Set-Location "$HOME\Projects\Git\test-gitgud\gitgud"

git switch main
git pull
git status
```

Both workspaces should now contain the same committed project content.

**Result:** Multiple development environments can independently contribute to and synchronize with a shared repository.

---

## Section 12 — GitHub Issues and AI-Assisted Development

GitHub Issues allow developers to organize tasks, track bugs, and request new features.

### 12.1 Create Development Issues

```powershell
gh issue create --title "Add a line" --body "Add one more line to our scary story in zombiestory.md."
```

```powershell
gh issue create --title "Japanese" --body "Translate zombiestory.md into Japanese in another file."
```

Verify:

```powershell
gh issue list
```

The original project created:

| Issue | Description |
|---|---|
| #1 | Add another line to the zombie story |
| #2 | Translate the zombie story into Japanese |

### 12.2 Configure the AI Agent Workspace

```powershell
Set-Location "$HOME\Projects\Git\test-gitgud\gitgud"

git switch main
git pull
```

Check whether GitHub Copilot CLI is available:

```powershell
Get-Command copilot -ErrorAction SilentlyContinue
```

If it is unavailable, follow the official GitHub Copilot CLI installation instructions linked in the References section.

Launch Copilot:

```powershell
copilot
```

Complete any required authentication and workspace trust prompts.

### 12.3 Assign Issue #1 to Copilot

Provide the following prompt:

```text
Work on GitHub issue #1.

Read the issue using GitHub CLI, complete the work on a
new branch, commit the changes, and push the branch
to GitHub.

Do not merge into main or create a pull request yet.
```

In my implementation, Copilot created:

```text
issue-1-add-line
```

It added the following sentence:

```text
With a fierce grin, he charged into the horde and saved the night.
```

Exit Copilot:

```text
/exit
```

### 12.4 Inspect the Agent's Work

Return to the primary workspace:

```powershell
Set-Location "$HOME\Projects\Git\gitgud"

git fetch
git branch -a
```

Switch to the agent's branch using its actual name:

```powershell
git switch issue-1-add-line
```

Inspect the changes:

```powershell
git log --oneline -3
Get-Content zombiestory.md
git diff main issue-1-add-line
git status
```

Return to main:

```powershell
git switch main
```

**Result:** An AI coding agent completes a tracked development task without directly modifying the main branch.

---

## Section 13 — Create, Review, and Merge Pull Requests

A pull request proposes integrating changes from one branch into another.

Pull requests provide an opportunity to review code before merging it.

### 13.1 Create a Pull Request

Return to the agent workspace:

```powershell
Set-Location "$HOME\Projects\Git\test-gitgud\gitgud"

copilot
```

Provide the following prompt:

```text
Create a pull request from issue-1-add-line into main
using GitHub CLI.

Title it "Add a line to the zombie story".

Include "Closes #1" in the description.

Do not merge the pull request.
```

Exit Copilot after it finishes.

Inspect the pull request:

```powershell
gh pr list
gh pr view 3
gh pr diff 3
gh pr view 3 --web
```

Replace `3` with the actual pull request number if necessary.

The `Closes #1` keyword automatically closes issue #1 when the pull request is merged into the default branch.

### 13.2 Check Out the Pull Request Locally

```powershell
Set-Location "$HOME\Projects\Git\gitgud"

gh pr checkout 3
git log --oneline -3
Get-Content zombiestory.md
git switch main
```

This allows the proposed changes to be inspected before merging.

### 13.3 Merge Through the GitHub Website

Open the pull request:

```powershell
gh pr view 3 --web
```

On GitHub:

1. Review the proposed changes.
2. Select Merge pull request.
3. Confirm the merge.
4. Optionally delete the completed remote branch.

Return to PowerShell:

```powershell
git pull
git log --oneline --graph -5
gh issue list
git status
```

Issue #1 should now be closed.

### 13.4 Assign the Japanese Translation Task

Synchronize the agent workspace:

```powershell
Set-Location "$HOME\Projects\Git\test-gitgud\gitgud"

git switch main
git pull
copilot
```

Provide the following prompt:

```text
Work on GitHub issue #2 on a new branch.

Translate the entire zombiestory.md into Japanese in a
separate UTF-8 file named zombiestory-ja.md.

Preserve the original English file.

Commit and push the changes, then create a pull request
into main with "Closes #2" in the description.

Do not merge it.
```

Exit Copilot when the task is complete.

### 13.5 Review the Japanese Translation

```powershell
Set-Location "$HOME\Projects\Git\gitgud"

gh pr list
gh pr view 4
gh pr diff 4
gh pr checkout 4
```

Inspect the Japanese file:

```powershell
Get-Content zombiestory-ja.md -Encoding UTF8
```

Verify that the original English file remains intact:

```powershell
Get-Content zombiestory.md
```

### 13.6 Merge Using GitHub CLI

```powershell
git switch main
gh pr merge 4 --merge
git pull
```

Verify:

```powershell
Get-ChildItem
git log --oneline --graph -6
gh issue list
git status
```

Both issues should now be closed.

### Collaborative Development Workflow

```mermaid
flowchart TD
    A["Create GitHub Issue"] --> B["Create Feature Branch"]
    B --> C["Implement Changes"]
    C --> D["Stage and Commit"]
    D --> E["Push Branch"]
    E --> F["Create Pull Request"]
    F --> G["Review Changes"]
    G --> H{"Approved?"}
    H -->|No| C
    H -->|Yes| I["Merge Into Main"]
    I --> J["Close Issue"]
    J --> K["Synchronize Workspaces"]
```

**Result:** Two development tasks are completed through separate branches and pull requests using both browser-based and CLI-based merging.

---

## Section 14 — Intentionally Create a Merge Conflict

A merge conflict occurs when Git cannot automatically reconcile competing changes.

For this exercise, both the human developer and the AI coding agent modify the same file independently.

### 14.1 Create a Website Development Issue

```powershell
Set-Location "$HOME\Projects\Git\test-gitgud\gitgud"

git switch main
git pull
```

Create the issue:

```powershell
gh issue create --title "Improve zombie website" --body "Redesign index.html into a proper zombie-themed website that displays our zombie story."
```

Launch Copilot:

```powershell
copilot
```

Provide the following prompt:

```text
Work on GitHub issue #5 on a new branch.

Completely rewrite index.html into a visually appealing
zombie-themed HTML website displaying our zombie story.

Replace the existing content, use embedded CSS,
and preserve all other files.

Commit and push the changes, then create a pull request
into main with "Closes #5" in the description.

Do not merge it.
```

Exit Copilot after it finishes.

### 14.2 Create a Conflicting Change

Return to the primary workspace:

```powershell
Set-Location "$HOME\Projects\Git\gitgud"

git switch main
code --wait index.html
```

Replace the entire contents of `index.html` with:

```text
The best zombie website ever.
```

Save the file.

Commit and push the change directly to main:

```powershell
git diff
git add index.html
git commit -m "Update zombie website"
git push
```

### 14.3 Attempt to Merge the Pull Request

```powershell
git fetch
git branch -a
gh pr list
```

Inspect the proposed website:

```powershell
gh pr checkout 6
Start-Process .\index.html
```

Return to main:

```powershell
git switch main
```

Attempt to merge:

```powershell
gh pr merge 6 --merge
```

Expected result:

```text
GraphQL: Pull Request has merge conflicts (mergePullRequest)
```

This error is intentional.

Both branches modified overlapping content in `index.html`, so GitHub requires manual conflict resolution.

```mermaid
flowchart TD
    A["Common Starting Commit"] --> B["AI Development Branch"]
    A --> C["Main Branch"]

    B --> D["Complete Website Redesign"]
    C --> E["Replace Website With One Line"]

    D --> F["Attempt Merge"]
    E --> F

    F --> G["Merge Conflict"]
    G --> H["Manual Resolution Required"]
```

**Result:** A real merge conflict is successfully reproduced in a controlled environment.

---

## Section 15 — Resolve the Merge Conflict

Open the pull request:

```powershell
gh pr view 6 --web
```

On GitHub:

1. Locate the merge conflict warning.
2. Select Resolve conflicts.
3. Inspect the conflicting changes.
4. Accept both changes, or manually preserve both sections.
5. Remove all conflict markers.
6. Select Mark as resolved.
7. Select Commit merge.
8. Select Merge pull request.
9. Confirm the merge.

Git conflict markers generally resemble:

```text
<<<<<<< feature-branch
Feature branch content
=======
Main branch content
>>>>>>> main
```

These markers must not remain in the resolved file.

For this exercise, both changes were preserved.

The resulting file contained the redesigned website and the manually added sentence.

In a production environment, the sentence should be placed inside a valid HTML element within the document body. For this exercise, it was intentionally retained after the closing HTML tag to follow the tutorial's conflict-resolution demonstration.

### Verify the Resolution

```powershell
git pull
git log --oneline --graph -8
gh pr view 6 --json state,mergeable
gh issue list
git status
```

Inspect the website:

```powershell
Get-Content index.html -Encoding UTF8 -Tail 12

Start-Process .\index.html
```

The pull request should report:

```json
{
  "state": "MERGED"
}
```

The mergeable field may report UNKNOWN after the pull request has already been merged.

**Result:** Competing changes are manually reconciled and successfully integrated into main.

---

## Section 16 — Revert a Merged Pull Request

The final exercise demonstrates how to undo an integrated change while preserving repository history.

### 16.1 Create a Revert Pull Request

Open the merged website pull request:

```powershell
gh pr view 6 --web
```

On GitHub:

1. Locate the merged pull request confirmation.
2. Select Revert.
3. Create the generated revert pull request.
4. Review the proposed reversal.
5. Merge the pull request.
6. Confirm the merge.

In my implementation, GitHub created pull request #7.

### 16.2 Synchronize and Verify

```powershell
git pull
git log --oneline --graph -10
Get-Content index.html -Encoding UTF8
gh pr list --state merged
gh issue list
git status
git rev-list --count HEAD
```

The website should return to:

```text
The best zombie website ever.
```

The English and Japanese zombie stories should remain unaffected.

### Understanding Reversion

```mermaid
flowchart LR
    A["Original Website"] --> B["Redesigned Website"]
    B --> C["Revert Commit"]
    C --> D["Original Website Restored"]
```

Reverting creates new commits that reverse previous changes.

Unlike resetting a branch backward, reverting preserves the existing commit history.

This makes reverting particularly useful for shared repositories.

**Result:** A previously merged feature is successfully reversed without destroying development history.

---

## Final Workspace Synchronization

Because the project uses two independent local repositories, both workspaces must be updated separately.

Updating one workspace does not automatically update the other.

Synchronize the primary workspace:

```powershell
Set-Location "$HOME\Projects\Git\gitgud"

git switch main
git pull
git status
git rev-list --count HEAD
git log --oneline -1
```

Synchronize the secondary workspace:

```powershell
Set-Location "$HOME\Projects\Git\test-gitgud\gitgud"

git switch main
git pull
git status
git rev-list --count HEAD
git log --oneline -1
```

Both workspaces should report the same latest main commit.

Return to the primary workspace:

```powershell
Set-Location "$HOME\Projects\Git\gitgud"
```

---

## Final Project Results

All 16 practical sections were successfully completed.

The following results were recorded immediately after completing the tutorial and before adding this README.

| Metric | Result |
|---|---|
| Tutorial sections completed | 16 / 16 |
| Completion percentage | 100% |
| Total commits | 17 |
| Completed GitHub issues | 3 |
| Merged pull requests | 4 |
| Open issues | 0 |
| Local development workspaces | 2 |
| Merge conflicts reproduced | 1 |
| Merge conflicts resolved | 1 |
| Merged pull requests reverted | 1 |
| Primary working tree | Clean |
| Secondary working tree | Clean |
| Remote synchronization | Verified |
| Final tutorial commit | `d94e843` |

### Completed Pull Requests

| Pull Request | Description | Result |
|---|---|---|
| #3 | Add a line to the zombie story | Merged |
| #4 | Add Japanese zombie story translation | Merged |
| #6 | Redesign zombie story website | Merged |
| #7 | Revert website redesign | Merged |

### Significant Commits

| Commit | Description |
|---|---|
| `de001b4` | Initial project commit |
| `cb61861` | First file modifications |
| `07f6c65` | Intentional unwanted change |
| `ccf619a` | New zombie story development |
| `8dc70ab` | Add environment file protection |
| `21efec5` | Continue zombie story |
| `1844c3b` | GitHub browser-based modification |
| `91cbcab` | AI-assisted story development |
| `716badc` | Merge pull request #3 |
| `4938f10` | Japanese story translation |
| `af5f2b7` | Merge pull request #4 |
| `25b6a6e` | Website redesign |
| `0277d15` | Intentional conflicting website change |
| `197d900` | Merge conflict resolution |
| `20e996a` | Merge pull request #6 |
| `a81d25f` | Revert website redesign |
| `d94e843` | Merge revert pull request #7 |

These hashes belong to my original implementation.

---

## View the Completed Website

The redesigned website was intentionally reverted during the final exercise.

However, the website remains accessible through Git's commit history.

To view the redesigned version of my original project:

```powershell
Set-Location "$HOME\Projects\Git\gitgud"

git status
git switch --detach 20e996a
Start-Process .\index.html
```

If you are reproducing this project independently, replace `20e996a` with your own website merge commit.

Make sure your working tree is clean before switching commits.

When finished, return to the latest version:

```powershell
git switch main
git status
```

The website source can also be inspected directly:

[View Historical Website Source](https://github.com/pizza-toast/gitgud/blob/20e996a/index.html)

---

## Troubleshooting

### Git Is Not Recognized

Example error:

```text
git : The term 'git' is not recognized
```

Possible causes:

- Git is not installed.
- PowerShell was not restarted after installation.
- Git is missing from the system PATH.

Verify:

```powershell
Get-Command git -ErrorAction SilentlyContinue
git --version
```

Restart PowerShell or reinstall Git if necessary.

### GitHub CLI Is Not Recognized

```text
gh : The term 'gh' is not recognized
```

Restart PowerShell after installation.

Verify:

```powershell
Get-Command gh -ErrorAction SilentlyContinue
gh --version
```

### Not a Git Repository

Example error:

```text
fatal: not a git repository (or any of the parent directories): .git
```

This means the current directory is not inside a Git repository.

A common example is opening PowerShell in:

```text
C:\WINDOWS\system32
```

Navigate to the project:

```powershell
Set-Location "$HOME\Projects\Git\gitgud"
```

Verify:

```powershell
Get-Location
git status
```

### GitHub Authentication Issues

Verify authentication:

```powershell
gh auth status
```

If necessary:

```powershell
gh auth login
gh auth setup-git
```

### No Newline at End of File

Git may display:

```text
\ No newline at end of file
```

This is an informational message, not an error.

It indicates that the file does not end with a newline character.

Do not copy this message into the source file.

### Staged Changes Do Not Match Current File Contents

Git's staging area represents a snapshot of the file when `git add` was executed.

If a file is modified after staging, stage it again:

```powershell
git add .
git diff --staged
git status
```

### Detached HEAD State

A detached HEAD occurs when checking out a specific commit instead of a branch.

To return to the main branch:

```powershell
git switch main
```

### Japanese Text or Special Characters Display Incorrectly

Windows PowerShell 5.1 may interpret UTF-8 files without a byte-order mark using a different encoding.

Read the file explicitly as UTF-8:

```powershell
Get-Content zombiestory-ja.md -Encoding UTF8
```

For HTML:

```powershell
Get-Content index.html -Encoding UTF8
```

Incorrect terminal rendering does not necessarily mean the underlying file is corrupted.

### Remote Branches Still Appear After Deletion

Git may retain stale remote-tracking references.

Refresh and prune them:

```powershell
git fetch --prune
git branch -a
```

This does not automatically delete local branches.

### Local Workspace Is Behind GitHub

```powershell
git switch main
git pull
git status
```

If multiple local clones exist, run these commands in each workspace separately.

### GitHub Pull Request Cannot Be Merged

Inspect the pull request:

```powershell
gh pr view PULL_REQUEST_NUMBER
```

If a merge conflict exists, resolve it before attempting another merge.

Do not force-push or reset shared history simply to bypass a conflict.

---

## Security Practices

The following security practices were incorporated into this project:

- Used a private GitHub repository during development.
- Used a GitHub no-reply email address for commit metadata.
- Authenticated using GitHub CLI's browser-based authentication.
- Excluded `.env` files from version control.
- Used fake credentials for security demonstrations.
- Verified tracked files before pushing.
- Reviewed staged changes before committing.
- Reviewed AI-generated changes before merging.
- Preserved commit history through revert operations.
- Avoided unnecessary force-push operations.

A private repository is not a substitute for proper secret management.

Real credentials should never be committed to a repository, regardless of its visibility.

---

## Git Command Reference

### Repository Management

| Command | Purpose |
|---|---|
| `git init` | Initialize a repository |
| `git clone URL` | Clone an existing repository |
| `git status` | Inspect repository status |
| `git config --global --list` | View global Git configuration |
| `git remote -v` | Inspect configured remotes |
| `git remote add origin URL` | Add a remote repository |

### Tracking Changes

| Command | Purpose |
|---|---|
| `git add FILE` | Stage a specific file |
| `git add .` | Stage changes in the current directory |
| `git diff` | Inspect unstaged changes |
| `git diff --staged` | Inspect staged changes |
| `git commit -m "MESSAGE"` | Create a commit |
| `git restore FILE` | Restore a working-directory file |
| `git ls-files` | List tracked files |

### Commit History

| Command | Purpose |
|---|---|
| `git log` | Display detailed commit history |
| `git log --oneline` | Display condensed history |
| `git log --oneline --graph --all` | Display branch history graph |
| `git switch --detach HASH` | Inspect a historical commit |
| `git rev-parse HEAD` | Display the current commit hash |
| `git rev-list --count HEAD` | Count reachable commits |

### Branch Management

| Command | Purpose |
|---|---|
| `git branch` | List local branches |
| `git branch -a` | List local and remote-tracking branches |
| `git branch NAME` | Create a branch |
| `git switch NAME` | Switch branches |
| `git switch -c NAME` | Create and switch to a branch |
| `git merge NAME` | Merge a branch |
| `git branch --merged` | List merged branches |
| `git branch -d NAME` | Safely delete a merged branch |

### Remote Synchronization

| Command | Purpose |
|---|---|
| `git push -u origin main` | Push and configure upstream |
| `git push` | Upload local commits |
| `git fetch` | Download remote references |
| `git pull` | Fetch and integrate remote changes |
| `git fetch --prune` | Remove stale remote-tracking references |

### GitHub CLI

| Command | Purpose |
|---|---|
| `gh auth login` | Authenticate with GitHub |
| `gh auth status` | Verify authentication |
| `gh repo create` | Create a GitHub repository |
| `gh repo view --web` | Open a repository in the browser |
| `gh issue create` | Create an issue |
| `gh issue list` | List open issues |
| `gh pr create` | Create a pull request |
| `gh pr list` | List open pull requests |
| `gh pr view NUMBER` | Inspect a pull request |
| `gh pr diff NUMBER` | Inspect proposed changes |
| `gh pr checkout NUMBER` | Check out a pull request |
| `gh pr merge NUMBER --merge` | Merge a pull request |
| `gh pr list --state merged` | List merged pull requests |

---

## Skills Demonstrated

This project demonstrates practical experience in the following areas:

### Version Control

- Distributed version control fundamentals
- Repository initialization and configuration
- Commit lifecycle management
- Branching and merging
- Historical commit inspection
- Change tracking and restoration
- Merge conflict resolution
- Non-destructive change reversal

### Software Development Workflows

- Feature-based development
- Issue-driven development
- Pull request management
- Code review
- Collaborative development
- Remote repository synchronization
- Development environment management

### Command-Line Administration

- Windows PowerShell
- Git command-line interface
- GitHub command-line interface
- Windows Package Manager
- File and directory management
- Command-line troubleshooting

### AI-Assisted Development

- GitHub Copilot CLI integration
- Assigning structured development tasks to an AI agent
- Reviewing AI-generated code
- Isolating AI development within feature branches
- Maintaining human oversight of merge decisions

### Security and Documentation

- Environment file exclusion
- Credential exposure prevention
- GitHub authentication
- Technical documentation
- Reproducible development procedures

---

## Lessons Learned

Completing this project provided practical experience with how version control is used throughout the software development lifecycle.

One of the most important lessons was understanding that Git and GitHub are not the same technology.

Git manages local version history, while GitHub provides remote repository hosting and collaborative development features.

Using two independent workspaces demonstrated why developers must regularly synchronize their repositories and why branches are important when multiple contributors are working on the same project.

The merge conflict exercise demonstrated that conflicts are a normal part of collaborative development rather than an indication that the repository is broken.

The revert exercise demonstrated that mistakes can be reversed without deleting historical commits.

Finally, integrating GitHub Copilot demonstrated how AI-assisted development can fit into an established software engineering workflow while maintaining human review and control.

---

## Future Applications

The knowledge gained from this project can be applied to:

- Cloud infrastructure projects
- Software engineering projects
- Infrastructure as Code
- PowerShell automation
- System administration
- AI-assisted software development
- DevOps workflows
- Technical portfolio development
- Collaborative open-source projects

This repository serves as a practical foundation for more advanced development and infrastructure projects.

---

## References and Credits

### Primary Tutorial

This project was inspired by NetworkChuck's Git and GitHub tutorial.

- Creator: NetworkChuck
- Tutorial: https://www.youtube.com/watch?v=c5TSRxrDEK8

The original tutorial provided the learning sequence and conceptual demonstrations.

I completed the exercises independently in a Windows 11 environment, with ChatGPT providing step-by-step guidance, Windows-specific command adaptations, troubleshooting, and verification.

GitHub Copilot was used for selected development tasks, including story expansion, Japanese translation, and website generation.

### Tutorial Timeline

| Section | Video Timestamp |
|---|---|
| Git installation and configuration | 03:08 |
| First commit | 04:56 |
| Inspecting differences | 06:53 |
| Restoring files | 08:56 |
| Historical commits | 09:57 |
| Branch management | 11:14 |
| Merging branches | 13:56 |
| GitHub CLI | 15:14 |
| Gitignore | 17:19 |
| Remote repositories | 18:03 |
| Cloning and synchronization | 19:27 |
| Issues and AI agents | 22:08 |
| Pull requests | 27:13 |
| Creating a merge conflict | 31:01 |
| Resolving merge conflicts | 32:42 |
| Reverting pull requests | 34:41 |

### Official Documentation

- [Git Documentation](https://git-scm.com/doc)
- [Git for Windows](https://gitforwindows.org/)
- [GitHub Documentation](https://docs.github.com/)
- [GitHub CLI Documentation](https://cli.github.com/manual/)
- [GitHub Copilot Documentation](https://docs.github.com/en/copilot)
- [Visual Studio Code Documentation](https://code.visualstudio.com/docs)
- [Microsoft PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/)
- [Windows Package Manager Documentation](https://learn.microsoft.com/en-us/windows/package-manager/)

---

## Author

**Salvatore S. Mannino**

Bachelor of Science — Computer Science

GitHub: [pizza-toast](https://github.com/pizza-toast)

Project focus: Version control, collaborative software development, command-line administration, and AI-assisted development workflows.

---

**Project Status: Completed**

All 16 practical tutorial sections were successfully executed and verified on Windows 11.
