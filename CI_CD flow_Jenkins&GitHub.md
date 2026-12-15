# PAIMANA — Git, GitHub & Jenkins Command Reference

One reference for creating, linking, pushing and pulling repositories, working with branches, connecting over HTTPS / SSH / GitHub CLI, running Playwright projects in Jenkins, and fixing every issue met along the way. Sections are named after the job you want to do.

The whole reference follows one rule: **every command that changes something is preceded by a command that checks something.** Most sections follow the same four steps: **Verify → Read → Act → Confirm**.

**How to read the commands**

| | Meaning |
|---|---|
| **PowerShell** block first, then **Command Prompt** block | The same steps for each window. Prompt `PS D:\...>` = PowerShell, `D:\...>` = Command Prompt |
| `#` / `REM` lines | Comments. The window ignores them, so every block can be pasted as-is |
| 🔴 / 🟢 | 🔴 **Mandatory** step / 🟢 **Optional** step or check |
| `<file>`, `<url>`, `<branch>` | Placeholders: replace them, brackets included, before running the line |

**Example values used**

| Item | General examples | This project (real log) |
|---|---|---|
| Local project folder | `C:\Projects\PlaywrightBasic1` | `D:\Projects\paimanaUAT_launchBrowsers`, `D:\Projects\paimanaUAT_login` |
| GitHub repository | `https://github.com/ShivamPandit1213/PlaywrightBasic1.git` | `https://github.com/ShivamPandit1213/Playwright_7Dec2026.git` |
| Branches | `main` | `master` (GitHub default), `main`, `launchbrowser`, `login` |

---

## Contents


- [1. The Rule](#1-the-rule)
- [2. Safe Diagnostic Commands](#2-safe-diagnostic-commands)
- [3. General Flow](#3-general-flow)
  - [Daily Workflow](#daily-workflow)
  - [Flow A: Add a branch](#flow-a-add-a-branch)
  - [Flow B: Rename a branch](#flow-b-rename-a-branch)
  - [Flow C: Switch branch](#flow-c-switch-branch)
  - [Flow D: Update a branch](#flow-d-update-a-branch)
  - [Flow E: Delete a branch](#flow-e-delete-a-branch)
  - [Flow F: Switch between HTTPS, SSH and GitHub CLI](#flow-f-switch-between-https-ssh-and-github-cli)
- [4. One-Time Setup](#4-one-time-setup)
  - [Check that Git is installed](#check-that-git-is-installed)
  - [Set your identity and defaults](#set-your-identity-and-defaults)
  - [Sign in to GitHub](#sign-in-to-github)
  - [Optional: GitHub CLI (gh)](#optional-github-cli-gh)
- [5. Create a Repository](#5-create-a-repository)
  - [Method A: create on GitHub in the browser, then link from the command line](#method-a-create-on-github-in-the-browser-then-link-from-the-command-line)
  - [Method B: create the GitHub repository from CMD with gh](#method-b-create-the-github-repository-from-cmd-with-gh)
  - [Add a .gitignore before the first commit](#add-a-gitignore-before-the-first-commit)
- [6. Clone an Existing Repository](#6-clone-an-existing-repository)
- [7. Verify the Repository Is Connected or Linked](#7-verify-the-repository-is-connected-or-linked)
  - [After a push: did it really land?](#after-a-push-did-it-really-land)
  - [More checks before a commit or push](#more-checks-before-a-commit-or-push)
- [8. Add, Change or Remove a Remote](#8-add-change-or-remove-a-remote)
  - [Pointing a project at a different GitHub repository](#pointing-a-project-at-a-different-github-repository)
- [9. Connect to GitHub: HTTPS, SSH and GitHub CLI](#9-connect-to-github-https-ssh-and-github-cli)
  - [Where each part of the address comes from](#where-each-part-of-the-address-comes-from)
  - [When to use HTTPS](#when-to-use-https)
  - [When to use SSH](#when-to-use-ssh)
  - [When to use GitHub CLI](#when-to-use-github-cli)
  - [Switch between HTTPS, SSH and GitHub CLI](#switch-between-https-ssh-and-github-cli)
  - [How to push from now on](#how-to-push-from-now-on)
- [10. Check Status and Changes](#10-check-status-and-changes)
- [11. Stage and Commit](#11-stage-and-commit)
  - [Staging a single file — why quote the filename](#staging-a-single-file--why-quote-the-filename)
- [12. Push to GitHub](#12-push-to-github)
  - [Push commands and options](#push-commands-and-options)
  - [Push safety](#push-safety)
  - [If the first push fails after the typo is fixed](#if-the-first-push-fails-after-the-typo-is-fixed)
- [13. Pull from GitHub](#13-pull-from-github)
  - [Pull refused because of uncommitted changes](#pull-refused-because-of-uncommitted-changes)
- [14. Fix a Rejected Push](#14-fix-a-rejected-push)
- [15. Resolve Merge Conflicts](#15-resolve-merge-conflicts)
  - [Conflict: same file on both sides with different content](#conflict-same-file-on-both-sides-with-different-content)
  - [Other scenarios](#other-scenarios)
- [16. Work with Branches](#16-work-with-branches)
  - [.gitignore differs per branch](#gitignore-differs-per-branch)
  - [Renaming master to main and pushing it as a new branch](#renaming-master-to-main-and-pushing-it-as-a-new-branch)
  - [Checking how many branches the GitHub repo has](#checking-how-many-branches-the-github-repo-has)
- [17. Undo Changes and Commits](#17-undo-changes-and-commits)
  - [Undo uncommitted changes](#undo-uncommitted-changes)
  - [Undo a commit](#undo-a-commit)
- [18. Recover Lost Work](#18-recover-lost-work)
- [19. Delete or Restore Files](#19-delete-or-restore-files)
- [20. Ignore and Untrack Files](#20-ignore-and-untrack-files)
- [21. Fix a Project Inside a Parent Repository](#21-fix-a-project-inside-a-parent-repository)
  - [Prevent it permanently](#prevent-it-permanently)
  - [Delete a GitHub repository](#delete-a-github-repository)
  - [Repository has wrong content baked into its history](#repository-has-wrong-content-baked-into-its-history)
  - [Real example: isolating one project from a shared parent folder](#real-example-isolating-one-project-from-a-shared-parent-folder)
- [22. Keep Two Clones in Sync](#22-keep-two-clones-in-sync)
- [23. Network and Connection Problems](#23-network-and-connection-problems)
  - [Sign-in problems](#sign-in-problems)
- [24. Create Files of Different Types](#24-create-files-of-different-types)
  - [Which command creates which file](#which-command-creates-which-file)
  - [Create files step by step (Command Prompt)](#create-files-step-by-step-command-prompt)
  - [Notepad adds .txt by mistake](#notepad-adds-txt-by-mistake)
  - [Copy a file in the same folder](#copy-a-file-in-the-same-folder)
  - [File names with spaces](#file-names-with-spaces)
- [25. Jenkins](#25-jenkins)
  - [Start Jenkins with JDK 21](#start-jenkins-with-jdk-21)
  - [Fixing Jenkinsfile.txt → Jenkinsfile](#fixing-jenkinsfiletxt--jenkinsfile)
- [26. Command Options Explained (-u, -m, --force, …)](#26-command-options-explained--u--m---force-)
  - [Easily confused options](#easily-confused-options)
  - [Git options used in this file](#git-options-used-in-this-file)
  - [SSH options](#ssh-options)
  - [Command Prompt options (/) vs PowerShell options (-)](#command-prompt-options--vs-powershell-options--)
  - [Playwright options (npx playwright test)](#playwright-options-npx-playwright-test)
- [27. Troubleshooting Index](#27-troubleshooting-index)
  - [Linking and remotes](#linking-and-remotes)
  - [Network, SSH and sign-in](#network-ssh-and-sign-in)
  - [Branches](#branches)
  - [Push and pull](#push-and-pull)
  - [Working folder and staging](#working-folder-and-staging)
  - [Conflicts and history](#conflicts-and-history)
  - [Playwright and CI (paimanaUAT_launchBrowsers)](#playwright-and-ci-paimanauat_launchbrowsers)
- [28. Commands That Need a Check First](#28-commands-that-need-a-check-first)
- [29. Detailed Fixes: paimanaUAT_launchBrowsers](#29-detailed-fixes-paimanauat_launchbrowsers)
  - [Before you start: go to the project (mandatory)](#before-you-start-go-to-the-project-mandatory)
  - [Issues 1–3: page load and slow browsers](#issues-13-page-load-and-slow-browsers)
  - [Issue 4: fatal: no branch named 'main'](#issue-4-fatal-no-branch-named-main)
  - [Issue 5: upstream name doesn't match after a rename](#issue-5-upstream-name-doesnt-match-after-a-rename)
  - [Issues 6–7: SSH port 22 blocked → use port 443](#issues-67-ssh-port-22-blocked--use-port-443)
  - [Issue 8: LF will be replaced by CRLF](#issue-8-lf-will-be-replaced-by-crlf)
  - [Issue 9: Bash commands don't work in PowerShell or Command Prompt](#issue-9-bash-commands-dont-work-in-powershell-or-command-prompt)
  - [Issue 10: commit a new file (already done)](#issue-10-commit-a-new-file-already-done)
  - [Issue 11: make CI run on launchbrowser (optional)](#issue-11-make-ci-run-on-launchbrowser-optional)
  - [Issue 12: find leftover names and unused code (optional)](#issue-12-find-leftover-names-and-unused-code-optional)
  - [Issue 13: Bad owner or permissions on .ssh\config](#issue-13-bad-owner-or-permissions-on-sshconfig)
  - [Issue 14: Connection reset on port 443 (SSH)](#issue-14-connection-reset-on-port-443-ssh)

---

## 1. The Rule

Before any command that writes, run the command that reads.

| Instead of assuming | Run this | Because |
|---|---|---|
| "I'm in the right repo" | `git rev-parse --show-toplevel` | You may be inside a parent repo you didn't know existed |
| "It's linked to my GitHub repo" | `git remote -v` | It may point at another project, or nothing |
| "Only my file is staged" | `git status` | `git add .` catches more than you think |
| "I'm up to date" | `git fetch` then `git log HEAD..origin/main` | Your view of the remote is a cached snapshot |
| "Nothing important is here" | `git clean -nd` | The dry run lists exactly what would be destroyed |
| "That commit is gone" | `git reflog` | It usually isn't, for about 30 days |

[⬆ Back to top](#contents)

---

## 2. Safe Diagnostic Commands

None of these change anything, so they are always safe to run.

| Command | Answers the question |
|---|---|
| `git rev-parse --show-toplevel` | Which repository am I actually in? |
| `git remote -v` | Which GitHub repository does it push to? |
| `git branch -vv` | Which branch am I on, and which remote branch does it track? |
| `git status` | What is staged, unstaged and untracked, and am I ahead or behind? |
| `git log --oneline -5` | What are the last five commits? |
| `git fetch origin` | Refresh my snapshot of GitHub (changes no files) |
| `git log --oneline HEAD..origin/main` | What does GitHub have that I don't? |
| `git log --oneline origin/main..HEAD` | What do I have that GitHub doesn't? |

The last two are the pair that explains every push rejection and every "diverged" message. Run both before reacting to either.

> **`git fetch` is not `git pull`.** Fetch updates your snapshot of GitHub and touches none of your files. Pull fetches *and* merges. When diagnosing, always fetch.

[⬆ Back to top](#contents)

---

## 3. General Flow

Every job in this guide fits into one flow. Find where you are, then jump to the matching flow or section. For a normal working day, start with the [Daily Workflow](#daily-workflow).

```text
 One-time setup (Section 4)
        │
        ▼
 Get a repository ── new project ──► Create (Section 5)
        │          └─ exists on GitHub ─► Clone (Section 6)
        ▼
 Verify the link (Section 7) ── wrong / missing ──► Add or change remote (Section 8)
        │                                          or switch HTTPS / SSH / GitHub CLI (Flow F)
        ▼
 Pick the branch to work on ── new work ──► Add a branch (Flow A)
        │                      ├─ other branch ─► Switch branch (Flow C)
        │                      └─ wrong name ──► Rename branch (Flow B)
        ▼
 Bring it up to date (Flow D / Section 13)
        │
        ▼
 Edit files ─► Check (Section 10) ─► Stage and commit (Section 11)
        │
        ▼
 Push (Section 12) ── rejected ──► Fix (Section 14) ── conflict ──► Resolve (Section 15)
        │
        ▼
 Confirm: git status = "up to date with 'origin/<branch>'"
        │
        ▼
 Branch finished and merged ──► Delete it (Flow E)
```

Every normal working day repeats the middle part (update → edit → commit → push): that is the [Daily Workflow](#daily-workflow).

Every flow gives the commands twice: first for **PowerShell** (comments start with `#`), then for **Command Prompt** (comments start with `REM`). Both kinds of comment line are ignored by the window, so every block can be pasted as-is. Each step is marked 🔴 **mandatory** or 🟢 **optional** (a check). Words in angle brackets, such as `<file>`, are placeholders: replace them, brackets included, before running the line (in CMD, `<` and `>` would otherwise be read as file redirection).

The `git`, `ssh` and `gh` lines are the same in both windows. Only these differ:

| Command Prompt | PowerShell |
|---|---|
| `REM comment` | `# comment` |
| `cd /d C:\Projects\PlaywrightBasic1` | `cd C:\Projects\PlaywrightBasic1` |
| `%USERPROFILE%\.ssh\...` | `$HOME\.ssh\...` |
| `type file \| clip` | `Get-Content file \| Set-Clipboard` |
| `ssh-keygen ... -N ""` | `ssh-keygen ... -N '""'` |

### Daily Workflow

The routine for every working day, once the repository is set up and linked. Replace `C:\Projects\PlaywrightBasic1` with your project folder.

**Start of the day: get the latest from GitHub**

**PowerShell** (`PS D:\...>`):

```powershell
# 🔴 1. Go to the project folder (PowerShell switches the drive by itself)
cd C:\Projects\PlaywrightBasic1
# 🔴 2. Check: nothing uncommitted left from yesterday (commit or stash it first)
git status
# 🟢 3. Refresh the snapshot of GitHub (changes no files; needed for step 4)
git fetch origin
# 🟢 4. Preview what GitHub has that you don't (on another branch: HEAD..origin/<branch>)
git log --oneline HEAD..origin/main
# 🔴 5. Download GitHub's new commits and merge them into your branch
git pull
```

**Command Prompt** (`D:\...>`):

```bat
REM 🔴 1. Go to the project folder (/d also switches the drive)
cd /d C:\Projects\PlaywrightBasic1
REM 🔴 2. Check: nothing uncommitted left from yesterday (commit or stash it first)
git status
REM 🟢 3. Refresh the snapshot of GitHub (changes no files; needed for step 4)
git fetch origin
REM 🟢 4. Preview what GitHub has that you don't (on another branch: HEAD..origin/<branch>)
git log --oneline HEAD..origin/main
REM 🔴 5. Download GitHub's new commits and merge them into your branch
git pull
```

**After making changes: review, commit and push**

**PowerShell** (`PS D:\...>`):

```powershell
# 🟢 1. See which files changed
git status
# 🟢 2. One line per changed file, with the number of changed lines
git diff --stat
# 🔴 3. Stage the file(s) to commit: replace <file> with the name ("git add ." = everything)
git add <file>
# 🟢 4. Check only the intended files are staged ("Changes to be committed")
git status
# 🔴 5. Save a local snapshot with a message
git commit -m "Describe what changed"
# 🔴 6. Upload the commit to the linked GitHub branch
git push
```

**Command Prompt** (`D:\...>`):

```bat
REM 🟢 1. See which files changed
git status
REM 🟢 2. One line per changed file, with the number of changed lines
git diff --stat
REM 🔴 3. Stage the file(s) to commit: replace <file> with the name ("git add ." = everything)
git add <file>
REM 🟢 4. Check only the intended files are staged ("Changes to be committed")
git status
REM 🔴 5. Save a local snapshot with a message
git commit -m "Describe what changed"
REM 🔴 6. Upload the commit to the linked GitHub branch
git push
```

**Confirm**

**PowerShell** (`PS D:\...>`):

```powershell
# 🟢 Should say "up to date with 'origin/<branch>'" and "nothing to commit, working tree clean"
git status
# 🟢 Your new commit is at the top
git log --oneline -3
```

**Command Prompt** (`D:\...>`):

```bat
REM 🟢 Should say "up to date with 'origin/<branch>'" and "nothing to commit, working tree clean"
git status
REM 🟢 Your new commit is at the top
git log --oneline -3
```

If `git push` fails: rejected → [Section 14](#14-fix-a-rejected-push); "upstream … does not match" → [Flow B](#flow-b-rename-a-branch); timed out → [Flow F](#flow-f-switch-between-https-ssh-and-github-cli).

### Flow A: Add a branch

**Mandatory:** a clean working folder (commit or stash first) and a linked remote (`git remote -v`).

**PowerShell** (`PS D:\...>`):

```powershell
# 🟢 1. Check: which branch am I on, and is anything uncommitted?
git branch --show-current
git status
# 🔴 2. Get GitHub's latest snapshot so the new branch starts from current code
git fetch origin
# 🔴 3. Create feature-login from GitHub's main and switch to it (-c = create).
#    Default branch is master? Use origin/master. This also links it to main for now
git switch -c feature-login origin/main
# 🔴 4. Push it and link it to its OWN GitHub branch (-u = set upstream; replaces the link from step 3)
git push -u origin feature-login
# 🟢 5. Confirm: shows [origin/feature-login] next to the branch
git branch -vv
```

**Command Prompt** (`D:\...>`):

```bat
REM 🟢 1. Check: which branch am I on, and is anything uncommitted?
git branch --show-current
REM Staged, unstaged and untracked files; ahead/behind GitHub
git status
REM 🔴 2. Get GitHub's latest snapshot so the new branch starts from current code
git fetch origin
REM 🔴 3. Create feature-login from GitHub's main and switch to it (-c = create).
REM    Default branch is master? Use origin/master. This also links it to main for now
git switch -c feature-login origin/main
REM 🔴 4. Push it and link it to its OWN GitHub branch (-u = set upstream; replaces the link from step 3)
git push -u origin feature-login
REM 🟢 5. Confirm: shows [origin/feature-login] next to the branch
git branch -vv
```

| Variation | Command |
|---|---|
| Start from where you are now, not from GitHub's `main` | `git switch -c feature-login` |
| Older Git (same result) | `git checkout -b feature-login` |
| Create without switching to it | `git branch feature-login` |

Branch names can't contain spaces: use `feature-login` or `feature/login`.

### Flow B: Rename a branch

`git branch -m` renames **only your local branch**. If the branch is already on GitHub, your local branch keeps tracking the **old** GitHub name, and a plain `git push` then fails.

**Real example:** `main` was renamed to `login`, then `git push` failed:

```text
PS D:\Projects\paimanaUAT_login> git branch -m login
PS D:\Projects\paimanaUAT_login> git push
fatal: The upstream branch of your current branch does not match
the name of your current branch.  To push to the upstream branch
on the remote, use

    git push origin HEAD:main
```

The fix was `git push -u origin login`, which created `login` on GitHub and linked to it (`branch 'login' set up to track 'origin/login'`).

**PowerShell** (`PS D:\...>`):

```powershell
# 🟢 1. See the real branch names first (renaming a name that doesn't exist gives "fatal: no branch named ...")
git branch
# 🔴 2. Rename. Current branch: git branch -m <new>. Another branch: git branch -m <old> <new>
git branch -m login
# 🔴 3. Create the new name on GitHub and link to it (-u); fixes "upstream ... does not match"
git push -u origin login
# 🟢 4. Confirm: shows [origin/login], not [origin/main]
git branch -vv
```

**Command Prompt** (`D:\...>`):

```bat
REM 🟢 1. See the real branch names first (renaming a name that doesn't exist gives "fatal: no branch named ...")
git branch
REM 🔴 2. Rename. Current branch: git branch -m <new>. Another branch: git branch -m <old> <new>
git branch -m login
REM 🔴 3. Create the new name on GitHub and link to it (-u); fixes "upstream ... does not match"
git push -u origin login
REM 🟢 4. Confirm: shows [origin/login], not [origin/main]
git branch -vv
```

**Choose what happens on GitHub:**

| Want | Command | Result |
|---|---|---|
| New name on GitHub too (recommended) | `git push -u origin login` | GitHub gets a branch `login`; the old `main` stays until you delete it |
| Keep pushing into the old GitHub branch | `git push origin HEAD:main` | Your `login` goes into GitHub's `main`; type it every time |
| Remove the old name from GitHub (🟢 optional) | `git push origin --delete main` | Only after the new branch is pushed and, if the old one was the default, after changing **GitHub → Settings → Default branch** |

> **`push.autoSetupRemote`:** `git config --global push.autoSetupRemote true` makes the first `git push` of a **brand-new** branch create and link it on GitHub, so `-u` isn't needed. It does **not** fix a renamed branch that still tracks the old name: that case still needs `git push -u origin <new-name>` once.

### Flow C: Switch branch

**Mandatory:** commit or stash your changes first. Uncommitted edits follow you to the other branch.

**PowerShell** (`PS D:\...>`):

```powershell
# 🔴 1. Is anything uncommitted? Commit it, or park it with "git stash"
git status
# 🔴 2. Refresh the list of GitHub branches
git fetch origin
# 🟢 3. See every branch, local and GitHub
git branch -a
# 🔴 4. Switch to the branch (here: main). Refused? Go back to step 1
git switch main
# 🟢 5. Confirm where you are
git branch --show-current
```

**Command Prompt** (`D:\...>`):

```bat
REM 🔴 1. Is anything uncommitted? Commit it, or park it with "git stash"
git status
REM 🔴 2. Refresh the list of GitHub branches
git fetch origin
REM 🟢 3. See every branch, local and GitHub
git branch -a
REM 🔴 4. Switch to the branch (here: main). Refused? Go back to step 1
git switch main
REM 🟢 5. Confirm where you are
git branch --show-current
```

| Situation | Command |
|---|---|
| Branch exists locally | `git switch <branch>` |
| Branch exists only on GitHub | `git switch <branch>` (Git creates the local copy and links it), or `git switch -c <branch> origin/<branch>` |
| Go back to the previous branch | `git switch -` |
| You stashed before switching | `git stash pop` on the branch where the work belongs |

After switching, check `type .gitignore` and `git status`: each branch has its own `.gitignore` ([Section 16](#16-work-with-branches)).

### Flow D: Update a branch

Two different updates: get **your branch's own** new commits from GitHub, or bring **`main`'s** new commits into your branch.

**PowerShell** (`PS D:\...>`):

```powershell
# 🔴 1. Nothing uncommitted (commit or stash first)
git status
# 🔴 2. Refresh the snapshot of GitHub
git fetch origin
# 🟢 3. What does GitHub's copy of THIS branch have that I don't?
git log --oneline HEAD..origin/login
# 🔴 4. Get this branch's new commits from GitHub
git pull
# 🟢 5. What does main have that my branch doesn't?
git log --oneline HEAD..origin/main
# 🔴 6. Bring main's new commits into this branch (conflicts: Section 15)
git merge origin/main
# 🔴 7. Upload the result
git push
```

**Command Prompt** (`D:\...>`):

```bat
REM 🔴 1. Nothing uncommitted (commit or stash first)
git status
REM 🔴 2. Refresh the snapshot of GitHub
git fetch origin
REM 🟢 3. What does GitHub's copy of THIS branch have that I don't?
git log --oneline HEAD..origin/login
REM 🔴 4. Get this branch's new commits from GitHub
git pull
REM 🟢 5. What does main have that my branch doesn't?
git log --oneline HEAD..origin/main
REM 🔴 6. Bring main's new commits into this branch (conflicts: Section 15)
git merge origin/main
REM 🔴 7. Upload the result
git push
```

Replace `login` with your branch name. Steps 1–4 are the normal update; steps 5–7 only when your branch must also contain `main`'s latest work. If step 6 stops with `CONFLICT`, fix it ([Section 15](#15-resolve-merge-conflicts)), then `git commit` before step 7.

### Flow E: Delete a branch

**PowerShell** (`PS D:\...>`):

```powershell
# 🔴 1. You can't delete the branch you are on: switch away first
git switch main
# 🟢 2. Check what is on the branch before deleting it
git log --oneline -5 feature-login
# 🔴 3. Delete the local branch (-d refuses if its work isn't merged; -D deletes anyway and that work is lost)
git branch -d feature-login
# 🟢 4. Delete it on GitHub too (only if nobody needs it)
git push origin --delete feature-login
# 🟢 5. Remove deleted branches from your GitHub branch list
git fetch --prune
```

**Command Prompt** (`D:\...>`):

```bat
REM 🔴 1. You can't delete the branch you are on: switch away first
git switch main
REM 🟢 2. Check what is on the branch before deleting it
git log --oneline -5 feature-login
REM 🔴 3. Delete the local branch (-d refuses if its work isn't merged; -D deletes anyway and that work is lost)
git branch -d feature-login
REM 🟢 4. Delete it on GitHub too (only if nobody needs it)
git push origin --delete feature-login
REM 🟢 5. Remove deleted branches from your GitHub branch list
git fetch --prune
```

### Flow F: Switch between HTTPS, SSH and GitHub CLI

Your project pushes to **one** address at a time, stored under the name `origin`. Switching changes only that address; files, commits and branches stay the same. All three addresses are on GitHub under **Code → Local**.

| Method | Address (example) | Sign-in | Use when |
|---|---|---|---|
| HTTPS | `https://github.com/ShivamPandit1213/PlaywrightBasic1.git` | Browser once (Git Credential Manager) or token | Any network; new PC; SSH blocked |
| SSH | `git@github.com:ShivamPandit1213/PlaywrightBasic1.git` | SSH key on the PC, added to GitHub | Your own PC, no prompts, SSH allowed on the network |
| GitHub CLI | `gh repo clone ShivamPandit1213/PlaywrightBasic1` | `gh auth login` once | Cloning, signing in, pull requests. Not a push address: it uses HTTPS or SSH |

**Check what you use now:**

**PowerShell** (`PS D:\...>`):

```powershell
# 🟢 https://... = HTTPS, git@github.com:... = SSH
git remote -v
```

**Command Prompt** (`D:\...>`):

```bat
REM 🟢 https://... = HTTPS, git@github.com:... = SSH
git remote -v
```

**SSH → HTTPS** (works on almost any network):

**PowerShell** (`PS D:\...>`):

```powershell
# 🔴 1. Point origin at the HTTPS address
git remote set-url origin https://github.com/ShivamPandit1213/PlaywrightBasic1.git
# 🟢 2. Confirm: both lines start with https://
git remote -v
# 🔴 3. Push; a browser sign-in appears the first time only ("Everything up-to-date" also = works)
git push
```

**Command Prompt** (`D:\...>`):

```bat
REM 🔴 1. Point origin at the HTTPS address
git remote set-url origin https://github.com/ShivamPandit1213/PlaywrightBasic1.git
REM 🟢 2. Confirm: both lines start with https://
git remote -v
REM 🔴 3. Push; a browser sign-in appears the first time only ("Everything up-to-date" also = works)
git push
```

**SSH key (once per PC, before switching to SSH):** [Create an SSH key and add it to GitHub](#create-an-ssh-key-and-add-it-to-github-once-per-pc).

**HTTPS → SSH** (test SSH first, or the push just hangs on a network that blocks it):

**PowerShell** (`PS D:\...>`):

```powershell
# 🔴 1. Test: "Hi <user>! You've successfully authenticated" = SSH works here.
#    "Permission denied (publickey)" = key missing on GitHub (see the SSH key link above)
ssh -T git@github.com
# 🟢    Port 22 timed out? Test GitHub's port-443 SSH server. Both time out = stay on HTTPS
ssh -T -p 443 git@ssh.github.com
# 🔴 2. Point origin at the SSH address
git remote set-url origin git@github.com:ShivamPandit1213/PlaywrightBasic1.git
# 🟢 3. Confirm: both lines start with git@github.com:
git remote -v
# 🔴 4. Push
git push
```

**Command Prompt** (`D:\...>`):

```bat
REM 🔴 1. Test: "Hi <user>! You've successfully authenticated" = SSH works here.
REM    "Permission denied (publickey)" = key missing on GitHub (see the SSH key link above)
ssh -T git@github.com
REM 🟢    Port 22 timed out? Test GitHub's port-443 SSH server. Both time out = stay on HTTPS
ssh -T -p 443 git@ssh.github.com
REM 🔴 2. Point origin at the SSH address
git remote set-url origin git@github.com:ShivamPandit1213/PlaywrightBasic1.git
REM 🟢 3. Confirm: both lines start with git@github.com:
git remote -v
REM 🔴 4. Push
git push
```

**GitHub CLI: choose HTTPS or SSH for `gh`:**

**PowerShell** (`PS D:\...>`):

```powershell
# 🔴 Sign in once (choose GitHub.com, then HTTPS or SSH, then the browser)
gh auth login
# 🟢 Use HTTPS for new clones (write "ssh" for SSH)
gh config set git_protocol https
# 🟢 Let git use the gh sign-in for HTTPS pushes
gh auth setup-git
# 🟢 Show the account and protocol gh uses
gh auth status
```

**Command Prompt** (`D:\...>`):

```bat
REM 🔴 Sign in once (choose GitHub.com, then HTTPS or SSH, then the browser)
gh auth login
REM 🟢 Use HTTPS for new clones (write "ssh" for SSH)
gh config set git_protocol https
REM 🟢 Let git use the gh sign-in for HTTPS pushes
gh auth setup-git
REM 🟢 Show the account and protocol gh uses
gh auth status
```

`gh` settings affect **new** clones only. To change an existing project, use `git remote set-url` above.

| SSH result on this network | Use |
|---|---|
| `ssh -T git@github.com` answers "Hi …" | SSH (port 22) |
| Only `ssh -T -p 443 git@ssh.github.com` answers | SSH over port 443 (add `Host github.com` / `Hostname ssh.github.com` / `Port 443` to `%USERPROFILE%\.ssh\config`) |
| Both time out | HTTPS |

[⬆ Back to top](#contents)

---

## 4. One-Time Setup

Do this once per computer.

### Check that Git is installed

**PowerShell** (`PS D:\...>`):

```powershell
# Is Git installed? Prints its version
git --version
# Where git.exe is installed
Get-Command git
```

**Command Prompt** (`D:\...>`):

```bat
REM Is Git installed? Prints its version
git --version
REM Where git.exe is installed
where git
```

If CMD says `'git' is not recognized`, install **Git for Windows** from https://git-scm.com, then open a **new** CMD window.

### Set your identity and defaults

**PowerShell** (`PS D:\...>`):

```powershell
# Your name on every commit
git config --global user.name "Your Name"
# Your e-mail on every commit (use the one linked to GitHub)
git config --global user.email "you@example.com"
# New repositories start on main instead of master
git config --global init.defaultBranch main
# Convert line endings automatically (CRLF on Windows, LF in the repository)
git config --global core.autocrlf true
# Make git pull merge (not rebase) by default
git config --global pull.rebase false
# Remember your GitHub sign-in with Git Credential Manager
git config --global credential.helper manager
# First push of a new branch creates and links it on GitHub without -u
git config --global push.autoSetupRemote true
```

**Command Prompt** (`D:\...>`):

```bat
REM Your name on every commit
git config --global user.name "Your Name"
REM Your e-mail on every commit (use the one linked to GitHub)
git config --global user.email "you@example.com"
REM New repositories start on main instead of master
git config --global init.defaultBranch main
REM Convert line endings automatically (CRLF on Windows, LF in the repository)
git config --global core.autocrlf true
REM Make git pull merge (not rebase) by default
git config --global pull.rebase false
REM Remember your GitHub sign-in with Git Credential Manager
git config --global credential.helper manager
REM First push of a new branch creates and links it on GitHub without -u
git config --global push.autoSetupRemote true
```

| Setting | What it does |
|---|---|
| `user.name` / `user.email` | Labels every commit you make. Use the email linked to your GitHub account |
| `init.defaultBranch main` | New repositories start on `main` instead of `master` |
| `core.autocrlf true` | Converts Windows line endings (CRLF) to LF on commit. Produces the harmless "LF will be replaced by CRLF" warning |
| `pull.rebase false` | Makes `git pull` merge by default and silences the "divergent branches" hint. Use `--rebase` when you want it (see [Section 13](#13-pull-from-github)) |
| `credential.helper manager` | Uses Git Credential Manager (bundled with Git for Windows) to remember your GitHub login |
| `push.autoSetupRemote true` | The first plain `git push` of a **new** branch creates it on GitHub and links it, so `-u` isn't needed. A **renamed** branch that still tracks its old name still needs `git push -u origin <new-name>` once ([Flow B](#flow-b-rename-a-branch)) |

### Confirm

**PowerShell** (`PS D:\...>`):

```powershell
# Show all your global Git settings
git config --global --list
```

**Command Prompt** (`D:\...>`):

```bat
REM Show all your global Git settings
git config --global --list
```

### Sign in to GitHub

GitHub no longer accepts your account password for `git push`. Two ways to sign in:

- **Browser sign-in (easiest):** on your first push, Git Credential Manager opens a GitHub sign-in window. Approve it once, and Windows remembers it.
- **Personal Access Token:** GitHub → Settings → Developer settings → Personal access tokens. When Git asks for a password, paste the token instead.

### Optional: GitHub CLI (`gh`)

The GitHub CLI lets you create and view GitHub repositories from CMD without opening the browser. Install it from https://cli.github.com, then:

**PowerShell** (`PS D:\...>`):

```powershell
# Is GitHub CLI installed? Prints its version
gh --version
# Sign in to GitHub from the terminal (choose GitHub.com, HTTPS or SSH, browser)
gh auth login
# Show the signed-in account and the protocol gh uses
gh auth status
```

**Command Prompt** (`D:\...>`):

```bat
REM Is GitHub CLI installed? Prints its version
gh --version
REM Sign in to GitHub from the terminal (choose GitHub.com, HTTPS or SSH, browser)
gh auth login
REM Show the signed-in account and the protocol gh uses
gh auth status
```

[⬆ Back to top](#contents)

---

## 5. Create a Repository

Choose **one** of the two methods below. Both end with a local folder linked to a GitHub repository.

### Verify: make sure you are not inside another repository

**PowerShell** (`PS D:\...>`):

```powershell
# Go to C:\Projects\PlaywrightBasic1 (PowerShell switches the drive by itself)
cd C:\Projects\PlaywrightBasic1
# Which repository am I in? Must print THIS project's folder
git rev-parse --show-toplevel
```

**Command Prompt** (`D:\...>`):

```bat
REM Go to C:\Projects\PlaywrightBasic1 (/d also switches the drive)
cd /d C:\Projects\PlaywrightBasic1
REM Which repository am I in? Must print THIS project's folder
git rev-parse --show-toplevel
```

| Output | Meaning |
|---|---|
| `fatal: not a git repository` | Clean slate. Proceed |
| This project's own path | Already a repository. Skip to [Section 7](#7-verify-the-repository-is-connected-or-linked) |
| A **parent** folder's path | This folder is inside another repository. Fix it first with [Section 21](#21-fix-a-project-inside-a-parent-repository) |

### Method A: create on GitHub in the browser, then link from the command line

**On GitHub:** **New repository**, with these fields:

| Field | Value |
|---|---|
| Repository name | `paimana_1point1` |
| Visibility | **Private** |
| Add README | Off |
| Add .gitignore | None |
| Add license | None |

Leave README/.gitignore/license off whenever you already have local commits — GitHub creating its own copy causes a conflict on first push.

**Then, in the project folder:**

**PowerShell** (`PS D:\...>`):

```powershell
# 🔴 1. Go into the EXACT project folder (never a parent folder)
cd <project-folder>
# 🔴 2. Create a new, separate Git repository (.git) in THIS folder
git init
# 🟢 3. Verify: this folder has its own hidden .git (the error "Cannot find path" = no repo here)
Get-ChildItem -Force .git
# 🔴 4. Stage this project's files
git add .
# 🟢 5. Verify: paths look like src/..., pom.xml; "../" in front = wrong repo, stop
git status
# 🔴 6. Save the first commit locally
git commit -m "Initial commit"
# 🔴 7. Link to the empty GitHub repo under the name "origin".
# <url> = Code → Local → HTTPS (works on any network) or SSH (needs an SSH key)
git remote add origin <url-from-GitHub>
# 🔴 8. Name the branch main (-M = even if that name already exists)
git branch -M main
# 🔴 9. Upload main and link it (-u), so a plain "git push" works next time
git push -u origin main
```

**Command Prompt** (`D:\...>`):

```bat
REM 🔴 1. Go into the EXACT project folder (never a parent folder)
cd <project-folder>
REM 🔴 2. Create a new, separate Git repository (.git) in THIS folder
git init
REM 🟢 3. Verify: this folder has its own hidden .git ("File Not Found" = no repo here)
dir /a:h .git
REM 🔴 4. Stage this project's files
git add .
REM 🟢 5. Verify: paths look like src/..., pom.xml; "../" in front = wrong repo, stop
git status
REM 🔴 6. Save the first commit locally
git commit -m "Initial commit"
REM 🔴 7. Link to the empty GitHub repo under the name "origin".
REM    <url> = Code → Local → HTTPS (works on any network) or SSH (needs an SSH key)
git remote add origin <url-from-GitHub>
REM 🔴 8. Name the branch main (-M = even if that name already exists)
git branch -M main
REM 🔴 9. Upload main and link it (-u), so a plain "git push" works next time
git push -u origin main
```

Which address to use in step 7: [Push methods: HTTPS, SSH and GitHub CLI](#9-connect-to-github-https-ssh-and-github-cli).

**Rename to `master` instead**, if you want consistency with an older repo:

**PowerShell** (`PS D:\...>`):

```powershell
# Rename the current branch to master (-M = even if that name already exists)
git branch -M master
# Upload master to GitHub and link it (-u), so a plain "git push" works next time
git push -u origin master
```

**Command Prompt** (`D:\...>`):

```bat
REM Rename the current branch to master (-M = even if that name already exists)
git branch -M master
REM Upload master to GitHub and link it (-u), so a plain "git push" works next time
git push -u origin master
```

Check your current branch name first if unsure:

**PowerShell** (`PS D:\...>`):

```powershell
# List local branches; * marks the one you are on
git branch
```

**Command Prompt** (`D:\...>`):

```bat
REM List local branches; * marks the one you are on
git branch
```

After step 9, run the checks in [Verify the Repository Is Connected or Linked](#7-verify-the-repository-is-connected-or-linked).

> If you ticked "Add a README" on GitHub, the push is rejected because GitHub already has a commit. Run `git pull --no-rebase origin main --allow-unrelated-histories`, then `git push -u origin main`.

### Method B: create the GitHub repository from CMD with `gh`

Requires the GitHub CLI from [Section 4](#4-one-time-setup).

**PowerShell** (`PS D:\...>`):

```powershell
# Create a new, separate repository (.git) in THIS folder
git init
# Stage every new, changed and deleted file in this folder
git add .
# Staged, unstaged and untracked files; ahead/behind GitHub
git status
# Save the staged changes as a commit with the message "Initial commit"
git commit -m "Initial commit"
# Create the GitHub repository from this folder, link it as origin and push (--public or --private)
gh repo create PlaywrightBasic1 --public --source=. --remote=origin --push
```

**Command Prompt** (`D:\...>`):

```bat
REM Create a new, separate repository (.git) in THIS folder
git init
REM Stage every new, changed and deleted file in this folder
git add .
REM Staged, unstaged and untracked files; ahead/behind GitHub
git status
REM Save the staged changes as a commit with the message "Initial commit"
git commit -m "Initial commit"
REM Create the GitHub repository from this folder, link it as origin and push (--public or --private)
gh repo create PlaywrightBasic1 --public --source=. --remote=origin --push
```

| Option | What it does |
|---|---|
| `--public` / `--private` | Visibility of the new GitHub repository |
| `--source=.` | Uses the current folder as the source |
| `--remote=origin` | Adds the GitHub repository as the remote `origin` |
| `--push` | Pushes the local commits straight away |

### Add a `.gitignore` before the first commit

For a Node / Playwright project:

**PowerShell** (`PS D:\...>`):

```powershell
# Add "node_modules/" as a new line at the end of .gitignore
Add-Content .gitignore "node_modules/"
# Add "test-results/" as a new line at the end of .gitignore
Add-Content .gitignore "test-results/"
# Add "playwright-report/" as a new line at the end of .gitignore
Add-Content .gitignore "playwright-report/"
# Add "blob-report/" as a new line at the end of .gitignore
Add-Content .gitignore "blob-report/"
# Add "playwright/.cache/" as a new line at the end of .gitignore
Add-Content .gitignore "playwright/.cache/"
# Show .gitignore's content
type .gitignore
```

**Command Prompt** (`D:\...>`):

```bat
REM Add "node_modules/" as a new line at the end of .gitignore
echo node_modules/>>.gitignore
REM Add "test-results/" as a new line at the end of .gitignore
echo test-results/>>.gitignore
REM Add "playwright-report/" as a new line at the end of .gitignore
echo playwright-report/>>.gitignore
REM Add "blob-report/" as a new line at the end of .gitignore
echo blob-report/>>.gitignore
REM Add "playwright/.cache/" as a new line at the end of .gitignore
echo playwright/.cache/>>.gitignore
REM Show .gitignore's content
type .gitignore
```

Don't put a space before `>>` in CMD, or the line gets a trailing space.

### Confirm

**PowerShell** (`PS D:\...>`):

```powershell
# Which GitHub address origin points to (fetch and push)
git remote -v
# Staged, unstaged and untracked files; ahead/behind GitHub
git status
# List every file Git tracks (what will be pushed)
git ls-files
# Open the repository on GitHub in your browser
gh repo view --web
```

**Command Prompt** (`D:\...>`):

```bat
REM Which GitHub address origin points to (fetch and push)
git remote -v
REM Staged, unstaged and untracked files; ahead/behind GitHub
git status
REM List every file Git tracks (what will be pushed)
git ls-files
REM Open the repository on GitHub in your browser
gh repo view --web
```

`git status` should say "Your branch is up to date with 'origin/main'". The last command opens the repository in your browser (or refresh the GitHub page manually). The file list should match the folder.

[⬆ Back to top](#contents)

---

## 6. Clone an Existing Repository

Use this when the repository already exists on GitHub and you want a copy on this computer.

### Verify

**PowerShell** (`PS D:\...>`):

```powershell
# Go to C:\Projects (PowerShell switches the drive by itself)
cd C:\Projects
# Which repository am I in? Must print THIS project's folder
git rev-parse --show-toplevel
```

**Command Prompt** (`D:\...>`):

```bat
REM Go to C:\Projects (/d also switches the drive)
cd /d C:\Projects
REM Which repository am I in? Must print THIS project's folder
git rev-parse --show-toplevel
```

You want `fatal: not a git repository` here, so the clone doesn't land inside another repository.

### Act

**PowerShell** (`PS D:\...>`):

```powershell
# Download the repository into a new folder (already linked and tracking)
git clone https://github.com/ShivamPandit1213/PlaywrightBasic1.git
# Go into the PlaywrightBasic1 folder
cd PlaywrightBasic1
```

**Command Prompt** (`D:\...>`):

```bat
REM Download the repository into a new folder (already linked and tracking)
git clone https://github.com/ShivamPandit1213/PlaywrightBasic1.git
REM Go into the PlaywrightBasic1 folder
cd PlaywrightBasic1
```

| Variation | Command |
|---|---|
| Clone into a folder with a different name | `git clone <url> MyFolder` |
| Clone one specific branch | `git clone -b <branch> <url>` |
| Clone with the GitHub CLI | `gh repo clone ShivamPandit1213/PlaywrightBasic1` |

### Confirm

**PowerShell** (`PS D:\...>`):

```powershell
# Which GitHub address origin points to (fetch and push)
git remote -v
# Each branch, its last commit and the GitHub branch it is linked to
git branch -vv
# Last 3 commit(s), newest first
git log --oneline -3
```

**Command Prompt** (`D:\...>`):

```bat
REM Which GitHub address origin points to (fetch and push)
git remote -v
REM Each branch, its last commit and the GitHub branch it is linked to
git branch -vv
REM Last 3 commit(s), newest first
git log --oneline -3
```

A clone is already linked and tracking. No `git remote add` or `-u` is needed.

> **Don't clone into OneDrive, Dropbox or Google Drive folders.** The sync client copies `.git` while Git is writing to it, which can corrupt the repository and cause `EBUSY` / `EPERM` errors. Use a plain local folder such as `C:\Projects`.

[⬆ Back to top](#contents)

---

## 7. Verify the Repository Is Connected or Linked

Run these whenever you are unsure whether a folder is a repository, which GitHub repository it points to, or whether GitHub is reachable.

**PowerShell** (`PS D:\...>`):

```powershell
# Which repository am I in? Must print THIS project's folder
git rev-parse --show-toplevel
# Which GitHub address origin points to (fetch and push)
git remote -v
# Each branch, its last commit and the GitHub branch it is linked to
git branch -vv
# Ask GitHub directly: reachable and access OK? Lists its branches
git ls-remote origin
# Full link details from GitHub: default branch and push/pull status
git remote show origin
```

**Command Prompt** (`D:\...>`):

```bat
REM Which repository am I in? Must print THIS project's folder
git rev-parse --show-toplevel
REM Which GitHub address origin points to (fetch and push)
git remote -v
REM Each branch, its last commit and the GitHub branch it is linked to
git branch -vv
REM Ask GitHub directly: reachable and access OK? Lists its branches
git ls-remote origin
REM Full link details from GitHub: default branch and push/pull status
git remote show origin
```

| Command | What it checks | Healthy output |
|---|---|---|
| `git rev-parse --show-toplevel` | This folder is its own repository | This project's path, not a parent folder |
| `git remote -v` | Which GitHub URL it is linked to | Your URL twice, `(fetch)` and `(push)` |
| `git branch -vv` | The current branch tracks a GitHub branch | `* main c5fc942 [origin/main] ...` |
| `git ls-remote origin` | GitHub is reachable and you have access | A list of hashes and `refs/heads/...` |
| `git remote show origin` | Full link details from GitHub | `HEAD branch: main` and `main pushes to main (up to date)` |

### Read

| You see | Meaning | Fix |
|---|---|---|
| `fatal: not a git repository` | The folder is not a repository | [Section 5](#5-create-a-repository) or [Section 6](#6-clone-an-existing-repository) |
| A parent folder's path | Inherited from a parent repository | [Section 21](#21-fix-a-project-inside-a-parent-repository) |
| `git remote -v` prints nothing | Not linked to GitHub | `git remote add origin <url>` |
| The wrong URL | Linked to a different repository | `git remote set-url origin <url>` |
| `git branch -vv` shows no `[origin/main]` | Linked, but the branch doesn't track | `git push -u origin main` (or `git branch -u origin/main`) |
| `remote: Repository not found.` | Wrong URL, or no access to a private repo | Compare `git remote -v` with the URL in the browser |
| `Could not resolve host: github.com` | Network or DNS problem | [Section 23](#23-network-and-connection-problems) |

---

### After a push: did it really land?

Run these checks any time after a push — don't assume it worked just because no error appeared.

| Check | Command | Expected result |
|---|---|---|
| Is a remote linked? | `git remote -v` | Shows your GitHub URL for both `(fetch)` and `(push)` — **not empty, not someone else's repo** |
| Was the commit saved? | `git log --oneline` | Shows your commit message at the top — confirms it's not still sitting unstaged |
| Is upstream tracking set? | `git status` | Says `Your branch is up to date with 'origin/main'` — confirms the push actually linked this branch to GitHub, not just uploaded once |
| Did everything actually land on GitHub? | Refresh the repo page in your browser | File list matches what's in your project folder — no leftover files from a different project |

If `git remote -v` shows a URL that isn't yours, or `git status` doesn't mention `origin/main`, stop here — something is misconfigured, and pushing further will make it worse. See [Fix a Project Inside a Parent Repository](#21-fix-a-project-inside-a-parent-repository) if the URL points at the wrong repo.

### More checks before a commit or push

| Command | What it tells you |
|---|---|
| `dir` | Lists files in the current folder — confirms you're in the right place |
| `git rev-parse --show-toplevel` | Prints the actual repo root — should be *this* project's path, not a parent's |
| `dir /a:h .git` | Confirms a `.git` folder physically exists here |
| `git remote -v` | Shows which GitHub URL this repo pushes to — should print nothing if not yet linked |
| `git branch` | Lists local branches; `*` marks the current one (`main` vs `master`) |
| `git branch --show-current` | Prints only the current branch name |
| `git branch -vv` | Each branch, its last commit and the GitHub branch it is linked to; `ahead 1` = 1 commit not pushed |
| `git status -sb` | Short status; first line shows branch and link, e.g. `## main...origin/main` |
| `git status` | Shows staged/unstaged/untracked files — check paths have no `../` |
| `git log --oneline` | Shows commit history, one line per commit |
| `git diff` | Shows exact line changes before staging |
| `git ls-files` | Lists every file Git is currently tracking — ground truth of what will be pushed |

[⬆ Back to top](#contents)

---

## 8. Add, Change or Remove a Remote

### Verify

**PowerShell** (`PS D:\...>`):

```powershell
# Which GitHub address origin points to (fetch and push)
git remote -v
```

**Command Prompt** (`D:\...>`):

```bat
REM Which GitHub address origin points to (fetch and push)
git remote -v
```

### Act

| Task | Command |
|---|---|
| Link to GitHub for the first time | `git remote add origin <url>` |
| Point at a different or renamed repository | `git remote set-url origin <url>` |
| Rename a remote | `git remote rename origin upstream` |
| Unlink completely | `git remote remove origin` |
| Set tracking for the current branch | `git branch -u origin/main` |

Switching the same repository between HTTPS and SSH: [Flow F](#flow-f-switch-between-https-ssh-and-github-cli).

Prefer `set-url` over remove-then-add. `git remote remove origin` is not part of any daily routine. After it, every `git push` and `git pull` fails until a remote is added again.

### Confirm

**PowerShell** (`PS D:\...>`):

```powershell
# Which GitHub address origin points to (fetch and push)
git remote -v
# Ask GitHub directly: reachable and access OK? Lists its branches
git ls-remote origin
```

**Command Prompt** (`D:\...>`):

```bat
REM Which GitHub address origin points to (fetch and push)
git remote -v
REM Ask GitHub directly: reachable and access OK? Lists its branches
git ls-remote origin
```

---

### Pointing a project at a different GitHub repository

Use `set-url` to change where `origin` points, without removing and re-adding it. First create the new, empty repository on GitHub ([Section 5](#5-create-a-repository)).

**PowerShell** (`PS D:\...>`):

```powershell
# Show the current GitHub URL (fetch and push)
git remote -v
# Point origin at the new, empty repository instead (HTTPS form)
git remote set-url origin https://github.com/ShivamPandit1213/paimanaUAT_login.git
# Check the URL changed
git remote -v
# Rename the local branch to main (skip if "git branch" already shows main)
git branch -m master main
# Upload to the new repository and link the branch
git push -u origin main
```

**Command Prompt** (`D:\...>`):

```bat
REM Show the current GitHub URL (fetch and push)
git remote -v
REM Point origin at the new, empty repository instead (HTTPS form)
git remote set-url origin https://github.com/ShivamPandit1213/paimanaUAT_login.git
REM Check the URL changed
git remote -v
REM Rename the local branch to main (skip if "git branch" already shows main)
git branch -m master main
REM Upload to the new repository and link the branch
git push -u origin main
```

`.env` and other git-ignored files are never uploaded, whichever repository you push to.

[⬆ Back to top](#contents)

---

## 9. Connect to GitHub: HTTPS, SSH and GitHub CLI

Commands below are given for both windows:

| | Command Prompt | PowerShell |
|---|---|---|
| Prompt looks like | `D:\Projects\...>` | `PS D:\Projects\...>` |
| Comment lines start with | `REM` | `#` |
| Your user folder | `%USERPROFILE%` (e.g. `C:\Users\shiva`) | `$HOME` |
| Your user name | `%USERNAME%` | `$env:USERNAME` |
| Open the SSH config | `notepad %USERPROFILE%\.ssh\config` | `notepad $HOME\.ssh\config` |
| `git`, `ssh`, `gh`, `winget`, `icacls` | Typed the same way | Typed the same way |

GitHub gives every repository three addresses: **Code** button → **Local** tab → **HTTPS** / **SSH** / **GitHub CLI**. For this project:

| Method | What you copy from GitHub | Purpose |
|---|---|---|
| HTTPS | `https://github.com/ShivamPandit1213/Playwright_7Dec2026.git` | Push and pull. You sign in with your GitHub account (browser or token). Works on almost any network. **Your current setup** |
| SSH | `git@github.com:ShivamPandit1213/Playwright_7Dec2026.git` | Push and pull. An SSH key on your PC proves who you are; no sign-in |
| GitHub CLI | `gh repo clone ShivamPandit1213/Playwright_7Dec2026` | Download (clone) the repo, sign in, open pull requests from the terminal. It is **not** a third way to push: `git push` still runs over HTTPS or SSH |

### Where each part of the address comes from

| Part | Value here | Where to find it | Mandatory? |
|---|---|---|---|
| Owner | `ShivamPandit1213` | Your GitHub user name: top left of the repo page (`ShivamPandit1213 / Playwright_7Dec2026`) | 🔴 Mandatory |
| Repository | `Playwright_7Dec2026` | The repo name next to the owner | 🔴 Mandatory |
| `.git` at the end | `.git` | Added by GitHub in the HTTPS and SSH addresses | 🟢 Optional (Git works without it) |
| Address type | `https://github.com/...` or `git@github.com:...` | **Code** → **Local** → **HTTPS** or **SSH** tab → copy button | 🔴 Mandatory (pick one) |
| Branch | `launchbrowser` | On your PC: `git branch --show-current`. On GitHub: the branch dropdown (shows `master`, the default) or the **Branches** page | 🔴 Mandatory for the first push (`-u`) and for one-time pushes to a URL |
| Remote name | `origin` | The short name your project uses for the address: `git remote -v` | 🔴 Mandatory (Git creates it with `git remote add origin <url>`) |

Check what your project uses right now:

**PowerShell** (`PS D:\...>`):

```powershell
# Show the address origin points to: https://... = HTTPS, git@github.com:... = SSH
git remote -v
# Show the branch you are on (this is the branch that gets pushed)
git branch --show-current
# Show which GitHub branch it is linked to, e.g. [origin/launchbrowser]
git branch -vv
```

**Command Prompt** (`D:\...>`):

```bat
REM Show the address origin points to: https://... = HTTPS, git@github.com:... = SSH
git remote -v
REM Show the branch you are on (this is the branch that gets pushed)
git branch --show-current
REM Show which GitHub branch it is linked to, e.g. [origin/launchbrowser]
git branch -vv
```

### When to use HTTPS

**Use it when:** you are on a new PC, on office or public Wi-Fi that blocks SSH (like the Wi-Fi where both SSH ports timed out), or you don't have an SSH key yet. It works on almost any network because it is the same connection websites use (port 443).

| What you need | Mandatory? |
|---|---|
| The HTTPS address (from **Code** → **HTTPS**) | 🔴 Mandatory |
| A GitHub sign-in. Git Credential Manager (installed with Git for Windows) opens the browser the first time and remembers you | 🔴 Mandatory |
| A Personal Access Token instead of the browser (GitHub → **Settings** → **Developer settings** → **Personal access tokens**). Your GitHub **password does not work** for Git | 🟢 Optional (only if the browser sign-in doesn't appear) |

**One-time push over HTTPS** (doesn't change your project's settings):

**PowerShell** (`PS D:\...>`):

```powershell
# 🔴 Push the launchbrowser branch to this address, this time only.
# origin keeps its old address; the first time a browser window asks you to sign in
git push https://github.com/ShivamPandit1213/Playwright_7Dec2026.git launchbrowser
```

**Command Prompt** (`D:\...>`):

```bat
REM 🔴 Push the launchbrowser branch to this address, this time only.
REM origin keeps its old address; the first time a browser window asks you to sign in
git push https://github.com/ShivamPandit1213/Playwright_7Dec2026.git launchbrowser
```

**Always use HTTPS** (change the project's address permanently): see [SSH → HTTPS](#flow-f-switch-between-https-ssh-and-github-cli).

### When to use SSH

**Use it when:** you push often from your own PC, SSH isn't blocked on the network, and you don't want sign-in prompts. Needs an SSH key once; after that there is nothing to type. Some networks block port 22, port 443 or both: see [Difference between SSH port 22 and port 443](#difference-between-ssh-port-22-and-port-443).

| What you need | Mandatory? |
|---|---|
| The SSH address (from **Code** → **SSH**) | 🔴 Mandatory |
| An SSH key on your PC: `id_ed25519` (private) and `id_ed25519.pub` (public) in `%USERPROFILE%\.ssh` (Command Prompt) = `$HOME\.ssh` (PowerShell) | 🔴 Mandatory |
| The `.pub` key added on GitHub: **Settings** → **SSH and GPG keys** → **New SSH key** | 🔴 Mandatory |
| `%USERPROFILE%\.ssh\config` (Command Prompt) = `$HOME\.ssh\config` (PowerShell) that sends SSH over port 443 | 🟢 Optional (only if port 22 is blocked on your network) |

No key yet? [Create an SSH key and add it to GitHub](#create-an-ssh-key-and-add-it-to-github-once-per-pc) first.

**Always use SSH** (change the project's address permanently): see [HTTPS → SSH](#flow-f-switch-between-https-ssh-and-github-cli).

#### Create an SSH key and add it to GitHub (once per PC)

**PowerShell** (`PS D:\...>`):

```powershell
# 🟢 1. Is there a key already? Look for id_ed25519 and id_ed25519.pub
dir $HOME\.ssh
# 🔴 2. Only if not: create one. -N '""' = no passphrase (PowerShell 5.1 needs the quotes like this)
ssh-keygen -t ed25519 -C "your-github-email@example.com" -f "$HOME\.ssh\id_ed25519" -N '""'
# 🔴 3. Copy the PUBLIC key (.pub) to the clipboard
Get-Content $HOME\.ssh\id_ed25519.pub | Set-Clipboard
# 🔴 4. On GitHub: Settings → SSH and GPG keys → New SSH key → paste → Add SSH key
# 🟢 5. Test: "Hi ShivamPandit1213! You've successfully authenticated"
#    (the first time it asks "continue connecting (yes/no)?": type yes)
ssh -T git@github.com
```

**Command Prompt** (`D:\...>`):

```bat
REM 🟢 1. Is there a key already? Look for id_ed25519 and id_ed25519.pub
dir %USERPROFILE%\.ssh
REM 🔴 2. Only if not: create one (-t = key type, -C = label, -f = file, -N "" = no passphrase)
ssh-keygen -t ed25519 -C "your-github-email@example.com" -f "%USERPROFILE%\.ssh\id_ed25519" -N ""
REM 🔴 3. Copy the PUBLIC key (.pub) to the clipboard
type %USERPROFILE%\.ssh\id_ed25519.pub | clip
REM 🔴 4. On GitHub: Settings → SSH and GPG keys → New SSH key → paste → Add SSH key
REM 🟢 5. Test: "Hi ShivamPandit1213! You've successfully authenticated"
REM    (the first time it asks "continue connecting (yes/no)?": type yes)
ssh -T git@github.com
```

Never share or upload `id_ed25519` (the file without `.pub`): it is your private key.

#### Difference between SSH port 22 and port 443

Both are the same SSH connection, with the same key and the same login. Only the "door" (port) and the address change:

| | Port 22 | Port 443 |
|---|---|---|
| Address | `github.com` | `ssh.github.com` |
| What the port is normally for | SSH (its standard port) | Websites (HTTPS) |
| Your SSH key and login | Same | Same |
| Speed / security | Same (both fully encrypted) | Same |
| Often blocked on | Office, college and public Wi-Fi | Rarely blocked (it would break websites), but some networks detect and block SSH on it |
| Used when | Default: no port-443 block in `.ssh\config` (or it is commented out with `#`) | The 4-line port-443 block in `.ssh\config` is switched on |
| Test command | `ssh -T -o HostName=github.com -o Port=22 git@github.com` | `ssh -T -p 443 git@ssh.github.com` |
| One push, without editing the config | `git -c core.sshCommand="ssh -o HostName=github.com -o Port=22" push` | `git -c core.sshCommand="ssh -o HostName=ssh.github.com -o Port=443" push` |

**How to choose on a network:** run both tests; use the one that answers `Hi ShivamPandit1213! You've successfully authenticated`. If neither does, use HTTPS ([Switch between HTTPS, SSH and GitHub CLI](#switch-between-https-ssh-and-github-cli)).

**Why HTTPS can work when SSH on port 443 doesn't:** HTTPS uses port 443 too, but it is a different protocol: the same traffic your browser sends. A network that blocks SSH on 443 still lets it through.

**Test both ports** (🟢 Optional, recommended before choosing):

**PowerShell** (`PS D:\...>`):

```powershell
# Test port 22 (ignores the port-443 block in .ssh\config for this test only)
ssh -T -o HostName=github.com -o Port=22 git@github.com
# Test port 443 (GitHub's backup address)
ssh -T -p 443 git@ssh.github.com
# "Hi ShivamPandit1213! You've successfully authenticated" = that port works on this network
# "Connection timed out" / "Connection reset" = that port is blocked here
```

**Command Prompt** (`D:\...>`):

```bat
REM Test port 22 (ignores the port-443 block in .ssh\config for this test only)
ssh -T -o HostName=github.com -o Port=22 git@github.com
REM Test port 443 (GitHub's backup address)
ssh -T -p 443 git@ssh.github.com
REM "Hi ShivamPandit1213! You've successfully authenticated" = that port works on this network
REM "Connection timed out" / "Connection reset" = that port is blocked here
```

**One push over a chosen port, without editing the config** (🟢 Optional):

**PowerShell** (`PS D:\...>`):

```powershell
# Push over port 22 this time only
git -c core.sshCommand="ssh -o HostName=github.com -o Port=22" push
# Push over port 443 this time only
git -c core.sshCommand="ssh -o HostName=ssh.github.com -o Port=443" push
```

**Command Prompt** (`D:\...>`):

```bat
REM Push over port 22 this time only
git -c core.sshCommand="ssh -o HostName=github.com -o Port=22" push
REM Push over port 443 this time only
git -c core.sshCommand="ssh -o HostName=ssh.github.com -o Port=443" push
```

**Choose the port with `.ssh\config`** (🟢 Optional: only needed for port 443). The file is `%USERPROFILE%\.ssh\config` in Command Prompt and `$HOME\.ssh\config` in PowerShell:

**PowerShell** (`PS D:\...>`):

```powershell
# Open the SSH config in Notepad
notepad $HOME\.ssh\config
```

**Command Prompt** (`D:\...>`):

```bat
REM Open the SSH config in Notepad
notepad %USERPROFILE%\.ssh\config
```

In the file, a `#` at the start of a line turns it off:

```text
# Port 443 OFF (commented out) → SSH uses github.com on port 22
# Host github.com
#     HostName ssh.github.com
#     Port 443
#     User git
```

Remove the four `#` in front of `Host`, `HostName`, `Port` and `User` to switch port 443 back on. Save; the next `git push` uses it.

#### From commit to push over SSH

```text
1. Edit files in VS Code (save)
        │
        ▼
2. git status
   See which files changed
        │
        ▼
3. git add <file>        (or: git add .  for everything)
   Put the changes in the "staging area": the list of what goes into the commit
        │
        ▼
4. git commit -m "message"
   Save a snapshot in your LOCAL repository (on your laptop only)
   → git status now says: "ahead of 'origin/launchbrowser' by 1 commit"
        │
        ▼
5. git push
   │
   ├─ 5.1 Git looks up the remote "origin"
   │      git@github.com:ShivamPandit1213/Playwright_7Dec2026.git
   │      "git@" = use SSH
   │
   ├─ 5.2 SSH reads C:\Users\shiva\.ssh\config
   │      Port-443 block commented out → connect to github.com on port 22
   │      Port-443 block active        → connect to ssh.github.com on port 443
   │      File readable by another account → "Bad owner or permissions"  ✘ stops here
   │
   ├─ 5.3 Network connection
   │      Port blocked → "Connection timed out" / "Connection reset"  ✘ stops here
   │
   ├─ 5.4 SSH login with your key
   │      Your laptop proves who you are with the private key ~/.ssh/id_ed25519
   │      GitHub checks it against the public key saved in your GitHub account
   │      Key wrong / not on GitHub → "Permission denied (publickey)"  ✘
   │
   ├─ 5.5 Git sends the new commits
   │      Only the commits GitHub doesn't have yet
   │      GitHub has commits you don't → "rejected (fetch first)"  ✘ pull first
   │
   └─ 5.6 GitHub updates the branch
          "573331f..2089734  launchbrowser -> launchbrowser"  ✔
        │
        ▼
6. git status -sb
   "## launchbrowser...origin/launchbrowser"  (no "ahead") = laptop and GitHub match
```

The same steps as commands, for Command Prompt and PowerShell: [6. Day-to-Day Workflow](#daily-workflow).

#### Checks when an SSH push fails

Run them top to bottom; the first one without the good answer is the problem.

| # | Step | Command (same in Command Prompt and PowerShell unless two are shown) | Good answer | If not |
|---|---|---|---|---|
| 1 | Is the remote SSH? | `git remote -v` | `git@github.com:...` | `git remote set-url origin git@github.com:ShivamPandit1213/Playwright_7Dec2026.git` |
| 2 | Is the config file allowed? | Command Prompt: `icacls "%USERPROFILE%\.ssh\config"`<br>PowerShell: `icacls "$HOME\.ssh\config"` | Only `SHIVAM\shiva:(F)` (SYSTEM / Administrators also OK) | [Issue 13](#issue-13-bad-owner-or-permissions-on-sshconfig) |
| 3 | Does SSH reach GitHub (current config)? | `ssh -T git@github.com` | `Hi ShivamPandit1213! You've successfully authenticated…` | Steps 4 and 5 |
| 4 | Test port 22 | `ssh -T -o HostName=github.com -o Port=22 git@github.com` | Same "Hi …" message | Port 22 blocked on this network |
| 5 | Test port 443 | `ssh -T -p 443 git@ssh.github.com` | Same "Hi …" message | Port 443 SSH blocked on this network |

Whichever port test answers "Hi …" is the one to use on that network (turn the port-443 block in `.ssh\config` off or on to match). If neither works, push over HTTPS, which uses the normal website connection:

**PowerShell** (`PS D:\...>`):

```powershell
# 🔴 One push over HTTPS (browser sign-in the first time)
git push https://github.com/ShivamPandit1213/Playwright_7Dec2026.git launchbrowser
```

**Command Prompt** (`D:\...>`):

```bat
REM 🔴 One push over HTTPS (browser sign-in the first time)
git push https://github.com/ShivamPandit1213/Playwright_7Dec2026.git launchbrowser
```

### When to use GitHub CLI

**Use it when:** you want to get the repository onto a new PC in one step, sign in from the terminal, or work with pull requests (for example the **Compare & pull request** banner on GitHub) without opening the browser. It doesn't push by itself: after cloning, you still run `git push`.

| What you need | Mandatory? |
|---|---|
| GitHub CLI installed (`gh --version` prints a version) | 🔴 Mandatory |
| Signed in: `gh auth login` (choose **GitHub.com**, then **HTTPS** or **SSH**, then **Login with a web browser**) | 🔴 Mandatory |
| The `owner/repo` name (from **Code** → **GitHub CLI**) | 🔴 Mandatory for `gh repo clone` |

**PowerShell** (`PS D:\...>`):

```powershell
# 🔴 Install GitHub CLI (once per PC). Close and reopen the window afterwards
winget install --id GitHub.cli
# 🔴 Sign in. The protocol you pick here (HTTPS or SSH) is what git push will use for cloned repos
gh auth login
# 🟢 Check you are signed in and which protocol is set
gh auth status
# 🟢 Download the repo into a new folder Playwright_7Dec2026 (only on a PC that doesn't have it yet)
gh repo clone ShivamPandit1213/Playwright_7Dec2026
# Go into it, then work and push as usual
cd Playwright_7Dec2026
git push
# 🟢 Open a pull request for the current branch (asks for title and target branch)
gh pr create
```

**Command Prompt** (`D:\...>`):

```bat
REM 🔴 Install GitHub CLI (once per PC). Close and reopen the window afterwards
winget install --id GitHub.cli
REM 🔴 Sign in. The protocol you pick here (HTTPS or SSH) is what git push will use for cloned repos
gh auth login
REM 🟢 Check you are signed in and which protocol is set
gh auth status
REM 🟢 Download the repo into a new folder Playwright_7Dec2026 (only on a PC that doesn't have it yet)
gh repo clone ShivamPandit1213/Playwright_7Dec2026
REM Go into it, then work and push as usual
cd Playwright_7Dec2026
REM Upload your new commits to the linked GitHub branch
git push
REM 🟢 Open a pull request for the current branch (asks for title and target branch)
gh pr create
```

### Switch between HTTPS, SSH and GitHub CLI

Step by step: [Flow F](#flow-f-switch-between-https-ssh-and-github-cli).

#### Switch summary

| From → To | Command (same in Command Prompt and PowerShell) | Mandatory first |
|---|---|---|
| SSH → HTTPS | `git remote set-url origin https://github.com/ShivamPandit1213/Playwright_7Dec2026.git` | Nothing (browser sign-in on the first push) |
| HTTPS → SSH | `git remote set-url origin git@github.com:ShivamPandit1213/Playwright_7Dec2026.git` | SSH key on GitHub; `ssh -T git@github.com` answers "Hi …" |
| SSH port 22 → port 443 | Turn on the port-443 block in `.ssh\config` | `ssh -T -p 443 git@ssh.github.com` answers "Hi …" |
| One push only, without switching | `git push https://github.com/ShivamPandit1213/Playwright_7Dec2026.git launchbrowser` | Nothing |
| `gh` clones → HTTPS / SSH | `gh config set git_protocol https` / `gh config set git_protocol ssh` | `gh auth login` |

### How to push from now on

1. 🔴 **First try a plain push.** It uses whatever `origin` is set to (HTTPS or SSH) and, for SSH, your `.ssh\config`:

   **PowerShell** (`PS D:\...>`):

   ```powershell
   # Push the current branch to its linked GitHub branch
   git push
   ```

   **Command Prompt** (`D:\...>`):

   ```bat
   REM Push the current branch to its linked GitHub branch
   git push
   ```

2. **If it times out**, check which address `origin` uses (`git remote -v`), then use whichever of these works on that network (🟢 pick one):

   | `origin` is | Network | Command (type it the same way in Command Prompt and PowerShell) | Changes your settings? |
   |---|---|---|---|
   | SSH | Port 22 blocked, port 443 open | `git -c core.sshCommand="ssh -o HostName=ssh.github.com -o Port=443" push` | No, this push only |
   | SSH | Port 443 SSH blocked, port 22 open | `git -c core.sshCommand="ssh -o HostName=github.com -o Port=22" push` | No, this push only |
   | SSH | SSH blocked on both ports | `git push https://github.com/ShivamPandit1213/Playwright_7Dec2026.git launchbrowser` | No, this push only. Browser sign-in the first time |
   | HTTPS | `Failed to connect to github.com port 443` | Wait a minute and run `git push` again; if it keeps failing, use another network (e.g. phone hotspot) | No |

3. 🟢 **If one way keeps working on that network**, make it permanent ([Switch between HTTPS, SSH and GitHub CLI](#switch-between-https-ssh-and-github-cli)), so plain `git push` works again.

4. 🟢 **Check it arrived:**

   **PowerShell** (`PS D:\...>`):

   ```powershell
   # Should say "Your branch is up to date with 'origin/launchbrowser'"
   git status
   ```

   **Command Prompt** (`D:\...>`):

   ```bat
   REM Should say "Your branch is up to date with 'origin/launchbrowser'"
   git status
   ```

   On GitHub: **Branches** page → `launchbrowser` shows "Updated just now".

[⬆ Back to top](#contents)

---

## 10. Check Status and Changes

**PowerShell** (`PS D:\...>`):

```powershell
# Staged, unstaged and untracked files; ahead/behind GitHub
git status
# Line-by-line changes NOT yet staged
git diff
# One line per changed file, with the number of changed lines
git diff --stat
# Line-by-line changes already staged (what the next commit will contain)
git diff --cached
# Last 5 commit(s), newest first
git log --oneline -5
```

**Command Prompt** (`D:\...>`):

```bat
REM Staged, unstaged and untracked files; ahead/behind GitHub
git status
REM Line-by-line changes NOT yet staged
git diff
REM One line per changed file, with the number of changed lines
git diff --stat
REM Line-by-line changes already staged (what the next commit will contain)
git diff --cached
REM Last 5 commit(s), newest first
git log --oneline -5
```

| Command | Shows |
|---|---|
| `git status` | Staged, unstaged and untracked files, plus ahead/behind counts |
| `git diff` | Line-by-line changes **not yet staged** |
| `git diff --stat` | One line per changed file, with a count of changed lines. Empty means nothing changed |
| `git diff --cached` | Line-by-line changes **already staged**, i.e. what the next commit will contain |
| `git log --oneline -5` | The last five commits |
| `git log --oneline --graph --all -15` | Branches and merges drawn as a graph |
| `git ls-files` | Every file Git is tracking |

> **Git only tracks files inside the repository.** Changing your Node version, installing browsers or editing Jenkins settings creates nothing to commit. Edit and save a file, confirm with `git diff --stat`, then commit.

If the terminal shows a `:` prompt and seems stuck, Git's pager is waiting. Press `q`. To turn the pager off permanently: `git config --global core.pager cat`.

[⬆ Back to top](#contents)

---

## 11. Stage and Commit

### Verify

**PowerShell** (`PS D:\...>`):

```powershell
# Staged, unstaged and untracked files; ahead/behind GitHub
git status
# Line-by-line changes NOT yet staged
git diff
```

**Command Prompt** (`D:\...>`):

```bat
REM Staged, unstaged and untracked files; ahead/behind GitHub
git status
REM Line-by-line changes NOT yet staged
git diff
```

Reading `git diff` before staging is the cheapest code review available.

### Act

**PowerShell** (`PS D:\...>`):

```powershell
# Stage the file(s) for the next commit: replace the placeholder with the name(s)
git add <file>
# Staged, unstaged and untracked files; ahead/behind GitHub
git status
# Save the staged changes as a commit with the message "Describe what changed"
git commit -m "Describe what changed"
```

**Command Prompt** (`D:\...>`):

```bat
REM Stage the file(s) for the next commit: replace the placeholder with the name(s)
git add <file>
REM Staged, unstaged and untracked files; ahead/behind GitHub
git status
REM Save the staged changes as a commit with the message "Describe what changed"
git commit -m "Describe what changed"
```

| Command | Use when |
|---|---|
| `git add <file>` | Staging one file. Preferred when the folder has other changes |
| `git add "my file.txt"` | The path contains spaces |
| `git add package.json package-lock.json` | Changing dependencies. Always commit both together, or `npm ci` fails |
| `git add .` | Staging everything not ignored. Check `git status` afterwards |
| `git restore --staged <file>` | You staged something by mistake (the edits are kept) |
| `git commit -m "message"` | Recording the staged snapshot |
| `git commit --amend -m "new message"` | Fixing the last commit's message (only if not yet pushed) |

### Confirm

**PowerShell** (`PS D:\...>`):

```powershell
# Last 1 commit(s), newest first
git log --oneline -1
# Staged, unstaged and untracked files; ahead/behind GitHub
git status
```

**Command Prompt** (`D:\...>`):

```bat
REM Last 1 commit(s), newest first
git log --oneline -1
REM Staged, unstaged and untracked files; ahead/behind GitHub
git status
```

> If the commit message needs the word "and", it is probably two commits.

---

### Staging a single file — why quote the filename

Quotes matter whenever a filename has spaces or special characters — common in this project set (e.g. `"Coolections and Arrays"`). Without quotes, CMD treats each space-separated word as a *separate* argument and Git tries to stage files that don't exist.

**PowerShell** (`PS D:\...>`):

```powershell
# Stage only this file for the next commit (quotes protect spaces in names)
git add "Jenkinsfile"
# Stage only the Playwright config
git add "playwright.config.ts"
# Stage one file deep in the source tree (forward slashes work on Windows too)
git add "src/main/java/com/paimana/pages/HomePage.java"
```

**Command Prompt** (`D:\...>`):

```bat
REM Stage only this file for the next commit (quotes protect spaces in names)
git add "Jenkinsfile"
REM Stage only the Playwright config
git add "playwright.config.ts"
REM Stage one file deep in the source tree (forward slashes work on Windows too)
git add "src/main/java/com/paimana/pages/HomePage.java"
```

Quotes are optional for simple filenames with no spaces, but using them every time removes the guesswork.

[⬆ Back to top](#contents)

---

## 12. Push to GitHub

### Verify

**PowerShell** (`PS D:\...>`):

```powershell
# Print the name of the branch you are on
git branch --show-current
# Staged, unstaged and untracked files; ahead/behind GitHub
git status
# Refresh your snapshot of GitHub (changes no files)
git fetch origin
# Commits you have that GitHub's main doesn't (= what a push would upload)
git log --oneline origin/main..HEAD
```

**Command Prompt** (`D:\...>`):

```bat
REM Print the name of the branch you are on
git branch --show-current
REM Staged, unstaged and untracked files; ahead/behind GitHub
git status
REM Refresh your snapshot of GitHub (changes no files)
git fetch origin
REM Commits you have that GitHub's main doesn't (= what a push would upload)
git log --oneline origin/main..HEAD
```

`git branch --show-current` prints the branch you are on, usually `main` or `master`. Use **that** name in every push command below. Older repositories, and repositories created before `init.defaultBranch main` was set, often use `master`.

The last command lists exactly what the push will upload. Empty output means there is nothing to push. On a `master` repository, use `origin/master..HEAD`. On the very first push, `origin/main` doesn't exist yet and the command errors. That is expected; skip it.

### Act

### Push commands and options

Every option used in this file, and the ones that are easy to mix up: [7.4 Command options explained](#26-command-options-explained--u--m---force-).

| When | Command | What the option does |
|---|---|---|
| First push of a branch | `git push -u origin main` | `-u` (= `--set-upstream`) links local `main` to GitHub's `main`, so plain `git push` / `git pull` work afterwards |
| Every push after that | `git push` | Pushes the current branch to its linked GitHub branch |
| Push a specific branch | `git push origin <branch-name>` | Pushes that branch, whichever branch you are on |
| Push a new branch | `git push -u origin <branch-name>` | Creates it on GitHub and links it |
| Push every local branch | `git push --all origin` | All branches at once |
| Push tags (versions) | `git push --tags` | Uploads tags such as `v1.0` |
| See what would be pushed, without pushing | `git push --dry-run` | Nothing is uploaded |
| Show more detail while pushing | `git push -v` | Verbose output (useful when debugging) |
| Delete a branch on GitHub | `git push origin --delete <branch-name>` | Removes the remote branch only |
| Overwrite GitHub, but only if nobody else pushed since your last fetch | `git push --force-with-lease` | Safer force: refuses if GitHub has commits you haven't seen |
| ⛔ Overwrite GitHub's branch with yours | `git push --force origin <branch-name>` | Replaces GitHub's history; other people's commits on that branch are lost |

### Push safety

| Command | Safe? | Use when |
|---|---|---|
| `git push` / `git push -u origin <branch>` | ✅ | Always the normal way |
| `git push --dry-run` | ✅ | Checking before a risky push |
| `git push --force-with-lease` | ⚠️ | Only after rewriting **your own** commits (e.g. `git commit --amend`) on a branch nobody else uses |
| `git push --force` | ⛔ | Almost never. Never on `main` / `master`, never to get past "fetch first" ([Section 14](#14-fix-a-rejected-push)) |

`-u` and `--set-upstream` are the same option: `-u` is the short form. It is needed only once per branch. After that, plain `git push` knows where to go.

> **Spelling:** it is `--set-upstream`, with an **r**: up-st**r**eam. A typo such as `--set-upsteam` fails with `error: unknown option 'set-upsteam'` and a long usage list, and nothing is pushed. Use the short `-u` to avoid the typo entirely.

**PowerShell** (`PS D:\...>`):

```powershell
# Print the name of the branch you are on
git branch --show-current
# Upload master and link it to GitHub's master (-u), so a plain "git push" works next time
git push -u origin master
# Each branch, its last commit and the GitHub branch it is linked to
git branch -vv
```

**Command Prompt** (`D:\...>`):

```bat
REM Print the name of the branch you are on
git branch --show-current
REM Upload master and link it to GitHub's master (-u), so a plain "git push" works next time
git push -u origin master
REM Each branch, its last commit and the GitHub branch it is linked to
git branch -vv
```

The last line must show `[origin/master]` next to the branch. From now on, `git push` and `git pull` work without arguments.

### If the first push fails after the typo is fixed

| You see | Cause | Fix |
|---|---|---|
| `! [rejected] master -> master (fetch first)` | The GitHub repository was created with a README, license or `.gitignore`, so it already has a commit you don't | `git pull --no-rebase origin master --allow-unrelated-histories`, then `git push -u origin master` |
| The push succeeds, but GitHub shows **two** branches, `main` and `master` | The GitHub repository's default branch is `main`, and your push created a separate `master` next to it | Rename locally and push to `main` (commands below) |
| A sign-in window, or `Authentication failed` | GitHub doesn't accept account passwords over HTTPS | Sign in through the Git Credential Manager browser window, or paste a Personal Access Token as the password ([Section 4](#4-one-time-setup)) |

**Check the GitHub default branch before choosing `master` or `main`:**

**PowerShell** (`PS D:\...>`):

```powershell
# Which branch is GitHub's default? (ref: refs/heads/...)
git ls-remote --symref origin HEAD
```

**Command Prompt** (`D:\...>`):

```bat
REM Which branch is GitHub's default? (ref: refs/heads/...)
git ls-remote --symref origin HEAD
```

| Output starts with | Push with |
|---|---|
| `ref: refs/heads/main` | `git branch -M main`, then `git push -u origin main` |
| `ref: refs/heads/master` | `git push -u origin master` |
| Nothing (empty repository) | Either. `main` matches GitHub's default for new repositories |

**Switch a `master` repository to `main`:**

**PowerShell** (`PS D:\...>`):

```powershell
# Rename the current branch to main (-M = even if main already exists)
git branch -M main
# Upload main and link it to GitHub's main (-u), so a plain "git push" works next time
git push -u origin main
# Each branch, its last commit and the GitHub branch it is linked to
git branch -vv
```

**Command Prompt** (`D:\...>`):

```bat
REM Rename the current branch to main (-M = even if main already exists)
git branch -M main
REM Upload main and link it to GitHub's main (-u), so a plain "git push" works next time
git push -u origin main
REM Each branch, its last commit and the GitHub branch it is linked to
git branch -vv
```

If a `master` branch was already pushed by mistake, delete it on GitHub only after `main` is pushed and set as the default (GitHub → Settings → Branches): `git push origin --delete master`.

### Read the output

| Output | Meaning |
|---|---|
| `2dd823e..c5fc942  main -> main` | Success. Commits in that range were uploaded |
| `Everything up-to-date` | Nothing new to send. Commit first if you expected changes |
| `! [rejected] main -> main (fetch first)` | GitHub has commits you don't. See [Section 14](#14-fix-a-rejected-push) |
| `src refspec main does not match any` | No commits on `main` yet, or the branch is called `master`. Check `git branch --show-current` |
| `error: unknown option 'set-upsteam'` | Misspelled option. Nothing was pushed. Use `-u` or `--set-upstream` |
| `branch 'master' set up to track 'origin/master'.` | Success: upstream set. Plain `git push` works from now on |

### Confirm

**PowerShell** (`PS D:\...>`):

```powershell
# Staged, unstaged and untracked files; ahead/behind GitHub
git status
# Last 3 commits on GitHub's main, as of the last fetch
git log --oneline origin/main -3
```

**Command Prompt** (`D:\...>`):

```bat
REM Staged, unstaged and untracked files; ahead/behind GitHub
git status
REM Last 3 commits on GitHub's main, as of the last fetch
git log --oneline origin/main -3
```

`git status` should say "up to date with 'origin/main'". Refresh the GitHub page to see the new commit.

[⬆ Back to top](#contents)

---

## 13. Pull from GitHub

### Verify

**PowerShell** (`PS D:\...>`):

```powershell
# Staged, unstaged and untracked files; ahead/behind GitHub
git status
# Refresh your snapshot of GitHub (changes no files)
git fetch origin
# Commits GitHub's main has that you don't (empty = nothing to pull)
git log --oneline HEAD..origin/main
# Commits you have that GitHub's main doesn't (= what a push would upload)
git log --oneline origin/main..HEAD
```

**Command Prompt** (`D:\...>`):

```bat
REM Staged, unstaged and untracked files; ahead/behind GitHub
git status
REM Refresh your snapshot of GitHub (changes no files)
git fetch origin
REM Commits GitHub's main has that you don't (empty = nothing to pull)
git log --oneline HEAD..origin/main
REM Commits you have that GitHub's main doesn't (= what a push would upload)
git log --oneline origin/main..HEAD
```

| First list (theirs) | Second list (yours) | Situation |
|---|---|---|
| Empty | Any | Nothing to pull |
| Has commits | Empty | You are only behind. The pull is a simple fast-forward |
| Has commits | Has commits | Diverged. The pull will merge or rebase |

### Act

| Command | What it does | Use when |
|---|---|---|
| `git pull` | Fetch and merge from the tracked branch | Everyday use once upstream is set |
| `git pull --ff-only` | Pull only if it's a fast-forward, otherwise stop | You expect to be only behind and want no surprises |
| `git pull --rebase origin main` | Replays your local commits on top of GitHub's | Your commits are unpushed; gives a straight history |
| `git pull --no-rebase origin main` | Creates a merge commit joining both histories | Others may already have your commits |
| `git pull --no-rebase -X ignore-space-at-eol origin main` | Merge that ignores line-ending differences | Every line conflicts only because of CRLF vs LF |

### Pull refused because of uncommitted changes

```text
error: Your local changes to the following files would be overwritten by merge
```

**PowerShell** (`PS D:\...>`):

```powershell
# Park uncommitted edits; the folder returns to the last commit
git stash
# Download GitHub's new commits and merge them into your branch
git pull
# Put the parked edits back
git stash pop
```

**Command Prompt** (`D:\...>`):

```bat
REM Park uncommitted edits; the folder returns to the last commit
git stash
REM Download GitHub's new commits and merge them into your branch
git pull
REM Put the parked edits back
git stash pop
```

`git stash` parks your edits, the pull runs on a clean folder, and `git stash pop` puts your edits back.

### Confirm

**PowerShell** (`PS D:\...>`):

```powershell
# Last 5 commit(s), newest first
git log --oneline -5
# Staged, unstaged and untracked files; ahead/behind GitHub
git status
```

**Command Prompt** (`D:\...>`):

```bat
REM Last 5 commit(s), newest first
git log --oneline -5
REM Staged, unstaged and untracked files; ahead/behind GitHub
git status
```

[⬆ Back to top](#contents)

---

## 14. Fix a Rejected Push

```text
! [rejected]        main -> main (fetch first)
```

GitHub has commits you don't. Nothing is wrong yet.

**Cause:** the branch on GitHub has a commit your local repo doesn't have. It got there without you — a README added or a file edited on the github.com website, a branch or pull request merged in the browser, or a push from another machine. Git refuses the push because accepting it would erase that commit. This is a safety feature, not a problem with your project.

**Why `git status` still said "up to date with 'origin/main'":** that line compares your branch to your *last-fetched snapshot* of GitHub, not to GitHub itself. The snapshot only refreshes when you run `git fetch` or `git pull` — the same staleness problem as `git branch -r` in [Section 16](#checking-how-many-branches-the-github-repo-has).

**Check first — is this your problem?**

**PowerShell** (`PS D:\...>`):

```powershell
# Ask GitHub right now which branches exist and which commit each is on
git ls-remote --heads origin
# Show the commit your local snapshot THINKS GitHub's main is on
git log --oneline -1 origin/main
```

**Command Prompt** (`D:\...>`):

```bat
REM Ask GitHub right now which branches exist and which commit each is on
git ls-remote --heads origin
REM Show the commit your local snapshot THINKS GitHub's main is on
git log --oneline -1 origin/main
```

The first shows the commit GitHub's `main` is *actually* on; the second shows the commit your local snapshot *thinks* it's on. If the two hashes differ, this is the cause.

Real example from `paimana_1point1`: `ls-remote` showed `main` at `4523a37`, local `origin/main` was at `b080ba4`, and `4523a37` appeared nowhere in `git log` — a commit existed on GitHub that had never been downloaded.

### Verify

**PowerShell** (`PS D:\...>`):

```powershell
# Refresh your snapshot of GitHub (changes no files)
git fetch origin
# Commits GitHub's main has that you don't (empty = nothing to pull)
git log --oneline HEAD..origin/main
# Commits you have that GitHub's main doesn't (= what a push would upload)
git log --oneline origin/main..HEAD
```

**Command Prompt** (`D:\...>`):

```bat
REM Refresh your snapshot of GitHub (changes no files)
git fetch origin
REM Commits GitHub's main has that you don't (empty = nothing to pull)
git log --oneline HEAD..origin/main
REM Commits you have that GitHub's main doesn't (= what a push would upload)
git log --oneline origin/main..HEAD
```

### Read

| Result | Situation | Act |
|---|---|---|
| Second list is **empty** | You are only behind | `git pull --ff-only`, then push |
| Both lists have entries | Genuinely diverged | `git pull --rebase origin main` or `git pull --no-rebase origin main` |
| First list is empty | Already current | Retry `git push` |

A real example: a branch reported "diverged, 1 and 9 commits", but after fetching, the second list was empty, because GitHub's merge commit already contained the local work. The pull became a fast-forward with nothing to replay. **The divergence message was stale information, not a conflict.**

### Act: download the missing commit, merge it into yours, then push

**PowerShell** (`PS D:\...>`):

```powershell
# 1. Download GitHub's latest commits WITHOUT touching any of your files.
# Refreshes your local snapshot of origin/main to match GitHub.
git fetch origin

# 2. Show what GitHub has that you don't.
# "main..origin/main" means "in origin/main but NOT in main".
# Expect one or more lines. If it prints nothing, skip to step 6.
git log --oneline main..origin/main

# 3. Optional — list the files that commit changed.
# Any file here that you ALSO changed locally = a conflict is coming in step 4.
git show --stat origin/main

# 4. Merge GitHub's commit into your local main.
# --no-rebase = keep both commits exactly as they are and add one "merge commit"
# that joins them (safest option, nothing rewritten).
# An editor may open with a pre-written message — just save and close it.
# If it stops with CONFLICT instead, jump to the conflict section below.
git pull --no-rebase origin main

# 5. Confirm it worked: top line is a "Merge branch 'main'..." commit, with
# your commit and GitHub's commit both underneath it.
git log --oneline

# 6. Push — succeeds now because your main contains everything GitHub's main has.
git push
```

**Command Prompt** (`D:\...>`):

```bat
REM 1. Download GitHub's latest commits WITHOUT touching any of your files.
REM    Refreshes your local snapshot of origin/main to match GitHub.
git fetch origin

REM 2. Show what GitHub has that you don't.
REM    "main..origin/main" means "in origin/main but NOT in main".
REM    Expect one or more lines. If it prints nothing, skip to step 6.
git log --oneline main..origin/main

REM 3. Optional — list the files that commit changed.
REM    Any file here that you ALSO changed locally = a conflict is coming in step 4.
git show --stat origin/main

REM 4. Merge GitHub's commit into your local main.
REM    --no-rebase = keep both commits exactly as they are and add one "merge commit"
REM    that joins them (safest option, nothing rewritten).
REM    An editor may open with a pre-written message — just save and close it.
REM    If it stops with CONFLICT instead, jump to the conflict section below.
git pull --no-rebase origin main

REM 5. Confirm it worked: top line is a "Merge branch 'main'..." commit, with
REM    your commit and GitHub's commit both underneath it.
git log --oneline

REM 6. Push — succeeds now because your main contains everything GitHub's main has.
git push
```

If the pull stops with conflicts, go to [Section 15](#15-resolve-merge-conflicts).

> **Never** fix a rejected push with `git push --force` or `--force-with-lease`. It deletes the GitHub commits you haven't looked at yet.

---

### Summary table

| Step | Command | Purpose |
|---|---|---|
| 1 | `git ls-remote --heads origin` vs `git log --oneline -1 origin/main` | Confirm GitHub is ahead of your local snapshot |
| 2 | `git fetch origin` | Download the missing commit(s) — your files are untouched |
| 3 | `git log --oneline main..origin/main` | See exactly what GitHub has that you don't |
| 4 | `git pull --no-rebase origin main` | Merge it into your local branch |
| 5 | `git checkout --ours <file>` (keep local) **or** `git checkout --theirs <file>` (keep GitHub's) **or** edit by hand → `git add <file>` → `git commit -m "..."` | Only if step 4 reported a conflict |
| 6 | `git push` | Now succeeds |

[⬆ Back to top](#contents)

---

## 15. Resolve Merge Conflicts

```text
CONFLICT (content): Merge conflict in suites/smoke.xml
Automatic merge failed; fix conflicts and then commit the result.
```

### Verify

**PowerShell** (`PS D:\...>`):

```powershell
# Staged, unstaged and untracked files; ahead/behind GitHub
git status
# List only the files still in conflict
git diff --name-only --diff-filter=U
```

**Command Prompt** (`D:\...>`):

```bat
REM Staged, unstaged and untracked files; ahead/behind GitHub
git status
REM List only the files still in conflict
git diff --name-only --diff-filter=U
```

The second command lists only the conflicted files.

### Read

Open each file. Git has written both versions in place:

```text
<<<<<<< HEAD
your version
=======
their version
>>>>>>> 4523a37
```

`HEAD` is yours. The hash at the bottom is theirs.

### Act

| Situation | Command |
|---|---|
| Both edits matter | Edit the file by hand. Keep what you need and delete the three marker lines |
| Your version is correct | `git checkout --ours <file>` |
| Their version is correct | `git checkout --theirs <file>` |
| The file was deleted on one side and should stay deleted | `git rm <file>` |

Then mark each file as resolved and finish:

**PowerShell** (`PS D:\...>`):

```powershell
# Stage the file(s) for the next commit: replace the placeholder with the name(s)
git add <file>
# Staged, unstaged and untracked files; ahead/behind GitHub
git status
# Create the merge commit (an editor may open: save and close it)
git commit
```

**Command Prompt** (`D:\...>`):

```bat
REM Stage the file(s) for the next commit: replace the placeholder with the name(s)
git add <file>
REM Staged, unstaged and untracked files; ahead/behind GitHub
git status
REM Create the merge commit (an editor may open: save and close it)
git commit
```

If you were rebasing, finish with `git rebase --continue` instead of `git commit`.

### Confirm no markers are left

**PowerShell** (`PS D:\...>`):

```powershell
# Find leftover conflict markers, with file and line number (nothing printed = clean)
git grep -n "<<<<<<<"
# Warn about leftover conflict markers and whitespace errors (nothing printed = clean)
git diff --check
```

**Command Prompt** (`D:\...>`):

```bat
REM Find leftover conflict markers, with file and line number (nothing printed = clean)
git grep -n "<<<<<<<"
REM Warn about leftover conflict markers and whitespace errors (nothing printed = clean)
git diff --check
```

Nothing should print. Committed conflict markers are a common and embarrassing mistake.

---

### Conflict: same file on both sides with different content

Git found two different versions of one file and can't choose for you. The message tells you which kind:

| Message | Meaning |
|---|---|
| `CONFLICT (content): Merge conflict in <file>` | The file already existed; you and GitHub both edited the same lines |
| `CONFLICT (add/add): Merge conflict in <file>` | The file is **new on both sides** — you created it locally, and a file with the same name was created on GitHub with different content (e.g. a `README.md` written on the website while you also added one locally) |

Nothing is broken — the merge is **paused**, waiting for you. `git status` says "You have unmerged paths" and lists the file as `both modified` or `both added`. Until you resolve it and commit, `git log` shows no merge commit and `git push` keeps failing.

**Naming trap:** during a merge, **ours** = your local branch (`HEAD`), **theirs** = the commit coming in from GitHub.

Pick **one** of the three:

| Want | Command |
|---|---|
| **Use the local file, remove GitHub's** | `git checkout --ours <file>` |
| **Remove the local file, use GitHub's** | `git checkout --theirs <file>` |
| Keep both / mix them by hand | Open the file in VS Code or Notepad and edit it — see C below |

**PowerShell** (`PS D:\...>`):

```powershell
# A. Keep YOUR local version, discard GitHub's
git checkout --ours README.md

# B. Keep GITHUB's version, discard your local one
git checkout --theirs README.md

# C. Keep both: the file currently holds both versions between marker lines:
# <<<<<<< HEAD        ← your version starts here
# =======             ← divider
# >>>>>>> 4523a37     ← GitHub's version ends here (hash = GitHub's commit)
# Delete ONLY the three marker lines, reorder the content if you like, save.
# VS Code shows "Accept Current / Incoming / Both Changes" buttons instead —
# Current = your local version, Incoming = GitHub's.
```

**Command Prompt** (`D:\...>`):

```bat
REM A. Keep YOUR local version, discard GitHub's
git checkout --ours README.md

REM B. Keep GITHUB's version, discard your local one
git checkout --theirs README.md

REM C. Keep both: the file currently holds both versions between marker lines:
REM    <<<<<<< HEAD        ← your version starts here
REM    =======             ← divider
REM    >>>>>>> 4523a37     ← GitHub's version ends here (hash = GitHub's commit)
REM    Delete ONLY the three marker lines, reorder the content if you like, save.
REM    VS Code shows "Accept Current / Incoming / Both Changes" buttons instead —
REM    Current = your local version, Incoming = GitHub's.
```

Run A **or** B, never both — each one overwrites the file with a single version, and whichever you ran **last** wins. `Updated 1 path from the index` is the confirmation. Check what you're holding before moving on:

**PowerShell** (`PS D:\...>`):

```powershell
# Print the file's content in the window to check it
type README.md
```

**Command Prompt** (`D:\...>`):

```bat
REM Print the file's content in the window to check it
type README.md
```

Then finish the merge — same in all three cases:

**PowerShell** (`PS D:\...>`):

```powershell
# marks the conflict resolved — after this, --ours/--theirs no longer work for this file
git add README.md
# should say "All conflicts fixed but you are still merging"
git status
# creates the merge commit
git commit -m "Merge GitHub main into local main"
# merge commit on top, your commit and GitHub's both below it
git log --oneline
# Upload your new commits to the linked GitHub branch
git push
```

**Command Prompt** (`D:\...>`):

```bat
REM marks the conflict resolved — after this, --ours/--theirs no longer work for this file
git add README.md
REM should say "All conflicts fixed but you are still merging"
git status
REM creates the merge commit
git commit -m "Merge GitHub main into local main"
REM merge commit on top, your commit and GitHub's both below it
git log --oneline
REM Upload your new commits to the linked GitHub branch
git push
```

**Getting the dropped version back later:** whichever version you discarded is still in history under its commit. Pull it out into a separate file:

**PowerShell** (`PS D:\...>`):

```powershell
# Save that commit's version of the file into a new file
cmd /c "git show <commit-hash>:<file> > <new-file-name>"
# Stage the recovered file
git add <new-file-name>
# Save the staged changes as one commit with this message
git commit -m "Keep other version of <file> as <new-file-name>"
# Upload your new commits to the linked GitHub branch
git push
```

**Command Prompt** (`D:\...>`):

```bat
REM Save that commit's version of the file into a new file
git show <commit-hash>:<file> > <new-file-name>
REM Stage the recovered file
git add <new-file-name>
REM Save the staged changes as one commit with this message
git commit -m "Keep other version of <file> as <new-file-name>"
REM Upload your new commits to the linked GitHub branch
git push
```

To find the hash, run `git log --oneline`: GitHub's version is the top commit that step 2 listed; your version is your own commit sitting directly under the merge commit.

Real example from `paimana_1point1`: `--ours` kept the local `README.md`, so GitHub's Git-guide README was dropped — but it still lived in commit `4523a37`, recoverable with `git show 4523a37:README.md > GIT_GUIDE.md`.

Other kinds of conflict — a file deleted on one side, binary files, line endings, several files at once, rebase, branch merges, GitHub pull requests — are in [Section 15](#other-scenarios).

**Never use `git push --force` to get past this error.** It would delete the GitHub commit from the branch — and you don't know what that commit was until step 2 shows you.

**The one-line rule:** `push` is only allowed when your branch already contains every commit the remote has. `fetch` downloads the missing commit, `pull` adds it to your branch, and then `push` goes through.

### Other scenarios

[Same file on both sides](#conflict-same-file-on-both-sides-with-different-content) covers the case already hit once. Below is the full list: every other way a conflict shows up during `pull` / `merge` / `rebase`, what the message means, and the exact commands to get out of it.

**The pattern is the same in every scenario:**

| Step | What to do | Command |
|---|---|---|
| 1 | Fix each conflicted file — edit by hand, or pick a side | hand-edit · `git checkout --ours <file>` · `git checkout --theirs <file>` · `git rm <file>` |
| 2 | Tell Git that file is done | `git add <file>` (or `git rm <file>` if the answer is "delete it") |
| 3 | Finish the operation you were in the middle of | merge or pull → `git commit` · rebase → `git rebase --continue` · stash pop → `git stash drop` |
| 4 | Push | `git push` |
| Escape hatch | Give up and put everything back exactly as it was | `git merge --abort` or `git rebase --abort` |

#### Which state am I in?

Run `git status` — its first lines say exactly what Git is waiting for:

| `git status` says | Meaning | Finish with |
|---|---|---|
| `Unmerged paths:` then `both modified` / `both added` / `deleted by us` / `deleted by them` | A conflict still needs resolving | Fix the file, then `git add <file>` (or `git rm <file>`) |
| `All conflicts fixed but you are still merging.` | Every file is resolved; the merge just needs its commit | `git commit -m "..."` |
| `You are currently rebasing` / `interactive rebase in progress` | The conflict happened during a rebase | `git add <file>` → `git rebase --continue` |
| `Your branch is ahead of 'origin/main' by N commits.` | Done locally, not pushed yet | `git push` |

#### Quick lookup — message to scenario

| What you see | Go to |
|---|---|
| `CONFLICT (content): Merge conflict in <file>` | [Scenario 1](#scenario-1--both-sides-edited-the-same-lines) |
| `CONFLICT (add/add): Merge conflict in <file>` | [Scenario 2](#scenario-2--both-sides-created-the-same-new-file) |
| `CONFLICT (modify/delete): <file> deleted in ... and modified in ...` | [Scenario 3](#scenario-3--edited-on-one-side-deleted-on-the-other) |
| `warning: Cannot merge binary files: <file>` | [Scenario 4](#scenario-4--binary-file-screenshot-excel-jar-pdf) |
| Markers wrap the **entire** file though you changed one line | [Scenario 5](#scenario-5--the-whole-file-conflicts-after-a-one-line-change-line-endings) |
| Several `CONFLICT` lines from one pull | [Scenario 6](#scenario-6--several-files-conflict-at-once) |
| `error: Your local changes to the following files would be overwritten by merge` | [Scenario 7](#scenario-7--pull-refused-your-local-changes-would-be-overwritten-by-merge) |
| `error: could not apply <hash>...` and a `git rebase --continue` hint | [Scenario 8](#scenario-8--conflict-during-a-rebase-pull) |
| Conflict after `git merge <branch>` | [Scenario 9](#scenario-9--conflict-when-merging-a-branch-locally) |
| GitHub: "This branch has conflicts that must be resolved" | [Scenario 10](#scenario-10--conflict-on-a-github-pull-request) |
| `<<<<<<< HEAD` lines showing up on GitHub or breaking the build | [Scenario 11](#scenario-11--conflict-markers-got-committed-by-mistake) |
| Don't want to deal with it right now | [Backing out](#backing-out--abort-and-return-to-before-the-pull) |

#### Scenario 1 — Both sides edited the same lines

```
CONFLICT (content): Merge conflict in src/main/resources/config.properties
```

**Cause:** the file already existed, and the same lines were changed locally and on GitHub in different ways.

**PowerShell** (`PS D:\...>`):

```powershell
# Option A — hand-merge: open the file, delete the <<<<<<< / ======= / >>>>>>> marker lines,
# keep the lines you want from each side, save.
# Option B — take one side whole (run ONE of these, not both — the last one wins):
# keep local, drop GitHub's
git checkout --ours <file>
# keep GitHub's, drop local
git checkout --theirs <file>

# Mark this file as ready / resolved
git add <file>
# Save the staged changes as one commit with this message
git commit -m "Merge GitHub main into local main"
# Upload your new commits to the linked GitHub branch
git push
```

**Command Prompt** (`D:\...>`):

```bat
REM Option A — hand-merge: open the file, delete the <<<<<<< / ======= / >>>>>>> marker lines,
REM            keep the lines you want from each side, save.
REM Option B — take one side whole (run ONE of these, not both — the last one wins):
REM keep local, drop GitHub's
git checkout --ours <file>
REM keep GitHub's, drop local
git checkout --theirs <file>

REM Mark this file as ready / resolved
git add <file>
REM Save the staged changes as one commit with this message
git commit -m "Merge GitHub main into local main"
REM Upload your new commits to the linked GitHub branch
git push
```

Full detail, including the `ours` / `theirs` naming trap and how to get the dropped version back: [Section 15](#conflict-same-file-on-both-sides-with-different-content).

#### Scenario 2 — Both sides created the same new file

```
CONFLICT (add/add): Merge conflict in README.md
```

**Cause:** you created a file locally, and a file with the same name was created on GitHub (typically on the website) with different content. Git has no common starting point to merge from, so it usually flags the whole file.

Resolution is identical to Scenario 1 — pick a side with `--ours` / `--theirs`, or hand-merge. The worked example with real output is in [Section 15](#conflict-same-file-on-both-sides-with-different-content).

#### Scenario 3 — Edited on one side, deleted on the other

```
CONFLICT (modify/delete): suites/env-check.xml deleted in HEAD and modified in 4523a37.
Version 4523a37 of suites/env-check.xml left in tree.
```

**Cause:** one side deleted the file, the other changed it. `deleted in HEAD` = you deleted it locally and GitHub edited it; `deleted in 4523a37` = the reverse. Git leaves the edited version in your folder and asks which you meant. There are no markers to edit — the choice is keep or delete.

**PowerShell** (`PS D:\...>`):

```powershell
# Keep the file (the edited version is already sitting in your folder):
git add <file>

# — or — delete it for good:
git rm <file>

# Save the staged changes as one commit with this message
git commit -m "Merge GitHub main into local main"
# Upload your new commits to the linked GitHub branch
git push
```

**Command Prompt** (`D:\...>`):

```bat
REM Keep the file (the edited version is already sitting in your folder):
git add <file>

REM — or — delete it for good:
git rm <file>

REM Save the staged changes as one commit with this message
git commit -m "Merge GitHub main into local main"
REM Upload your new commits to the linked GitHub branch
git push
```

`git status` shows this one as `deleted by us` or `deleted by them` under Unmerged paths.

#### Scenario 4 — Binary file (screenshot, Excel, jar, PDF)

```
warning: Cannot merge binary files: screenshots/login.png (HEAD vs. 4523a37)
CONFLICT (content): Merge conflict in screenshots/login.png
```

**Cause:** both sides changed a file that isn't text, so Git can't put markers inside it — there is nothing to hand-merge. Common in test projects: screenshots, `.xlsx` test data, `.jar`, `.pdf`.

**PowerShell** (`PS D:\...>`):

```powershell
# keep your version
git checkout --ours <file>
# ...or keep GitHub's version (run only ONE of these two)
git checkout --theirs <file>

# Mark this file as ready / resolved
git add <file>
# Save the staged changes as one commit with this message
git commit -m "Merge GitHub main into local main"
# Upload your new commits to the linked GitHub branch
git push
```

**Command Prompt** (`D:\...>`):

```bat
REM keep your version
git checkout --ours <file>
REM ...or keep GitHub's version (run only ONE of these two)
git checkout --theirs <file>

REM Mark this file as ready / resolved
git add <file>
REM Save the staged changes as one commit with this message
git commit -m "Merge GitHub main into local main"
REM Upload your new commits to the linked GitHub branch
git push
```

If you need both, keep one under the original name and pull the other out of history under a new name: `git show <commit-hash>:<file> > <new-file-name>`, then `git add` / `git commit` / `git push` it.

#### Scenario 5 — The whole file conflicts after a one-line change (line endings)

**Symptom:** you changed one or two lines, but the conflict markers wrap the **entire** file — every line looks different. `git diff` shows `^M` at the ends of lines. Usually preceded by warnings like `CRLF will be replaced by LF the next time Git touches it`.

**Cause:** one side saved the file with Windows line endings (CRLF), the other with Unix (LF), so Git sees every line as changed. The content is the same — only the invisible end-of-line characters differ.

**PowerShell** (`PS D:\...>`):

```powershell
# 1. Back out of the half-done merge — nothing is lost
git merge --abort

# 2. Redo the pull, telling Git to ignore end-of-line differences while merging
git pull --no-rebase -X ignore-space-at-eol origin main

# 3a. If it completes cleanly (an editor may open — save and close), you're done:
git push

# 3b. If a CONFLICT remains, it's now only the lines you really changed — fix as in Scenario 1:
git add <file>
# Save the staged changes as one commit with this message
git commit -m "Merge GitHub main into local main"
# Upload your new commits to the linked GitHub branch
git push
```

**Command Prompt** (`D:\...>`):

```bat
REM 1. Back out of the half-done merge — nothing is lost
git merge --abort

REM 2. Redo the pull, telling Git to ignore end-of-line differences while merging
git pull --no-rebase -X ignore-space-at-eol origin main

REM 3a. If it completes cleanly (an editor may open — save and close), you're done:
git push

REM 3b. If a CONFLICT remains, it's now only the lines you really changed — fix as in Scenario 1:
git add <file>
REM Save the staged changes as one commit with this message
git commit -m "Merge GitHub main into local main"
REM Upload your new commits to the linked GitHub branch
git push
```

**Prevent it:** make sure the project's `.gitattributes` contains the line `* text=auto`. Git then stores every text file with LF and hands you CRLF on Windows, so both sides always agree.

#### Scenario 6 — Several files conflict at once

```
CONFLICT (content): Merge conflict in pom.xml
CONFLICT (content): Merge conflict in Jenkinsfile
CONFLICT (add/add): Merge conflict in README.md
Automatic merge failed; fix conflicts and then commit the result.
```

**Cause:** nothing special — one pull, several files touched on both sides. Each file is resolved on its own (whichever scenario above applies to it); the merge is finished **once**, after all of them.

**PowerShell** (`PS D:\...>`):

```powershell
# List every file still waiting — repeat until it prints nothing
git diff --name-only --diff-filter=U

# For each file: fix it (hand-edit / --ours / --theirs / git rm), then mark it done
git add <file>

# When the list is empty:
# should say "All conflicts fixed but you are still merging"
git status
# Save the staged changes as one commit with this message
git commit -m "Merge GitHub main into local main"
# Upload your new commits to the linked GitHub branch
git push
```

**Command Prompt** (`D:\...>`):

```bat
REM List every file still waiting — repeat until it prints nothing
git diff --name-only --diff-filter=U

REM For each file: fix it (hand-edit / --ours / --theirs / git rm), then mark it done
git add <file>

REM When the list is empty:
REM should say "All conflicts fixed but you are still merging"
git status
REM Save the staged changes as one commit with this message
git commit -m "Merge GitHub main into local main"
REM Upload your new commits to the linked GitHub branch
git push
```

`git add .` at the end marks everything at once — fine, but only after you have actually looked at every file. A file still containing `<<<<<<<` markers gets committed as-is, markers and all (that's Scenario 11).

#### Scenario 7 — Pull refused: "Your local changes would be overwritten by merge"

```
error: Your local changes to the following files would be overwritten by merge:
        src/main/resources/config.properties
Please commit your changes or stash them before you merge.
Aborting
```

**Cause:** not a conflict yet. Git stopped *before* merging because you have uncommitted edits in a file the incoming commit also changes, and merging would destroy them. Nothing has been touched.

**PowerShell** (`PS D:\...>`):

```powershell
# Option A (usual) — commit your work first, then pull
git add .
# Save the staged changes as one commit with this message
git commit -m "what changed"
# Download GitHub's main and merge it into yours (adds a merge commit, rewrites nothing)
git pull --no-rebase origin main

# Option B — not ready to commit? Park the edits, pull, bring them back
# sets your uncommitted edits aside; folder returns to the last commit
git stash
# Download GitHub's main and merge it into yours (adds a merge commit, rewrites nothing)
git pull --no-rebase origin main
# re-applies your edits on top of the new code
git stash pop
```

**Command Prompt** (`D:\...>`):

```bat
REM Option A (usual) — commit your work first, then pull
git add .
REM Save the staged changes as one commit with this message
git commit -m "what changed"
REM Download GitHub's main and merge it into yours (adds a merge commit, rewrites nothing)
git pull --no-rebase origin main

REM Option B — not ready to commit? Park the edits, pull, bring them back
REM sets your uncommitted edits aside; folder returns to the last commit
git stash
REM Download GitHub's main and merge it into yours (adds a merge commit, rewrites nothing)
git pull --no-rebase origin main
REM re-applies your edits on top of the new code
git stash pop
```

If `git stash pop` itself reports `CONFLICT`, fix the file as in Scenario 1, `git add <file>`, then finish with `git stash drop` (not `git commit` — nothing is being merged), and carry on with the usual add / commit / push.

#### Scenario 8 — Conflict during a rebase pull

If you ever use `git pull --rebase` instead of `--no-rebase`, a conflict looks like this:

```
CONFLICT (content): Merge conflict in Jenkinsfile
error: could not apply e2c1786... Update suite's testng file
hint: Resolve all conflicts manually, mark them as resolved with
hint: "git add/rm <conflicted_files>", then run "git rebase --continue".
```

**Cause:** a rebase replays your commits one at a time on top of GitHub's and stops at the first one that clashes. Two things differ from a merge:

1. **`--ours` and `--theirs` are swapped.** During a rebase Git stands on GitHub's commit and applies yours on top, so `--ours` = **GitHub's** version and `--theirs` = **your** version — the reverse of a merge. Hand-merging avoids the trap: the `<<<<<<< HEAD` side is GitHub's, the `>>>>>>>` side is yours.
2. **Finish with `git rebase --continue`, not `git commit`.**

**PowerShell** (`PS D:\...>`):

```powershell
# fix the file: hand-edit, or  --ours = GitHub's / --theirs = yours
git add <file>
# an editor may open to confirm the commit message — save and close
git rebase --continue
# If it stops again on the next commit: fix that file, git add it, git rebase --continue again
# When the rebase has finished, upload the result
git push
```

**Command Prompt** (`D:\...>`):

```bat
REM fix the file: hand-edit, or  --ours = GitHub's / --theirs = yours
git add <file>
REM an editor may open to confirm the commit message — save and close
git rebase --continue
REM If it stops again on the next commit: fix that file, git add it, git rebase --continue again
REM When the rebase has finished, upload the result
git push
```

To back out: `git rebase --abort` — your branch returns to exactly how it was before the pull.

#### Scenario 9 — Conflict when merging a branch locally

Merging a branch (`git checkout main` → `git merge QA_Testing`) can conflict exactly like a pull:

```
Auto-merging suites/smoke.xml
CONFLICT (content): Merge conflict in suites/smoke.xml
Automatic merge failed; fix conflicts and then commit the result.
```

**Cause:** same mechanics — a pull *is* a fetch followed by a merge. Here **ours** = the branch you are standing on (`main`), **theirs** = the branch being merged in (`QA_Testing`).

**PowerShell** (`PS D:\...>`):

```powershell
# fix each file: hand-edit, or
# keep main's version
git checkout --ours <file>
# keep QA_Testing's version
git checkout --theirs <file>

# Mark this file as ready / resolved
git add <file>
# Save the staged changes as one commit with this message
git commit -m "Merge QA_Testing into main"
# Upload your new commits to the linked GitHub branch
git push
```

**Command Prompt** (`D:\...>`):

```bat
REM fix each file: hand-edit, or
REM keep main's version
git checkout --ours <file>
REM keep QA_Testing's version
git checkout --theirs <file>

REM Mark this file as ready / resolved
git add <file>
REM Save the staged changes as one commit with this message
git commit -m "Merge QA_Testing into main"
REM Upload your new commits to the linked GitHub branch
git push
```

Back out with `git merge --abort`.

#### Scenario 10 — Conflict on a GitHub pull request

**Symptom:** on github.com the pull request shows **"This branch has conflicts that must be resolved"** and the Merge button is disabled.

**Cause:** `main` moved on after the branch was created — `QA_Testing` was branched, then `main` received new commits — and both touched the same lines. GitHub won't merge until someone chooses.

**Option A — in the browser (simple text conflicts):** click **Resolve conflicts** → GitHub opens the file with the same `<<<<<<<` / `=======` / `>>>>>>>` markers → edit, delete the markers → **Mark as resolved** → **Commit merge**. The PR becomes mergeable. GitHub refuses this route for binary files or large conflicts — use Option B.

**Option B — locally (any conflict, including binary):** bring `main` into the branch, fix it there, push the branch — the PR updates itself.

**PowerShell** (`PS D:\...>`):

```powershell
# Download GitHub's new commits without changing your files
git fetch origin
# Switch to the QA_Testing branch
git checkout QA_Testing
# merges main INTO the branch — conflicts show up here
git pull --no-rebase origin main
# fix each file (ours = QA_Testing, theirs = main), then:
git add <file>
# Save the staged changes as one commit with this message
git commit -m "Merge main into QA_Testing"
# PR now shows "This branch has no conflicts with the base branch"
git push
```

**Command Prompt** (`D:\...>`):

```bat
REM Download GitHub's new commits without changing your files
git fetch origin
REM Switch to the QA_Testing branch
git checkout QA_Testing
REM merges main INTO the branch — conflicts show up here
git pull --no-rebase origin main
REM fix each file (ours = QA_Testing, theirs = main), then:
git add <file>
REM Save the staged changes as one commit with this message
git commit -m "Merge main into QA_Testing"
REM PR now shows "This branch has no conflicts with the base branch"
git push
```

#### Scenario 11 — Conflict markers got committed by mistake

**Symptom:** a file on GitHub shows `<<<<<<< HEAD` / `=======` / `>>>>>>>` lines, or the build fails with a strange parse error (Maven on `pom.xml`, Jenkins on `Jenkinsfile`, TestNG on a suite XML).

**Cause:** `git add .` was run while a file still contained markers, so the half-resolved file was committed and pushed as-is.

**PowerShell** (`PS D:\...>`):

```powershell
# Find every tracked file that still contains markers
git grep -n "<<<<<<<"

# Open each one, delete the marker lines, keep the correct content, save. Then:
git add <file>
# Save the staged changes as one commit with this message
git commit -m "Remove leftover conflict markers"
# Upload your new commits to the linked GitHub branch
git push
```

**Command Prompt** (`D:\...>`):

```bat
REM Find every tracked file that still contains markers
git grep -n "<<<<<<<"

REM Open each one, delete the marker lines, keep the correct content, save. Then:
git add <file>
REM Save the staged changes as one commit with this message
git commit -m "Remove leftover conflict markers"
REM Upload your new commits to the linked GitHub branch
git push
```

#### Backing out — abort and return to before the pull

Any time a conflict is more than you want to deal with right now:

**PowerShell** (`PS D:\...>`):

```powershell
# tells you whether you're mid-merge or mid-rebase
git status
# if it said "you are still merging" or listed Unmerged paths after a pull / merge
git merge --abort
# if it said "You are currently rebasing"
git rebase --abort
```

**Command Prompt** (`D:\...>`):

```bat
REM tells you whether you're mid-merge or mid-rebase
git status
REM if it said "you are still merging" or listed Unmerged paths after a pull / merge
git merge --abort
REM if it said "You are currently rebasing"
git rebase --abort
```

Both put every file back exactly as it was before the pull — your commits, your files, nothing lost. GitHub's commits stay downloaded (the fetch already happened), so `git log --oneline main..origin/main` still shows what's waiting. Run the pull again whenever you're ready.

**Never** try to escape a conflict with `git push --force` (it deletes GitHub's commits) or by deleting the `.git` folder.

#### Conflict summary table

| # | Scenario | Fix | Finish |
|---|---|---|---|
| 1 | Both edited the same lines | hand-edit, or `git checkout --ours <file>` / `--theirs <file>` → `git add <file>` | `git commit` → `git push` |
| 2 | Both created the same new file | same as 1 | `git commit` → `git push` |
| 3 | Edited on one side, deleted on the other | keep: `git add <file>` — delete: `git rm <file>` | `git commit` → `git push` |
| 4 | Binary file | `git checkout --ours <file>` / `--theirs <file>` → `git add <file>` | `git commit` → `git push` |
| 5 | Whole file conflicts (line endings) | `git merge --abort` → `git pull --no-rebase -X ignore-space-at-eol origin main` | `git push` |
| 6 | Several files at once | `git diff --name-only --diff-filter=U` → fix + `git add` each | one `git commit` → `git push` |
| 7 | Pull refused (uncommitted edits) | `git add .` → `git commit` → pull again, or `git stash` → pull → `git stash pop` | usual `git push` |
| 8 | Conflict during a rebase | fix (`--ours` = GitHub's, `--theirs` = yours — swapped) → `git add <file>` | `git rebase --continue` → `git push` |
| 9 | Merging a branch locally | fix (`--ours` = current branch, `--theirs` = incoming branch) → `git add <file>` | `git commit` → `git push` |
| 10 | GitHub pull request | **Resolve conflicts** button, or merge `main` into the branch locally and push | PR becomes mergeable |
| 11 | Markers committed by mistake | `git grep -n "<<<<<<<"` → clean each file → `git add <file>` | `git commit` → `git push` |
| — | Give up for now | `git merge --abort` or `git rebase --abort` | nothing lost; pull again later |

[⬆ Back to top](#contents)

---

## 16. Work with Branches

Step-by-step versions: [add](#flow-a-add-a-branch), [rename](#flow-b-rename-a-branch), [switch](#flow-c-switch-branch), [update](#flow-d-update-a-branch), [delete](#flow-e-delete-a-branch).

### Verify

**PowerShell** (`PS D:\...>`):

```powershell
# Staged, unstaged and untracked files; ahead/behind GitHub
git status
# Refresh your snapshot of GitHub (changes no files)
git fetch origin
# List local and GitHub branches
git branch -a
```

**Command Prompt** (`D:\...>`):

```bat
REM Staged, unstaged and untracked files; ahead/behind GitHub
git status
REM Refresh your snapshot of GitHub (changes no files)
git fetch origin
REM List local and GitHub branches
git branch -a
```

Commit or stash anything pending before switching. Uncommitted work follows you to the new branch and lands wherever you commit it.

### Act

| When | Command |
|---|---|
| Start a new repo here (creates the first branch, usually `master`) | `git init` |
| Start a new repo with `main` as the first branch | `git init -b main` |
| Show the current branch (`*` marks it) | `git branch` |
| Show only the current branch's name | `git branch --show-current` |
| Set / rename the **current** branch | `git branch -M main` (or `master`) |
| Rename a **specific** local branch (old → new) | `git branch -m master main` |
| Create a new branch and switch to it | `git checkout -b <branch-name>` (or `git switch -c <branch-name>`) |
| Create a branch without switching to it | `git branch <branch-name>` |
| Switch to an existing branch | `git checkout <branch-name>` (or `git switch <branch-name>`) |
| Switch back to the previous branch | `git switch -` |
| Get a branch that exists only on GitHub | `git switch -c <branch> origin/<branch>` |
| Bring `main`'s latest commits into your branch | `git merge origin/main` |
| Push a new branch and set tracking | `git push -u origin <branch-name>` |
| Link the current branch to its GitHub branch (no push) | `git branch -u origin/<branch-name>` |
| Show each branch's linked GitHub branch and ahead/behind count | `git branch -vv` |
| List or count the branches on GitHub | see [Checking how many branches](#checking-how-many-branches-the-github-repo-has) |
| Delete a local branch (already merged) | `git branch -d <branch-name>` |
| Delete a local branch (even if not merged) | `git branch -D <branch-name>` |
| Delete a branch on GitHub | `git push origin --delete <branch-name>` |

`-m` vs `-M`: both rename. `-M` also overwrites a branch that already has the new name; `-m` refuses, which is safer.

### `.gitignore` differs per branch

`.gitignore` is a tracked file, so each branch has its own version. A file ignored on `main` may be unprotected on an older feature branch.

**PowerShell** (`PS D:\...>`):

```powershell
# Show .gitignore's content
type .gitignore
# Staged, unstaged and untracked files; ahead/behind GitHub
git status
```

**Command Prompt** (`D:\...>`):

```bat
REM Show .gitignore's content
type .gitignore
REM Staged, unstaged and untracked files; ahead/behind GitHub
git status
```

Any file that newly appears under "Untracked files" after a switch is not ignored on this branch. If it holds credentials, `git add .` here will commit it. To copy `main`'s ignore rules into this branch:

**PowerShell** (`PS D:\...>`):

```powershell
# Copy GitHub main's .gitignore into this branch
git checkout origin/main -- .gitignore
# Staged, unstaged and untracked files; ahead/behind GitHub
git status
# Line-by-line changes already staged (what the next commit will contain)
git diff --cached
```

**Command Prompt** (`D:\...>`):

```bat
REM Copy GitHub main's .gitignore into this branch
git checkout origin/main -- .gitignore
REM Staged, unstaged and untracked files; ahead/behind GitHub
git status
REM Line-by-line changes already staged (what the next commit will contain)
git diff --cached
```

> **Close your IDE before switching on Windows.** An open project holds folders locked, and Git asks `Deletion of directory '...' failed. Should I try again? (y/n)`. Answering `n` still completes the switch, but leaves empty folders behind.

### Confirm

**PowerShell** (`PS D:\...>`):

```powershell
# Each branch, its last commit and the GitHub branch it is linked to
git branch -vv
# Last 3 commit(s), newest first
git log --oneline -3
```

**Command Prompt** (`D:\...>`):

```bat
REM Each branch, its last commit and the GitHub branch it is linked to
git branch -vv
REM Last 3 commit(s), newest first
git log --oneline -3
```

---

### Renaming master to main and pushing it as a new branch

**Situation:** `git init` named your local branch `master`, but you want to push it as `main`. `git push origin main` fails because no local branch called `main` exists yet:

```
error: src refspec main does not match any
```

**PowerShell** (`PS D:\...>`):

```powershell
# See the current branch name (* marks it); git init usually creates "master"
git branch
# Rename the local branch master -> main. -m = rename; only the NAME changes, the commits stay the same
git branch -m master main
# Create "main" on GitHub with this project's code, and link it (-u) so plain "git push" works next time
git push -u origin main
# Check: should say "Your branch is up to date with 'origin/main'"
git status
```

**Command Prompt** (`D:\...>`):

```bat
REM See the current branch name (* marks it); git init usually creates "master"
git branch
REM Rename the local branch master -> main. -m = rename; only the NAME changes, the commits stay the same
git branch -m master main
REM Create "main" on GitHub with this project's code, and link it (-u) so plain "git push" works next time
git push -u origin main
REM Check: should say "Your branch is up to date with 'origin/main'"
git status
```

If the GitHub repository already has a `master` branch with **another project's** code, pushing `main` adds a separate branch and leaves `master` untouched:

| Command | Effect on GitHub's existing `master` |
|---|---|
| `git push -u origin main` | ✅ None: creates a separate `main` branch |
| `git push origin master` | ❌ Rejected: the two histories don't match |
| `git push --force origin master` | ⛔ Replaces the other project's code on `master`: never run this |

Things to know when two projects share one repository:

- **The branches are unrelated.** `main` and `master` share no history, so you can't merge one into the other or open a pull request between them.
- **GitHub shows `master` by default.** Visitors see the other project unless they switch to `main` (or you change the default branch under **Settings → General → Default branch**).
- **CI runs on both branches.** A GitHub Actions workflow that runs on pushes to `main` and `master` will fail on `main` until that project's secrets (e.g. `BASE_UAT`, `BASE_CRIP`, `APP_USER`, `APP_PASS`) are added under **Settings → Secrets and variables → Actions**.
- **Sign-in:** a remote added with an `https://` URL may ask you to sign in; an SSH URL (`git@github.com:...`) uses your SSH key instead.

**Better: keep each project in its own repository** (see *Pointing a project at a different GitHub repository* below).

### Checking how many branches the GitHub repo has

`git branch` on its own lists **local** branches only — it says nothing about what's on GitHub. Use these instead:

| Command | What it shows |
|---|---|
| `git branch -r` | Remote branches as of your **last fetch** — each listed as `origin/<name>` |
| `git branch -a` | Local **and** remote branches together — local ones plain, remote ones prefixed `remotes/origin/` |
| `git ls-remote --heads origin` | Asks GitHub **right now** for every branch it has, one per line — no fetch needed, always current |
| `git ls-remote --heads origin \| find /c "refs/heads/"` | Same query, but prints just the **number** of branches (Windows CMD). In Git Bash use `\| wc -l` instead |

`git branch -r` can be stale — a branch deleted on GitHub still shows up until you refresh the list:

**PowerShell** (`PS D:\...>`):

```powershell
# Refresh the remote-branch list and drop branches deleted on GitHub
git fetch --prune
# List GitHub's branches as of the last fetch
git branch -r
```

**Command Prompt** (`D:\...>`):

```bat
REM Refresh the remote-branch list and drop branches deleted on GitHub
git fetch --prune
REM List GitHub's branches as of the last fetch
git branch -r
```

`git ls-remote --heads origin` never has this problem because it talks to GitHub directly, so it's the one to trust when the exact number matters.

**Browser check:** open the repo on github.com — the count is shown next to the branch dropdown (e.g. **3 Branches**). Click it to see every branch, who last committed to it, and how far ahead/behind the default branch it is.

[⬆ Back to top](#contents)

---

## 17. Undo Changes and Commits

### Verify

**PowerShell** (`PS D:\...>`):

```powershell
# Staged, unstaged and untracked files; ahead/behind GitHub
git status
# Last 5 commit(s), newest first
git log --oneline -5
# Commits you have that GitHub's main doesn't (= what a push would upload)
git log --oneline origin/main..HEAD
```

**Command Prompt** (`D:\...>`):

```bat
REM Staged, unstaged and untracked files; ahead/behind GitHub
git status
REM Last 5 commit(s), newest first
git log --oneline -5
REM Commits you have that GitHub's main doesn't (= what a push would upload)
git log --oneline origin/main..HEAD
```

The last command decides the approach. If the commit appears there, it hasn't been pushed yet.

### Undo uncommitted changes

| Task | Command | Check first |
|---|---|---|
| Unstage a file (keep the edits) | `git restore --staged <file>` | `git status` |
| Discard edits to one file | `git restore <file>` | `git diff <file>` |
| Discard all uncommitted edits to tracked files | `git restore .` | `git diff --stat` |
| Delete untracked files and folders | `git clean -fd` | `git clean -nd` (dry run) |

### Undo a commit

| Pushed? | Shared branch? | Use |
|---|---|---|
| No | — | `git reset`. Safe, because the history is only yours |
| Yes | No | `git reset`, then `git push --force-with-lease` |
| Yes | **Yes** | `git revert`. Never rewrite shared history |

| Command | Effect |
|---|---|
| `git reset --soft HEAD~1` | Undo the commit, keep the changes staged |
| `git reset HEAD~1` | Undo the commit, keep the changes as unstaged edits |
| `git reset --hard HEAD~1` | Undo the commit **and discard** its changes |
| `git revert HEAD` | Add a new commit that reverses the last one. History stays intact |

**Committed to the wrong branch?** Run `git reset --soft HEAD~1`, switch to the right branch, and commit again.

### Confirm

**PowerShell** (`PS D:\...>`):

```powershell
# Last 3 commit(s), newest first
git log --oneline -3
# Staged, unstaged and untracked files; ahead/behind GitHub
git status
```

**Command Prompt** (`D:\...>`):

```bat
REM Last 3 commit(s), newest first
git log --oneline -3
REM Staged, unstaged and untracked files; ahead/behind GitHub
git status
```

> `--hard` discards **uncommitted** work permanently. Committed work survives in the reflog for roughly 30 days (see the next section).

[⬆ Back to top](#contents)

---

## 18. Recover Lost Work

### Verify

**PowerShell** (`PS D:\...>`):

```powershell
# Every move of HEAD, newest first (commits are kept about 30 days)
git reflog
```

**Command Prompt** (`D:\...>`):

```bat
REM Every move of HEAD, newest first (commits are kept about 30 days)
git reflog
```

Every movement of `HEAD` is listed, newest first:

```text
b080ba4 HEAD@{0}: reset: moving to HEAD~1
31e88d2 HEAD@{1}: commit: Refactor Jenkinsfile
f09dd0b HEAD@{2}: commit: update mvn version details
```

### Read

Find the entry from *before* the mistake, and inspect it before using it:

**PowerShell** (`PS D:\...>`):

```powershell
# Show what that commit contains, before using it
git show 31e88d2
```

**Command Prompt** (`D:\...>`):

```bat
REM Show what that commit contains, before using it
git show 31e88d2
```

### Act

| Goal | Command |
|---|---|
| Move the branch back to that commit | `git reset --hard 31e88d2` |
| Look around without moving the branch | `git checkout 31e88d2` (then `git switch -` to return) |
| Save it as a new branch | `git branch recovered-work 31e88d2` |

### Confirm

**PowerShell** (`PS D:\...>`):

```powershell
# Last 3 commit(s), newest first
git log --oneline -3
# Staged, unstaged and untracked files; ahead/behind GitHub
git status
```

**Command Prompt** (`D:\...>`):

```bat
REM Last 3 commit(s), newest first
git log --oneline -3
REM Staged, unstaged and untracked files; ahead/behind GitHub
git status
```

**Limits:** the reflog exists only in this clone (a fresh clone doesn't have it), and unreachable commits are eventually deleted. If the branch was already pushed, restoring it rewrites GitHub history and needs `--force-with-lease`, with the shared-branch caution from [Section 17](#17-undo-changes-and-commits).

[⬆ Back to top](#contents)

---

## 19. Delete or Restore Files

```text
Changes not staged for commit:
        deleted:    Coal.txt
        deleted:    Payload.json
```

The files are tracked by Git, gone from disk, and the deletion hasn't been committed. The question is whether the deletion was intentional.

### Verify

**PowerShell** (`PS D:\...>`):

```powershell
# Staged, unstaged and untracked files; ahead/behind GitHub
git status
# Commits that changed this file: replace <file> with its name
git log --oneline -- <file>
# Print the file as it was in the last commit: replace <file> with its name
git show HEAD:<file>
```

**Command Prompt** (`D:\...>`):

```bat
REM Staged, unstaged and untracked files; ahead/behind GitHub
git status
REM Commits that changed this file: replace <file> with its name
git log --oneline -- <file>
REM Print the file as it was in the last commit: replace <file> with its name
git show HEAD:<file>
```

The last command prints the file's contents from the last commit, so you can read it before deciding.

### Act

| Situation | Command |
|---|---|
| Deletion was intentional | `git rm <file-1> <file-2>`, then commit and push |
| Deleted by accident | `git restore <file-1> <file-2>` |
| Delete a tracked file from disk and Git in one step | `git rm <file>` |
| Restore a file from an older commit | `git restore --source <hash> <file>` |

**PowerShell** (`PS D:\...>`):

```powershell
# Record the deletion of these files (stages it)
git rm Coal.txt Payload.json
# Staged, unstaged and untracked files; ahead/behind GitHub
git status
# Save the staged changes as a commit with the message "Remove Coal.txt and Payload.json"
git commit -m "Remove Coal.txt and Payload.json"
# Upload your new commits to the linked GitHub branch
git push
```

**Command Prompt** (`D:\...>`):

```bat
REM Record the deletion of these files (stages it)
git rm Coal.txt Payload.json
REM Staged, unstaged and untracked files; ahead/behind GitHub
git status
REM Save the staged changes as a commit with the message "Remove Coal.txt and Payload.json"
git commit -m "Remove Coal.txt and Payload.json"
REM Upload your new commits to the linked GitHub branch
git push
```

### Confirm

**PowerShell** (`PS D:\...>`):

```powershell
# Staged, unstaged and untracked files; ahead/behind GitHub
git status
# Any tracked file still named like "Coal"? Nothing printed = gone
git ls-files | Select-String Coal
```

**Command Prompt** (`D:\...>`):

```bat
REM Staged, unstaged and untracked files; ahead/behind GitHub
git status
REM Any tracked file still named like "Coal"? Nothing printed = gone
git ls-files | findstr Coal
```

> **Deleting a file doesn't remove it from history.** Every earlier version stays readable by anyone with access to the repository. If the file contained a password or token, change (rotate) that secret first. Removing it from history needs `git filter-repo` plus a force-push.

[⬆ Back to top](#contents)

---

## 20. Ignore and Untrack Files

These are three different fixes, and each solves a different part of the problem.

| Goal | Command | Files on disk |
|---|---|---|
| **Unstage**: remove from the next commit only | `git restore --staged <path>` | Kept, still tracked |
| **Untrack**: stop Git watching a file or folder | `git rm -r --cached <path>` | Kept |
| **Ignore**: stop it ever being added again | Add a line to `.gitignore` | Kept |

To stop tracking a folder that was committed by mistake, such as `node_modules/`:

### Verify

**PowerShell** (`PS D:\...>`):

```powershell
# Is node_modules tracked? File paths printed = yes, nothing = no
git ls-files node_modules
```

**Command Prompt** (`D:\...>`):

```bat
REM Is node_modules tracked? File paths printed = yes, nothing = no
git ls-files node_modules
```

If this prints file paths, the folder is tracked and needs untracking.

### Act

**PowerShell** (`PS D:\...>`):

```powershell
# Stop tracking the whole node_modules folder; files stay on disk
git rm -r --cached node_modules
# Add "node_modules/" as a new line at the end of .gitignore
Add-Content .gitignore "node_modules/"
# Show .gitignore's content
type .gitignore
# Stage the updated .gitignore
git add .gitignore
# Staged, unstaged and untracked files; ahead/behind GitHub
git status
# Save the staged changes as a commit with the message "Stop tracking node_modules"
git commit -m "Stop tracking node_modules"
# Upload your new commits to the linked GitHub branch
git push
```

**Command Prompt** (`D:\...>`):

```bat
REM Stop tracking the whole node_modules folder; files stay on disk
git rm -r --cached node_modules
REM Add "node_modules/" as a new line at the end of .gitignore
echo node_modules/>>.gitignore
REM Show .gitignore's content
type .gitignore
REM Stage the updated .gitignore
git add .gitignore
REM Staged, unstaged and untracked files; ahead/behind GitHub
git status
REM Save the staged changes as a commit with the message "Stop tracking node_modules"
git commit -m "Stop tracking node_modules"
REM Upload your new commits to the linked GitHub branch
git push
```

### Confirm

**PowerShell** (`PS D:\...>`):

```powershell
# Is node_modules tracked? File paths printed = yes, nothing = no
git ls-files node_modules
# Staged, unstaged and untracked files; ahead/behind GitHub
git status
```

**Command Prompt** (`D:\...>`):

```bat
REM Is node_modules tracked? File paths printed = yes, nothing = no
git ls-files node_modules
REM Staged, unstaged and untracked files; ahead/behind GitHub
git status
```

The first command should print nothing. After a test run, ignored folders shouldn't appear in `git status`.

> **`git clean` skips ignored files** unless you add `-x`. That's usually what you want, and occasionally a surprise.

[⬆ Back to top](#contents)

---

## 21. Fix a Project Inside a Parent Repository

**Symptom:** `git status` inside your project lists dozens of unrelated folders, or paths start with `../`.

### Verify

**PowerShell** (`PS D:\...>`):

```powershell
# Go to C:\Projects\PlaywrightBasic1 (PowerShell switches the drive by itself)
cd C:\Projects\PlaywrightBasic1
# Which repository am I in? Must print THIS project's folder
git rev-parse --show-toplevel
# Does this folder have its own hidden .git? (the error "Cannot find path" = no)
Get-ChildItem -Force .git
```

**Command Prompt** (`D:\...>`):

```bat
REM Go to C:\Projects\PlaywrightBasic1 (/d also switches the drive)
cd /d C:\Projects\PlaywrightBasic1
REM Which repository am I in? Must print THIS project's folder
git rev-parse --show-toplevel
REM Does this folder have its own hidden .git? ("File Not Found" = no)
dir /a:h .git
```

If the first command prints a **parent** path and the second says `File Not Found`, the project has no repository of its own and is using the parent's.

### Act, part 1: decide what to do with the parent repository

**If the parent repository was created by accident** and holds nothing you need, delete its `.git` folder. Your files stay; only the parent's Git history is removed.

**PowerShell** (`PS D:\...>`):

```powershell
# Go to C:\Projects (PowerShell switches the drive by itself)
cd C:\Projects
# Does this folder have its own hidden .git? (the error "Cannot find path" = no)
Get-ChildItem -Force .git
# DANGER: delete this folder's .git (all its Git history); your files stay
Remove-Item .git -Recurse -Force
```

**Command Prompt** (`D:\...>`):

```bat
REM Go to C:\Projects (/d also switches the drive)
cd /d C:\Projects
REM Does this folder have its own hidden .git? ("File Not Found" = no)
dir /a:h .git
REM DANGER: delete this folder's .git (all its Git history); your files stay
rmdir /s /q .git
```

**If the parent repository is real and must be kept,** stop it tracking the other projects instead:

**PowerShell** (`PS D:\...>`):

```powershell
# Go to C:\Projects (PowerShell switches the drive by itself)
cd C:\Projects
# Take PlaywrightBasic1 out of the next commit (unstage)
git restore --staged PlaywrightBasic1
# Stop tracking the whole PlaywrightBasic1 folder; files stay on disk
git rm -r --cached PlaywrightBasic1
# Add "PlaywrightBasic1/" as a new line at the end of .gitignore
Add-Content .gitignore "PlaywrightBasic1/"
# Stage the updated .gitignore
git add .gitignore
# Save the staged changes as a commit with the message "Ignore PlaywrightBasic1 folder"
git commit -m "Ignore PlaywrightBasic1 folder"
# Staged, unstaged and untracked files; ahead/behind GitHub
git status
```

**Command Prompt** (`D:\...>`):

```bat
REM Go to C:\Projects (/d also switches the drive)
cd /d C:\Projects
REM Take PlaywrightBasic1 out of the next commit (unstage)
git restore --staged PlaywrightBasic1
REM Stop tracking the whole PlaywrightBasic1 folder; files stay on disk
git rm -r --cached PlaywrightBasic1
REM Add "PlaywrightBasic1/" as a new line at the end of .gitignore
echo PlaywrightBasic1/>>.gitignore
REM Stage the updated .gitignore
git add .gitignore
REM Save the staged changes as a commit with the message "Ignore PlaywrightBasic1 folder"
git commit -m "Ignore PlaywrightBasic1 folder"
REM Staged, unstaged and untracked files; ahead/behind GitHub
git status
```

### Act, part 2: give the project its own repository

**PowerShell** (`PS D:\...>`):

```powershell
# Go to C:\Projects\PlaywrightBasic1 (PowerShell switches the drive by itself)
cd C:\Projects\PlaywrightBasic1
# Create a new, separate repository (.git) in THIS folder
git init
# Which repository am I in? Must print THIS project's folder
git rev-parse --show-toplevel
# Stage every new, changed and deleted file in this folder
git add .
# Staged, unstaged and untracked files; ahead/behind GitHub
git status
# Save the staged changes as a commit with the message "Initial commit"
git commit -m "Initial commit"
# Link this folder to the GitHub repository under the name origin
git remote add origin https://github.com/ShivamPandit1213/PlaywrightBasic1.git
# Rename the current branch to main (-M = even if main already exists)
git branch -M main
# Upload main and link it to GitHub's main (-u), so a plain "git push" works next time
git push -u origin main
```

**Command Prompt** (`D:\...>`):

```bat
REM Go to C:\Projects\PlaywrightBasic1 (/d also switches the drive)
cd /d C:\Projects\PlaywrightBasic1
REM Create a new, separate repository (.git) in THIS folder
git init
REM Which repository am I in? Must print THIS project's folder
git rev-parse --show-toplevel
REM Stage every new, changed and deleted file in this folder
git add .
REM Staged, unstaged and untracked files; ahead/behind GitHub
git status
REM Save the staged changes as a commit with the message "Initial commit"
git commit -m "Initial commit"
REM Link this folder to the GitHub repository under the name origin
git remote add origin https://github.com/ShivamPandit1213/PlaywrightBasic1.git
REM Rename the current branch to main (-M = even if main already exists)
git branch -M main
REM Upload main and link it to GitHub's main (-u), so a plain "git push" works next time
git push -u origin main
```

`git rev-parse --show-toplevel` must now print the project folder, and no path in `git status` may start with `../`.

### Confirm

**PowerShell** (`PS D:\...>`):

```powershell
# Commit history, one line per commit, newest first
git log --oneline
# Staged, unstaged and untracked files; ahead/behind GitHub
git status
# List every file Git tracks (what will be pushed)
git ls-files
```

**Command Prompt** (`D:\...>`):

```bat
REM Commit history, one line per commit, newest first
git log --oneline
REM Staged, unstaged and untracked files; ahead/behind GitHub
git status
REM List every file Git tracks (what will be pushed)
git ls-files
```

### Prevent it permanently

Once a folder has its own `.git`, Git stops searching upward, so the parent can no longer interfere. Make these the first three commands in every new project folder, before writing any code:

**PowerShell** (`PS D:\...>`):

```powershell
# Go into the new project folder (PowerShell switches the drive by itself)
cd <new-project-folder>
# Create a new, separate repository (.git) in THIS folder
git init
# Which repository am I in? Must print THIS project's folder
git rev-parse --show-toplevel
```

**Command Prompt** (`D:\...>`):

```bat
REM Go into the new project folder (/d also switches the drive)
cd /d <new-project-folder>
REM Create a new, separate repository (.git) in THIS folder
git init
REM Which repository am I in? Must print THIS project's folder
git rev-parse --show-toplevel
```

---

### Delete a GitHub repository

Use when a repo was created by mistake or ended up with the wrong content (e.g. it inherited files from a parent folder's `.git`).

1. Open the repo on GitHub → **Settings** (top nav)
2. Scroll to the bottom → **Danger Zone**
3. Click **Delete this repository**
4. Type the full name to confirm: `owner/repo-name`
5. Click **I understand the consequences, delete this repository**

There is no undo. Only delete a repo you're certain you want gone — if in doubt, make it private instead.

### Repository has wrong content baked into its history

If a repo's commit history already contains the wrong files (rather than just the working directory), delete-and-recreate is simpler than surgical fixes.

| Step | Command / Action |
|---|---|
| 1 | Delete the repo on GitHub (Settings → Danger Zone) |
| 2 | Create a new empty repo, same name, no README/gitignore/license |
| 3–11 | Run [Method A](#method-a-create-on-github-in-the-browser-then-link-from-the-command-line) steps 1–9 in the project folder |

### Real example: isolating one project from a shared parent folder

Use this when the parent folder (e.g. `JavaSelenium`) has an old `.git` that all subfolders have been inheriting from, and you want **only one specific subfolder** — such as `PAIMANA_PlaywrightMavenJavaSelenium` — to have its own clean, independent repo.

**Symptom:** `git status` inside the parent folder lists dozens of unrelated project folders, and `git rev-parse --show-toplevel` from inside your target subfolder prints the *parent's* path instead of its own.

#### Step 1 — Remove everything else from the parent repo first

Before touching your target project, stop the parent repo from tracking every other folder in it. This step actually involves **three different fixes layered together** — each solves a different part of the problem, and skipping any one of them leaves the mess half-solved.

| Option | What it undoes | What it leaves behind | Use when |
|---|---|---|---|
| **Unstage** — `git restore --staged <folder>` | Removes files from the "about to commit" list | Files are still **tracked** — Git still watches them and will offer to re-stage them next time something changes | A folder shows under "Changes to be committed" and you don't want it committed |
| **Remove** — `git rm -r --cached <folder>` | Stops Git from tracking the folder entirely | Files stay safely on disk, but move into the "untracked" list in `git status` | You want Git to stop watching a folder for good, without deleting anything |
| **Ignore** — add to `.gitignore` | Stops untracked folders from ever reappearing in `git status` | Nothing — this is the permanent fix | You never want this folder tracked again, by accident or otherwise |

None of the three alone is sufficient here — **use all three, in this order**:

**PowerShell** (`PS D:\...>`):

```powershell
# Go into the project folder; git works on the repo it finds from here
cd C:\Users\shiva\OneDrive\JavaSelenium

# 1. Unstage first (undo the pending commit)
git restore --staged paimana-automation_1.1
# Unstage this folder (take it out of the next commit)
git restore --staged paimana_1point1

# 2. Remove from tracking (stop watching them, keep files on disk)
git rm -r --cached paimana-automation_1.1
# Stop tracking this folder/file in Git (the files stay on disk)
git rm -r --cached paimana_1point1

# 3. Ignore permanently (stop them resurfacing, ever)
# — add all 55 folder names to .gitignore, as listed below
```

**Command Prompt** (`D:\...>`):

```bat
REM Go into the project folder; git works on the repo it finds from here
cd C:\Users\shiva\OneDrive\JavaSelenium

REM 1. Unstage first (undo the pending commit)
git restore --staged paimana-automation_1.1
REM Unstage this folder (take it out of the next commit)
git restore --staged paimana_1point1

REM 2. Remove from tracking (stop watching them, keep files on disk)
git rm -r --cached paimana-automation_1.1
REM Stop tracking this folder/file in Git (the files stay on disk)
git rm -r --cached paimana_1point1

REM 3. Ignore permanently (stop them resurfacing, ever)
REM — add all 55 folder names to .gitignore, as listed below
```

For every other folder currently listed as "Untracked files" in `git status`, skip Unstage/Remove (they were never tracked) and go straight to Ignore — add each one to `.gitignore` below.

Create or edit `.gitignore` in `JavaSelenium` and list every folder except the one you're keeping:

```
paimana-automation_1.1/
paimana_1point1/
PAIMANA_Cucumber/
PAIMANA_Cucumber_1.1/
PAIMANA_PlaywrightJavaSelenium/
PAIMANA_PlaywrightTypeScript/
Appium/
Cypress/
Playwright/
Playwright_TestNG/
... (add every other project folder here)
```

Do **not** add `PAIMANA_PlaywrightMavenJavaSelenium/` to this list — that's the one folder you want tracked.

Confirm the parent has no dangling remote pointing at the wrong GitHub repo:

**PowerShell** (`PS D:\...>`):

```powershell
# Show which GitHub URL origin points to (fetch and push); empty = not linked
git remote -v
```

**Command Prompt** (`D:\...>`):

```bat
REM Show which GitHub URL origin points to (fetch and push); empty = not linked
git remote -v
```

Should print nothing. If it shows a URL, remove it:

**PowerShell** (`PS D:\...>`):

```powershell
# Unlink the GitHub URL (local commits are untouched)
git remote remove origin
```

**Command Prompt** (`D:\...>`):

```bat
REM Unlink the GitHub URL (local commits are untouched)
git remote remove origin
```

Commit the cleanup:

**PowerShell** (`PS D:\...>`):

```powershell
# Stage the updated .gitignore
git add .gitignore
# Save the staged changes as one commit with this message
git commit -m "Ignore unrelated project folders, keep only PAIMANA_PlaywrightMavenJavaSelenium"
```

**Command Prompt** (`D:\...>`):

```bat
REM Stage the updated .gitignore
git add .gitignore
REM Save the staged changes as one commit with this message
git commit -m "Ignore unrelated project folders, keep only PAIMANA_PlaywrightMavenJavaSelenium"
```

The parent repo itself is not being deleted here — just cleared of everything except optionally your target project, or left entirely unused going forward.

**Confirm the cleanup worked:**

**PowerShell** (`PS D:\...>`):

```powershell
# Show staged, unstaged and untracked files (paths must not start with ../)
git status
```

**Command Prompt** (`D:\...>`):

```bat
REM Show staged, unstaged and untracked files (paths must not start with ../)
git status
```

Should now show only `.gitignore` and your target folder — nothing else.

#### Step 2 — Give the target project its own independent repo

**PowerShell** (`PS D:\...>`):

```powershell
# Go into the project folder; git works on the repo it finds from here
cd C:\Users\shiva\OneDrive\JavaSelenium\PAIMANA_PlaywrightMavenJavaSelenium
# Check this folder has its own hidden .git folder (the error "Cannot find path" = no repo here yet)
Get-ChildItem -Force .git
```

**Command Prompt** (`D:\...>`):

```bat
REM Go into the project folder; git works on the repo it finds from here
cd C:\Users\shiva\OneDrive\JavaSelenium\PAIMANA_PlaywrightMavenJavaSelenium
REM Check this folder has its own hidden .git folder ("File Not Found" = no repo here yet)
dir /a:h .git
```

If this says **File Not Found**, the folder has no repo of its own yet — proceed.

**PowerShell** (`PS D:\...>`):

```powershell
# Create a new, empty Git repository (.git) in THIS folder
git init
# Check this folder has its own hidden .git folder (the error "Cannot find path" = no repo here yet)
Get-ChildItem -Force .git
# Print the repo's root folder: must be THIS project, not a parent
git rev-parse --show-toplevel
```

**Command Prompt** (`D:\...>`):

```bat
REM Create a new, empty Git repository (.git) in THIS folder
git init
REM Check this folder has its own hidden .git folder ("File Not Found" = no repo here yet)
dir /a:h .git
REM Print the repo's root folder: must be THIS project, not a parent
git rev-parse --show-toplevel
```

`git rev-parse` must now print **this project's own path**, not the parent's. This is the check that confirms isolation actually worked.

#### Step 3 — Stage, verify, and commit only this project

**PowerShell** (`PS D:\...>`):

```powershell
# Stage every new and changed file in this folder
git add .
# Show staged, unstaged and untracked files (paths must not start with ../)
git status
```

**Command Prompt** (`D:\...>`):

```bat
REM Stage every new and changed file in this folder
git add .
REM Show staged, unstaged and untracked files (paths must not start with ../)
git status
```

Every path listed must start with `src/`, `suites/`, `pom.xml`, etc. — **no `../`** prefix anywhere. If `../` appears, `git init` did not run in the right folder — go back to Step 2.

**PowerShell** (`PS D:\...>`):

```powershell
# Save the staged changes as one commit with this message
git commit -m "Initial commit: PAIMANA Playwright Java Maven project"
```

**Command Prompt** (`D:\...>`):

```bat
REM Save the staged changes as one commit with this message
git commit -m "Initial commit: PAIMANA Playwright Java Maven project"
```

#### Step 4 — Delete the old GitHub repo and create a fresh one

The existing `PAIMANA_PlaywrightMavenJavaSelenium` repo on GitHub has the wrong content baked into its history — delete and recreate rather than trying to fix it in place.

1. github.com → open the repo → **Settings** → **Danger Zone** → **Delete this repository** → type the name to confirm
2. **New repository** → same name → Private → no README/gitignore/license

#### Step 5 — Link and push

**PowerShell** (`PS D:\...>`):

```powershell
# Link this repo to the GitHub repository, under the name "origin"
git remote add origin https://github.com/ShivamPandit1213/PAIMANA_PlaywrightMavenJavaSelenium.git
# Show which GitHub URL origin points to (fetch and push); empty = not linked
git remote -v
# Rename the current branch to master (-M = even if that name already exists)
git branch -M master
# Upload master to GitHub and link it (-u), so a plain "git push" works next time
git push -u origin master
```

**Command Prompt** (`D:\...>`):

```bat
REM Link this repo to the GitHub repository, under the name "origin"
git remote add origin https://github.com/ShivamPandit1213/PAIMANA_PlaywrightMavenJavaSelenium.git
REM Show which GitHub URL origin points to (fetch and push); empty = not linked
git remote -v
REM Rename the current branch to master (-M = even if that name already exists)
git branch -M master
REM Upload master to GitHub and link it (-u), so a plain "git push" works next time
git push -u origin master
```

#### Step 6 — Verify

**PowerShell** (`PS D:\...>`):

```powershell
# Show commit history, one line per commit, newest first
git log --oneline
# Show staged, unstaged and untracked files (paths must not start with ../)
git status
```

**Command Prompt** (`D:\...>`):

```bat
REM Show commit history, one line per commit, newest first
git log --oneline
REM Show staged, unstaged and untracked files (paths must not start with ../)
git status
```

`git status` should say `Your branch is up to date with 'origin/master'`. Refresh the GitHub page — the file list should show **only** `src`, `suites`, `pom.xml`, `README.md`, `.classpath`, `.project`, `.settings`, `.gitignore`.

#### Summary table

| Step | Command | Where |
|---|---|---|
| 1 | `git status` → `git restore --staged <folder>` for each unwanted folder | `JavaSelenium` |
| 2 | Add unwanted folders to `.gitignore` | `JavaSelenium` |
| 3 | `git remote -v` → `git remote remove origin` if needed | `JavaSelenium` |
| 4 | `dir /a:h .git` — confirm no repo exists yet | Target project folder |
| 5 | `git init` | Target project folder |
| 6 | `git rev-parse --show-toplevel` — confirm it prints the project's own path | Target project folder |
| 7 | `git add .` → `git status` — confirm no `../` paths | Target project folder |
| 8 | `git commit -m "Initial commit"` | Target project folder |
| 9 | Delete + recreate the GitHub repo | github.com |
| 10 | `git remote add origin <url>` → `git branch -M master` → `git push -u origin master` | Target project folder |

#### Avoiding this problem for every future project

Unstage / Remove / Ignore are **repair tools** — used once, to fix a mistake that already happened. They are not meant to be an ongoing workflow. `.gitignore` in the parent folder has no effect on a subfolder that already has its own `.git` — Git stops looking at parent folders the moment it finds one in the current directory.

**The rule that prevents needing this section again:** the moment a new project folder is created, before writing any code:

**PowerShell** (`PS D:\...>`):

```powershell
# Go into the project folder; git works on the repo it finds from here
cd <new-project-folder>
# Create a new, empty Git repository (.git) in THIS folder
git init
# Print the repo's root folder: must be THIS project, not a parent
git rev-parse --show-toplevel
```

**Command Prompt** (`D:\...>`):

```bat
REM Go into the project folder; git works on the repo it finds from here
cd <new-project-folder>
REM Create a new, empty Git repository (.git) in THIS folder
git init
REM Print the repo's root folder: must be THIS project, not a parent
git rev-parse --show-toplevel
```

If that last command prints the new folder's own path (not the parent's), the project is fully isolated — Unstage, Remove, and Ignore will never be needed for it again.

[⬆ Back to top](#contents)

---

## 22. Keep Two Clones in Sync

Two copies of the same repository drift apart independently. Each has its own branch, its own uncommitted work and its own snapshot of GitHub. `git status` in one tells you nothing about the other.

### Verify: in each clone separately

**PowerShell** (`PS D:\...>`):

```powershell
# Which repository am I in? Must print THIS project's folder
git rev-parse --show-toplevel
# List local branches; * marks the current one
git branch
# Staged, unstaged and untracked files; ahead/behind GitHub
git status
# Refresh your snapshot of GitHub (changes no files)
git fetch origin
# Commits GitHub's main has that you don't (empty = nothing to pull)
git log --oneline HEAD..origin/main
```

**Command Prompt** (`D:\...>`):

```bat
REM Which repository am I in? Must print THIS project's folder
git rev-parse --show-toplevel
REM List local branches; * marks the current one
git branch
REM Staged, unstaged and untracked files; ahead/behind GitHub
git status
REM Refresh your snapshot of GitHub (changes no files)
git fetch origin
REM Commits GitHub's main has that you don't (empty = nothing to pull)
git log --oneline HEAD..origin/main
```

A clone that hasn't fetched recently reports "up to date" from a snapshot that may be days old.

### Read

```text
f90bc4c (main) Remove Coal.txt and Payload.json
bb6e9a7 (origin/main, origin/HEAD) Add README pointing at ProjectInfo.html
```

The labels in brackets show where each branch points. Here local `main` and `origin/main` are on different commits, so this clone is out of date.

### Act: finish outstanding work first

**PowerShell** (`PS D:\...>`):

```powershell
# Staged, unstaged and untracked files; ahead/behind GitHub
git status
# Stage the file(s) for the next commit: replace the placeholder with the name(s)
git add <files>
# Save the staged changes as a commit with the message "Describe what changed"
git commit -m "Describe what changed"
# Upload that branch to GitHub: replace <branch> with its name
git push origin <branch>
```

**Command Prompt** (`D:\...>`):

```bat
REM Staged, unstaged and untracked files; ahead/behind GitHub
git status
REM Stage the file(s) for the next commit: replace the placeholder with the name(s)
git add <files>
REM Save the staged changes as a commit with the message "Describe what changed"
git commit -m "Describe what changed"
REM Upload that branch to GitHub: replace <branch> with its name
git push origin <branch>
```

### Act: then sync

**PowerShell** (`PS D:\...>`):

```powershell
# Switch to the main branch
git switch main
# Commits GitHub's main has that you don't (empty = nothing to pull)
git log --oneline HEAD..origin/main
# Bring GitHub's main into the current branch
git merge origin/main
# Last 3 commit(s), newest first
git log --oneline -3
```

**Command Prompt** (`D:\...>`):

```bat
REM Switch to the main branch
git switch main
REM Commits GitHub's main has that you don't (empty = nothing to pull)
git log --oneline HEAD..origin/main
REM Bring GitHub's main into the current branch
git merge origin/main
REM Last 3 commit(s), newest first
git log --oneline -3
```

### Confirm

**PowerShell** (`PS D:\...>`):

```powershell
# Staged, unstaged and untracked files; ahead/behind GitHub
git status
# Commits you have that GitHub's main doesn't (= what a push would upload)
git log --oneline origin/main..HEAD
```

**Command Prompt** (`D:\...>`):

```bat
REM Staged, unstaged and untracked files; ahead/behind GitHub
git status
REM Commits you have that GitHub's main doesn't (= what a push would upload)
git log --oneline origin/main..HEAD
```

Empty output from the last command means nothing is left unpushed.

**Pick one clone and work in it.** Files deleted in one still exist in the other, and ignore rules fixed in one stay broken in the other. If you keep a second clone for a reason, treat it as read-only.

[⬆ Back to top](#contents)

---

## 23. Network and Connection Problems

| Command | Purpose |
|---|---|
| `ping github.com` | Basic reachability. GitHub may drop ping, so a timeout isn't conclusive |
| `curl -I https://github.com` | Tests HTTPS on port 443, the same route Git uses. `200` or `301` means it works |
| `git ls-remote origin` | Tests the connection **and** your access to the repository |
| `ipconfig /flushdns` | Clears the Windows DNS cache. Use for `Could not resolve host: github.com` |
| `git config --global --get http.proxy` | Shows the proxy Git is using, if any |
| `git config --global --unset http.proxy` | Removes a proxy setting, e.g. after leaving an office network or VPN |

### Sign-in problems

| Message | Fix |
|---|---|
| `Authentication failed` / `Support for password authentication was removed` | Use browser sign-in or a Personal Access Token, not your password ([Section 4](#4-one-time-setup)) |
| Git keeps using an old, wrong login | Control Panel → Credential Manager → Windows Credentials → remove the `git:https://github.com` entry, then push again to sign in fresh |
| `remote: Permission to ... denied` | The signed-in account has no write access to that repository |

[⬆ Back to top](#contents)

---

## 24. Create Files of Different Types

All files are created in the **current** folder, so `cd` into the project first.

### Which command creates which file

| File type | Example | Command Prompt (`D:\...>`) | PowerShell (`PS D:\...>`) |
|---|---|---|---|
| Any empty file | `notes.txt` | `type nul > notes.txt` | `New-Item -ItemType File notes.txt` |
| Folder (and sub-folders) | `src\test\java\tests` | `mkdir src\test\java\tests` | `New-Item -ItemType Directory src\test\java\tests -Force` |
| Playwright test (TypeScript) | `tests\login.spec.ts` | `type nul > tests\login.spec.ts` | `New-Item -ItemType File tests\login.spec.ts` |
| JavaScript | `utils\helpers.js` | `type nul > utils\helpers.js` | `New-Item -ItemType File utils\helpers.js` |
| Java class | `src\test\java\tests\HomePageTest.java` | `type nul > src\test\java\tests\HomePageTest.java` | `New-Item -ItemType File src\test\java\tests\HomePageTest.java` |
| TestNG / Maven XML | `testng.xml` | `type nul > testng.xml` | `New-Item -ItemType File testng.xml` |
| JSON | `package.json` | `npm init -y` (creates a filled-in one) | `npm init -y` |
| Markdown | `README.md` | `echo # PAIMANA tests> README.md` | `Set-Content README.md "# PAIMANA tests"` |
| Environment file | `.env` | `type nul > .env` | `New-Item -ItemType File .env` |
| Git ignore list | `.gitignore` | `echo node_modules/> .gitignore` | `Set-Content .gitignore "node_modules/"` |
| Jenkinsfile (no extension) | `Jenkinsfile` | `type nul > Jenkinsfile` | `New-Item -ItemType File Jenkinsfile` |
| Batch script | `start-jenkins.bat` | `type nul > start-jenkins.bat` | `New-Item -ItemType File start-jenkins.bat` |
| Properties | `config.properties` | `type nul > config.properties` | `New-Item -ItemType File config.properties` |

### Create files step by step (Command Prompt)

PowerShell versions of each command are in the table above.

```bat
REM Go to the project folder first: new files are created in the CURRENT folder
cd /d D:\Projects\paimanaUAT_login

REM ----- Folders -----
REM Create a folder; also creates any missing parent folders (src, test, java)
mkdir src\test\java\tests
REM Create a folder only if it doesn't exist (no "already exists" error)
if not exist fixtures mkdir fixtures

REM ----- Empty files of any type -----
REM "type nul >" writes nothing into a new file = empty file. Works for every extension
type nul > tests\login.spec.ts
type nul > fixtures\fixtures.ts
type nul > testng.xml
type nul > Jenkinsfile
type nul > .env

REM ----- Files with a first line already in them -----
REM ">" creates (or OVERWRITES) the file with this one line; no space before ">"
echo node_modules/> .gitignore
REM ">>" ADDS a line at the end of an existing file
echo .env>> .gitignore
echo playwright-report/>> .gitignore
REM Several lines at once: put them in brackets, separated by "&"
(echo BASE_URL=https://iigdev.uatnegd.online& echo APP_USER=your_user& echo APP_PASS=your_password)> .env

REM ----- package.json -----
REM Create a package.json with default values (name, version, scripts)
npm init -y

REM ----- Open a file to edit it -----
REM Notepad (asks "create new file?" if it doesn't exist: click Yes)
notepad tests\login.spec.ts
REM VS Code
code tests\login.spec.ts

REM ----- Check -----
REM List files, including hidden ones such as .env and .gitignore
dir /a
REM Show a file's content in the window
type .gitignore
```

### Notepad adds `.txt` by mistake

Notepad's *Save as type: Text Documents* turns `Jenkinsfile` into `Jenkinsfile.txt` and `.env` into `.env.txt`, and Jenkins / dotenv then can't find them. Either create the file with `type nul >` first and then open it with `notepad`, or choose **Save as type: All files (\*.\*)** in Notepad.

**PowerShell** (`PS D:\...>`):

```powershell
# Show files whose name starts with "Jenkinsfile" or ".env" (-Force = include hidden)
Get-ChildItem -Force Jenkinsfile*, .env*
# Remove the .txt that Notepad added
Rename-Item Jenkinsfile.txt Jenkinsfile
# Remove the .txt that Notepad added
Rename-Item .env.txt .env
# Check: the names must be exactly Jenkinsfile and .env, nothing after them
Get-ChildItem -Force Jenkinsfile, .env
```

**Command Prompt** (`D:\...>`):

```bat
REM Show files whose name starts with "Jenkinsfile" or ".env" (/a = include hidden)
dir /a Jenkinsfile* .env*
REM Remove the .txt that Notepad added
ren Jenkinsfile.txt Jenkinsfile
REM Remove the .txt that Notepad added
ren .env.txt .env
REM Check: the names must be exactly Jenkinsfile and .env, nothing after them
dir /a Jenkinsfile .env
```

### Copy a file in the same folder

Make a duplicate under a new name, for example to start a new test from an existing one.

**PowerShell** (`PS D:\...>`):

```powershell
# Duplicate in the same folder; -Force = overwrite if the new name exists
Copy-Item .\paimanaUAT.spec.ts .\paimanaUAT_copy.spec.ts -Force
```

**Command Prompt** (`D:\...>`):

```bat
REM Go to the folder that holds the file
cd /d D:\Projects\paimanaUAT_login\tests
REM copy <existing file> <new name>: makes a duplicate in the SAME folder.
REM If the new name already exists, cmd asks "Overwrite? (Yes/No/All)"
copy paimanaUAT.spec.ts paimanaUAT_copy.spec.ts
REM Same, but overwrite an existing copy without asking (/Y)
copy /Y paimanaUAT.spec.ts paimanaUAT_copy.spec.ts
REM Names with spaces need quotes
copy "Collections and Arrays.md" "Collections and Arrays - copy.md"
REM Copy several files at once, keeping their names, into a sub-folder of this folder
if not exist backup mkdir backup
REM Copy every .spec.ts file into backup, keeping their names
copy *.spec.ts backup\
REM Check both files are there
dir
```

| Task | Command Prompt | PowerShell |
|---|---|---|
| Copy, ask before overwriting | `copy a.ts b.ts` | `Copy-Item a.ts b.ts` (overwrites silently) |
| Copy, overwrite without asking | `copy /Y a.ts b.ts` | `Copy-Item a.ts b.ts -Force` |
| Copy a whole folder with sub-folders | `xcopy /E /I tests tests_backup` | `Copy-Item tests tests_backup -Recurse` |
| Rename instead of copy | `ren a.ts b.ts` | `Rename-Item a.ts b.ts` |

A copied test file runs as an extra test: Playwright picks up every `*.spec.ts`. Give the copy a test title of its own, or delete it when no longer needed (`del paimanaUAT_copy.spec.ts`).

### File names with spaces

**PowerShell** (`PS D:\...>`):

```powershell
# Quotes keep a name with spaces together as ONE file name
New-Item -ItemType File "Collections and Arrays.md"
```

**Command Prompt** (`D:\...>`):

```bat
REM Quotes keep a name with spaces together as ONE file name
type nul > "Collections and Arrays.md"
REM Without quotes, cmd would create a file called "Collections" and fail on the rest
```

[⬆ Back to top](#contents)

---

## 25. Jenkins

### Start Jenkins with JDK 21

**start-jenkins.bat**

```bat
@echo off
REM "@echo off" must stay the FIRST line: it hides the commands, so the window shows only their output
echo Starting Jenkins with JDK 21...
REM Point JAVA_HOME at JDK 21 for this window only (quotes keep the space in Program Files)
set "JAVA_HOME=C:\Program Files\Java\jdk-21.0.12"
REM Go to the folder that holds jenkins.war (/d also switches the drive)
cd /d C:\Users\shiva\OneDrive\Jenkins
REM Start Jenkins with that JDK's java.exe (dashboard: http://localhost:8080/)
"%JAVA_HOME%\bin\java" -jar jenkins.war
REM Keep the window open; closing it stops Jenkins
pause
```

Double-click to run. Watch the console for the initial admin password on first launch.

### Fixing `Jenkinsfile.txt` → `Jenkinsfile`

Windows often saves `Jenkinsfile` as `Jenkinsfile.txt`. Jenkins requires the exact filename with no extension. Rename it: [Notepad adds .txt by mistake](#notepad-adds-txt-by-mistake).

Then commit it:

**PowerShell** (`PS D:\...>`):

```powershell
# Stage only this file for the next commit
git add Jenkinsfile
# Save the staged changes as one commit with this message
git commit -m "Add Jenkinsfile"
# Upload your new commits to the linked GitHub branch
git push
```

**Command Prompt** (`D:\...>`):

```bat
REM Stage only this file for the next commit
git add Jenkinsfile
REM Save the staged changes as one commit with this message
git commit -m "Add Jenkinsfile"
REM Upload your new commits to the linked GitHub branch
git push
```

[⬆ Back to top](#contents)

---

## 26. Command Options Explained (-u, -m, --force, …)

An **option** (also called a flag) changes what a command does. Git options are typed the same way in Command Prompt and PowerShell. Windows commands (`dir`, `copy`, `icacls`) use `/` options instead, and PowerShell's own commands use `-Word` options.

Each explanation first says what every part of the example means, then **Result:** what the whole command does.

| Option | Example command | What the option means in this example |
|---|---|---|
| `-u` | `git push -u origin main` | `-u` = **set upstream** (link)<br>`origin` = the short name of your GitHub repository<br>`main` = the branch to push<br>**Result:** pushes `main` to GitHub **and** links your local `main` to GitHub's `main`. After this, a plain `git push` or `git pull` knows where to go. Needed only the first time |
| `--set-upstream` | `git push --set-upstream origin main` | `--set-upstream` = the **long name of `-u`**<br>**Result:** exactly the same as `git push -u origin main`. The long name is easier to understand in scripts and Jenkins jobs |
| `-sb` | `git status -sb` | `-s` = **short** output (one line per file)<br>`-b` = show the **branch**<br>**Result:** first line shows the branch and its GitHub link, e.g. `## main...origin/main`, then one short line per changed file |
| `-m` | `git commit -m "Add login test"` | `-m` = **message**<br>`"Add login test"` = the message text<br>**Result:** saves the staged changes as a commit called "Add login test". Without `-m`, an editor opens to type the message |
| `-p` | `ssh -T -p 443 git@ssh.github.com` | `-T` = test only, no terminal<br>`-p 443` = use **port** 443<br>`git@ssh.github.com` = GitHub's SSH user and backup server<br>**Result:** tests your GitHub login over port 443 instead of the normal 22 |
| `/d` | `cd /d D:\Projects\paimanaUAT_launchBrowsers` | `/d` = also change the **drive**<br>`D:\Projects\...` = the folder to go to<br>**Result:** goes to that folder and switches from `C:` to `D:`. Without `/d`, Command Prompt stays on `C:`. Command Prompt only |
| `/a` | `dir /a` | `/a` = show **all** files<br>**Result:** lists every file in the folder, including hidden ones such as `.env`, `.gitignore` and `.git`. Command Prompt only |
| `-Force` | `Copy-Item a.ts b.ts -Force` | `a.ts` = file to copy, `b.ts` = new copy<br>`-Force` = **overwrite** without asking<br>**Result:** copies `a.ts` to `b.ts`, replacing `b.ts` if it exists. PowerShell only |
| `-Path` / `-Pattern` | `Select-String -Path tests\*.ts -Pattern "paimanadev"` | `-Path tests\*.ts` = **which files**: every `.ts` file in `tests`<br>`-Pattern "paimanadev"` = **the text** to find<br>**Result:** prints every line containing "paimanadev", with file name and line number. PowerShell only |

### Easily confused options

| Option | Example command | What the option means in this example | Not the same as |
|---|---|---|---|
| `-m` (commit) | `git commit -m "Add login test"` | `-m` = **message**<br>**Result:** saves the staged changes as a commit called "Add login test" | `git branch -m old new`: **rename** a branch |
| `-m` (branch) | `git branch -m master main` | `-m` = **move** (rename)<br>`master` = current name, `main` = new name<br>**Result:** renames your local branch `master` to `main`; refuses if `main` already exists | `-M`: overwrites an existing `main` |
| `-M` (branch) | `git branch -M main` | `-M` = **force rename**<br>`main` = new name for the branch you are on<br>**Result:** renames the current branch to `main`, even if a branch `main` already exists | `-m`: refuses instead |
| `-u` (push) | `git push -u origin main` | `-u` = **set upstream**, `origin` = your GitHub repository, `main` = the branch<br>**Result:** pushes `main` **and** links it to GitHub's `main`; afterwards plain `git push` works | `git branch -u`: links only, no push |
| `-u` (branch) | `git branch -u origin/launchbrowser` | `-u` = **set upstream**<br>`origin/launchbrowser` = GitHub's `launchbrowser` branch<br>**Result:** links the current branch to it **without pushing** (the branch must already be on GitHub) | `git push -u`: pushes **and** links |
| `-d` | `git branch -d feature-login` | `-d` = **delete** (safe)<br>`feature-login` = the local branch<br>**Result:** deletes it only if its work is already merged into another branch | `-D`: deletes even if not merged |
| `-D` | `git branch -D feature-login` | `-D` = **force delete**<br>**Result:** deletes the local branch `feature-login` even if its commits were never merged: that work is lost | `git push origin --delete`: deletes on **GitHub** |
| `--force` | `git push --force origin main` | `--force` = **overwrite** GitHub<br>`origin main` = GitHub's `main`<br>**Result:** ⛔ replaces GitHub's `main` with yours; commits that exist only on GitHub are deleted | `--force-with-lease`: checks first |
| `--force-with-lease` | `git push --force-with-lease` | `--force-with-lease` = overwrite **only if safe**<br>**Result:** ⚠️ replaces the linked GitHub branch only if nobody pushed to it since your last `git fetch`; otherwise refuses | `--force`: never checks |
| `-c` (git) | `git -c core.sshCommand="ssh -o Port=22" push` | `-c` = a **setting for this one command**<br>`core.sshCommand="ssh -o Port=22"` = run SSH on port 22<br>**Result:** this push uses port 22; your saved settings don't change | `git switch -c`: **create** a branch |
| `-c` (switch) | `git switch -c feature-login` | `-c` = **create**<br>`feature-login` = new branch name<br>**Result:** creates `feature-login` from your current commit and switches to it | `git branch feature-login`: creates but **stays** where you are |
| `-b` (checkout) | `git checkout -b feature-login` | `-b` = new **branch**<br>**Result:** same as `git switch -c feature-login`: create and switch | |
| `-r` (branch) | `git branch -r` | `-r` = **remote**<br>**Result:** lists GitHub's branches as `origin/master`, `origin/launchbrowser`… (as of your last fetch) | `git rm -r`: **recursive** (whole folder) |
| `-v` (remote) | `git remote -v` | `-v` = **verbose**<br>**Result:** shows the full address of `origin` for fetch and push, so you see if it is HTTPS or SSH | `git branch -vv` |
| `-vv` (branch) | `git branch -vv` | `-vv` = **extra verbose**<br>**Result:** each local branch, its last commit and linked GitHub branch, e.g. `launchbrowser 2089734 [origin/launchbrowser: ahead 1]` = 1 commit not pushed | |
| `--soft` | `git reset --soft HEAD~1` | `--soft` = keep the changes<br>`HEAD~1` = one commit back<br>**Result:** undoes your last commit; its changes stay staged, ready to commit again | `--hard`: deletes them |
| `--hard` | `git reset --hard 4523a37` | `--hard` = **also reset the files**<br>`4523a37` = the commit to go back to<br>**Result:** ⛔ your branch and files go back to `4523a37`; every change after it is deleted | `--soft`: keeps them |
| `--no-rebase` | `git pull --no-rebase origin main` | `--no-rebase` = **merge** (don't rewrite)<br>`origin main` = GitHub's `main`<br>**Result:** downloads GitHub's `main` and joins it with yours in one merge commit; your commits stay as they are | `--rebase`: rewrites your commits on top |
| `--ours` | `git checkout --ours README.md` | `--ours` = **your** side<br>`README.md` = the conflicted file<br>**Result:** during a merge/pull, keeps your local `README.md` and drops GitHub's. ⚠️ During a rebase: GitHub's | `--theirs` |
| `--theirs` | `git checkout --theirs README.md` | `--theirs` = **the incoming** side<br>**Result:** during a merge/pull, keeps GitHub's `README.md` and drops yours. ⚠️ During a rebase: yours | `--ours` |
| `-p` (ssh) | `ssh -T -p 443 git@ssh.github.com` | `-p 443` = **port** 443<br>**Result:** tests the login on `ssh.github.com` port 443 instead of 22 | `-o Port=443`: same, as a setting |
| `--cached` | `git rm --cached .env` | `--cached` = only Git's **tracking list**<br>`.env` = the file<br>**Result:** Git stops tracking `.env` (removed from GitHub on the next push); the file stays on your PC | `git rm .env`: also deletes the file |
| `--staged` | `git restore --staged app.ts` | `--staged` = the **staging area**<br>**Result:** takes `app.ts` out of the next commit; your edits in the file are kept | `git restore app.ts`: throws the edits away |

### Git options used in this file

| Option | Example command | What the option means in this example |
|---|---|---|
| `-u` | `git push -u origin launchbrowser` | `-u` = set upstream, `origin` = your GitHub repository, `launchbrowser` = the branch<br>**Result:** pushes `launchbrowser` and links it to GitHub's `launchbrowser`; next time plain `git push` is enough |
| `--force` | `git push --force origin main` | `--force` = overwrite<br>**Result:** ⛔ GitHub's `main` becomes a copy of yours; commits only on GitHub are deleted |
| `--force-with-lease` | `git push --force-with-lease` | `--force-with-lease` = overwrite only if safe<br>**Result:** ⚠️ overwrites the linked GitHub branch only if nobody pushed to it since your last fetch |
| `--dry-run` | `git push --dry-run` | `--dry-run` = **rehearsal**<br>**Result:** shows which commits would go to which branch; uploads nothing |
| `-v` | `git push -v` | `-v` = **verbose**<br>**Result:** prints the address and every step of the push, to see where it fails |
| `--all` | `git push --all origin` | `--all` = **every branch**<br>**Result:** pushes all local branches to GitHub at once, not just the current one |
| `--tags` | `git push --tags` | `--tags` = **version labels**<br>**Result:** pushes your tags (such as `v1.0`) to GitHub |
| `--delete` | `git push origin --delete master` | `--delete` = **remove on GitHub**<br>`master` = the GitHub branch<br>**Result:** deletes `master` on GitHub; your local branches are not touched |
| `HEAD:master` | `git push origin HEAD:master` | `HEAD` = your current commit<br>`:master` = into GitHub's `master`<br>**Result:** pushes your current branch into GitHub's `master`, even though your branch has another name |
| `-m` | `git commit -m "Add projectinfo.html"` | `-m` = **message**<br>**Result:** saves the staged changes as a commit called "Add projectinfo.html" |
| `--amend` | `git commit --amend -m "Better message"` | `--amend` = **replace the last commit**<br>**Result:** the last commit is replaced by one with the message "Better message" (plus any newly staged changes). Only before pushing |
| `.` | `git add .` | `.` = **this folder** and everything in it<br>**Result:** stages every new, changed and deleted file in this folder and its sub-folders |
| `-m` | `git branch -m master launchbrowser` | `-m` = rename, `master` = old name, `launchbrowser` = new name<br>**Result:** renames your local branch; GitHub's branch keeps its old name until you push the new one |
| `-d` | `git branch -d feature-login` | `-d` = delete (safe)<br>**Result:** deletes the local `feature-login` only if its work is merged |
| `-u` | `git branch -u origin/launchbrowser` | `-u` = set upstream, `origin/launchbrowser` = GitHub's branch<br>**Result:** links the current branch to it, without pushing |
| `-a` | `git branch -a` | `-a` = **all**<br>**Result:** lists your local branches and GitHub's (`remotes/origin/...`) together |
| `-vv` | `git branch -vv` | `-vv` = extra verbose<br>**Result:** each branch's last commit and linked GitHub branch; `ahead 1` = one commit waiting to be pushed |
| `--show-current` | `git branch --show-current` | `--show-current` = only the current branch<br>**Result:** prints just its name, e.g. `launchbrowser` |
| `-c` | `git switch -c feature-login` | `-c` = create, `feature-login` = new branch<br>**Result:** creates `feature-login` and switches to it |
| `-` | `git switch -` | `-` = **previous branch**<br>**Result:** switches back to the branch you were on just before |
| `-b` | `git checkout -b feature-login` | `-b` = new branch<br>**Result:** same as `git switch -c feature-login` |
| `-- .` | `git checkout -- .` | `--` = what follows are files, `.` = this folder<br>**Result:** ⛔ throws away all uncommitted changes; files go back to the last commit |
| `-sb` | `git status -sb` | `-s` = short, `-b` = branch<br>**Result:** `## launchbrowser...origin/launchbrowser` on the first line, then one short line per changed file |
| `--short` | `git status --short` | `--short` = one line per file<br>**Result:** `??` = new file, `M` = modified, `A` = staged new file; nothing printed = nothing to commit |
| `--oneline` | `git log --oneline` | `--oneline` = one line per commit<br>**Result:** short hash + message, e.g. `2089734 update multiple files…` |
| `-3` | `git log --oneline -3` | `-3` = only **3** commits<br>**Result:** shows the last 3 commits, newest first |
| `main..origin/main` | `git log --oneline main..origin/main` | `A..B` = commits in B that are not in A<br>**Result:** commits that GitHub's `main` has and your `main` doesn't (what a pull would bring) |
| `--no-rebase` | `git pull --no-rebase origin main` | `--no-rebase` = merge, `origin main` = GitHub's `main`<br>**Result:** downloads GitHub's `main` and joins it with yours in one merge commit |
| `-X ignore-space-at-eol` | `git pull --no-rebase -X ignore-space-at-eol origin main` | `-X` = a merge setting, `ignore-space-at-eol` = ignore line endings<br>**Result:** merges while ignoring CRLF/LF differences, so only real changes conflict |
| `--prune` | `git fetch --prune` | `--prune` = **clean up**<br>**Result:** downloads GitHub's branch list and removes branches deleted on GitHub from `git branch -r` |
| `-v` | `git remote -v` | `-v` = verbose<br>**Result:** shows `origin`'s address for fetch and push, e.g. `https://github.com/ShivamPandit1213/Playwright_7Dec2026.git` |
| `-r --cached` | `git rm -r --cached node_modules` | `-r` = **whole folder**, `--cached` = tracking only<br>**Result:** `node_modules` leaves Git (and GitHub after the next push) but stays on your PC |
| `--staged` | `git restore --staged app.ts` | `--staged` = staging area<br>**Result:** unstages `app.ts`; your edits stay |
| `--soft HEAD~1` | `git reset --soft HEAD~1` | `--soft` = keep changes, `HEAD~1` = one commit back<br>**Result:** undoes the last commit; its changes stay staged |
| `--hard` | `git reset --hard 4523a37` | `--hard` = reset files too, `4523a37` = target commit<br>**Result:** ⛔ branch and files go back to `4523a37`; everything after is deleted |
| `--abort` | `git merge --abort` | `--abort` = **cancel**<br>**Result:** cancels the half-finished merge/pull; every file goes back to before the pull |
| `--abort` | `git rebase --abort` | `--abort` = cancel<br>**Result:** your branch goes back to how it was before the rebase |
| `--continue` | `git rebase --continue` | `--continue` = **go on**<br>**Result:** after fixing and `git add`-ing a conflicted file, continues with the next commit |
| `--name-only --diff-filter=U` | `git diff --name-only --diff-filter=U` | `--name-only` = only file names, `--diff-filter=U` = only **unmerged** files<br>**Result:** lists the files still in conflict |
| `-n` | `git grep -n "<<<<<<<"` | `-n` = **line numbers**, `"<<<<<<<"` = the text<br>**Result:** finds leftover conflict markers in tracked files, with file and line number |
| `--stat` | `git show --stat origin/main` | `--stat` = **file summary**, `origin/main` = GitHub's latest `main` commit<br>**Result:** lists the files that commit changed and how many lines |
| `--heads` | `git ls-remote --heads origin` | `--heads` = **branches only** (no tags), `origin` = your GitHub repository<br>**Result:** asks GitHub right now which branches it has |
| `--show-toplevel` | `git rev-parse --show-toplevel` | `--show-toplevel` = the **root folder**<br>**Result:** prints the repository's root, e.g. `D:/Projects/paimanaUAT_launchBrowsers`; a parent folder = wrong repo |
| `--global` | `git config --global core.autocrlf true` | `--global` = **every repository** on this PC, `core.autocrlf true` = convert line endings automatically<br>**Result:** stops the "LF will be replaced by CRLF" warnings everywhere |
| `-b main` | `git init -b main` | `-b main` = first **branch** name<br>**Result:** creates a new repository whose first branch is `main` instead of `master` |
| `-c` | `git -c core.sshCommand="ssh -o HostName=github.com -o Port=22" push` | `-c` = setting for this one command, `HostName=github.com -o Port=22` = server and port<br>**Result:** this one push goes over port 22, ignoring the port-443 block in `.ssh\config` |

### SSH options

| Option | Example command | What the option means in this example |
|---|---|---|
| `-T` | `ssh -T git@github.com` | `-T` = **no terminal** (test only), `git@github.com` = GitHub's SSH user and server<br>**Result:** GitHub replies `Hi ShivamPandit1213! You've successfully authenticated` and closes |
| `-p` | `ssh -T -p 443 git@ssh.github.com` | `-p 443` = **port** 443, `ssh.github.com` = GitHub's backup SSH server<br>**Result:** tests the login over port 443 |
| `-o` | `ssh -T -o HostName=github.com -o Port=22 git@github.com` | `-o` = **one setting**, `HostName=github.com` = server, `Port=22` = port<br>**Result:** tests port 22, overriding `.ssh\config` for this test only |
| `-t` | `ssh-keygen -t ed25519` | `-t` = key **type**, `ed25519` = modern type GitHub recommends<br>**Result:** creates an ed25519 key pair |
| `-C` | `-C "your-github-email@example.com"` | `-C` = **comment** (label)<br>**Result:** your e-mail is stored in the key, so you recognise it on GitHub |
| `-f` | `-f "%USERPROFILE%\.ssh\id_ed25519"` | `-f` = **file**<br>**Result:** saves the private key as `id_ed25519` and the public key as `id_ed25519.pub` in your `.ssh` folder |
| `-N` | `-N ""` (PowerShell 5.1: `-N '""'`) | `-N` = new **passphrase**, `""` = empty<br>**Result:** no passphrase, so `git push` never asks for one |

### Command Prompt options (`/`) vs PowerShell options (`-`)

| Command Prompt option | Example command | What the option means in this example | PowerShell equivalent |
|---|---|---|---|
| `/d` | `cd /d D:\Projects\paimanaUAT_launchBrowsers` | `/d` = also change **drive**<br>**Result:** goes to that folder and switches from `C:` to `D:` | `cd D:\Projects\paimanaUAT_launchBrowsers` |
| `/a` | `dir /a` | `/a` = **all** files<br>**Result:** lists every file, including hidden `.env`, `.gitignore`, `.git` | `Get-ChildItem -Force` |
| `/a:h` | `dir /a:h .git` | `/a:h` = only **hidden** items, `.git` = the name<br>**Result:** shows the `.git` folder; "File Not Found" = this folder has no repository of its own | `Get-ChildItem -Force .git` |
| `/Y` | `copy /Y a.ts b.ts` | `/Y` = **yes** to overwrite<br>**Result:** copies `a.ts` to `b.ts`, replacing `b.ts` without asking | `Copy-Item a.ts b.ts -Force` |
| `/E /I` | `xcopy /E /I tests tests_backup` | `/E` = all **sub-folders**, `/I` = target is a folder<br>**Result:** copies the whole `tests` folder to `tests_backup` | `Copy-Item tests tests_backup -Recurse` |
| `/n` | `findstr /n "paimanadev" tests\*.ts` | `/n` = **line numbers**, `"paimanadev"` = text, `tests\*.ts` = files<br>**Result:** every matching line with its file and line number | `Select-String -Path tests\*.ts -Pattern "paimanadev"` |
| `/c:` | `findstr /c:"Done" file.html` | `/c:"Done"` = the **exact** text (spaces included)<br>**Result:** lines in `file.html` containing "Done" | `Select-String -Path file.html -Pattern "Done"` |
| `/c /v ""` | `findstr "Done" file.html \| find /c /v ""` | `\|` = pass the result on, `/c` = **count**, `/v ""` = every line<br>**Result:** prints how many lines matched | `(Select-String -Path file.html -Pattern "Done").Count` |
| `/L` | `for /L %i in (1,1,3) do ssh -T git@github.com` | `/L` = **count**, `(1,1,3)` = start 1, step 1, end 3<br>**Result:** runs `ssh -T git@github.com` 3 times | `1..3 \| ForEach-Object { ssh -T git@github.com }` |
| — | `Set-Content -Path "$HOME\.ssh\config" -Encoding ascii -Value "..."` (PowerShell) | `-Path` = the file, `-Encoding ascii` = plain text, `-Value` = what to write<br>**Result:** writes `.ssh\config` in a format SSH can read (PowerShell 5.1 would otherwise use one it rejects) | — |

`icacls` options (same in both windows):

| Option | Example command | What the option means in this example |
|---|---|---|
| `/setowner` | `icacls "%USERPROFILE%\.ssh\config" /setowner "%USERNAME%"` | `/setowner` = set the **owner**, `"%USERNAME%"` = you<br>**Result:** you become the owner of `.ssh\config` (fixes "Bad owner") |
| `/grant:r` | `icacls "%USERPROFILE%\.ssh\config" /grant:r "%USERNAME%:F"` | `/grant` = give access, `:r` = **replace** older entries, `F` = **Full** control<br>**Result:** you get full control of `.ssh\config` |
| `/inheritance:r` | `icacls "%USERPROFILE%\.ssh\config" /inheritance:r` | `/inheritance` = permissions copied from the folder, `:r` = **remove** them<br>**Result:** only permissions set on the file itself remain |
| `/remove` | `icacls "%USERPROFILE%\.ssh\config" /remove "*S-1-5-21-4035315360-2231493544-1683330682-1003"` | `/remove` = take an account out, `*S-1-5-21-…` = the deleted `UNKNOWN` account (`*` = it is a SID)<br>**Result:** that account no longer has access (fixes "Bad permissions") |

### Playwright options (`npx playwright test`)

| Option | Example command | What the option means in this example |
|---|---|---|
| `--headed` | `npx playwright test --headed` | `--headed` = **show** the browser<br>**Result:** runs all tests with visible browser windows (default: hidden) |
| `--project` | `npx playwright test --project=chromium` | `--project=chromium` = only the `chromium` project in `playwright.config.ts`<br>**Result:** runs the tests in Chromium only |
| `--workers` | `npx playwright test --workers=1` | `--workers=1` = **1** test at a time<br>**Result:** only one browser open at once (slow PC, Jenkins) |
| `--timeout` | `npx playwright test --timeout=90000` | `--timeout=90000` = 90000 ms = **90 seconds** per test<br>**Result:** each test gets 90 s instead of the limit in `playwright.config.ts` |
| `--reporter` | `npx playwright test --reporter=list` | `--reporter=list` = **list** output<br>**Result:** prints each test with ✓ or ✘ as it finishes |

[⬆ Back to top](#contents)

---

## 27. Troubleshooting Index

Find the message you see in the **Issue** column, read the cause, run the fix. The **More** column links to the full walkthrough.

**Fix needed?** 🔴 **Mandatory** = the command or test fails until you fix it. 🟢 **Optional** / check = everything still works. ⚪ = not an error.

### Linking and remotes

| Cause | How to fix | Fix needed? | Issue (what you see) | More |
|---|---|---|---|---|
| `git remote add` run twice | `git remote set-url origin <url>` | 🔴 Mandatory | `error: remote origin already exists` | [Section 8](#8-add-change-or-remove-a-remote) |
| No remote linked yet | `git remote add origin <url>` | 🔴 Mandatory | `fatal: 'origin' does not appear to be a git repository` | [Section 8](#8-add-change-or-remove-a-remote) |
| Wrong URL, wrong account, or repo not created | Check `git remote -v`; create the repo on GitHub; fix with `git remote set-url origin <url>` | 🔴 Mandatory | `remote: Repository not found` | [Section 5](#5-create-a-repository) |
| Project has no `.git`; a parent folder's repo is used | `git rev-parse --show-toplevel`, then fix the parent and `git init` in the project | 🔴 Mandatory | `git status` shows paths starting with `../`, or GitHub shows files from other projects | [Section 21](#21-fix-a-project-inside-a-parent-repository), [Section 21](#real-example-isolating-one-project-from-a-shared-parent-folder) |
| The folder isn't a repository | `git init` ([Create a Repository](#5-create-a-repository)) or `cd` into the right folder | 🔴 Mandatory | `fatal: not a git repository` | [Verify](#7-verify-the-repository-is-connected-or-linked) |
| The branch has no upstream (not linked to a GitHub branch) | `git branch -u origin/main` or `git push -u origin main` | 🔴 Mandatory | `There is no tracking information for the current branch` | [Push](#12-push-to-github) |

### Network, SSH and sign-in

| Cause | How to fix | Fix needed? | Issue (what you see) | More |
|---|---|---|---|---|
| SSH key missing or not added to GitHub | `ssh-keygen ...` → add `.pub` on GitHub → `ssh -T git@github.com` | 🔴 Mandatory | `Permission denied (publickey)` | [Create an SSH key](#create-an-ssh-key-and-add-it-to-github-once-per-pc) |
| Network blocks HTTPS to GitHub | Switch to SSH: `git remote set-url origin git@github.com:<owner>/<repo>.git` | 🔴 Mandatory | `Failed to connect to github.com port 443` / `Connection was reset` (HTTPS) | [When to use SSH](#when-to-use-ssh) |
| Network blocks SSH port 22 | `%USERPROFILE%\.ssh\config` with `HostName ssh.github.com` / `Port 443`, or `ssh://git@ssh.github.com:443/<owner>/<repo>.git` | 🔴 Mandatory | `ssh: connect to host github.com port 22: Connection timed out` | [Issues 6–7](#issues-67-ssh-port-22-blocked--use-port-443), [How to push from now on](#how-to-push-from-now-on) |
| Your network blocks SSH over port 443 (`ssh.github.com`), which your `.ssh\config` uses | One push over port 22: `git -c core.sshCommand="ssh -o HostName=github.com -o Port=22" push`; or over HTTPS: `git push https://github.com/ShivamPandit1213/Playwright_7Dec2026.git launchbrowser` | 🔴 Mandatory (pick one) | `git push` times out / `ssh: connect to host ssh.github.com port 443: Connection timed out` | [How to push from now on](#how-to-push-from-now-on) |
| The network cuts SSH to GitHub on port 443 (HTTPS on the same port still works) | Test `ssh -T -o HostName=github.com -o Port=22 git@github.com`; if that also fails, switch to HTTPS: `git remote set-url origin https://github.com/<owner>/<repo>.git` → `git push` | 🔴 Mandatory (pick one) | `Connection reset by 20.207.73.83 port 443` / `fatal: Could not read from remote repository` | [Issue 14](#issue-14-connection-reset-on-port-443-ssh) |
| The network blocks SSH on both port 22 and port 443 | Switch to HTTPS: `git remote set-url origin https://github.com/ShivamPandit1213/Playwright_7Dec2026.git` → `git remote -v` → `git push` | 🔴 Mandatory | `ssh: connect to host github.com port 22: Connection timed out` **and** `ssh: connect to host ssh.github.com port 443: Connection timed out` | [Switch between HTTPS, SSH and GitHub CLI](#switch-between-https-ssh-and-github-cli) |
| Brief network hiccup during the SSH handshake | Press Ctrl+C and run `ssh -T git@github.com` / `git push` again | 🔴 Mandatory (retry) | SSH login hangs once right after adding the port-443 config | [Issues 6–7](#issues-67-ssh-port-22-blocked--use-port-443) |
| GitHub CLI not installed, or the window was opened before installing it | `winget install --id GitHub.cli`, close and reopen the window, then `gh auth login` | 🔴 Mandatory (only if you use GitHub CLI) | `'gh' is not recognized as an internal or external command` | [When to use GitHub CLI](#when-to-use-github-cli) |
| HTTPS push asked for a password and your GitHub password was refused | Sign in through the browser window, or use a Personal Access Token as the password | 🔴 Mandatory | `remote: Support for password authentication was removed` | [When to use HTTPS](#when-to-use-https) |
| `.ssh\config` (or the key) can be read by another account, e.g. a deleted `UNKNOWN` account. Windows' own `ssh.exe` refuses it (Git's `ssh.exe` doesn't check) | `icacls "%USERPROFILE%\.ssh\config" /setowner "%USERNAME%"` → `/grant:r "%USERNAME%:F"` → `/inheritance:r` → `/remove "*<SID>"` | 🔴 Mandatory | `Bad permissions. Try removing permissions for user: UNKNOWN\\UNKNOWN (S-1-5-21-...)` / `Bad owner or permissions on C:\\Users\\<you>/.ssh/config` | [Issue 13](#issue-13-bad-owner-or-permissions-on-sshconfig) |
| GitHub's key not yet in `known_hosts` | Run `ssh -T git@github.com` once and type `yes` | 🔴 Mandatory | `Host key verification failed` | — |
| Network or DNS problem | `ipconfig /flushdns`, then check the proxy | 🔴 Mandatory | `Could not resolve host: github.com` | [Network](#23-network-and-connection-problems) |

### Branches

| Cause | How to fix | Fix needed? | Issue (what you see) | More |
|---|---|---|---|---|
| No local branch called `main` (usually it's `master`), or nothing committed yet | `git branch` → `git branch -m master main` → `git push -u origin main`; if no commit yet: `git add .` → `git commit -m "Initial commit"` first | 🔴 Mandatory | `error: src refspec main does not match any` | [Section 16](#renaming-master-to-main-and-pushing-it-as-a-new-branch) |
| The branch you try to rename doesn't exist | `git branch` to see the real names, then `git branch -m <existing> <new>` | 🔴 Mandatory | `fatal: no branch named 'main'` (on `git branch -m`) | [Section 3](#flow-b-rename-a-branch), [Issue 4](#issue-4-fatal-no-branch-named-main) |
| Local branch renamed with `git branch -m`; it still tracks the old GitHub branch | `git push -u origin <new-name>` (or `git push origin HEAD:<old-name>`) | 🔴 Mandatory | `fatal: The upstream branch of your current branch does not match the name of your current branch` | [Section 3](#flow-b-rename-a-branch), [Issue 5](#issue-5-upstream-name-doesnt-match-after-a-rename) |
| Branch never pushed with `-u` | `git push -u origin main` | 🔴 Mandatory | `fatal: The current branch main has no upstream branch` | [Section 12](#12-push-to-github) |
| Branch doesn't exist locally or on GitHub | `git branch -a` to see names; `git fetch origin` first; or create it: `git switch -c main` | 🔴 Mandatory | `error: pathspec 'main' did not match any file(s) known to git` (on switch) | [Section 3](#flow-c-switch-branch) |
| Uncommitted edits when switching branch | `git add .` → `git commit -m "..."`, or `git stash` → switch → `git stash pop` | 🔴 Mandatory | `error: Your local changes ... would be overwritten by checkout` | [Section 3](#flow-c-switch-branch) |
| Deleting the branch you are on | `git switch <other-branch>` first, then `git branch -d main` | 🔴 Mandatory | `error: Cannot delete branch 'main' checked out` | — |
| Checked out a commit, not a branch | `git switch main` (or keep the work: `git switch -c new-branch`) | 🔴 Mandatory (before you commit) | `You are in 'detached HEAD' state` | — |
| `.gitignore` differs per branch | `git checkout origin/main -- .gitignore` | 🔴 Mandatory (secrets!) | A credentials file shows as untracked after a branch switch | [Branches](#16-work-with-branches) |
| Windows held folders open during the switch | Close the IDE and delete them (Git doesn't track empty folders) | 🟢 Optional | Empty folders left after a branch switch | [Branches](#16-work-with-branches) |

### Push and pull

| Cause | How to fix | Fix needed? | Issue (what you see) | More |
|---|---|---|---|---|
| GitHub has a commit you don't (your branch is behind) | `git fetch origin` → `git pull --no-rebase origin main` → `git push` | 🔴 Mandatory | `! [rejected] main -> main (fetch first)` / `! [rejected] ... (non-fast-forward)` | [Section 14](#14-fix-a-rejected-push) |
| Often **stale**: your snapshot of GitHub predates a merge | `git fetch origin`, then `git log --oneline origin/main..HEAD`. Empty = you're only behind | 🟢 Check first | `Your branch and 'origin/main' have diverged` | [Rejected push](#14-fix-a-rejected-push) |
| Only behind, no conflict | `git pull --ff-only` | 🔴 Mandatory (before pushing) | `Your branch is behind 'origin/main' by 2 commits, and can be fast-forwarded` | [Pull](#13-pull-from-github) |
| Typo in the option name: missing **r** | `git push --set-upstream origin <branch>`, or the short form `git push -u origin <branch>` | 🔴 Mandatory | `error: unknown option 'set-upsteam'` (followed by a long usage list) | [Push](#12-push-to-github) |
| No new local commits | Nothing to do if you already pushed; commit first if you expected changes | ⚪ Nothing to do | `Everything up-to-date` | [Push](#12-push-to-github) |
| The GitHub repository was created with a README | `git pull --no-rebase origin main --allow-unrelated-histories`, then `git push -u origin main` | 🔴 Mandatory | `refusing to merge unrelated histories` | [Create a Repository](#5-create-a-repository) |
| Uncommitted edits block the pull | `git stash` → `git pull` → `git stash pop` | 🔴 Mandatory | `Your local changes to the following files would be overwritten by merge` | [Pull](#13-pull-from-github) |
| Its snapshot of GitHub is cached, not live | `git fetch origin` before trusting `git status` | 🟢 Check first | A clone says "up to date" but is several commits behind | [Two clones](#22-keep-two-clones-in-sync) |

### Working folder and staging

| Cause | How to fix | Fix needed? | Issue (what you see) | More |
|---|---|---|---|---|
| Git name/e-mail not set | `git config user.name "Your Name"` and `git config user.email "you@example.com"` (add `--global` for all repos) | 🔴 Mandatory | `Author identity unknown` / `Please tell me who you are` | — |
| No changes since the last commit | Nothing to do; just `git push` if commits are waiting | ⚪ Nothing to do | `nothing to commit, working tree clean` | — |
| New file not yet committed | `git add <file>` → `git commit -m "Add <file>"` → `git push` | 🔴 Mandatory (to get it on GitHub) | `?? <file>` in `git status --short` | [Issue 10](#issue-10-commit-a-new-file-already-done) |
| File name with spaces not quoted | `git add "Collections and Arrays"` | 🔴 Mandatory | `pathspec 'Collections' did not match any files` | [Section 11](#staging-a-single-file--why-quote-the-filename) |
| Notepad added `.txt` | `ren Jenkinsfile.txt Jenkinsfile` / `ren .env.txt .env` | 🔴 Mandatory | `Jenkinsfile.txt` / `.env.txt` in the folder | [Section 24](#notepad-adds-txt-by-mistake) |
| Not in `.gitignore` | `echo .env>> .gitignore`; if already committed: `git rm -r --cached .env` → commit → push, and change the passwords | 🔴 Mandatory (secrets!) | `.env` or `node_modules` shows in `git status` | [Section 17](#17-undo-changes-and-commits) |
| Line-ending conversion on Windows | Harmless. To silence it: `git config --global core.autocrlf true`; to make it consistent for everyone: `.gitattributes` with `* text=auto` | 🟢 Optional (harmless) | `warning: LF will be replaced by CRLF` | [Section 15](#scenario-5--the-whole-file-conflicts-after-a-one-line-change-line-endings), [Issue 8](#issue-8-lf-will-be-replaced-by-crlf) |
| Git Bash commands pasted into Windows PowerShell 5.1 | Use the Command Prompt or PowerShell version (translation table) | 🔴 Mandatory | `The token '&&' is not a valid statement separator` / `'which'`, `'head'`, `'cat'` not recognized / `python - <<'EOF'` errors | [Issue 9](#issue-9-bash-commands-dont-work-in-powershell-or-command-prompt) |
| Removed from disk, deletion not recorded | Intentional: `git rm <file>`. Accidental: `git restore <file>` | 🔴 Mandatory | `deleted: <file>` under *Changes not staged for commit* | [Delete or Restore Files](#19-delete-or-restore-files) |
| The file isn't tracked | Check the name with `git ls-files`; `git rm --cached` only works on tracked files | 🔴 Mandatory | `error: pathspec '<file>' did not match any file(s) known to git` (on `git rm`) | [Ignore and Untrack](#20-ignore-and-untrack-files) |
| `.` means everything not ignored | `git restore --staged <file>`, then add an ignore rule | 🔴 Mandatory | `git add .` staged unexpected files | [Stage and Commit](#11-stage-and-commit) |
| Git's pager is waiting | Press `q` (`git config --global core.pager cat` turns the pager off) | ⚪ Not an error | Terminal stuck at `:` | [Check Status](#10-check-status-and-changes) |

### Conflicts and history

| Cause | How to fix | Fix needed? | Issue (what you see) | More |
|---|---|---|---|---|
| Same file changed on both sides | Pick a side (`git checkout --ours <file>` / `--theirs <file>`) or edit by hand → `git add <file>` → `git commit` → `git push` | 🔴 Mandatory | `CONFLICT (content)` / `(add/add)` / `(modify/delete)` | [Section 15](#conflict-same-file-on-both-sides-with-different-content), [Section 15](#conflict-summary-table) |
| Usually after `git reset --hard` | `git reflog` → `git show <hash>` → `git reset --hard <hash>` | 🔴 Mandatory | A commit seems to have vanished | [Recover Lost Work](#18-recover-lost-work) |
| Uncommitted work followed you across a branch switch | `git reset --soft HEAD~1`, switch to the right branch, commit again | 🔴 Mandatory | Committed to the wrong branch | [Undo](#17-undo-changes-and-commits) |
| Staged without deleting the conflict markers | `git grep -n "<<<<<<<"`, fix each file, commit | 🔴 Mandatory | Conflict markers `<<<<<<<` were committed | [Scenario 11](#scenario-11--conflict-markers-got-committed-by-mistake) |
| Deleting the file doesn't remove it from history | Change (rotate) the secret first, then `git filter-repo` and force-push | 🔴 Mandatory (secrets!) | A password or token was committed | [Delete or Restore Files](#19-delete-or-restore-files) |

### Playwright and CI (paimanaUAT_launchBrowsers)

| Cause | How to fix | Fix needed? | Issue (what you see) | More |
|---|---|---|---|---|
| The workflow runs only on `main` and `master` | Add your branch to both `branches:` lines in `.github\workflows\playwright.yml` | 🟢 Optional | GitHub Actions (CI) didn't run for the push | [Issue 11](#issue-11-make-ci-run-on-launchbrowser-optional) |
| `goto(..., { waitUntil: 'domcontentloaded' })` continues as soon as the HTML arrives, and the title is already in it | After `goto`, add `await page.waitForLoadState('load', { timeout: 30_000 }).catch(...)` | 🔴 Mandatory (already in the spec) | Playwright test passes, but the browser closes before the page finishes loading | [Issues 1–3](#issues-13-page-load-and-slow-browsers) |
| A widget on the UAT site never finishes loading in Firefox | Keep the 30 s cap with `.catch(...)`: a warning instead of a failure | 🔴 Mandatory (keep the `.catch`) | Firefox: `page 'load' event not fired within 30s` | [Issues 1–3](#issues-13-page-load-and-slow-browsers) |
| UAT site slow; the per-test limit is 60 s | `npx playwright test --timeout=90000`, or `timeout: 90_000` in `playwright.config.ts` | 🟢 Optional (only if it times out) | Chromium sometimes takes about 47 s | [Issues 1–3](#issues-13-page-load-and-slow-browsers) |
| Leftovers from a spec-file rename | Find with `findstr /n "paimanadev laptopScreen" playwright.config.ts tests\*.ts`, then edit | 🟢 Optional | Comments still say `paimanadev.spec.ts`; unused `laptopScreen`; one mis-indented line | [Issue 12](#issue-12-find-leftover-names-and-unused-code-optional) |

[⬆ Back to top](#contents)

---

## 28. Commands That Need a Check First

| Command | What it destroys | Run this first |
|---|---|---|
| `git reset --hard` | Uncommitted changes, permanently | `git status`, and `git stash` if unsure |
| `git clean -fd` | Untracked files, bypassing the Recycle Bin | `git clean -nd` (dry run) |
| `git restore <file>` | Unstaged edits to that file | `git diff <file>` |
| `git push --force-with-lease` | Commits on GitHub | `git fetch` then `git log HEAD..origin/main` |
| `git rm -r --cached <path>` | Tracking only; files survive | `git ls-files <path>` |
| `git rm <file>` | The file, and stages the deletion | `git show HEAD:<file>` |
| `git branch -D <branch>` | An unmerged branch | `git log --oneline <branch>` |
| `git remote remove origin` | The link to GitHub | `git remote -v` (consider `set-url` instead) |
| `rmdir /s /q .git` | All local history of that repository | `git rev-parse --show-toplevel` and `git log --oneline` |
| `git switch <branch>` | Nothing, but changes which `.gitignore` applies | `type .gitignore` after switching |

Two commands look dangerous but aren't: `git fetch` changes no files, and `git stash` is fully reversible with `git stash pop`.

[⬆ Back to top](#contents)

---

## 29. Detailed Fixes: paimanaUAT_launchBrowsers

Real issues from the `paimanaUAT_launchBrowsers` project, step by step. The [Troubleshooting Index](#27-troubleshooting-index) links to each one.

### Before you start: go to the project (mandatory)

Used by every fix below (project `D:\Projects\paimanaUAT_launchBrowsers`, repo `ShivamPandit1213/Playwright_7Dec2026`, branch `launchbrowser`).

**PowerShell** (`PS D:\...>`):

```powershell
# PowerShell: go to the project folder (no /d needed; PowerShell switches drives by itself)
cd D:\Projects\paimanaUAT_launchBrowsers
```

**Command Prompt** (`D:\...>`):

```bat
REM Command Prompt: go to the project folder. /d also switches the drive (e.g. from C: to D:)
cd /d D:\Projects\paimanaUAT_launchBrowsers
```

Every step is marked 🔴 **Mandatory** (needed to fix the issue) or 🟢 **Optional** (a check, a shortcut or an alternative).

### Issues 1–3: page load and slow browsers

**Step 1 (🔴 Mandatory): keep this fix in `tests\paimanaUATLaunch.spec.ts`** (already done):

```ts
// Open the home page; continue as soon as the HTML is ready (title is already in it)
await page.goto('/', { waitUntil: 'domcontentloaded' });

// Then wait for the FULL page load (images, scripts, styles), so the test doesn't
// finish and close the browser while the page is still loading.
// Max 30 s: Firefox never fires "load" on this site, so print a warning and carry on
await page.waitForLoadState('load', { timeout: 30_000 }).catch(() => {
  console.warn(`[${test.info().project.name}] page 'load' event not fired within 30s — continuing`);
});

// Check the browser tab title contains "PAIMANA" (retries for up to 5 s)
await expect(page).toHaveTitle(/PAIMANA/);
```

**Step 2 (🟢 Optional): check it**:

**PowerShell** (`PS D:\...>`):

```powershell
# Run every browser project with visible windows; --reporter=list prints each test as it finishes
npx playwright test --headed --reporter=list
# Run only Chromium, visible
npx playwright test --project=chromium --headed
# Open the HTML report of the last run in your browser
npx playwright show-report
```

**Command Prompt** (`D:\...>`):

```bat
REM Run every browser project with visible windows; --reporter=list prints each test as it finishes
npx playwright test --headed --reporter=list
REM Run only Chromium, visible
npx playwright test --project=chromium --headed
REM Open the HTML report of the last run in your browser
npx playwright show-report
```

**Step 3 (🟢 Optional, only if Chromium times out** with `Test timeout of 60000ms exceeded`**): allow more time**

**PowerShell** (`PS D:\...>`):

```powershell
# Allow 90 s per test for THIS run only (overrides "timeout" in playwright.config.ts)
npx playwright test --timeout=90000
```

**Command Prompt** (`D:\...>`):

```bat
REM Allow 90 s per test for THIS run only (overrides "timeout" in playwright.config.ts)
npx playwright test --timeout=90000
```

🟢 Optional: to make it permanent, in `playwright.config.ts` change `timeout: 60_000` to `timeout: 90_000`.

### Issue 4: `fatal: no branch named 'main'`

The branch you rename must exist.

**Step 1 (🔴 Mandatory): see the real branch names, then rename an existing one**

**PowerShell** (`PS D:\...>`):

```powershell
# List local branches; * marks the one you are on. Only these names can be renamed
git branch
# Rename an EXISTING branch: git branch -m <existing name> <new name>
git branch -m launchbrowser loginOnPage
```

**Command Prompt** (`D:\...>`):

```bat
REM List local branches; * marks the one you are on. Only these names can be renamed
git branch
REM Rename an EXISTING branch: git branch -m <existing name> <new name>
git branch -m launchbrowser loginOnPage
```

**Step 2 (🟢 Optional): check the new name**

**PowerShell** (`PS D:\...>`):

```powershell
# List the branches again; the new name should be there
git branch
```

**Command Prompt** (`D:\...>`):

```bat
REM List the branches again; the new name should be there
git branch
```

### Issue 5: upstream name doesn't match after a rename

`git branch -m` renames only the local branch; it still points at the old GitHub branch.

**Step 1 (🔴 Mandatory): choose ONE option**

**PowerShell** (`PS D:\...>`):

```powershell
# Option A (recommended): create a branch with the SAME name on GitHub and link to it (-u).
# After this, a plain "git push" works on this branch
git push -u origin launchbrowser

# Option B: push into GitHub's master instead.
# HEAD = your current commit; you must type this every time
git push origin HEAD:master
```

**Command Prompt** (`D:\...>`):

```bat
REM Option A (recommended): create a branch with the SAME name on GitHub and link to it (-u).
REM After this, a plain "git push" works on this branch
git push -u origin launchbrowser

REM Option B: push into GitHub's master instead.
REM HEAD = your current commit; you must type this every time
git push origin HEAD:master
```

**Step 2 (🟢 Optional): check the link**

**PowerShell** (`PS D:\...>`):

```powershell
# Each branch, its last commit and the GitHub branch it tracks,
# e.g.  * launchbrowser 573331f [origin/launchbrowser]
git branch -vv
```

**Command Prompt** (`D:\...>`):

```bat
REM Each branch, its last commit and the GitHub branch it tracks,
REM e.g.  * launchbrowser 573331f [origin/launchbrowser]
git branch -vv
```

🟢 Optional: re-link without pushing (only if the branch already exists on GitHub):

**PowerShell** (`PS D:\...>`):

```powershell
# Make the current branch track origin/launchbrowser (-u = set upstream)
git branch -u origin/launchbrowser
```

**Command Prompt** (`D:\...>`):

```bat
REM Make the current branch track origin/launchbrowser (-u = set upstream)
git branch -u origin/launchbrowser
```

### Issues 6–7: SSH port 22 blocked → use port 443

**Step 1 (🔴 Mandatory): does the SSH config file exist?**

**PowerShell** (`PS D:\...>`):

```powershell
# PowerShell: show the file if it exists, otherwise print NOT FOUND
if (Test-Path "$HOME\.ssh\config") { Get-Content "$HOME\.ssh\config" } else { "NOT FOUND" }
```

**Command Prompt** (`D:\...>`):

```bat
REM Command Prompt: show the file if it exists, otherwise print NOT FOUND
if exist "%USERPROFILE%\.ssh\config" (type "%USERPROFILE%\.ssh\config") else (echo NOT FOUND)
```

**Step 2 (🔴 Mandatory if Step 1 printed NOT FOUND; skip it otherwise): create it**

**PowerShell** (`PS D:\...>`):

```powershell
# PowerShell: write the 4 lines into $HOME\.ssh\config.
# `n = new line inside the text. -Encoding ascii: PowerShell 5.1 could otherwise
# save the file in a format SSH can't read
Set-Content -Path "$HOME\.ssh\config" -Encoding ascii -Value "Host github.com`n    HostName ssh.github.com`n    Port 443`n    User git"
```

**Command Prompt** (`D:\...>`):

```bat
REM Command Prompt: write the 4 lines into %USERPROFILE%\.ssh\config.
REM The brackets group the echo commands; ">" sends their output into the file.
REM No space before each "&", or a trailing space ends up in the file
(echo Host github.com& echo     HostName ssh.github.com& echo     Port 443& echo     User git)> "%USERPROFILE%\.ssh\config"
```

What the 4 lines mean:

```text
Host github.com              ← applies to every git@github.com:... address
    HostName ssh.github.com  ← GitHub's server that accepts SSH on port 443
    Port 443                 ← use port 443 (usually open) instead of 22 (blocked)
    User git                 ← GitHub's SSH user is always "git"
```

**Step 3 (🟢 Optional, recommended): test the login.** Success: `Hi ShivamPandit1213! You've successfully authenticated`. If it hangs, press **Ctrl+C** and try again.

**PowerShell** (`PS D:\...>`):

```powershell
# PowerShell: try the GitHub login 3 times
1..3 | ForEach-Object { ssh -T git@github.com }
```

**Command Prompt** (`D:\...>`):

```bat
REM Command Prompt: try the GitHub login 3 times (/L = count from 1, step 1, up to 3)
for /L %i in (1,1,3) do ssh -T git@github.com
```

**Step 4 (🔴 Mandatory): push.**

**PowerShell** (`PS D:\...>`):

```powershell
# Upload the branch
git push
```

**Command Prompt** (`D:\...>`):

```bat
REM Upload the branch
git push
```

**🟢 Optional: other ways to avoid port 22** (use one of these instead of Steps 1–2):

**PowerShell** (`PS D:\...>`):

```powershell
# Put port 443 directly in THIS repo's URL (no config file needed)
git remote set-url origin ssh://git@ssh.github.com:443/ShivamPandit1213/Playwright_7Dec2026.git
# Or switch this repo to HTTPS (sign in through the browser pop-up or a token)
git remote set-url origin https://github.com/ShivamPandit1213/Playwright_7Dec2026.git
# Check which URL the repo now uses (fetch and push)
git remote -v
```

**Command Prompt** (`D:\...>`):

```bat
REM Put port 443 directly in THIS repo's URL (no config file needed)
git remote set-url origin ssh://git@ssh.github.com:443/ShivamPandit1213/Playwright_7Dec2026.git
REM Or switch this repo to HTTPS (sign in through the browser pop-up or a token)
git remote set-url origin https://github.com/ShivamPandit1213/Playwright_7Dec2026.git
REM Check which URL the repo now uses (fetch and push)
git remote -v
```

### Issue 8: `LF will be replaced by CRLF`

Harmless: no action needed.

**🟢 Optional: stop the warnings**:

**PowerShell** (`PS D:\...>`):

```powershell
# Git stores files with LF and gives Windows CRLF on checkout, without warning about it.
# --global = for every repository on this PC
git config --global core.autocrlf true
```

**Command Prompt** (`D:\...>`):

```bat
REM Git stores files with LF and gives Windows CRLF on checkout, without warning about it.
REM --global = for every repository on this PC
git config --global core.autocrlf true
```

### Issue 9: Bash commands don't work in PowerShell or Command Prompt

Commands from the other assistant's log were **Git Bash** commands it ran itself, not steps to repeat.

**Step 1 (🔴 Mandatory): use the command for YOUR shell** from this table:

| Task | Git Bash (failed) | Command Prompt | PowerShell 5.1 |
|---|---|---|---|
| Run B only if A worked | `A && B` | `A && B` (works in cmd) | `A; if ($?) { B }` |
| Go to the project | `cd /d/Projects/...` | `cd /d D:\Projects\...` | `cd D:\Projects\...` |
| Show a file | `cat file` | `type file` | `Get-Content file` |
| First 30 lines | `... \| head -30` | `more` (page by page) | `... \| Select-Object -First 30` |
| Last 2 lines | `... \| tail -2` | — | `... \| Select-Object -Last 2` |
| Where is a program | `which ssh` | `where ssh` | `Get-Command ssh` |
| Count matching lines | `grep -c "text" file` | `findstr /c:"text" file \| find /c /v ""` | `(Select-String -Path file -Pattern "text").Count` |
| Repeat 3 times | `for i in 1 2 3; do ...; done` | `for /L %i in (1,1,3) do ...` | `1..3 \| ForEach-Object { ... }` |
| Does a file exist | `test -e file` | `if exist file echo yes` | `Test-Path file` |
| Run inline Python | `python - <<'EOF' ... EOF` | Save as `fix.py`, then `python fix.py` | Same |

**Step 2 (🟢 Optional): the final check from the log, in both shells:**

**PowerShell** (`PS D:\...>`):

```powershell
# PowerShell
# Branch, last commit and what it tracks: expect "launchbrowser 573331f [origin/launchbrowser]"
git branch -vv
# Files not yet committed: expect no output
git status --short
# Is projectinfo.html tracked by Git? Prints the file name if yes, nothing if not
git ls-files projectinfo.html
# Last 3 commits on this branch, newest first
git log --oneline -3
```

**Command Prompt** (`D:\...>`):

```bat
REM Command Prompt
REM Branch, last commit and what it tracks: expect "launchbrowser 573331f [origin/launchbrowser]"
git branch -vv
REM Files not yet committed: expect no output
git status --short
REM Is projectinfo.html tracked by Git? Prints the file name if yes, nothing if not
git ls-files projectinfo.html
REM Last 3 commits on this branch, newest first
git log --oneline -3
```

### Issue 10: commit a new file (already done)

For next time. **All 3 steps 🔴 Mandatory**, in this order:

**PowerShell** (`PS D:\...>`):

```powershell
# 1. Stage the new file for the next commit
git add projectinfo.html
# 2. Save it as a commit with a message
git commit -m "Add projectinfo.html"
# 3. Upload it; plain "git push" works because the branch is linked to origin/launchbrowser
git push
```

**Command Prompt** (`D:\...>`):

```bat
REM 1. Stage the new file for the next commit
git add projectinfo.html
REM 2. Save it as a commit with a message
git commit -m "Add projectinfo.html"
REM 3. Upload it; plain "git push" works because the branch is linked to origin/launchbrowser
git push
```

### Issue 11: make CI run on `launchbrowser` (optional)

The whole issue is 🟢 Optional. If you do it, all steps below are needed.

**Step 1: open the workflow**

**PowerShell** (`PS D:\...>`):

```powershell
# Open the GitHub Actions workflow in Notepad
notepad .github\workflows\playwright.yml
```

**Command Prompt** (`D:\...>`):

```bat
REM Open the GitHub Actions workflow in Notepad
notepad .github\workflows\playwright.yml
```

**Step 2: edit it.** In the file, change **both** `branches:` lines (under `push:` and `pull_request:`):

```yaml
# Run the workflow for pushes / pull requests on these branches
branches: [ main, master, launchbrowser ]
```

**Step 3: save, then commit and push**

**PowerShell** (`PS D:\...>`):

```powershell
# Stage the changed workflow
git add .github\workflows\playwright.yml
# Commit it
git commit -m "Run CI on launchbrowser"
# Upload; GitHub Actions now starts for this branch (see the repo's Actions tab)
git push
```

**Command Prompt** (`D:\...>`):

```bat
REM Stage the changed workflow
git add .github\workflows\playwright.yml
REM Commit it
git commit -m "Run CI on launchbrowser"
REM Upload; GitHub Actions now starts for this branch (see the repo's Actions tab)
git push
```

### Issue 12: find leftover names and unused code (optional)

The whole issue is 🟢 Optional (tests pass without it). If you do it, all steps below are needed.

**Step 1: find the leftovers**

**PowerShell** (`PS D:\...>`):

```powershell
# PowerShell: same search; | means "either word"
Select-String -Path playwright.config.ts, tests\*.ts -Pattern "paimanadev|laptopScreen"
```

**Command Prompt** (`D:\...>`):

```bat
REM Command Prompt: list every line (with its number, /n) that still mentions
REM paimanadev or laptopScreen, in the config and all test files
findstr /n "paimanadev laptopScreen" playwright.config.ts tests\*.ts
```

**Step 2: edit them**

1. Change `paimanadev.spec.ts` to `paimanaUATLaunch.spec.ts` in those comments.
2. Delete the unused `laptopScreen` block from `playwright.config.ts`.
3. Open `tests\fixtures.ts` in VS Code and press **Shift+Alt+F** to fix the indentation.

**Step 3: re-test, then commit and push**

**PowerShell** (`PS D:\...>`):

```powershell
# Re-run the tests to make sure nothing broke
npx playwright test
# Stage, commit and upload the clean-up
git add .
# Save the staged changes as a commit with the message "Clean up comments and unused config"
git commit -m "Clean up comments and unused config"
# Upload your new commits to the linked GitHub branch
git push
```

**Command Prompt** (`D:\...>`):

```bat
REM Re-run the tests to make sure nothing broke
npx playwright test
REM Stage, commit and upload the clean-up
git add .
REM Save the staged changes as a commit with the message "Clean up comments and unused config"
git commit -m "Clean up comments and unused config"
REM Upload your new commits to the linked GitHub branch
git push
```

### Issue 13: Bad owner or permissions on `.ssh\config`

```text
Bad permissions. Try removing permissions for user: UNKNOWN\\UNKNOWN (S-1-5-21-4035315360-2231493544-1683330682-1003) on file C:/Users/shiva/.ssh/config.
Bad owner or permissions on C:\\Users\\shiva/.ssh/config
```

**Cause:** the file's permissions still list an account that no longer exists. `ssh` typed in a shell is Windows' own OpenSSH, which refuses a config that any other account can access. `git push` uses Git's own `ssh.exe`, which doesn't check this, so the error shows only with `ssh -T`.

**Step 1 (🔴 Mandatory): make yourself the owner and give only your account access, in this order.** Each line must print `Successfully processed 1 files; Failed processing 0 files`.

**PowerShell** (`PS D:\...>`):

```powershell
# PowerShell
# 0. Make YOUR account the owner ("Bad owner" = the owner may be the deleted account)
icacls "$HOME\.ssh\config" /setowner "$env:USERNAME"
# 1. Give your own account full control; ${env:USERNAME} = your Windows user name
icacls "$HOME\.ssh\config" /grant:r "${env:USERNAME}:F"
# 2. Stop inheriting permissions from the .ssh folder
icacls "$HOME\.ssh\config" /inheritance:r
# 3. Remove the deleted account by its SID (use the SID from YOUR message)
icacls "$HOME\.ssh\config" /remove "*S-1-5-21-4035315360-2231493544-1683330682-1003"
```

**Command Prompt** (`D:\...>`):

```bat
REM Command Prompt
REM 0. Make YOUR account the owner ("Bad owner" = the owner may be the deleted account)
icacls "%USERPROFILE%\.ssh\config" /setowner "%USERNAME%"
REM 1. Give your own account full control (F), replacing any old entry for you (/grant:r)
icacls "%USERPROFILE%\.ssh\config" /grant:r "%USERNAME%:F"
REM 2. Stop inheriting permissions from the .ssh folder and drop the inherited ones
icacls "%USERPROFILE%\.ssh\config" /inheritance:r
REM 3. Remove the deleted account; * = "this is a SID, not a name" (use the SID from YOUR message)
icacls "%USERPROFILE%\.ssh\config" /remove "*S-1-5-21-4035315360-2231493544-1683330682-1003"
```

**Step 2 (🟢 Optional): check**

**PowerShell** (`PS D:\...>`):

```powershell
# Only your user should be listed (SYSTEM / Administrators are also OK)
icacls "$HOME\.ssh\config"
# Test the login again
ssh -T git@github.com
```

**Command Prompt** (`D:\...>`):

```bat
REM Only your user should be listed (SYSTEM / Administrators are also OK)
icacls "%USERPROFILE%\.ssh\config"
REM Test the login again
ssh -T git@github.com
```

🟢 Optional: if `ssh -T` then reports `UNPROTECTED PRIVATE KEY FILE`, run Step 1 on `id_ed25519` instead of `config`.

### Issue 14: Connection reset on port 443 (SSH)

```text
Connection reset by 20.207.73.83 port 443
fatal: Could not read from remote repository.
```

**Cause:** `.ssh\config` sends SSH to GitHub over port 443, and this network cuts that connection. HTTPS uses the same port but is a different protocol, so `git push https://...` still works.

**Step 1 (🟢 Optional): is anything waiting to be pushed?** Run `git branch -vv`: no `ahead N` after `[origin/launchbrowser]` = nothing to push.

**Step 2 (🔴 Mandatory): test both SSH ports:** [Difference between SSH port 22 and port 443](#difference-between-ssh-port-22-and-port-443).

**Step 3 (🔴 Mandatory): push with the way that works:** [How to push from now on](#how-to-push-from-now-on). On the network where both ports were blocked, the fix was switching to HTTPS ([SSH → HTTPS](#flow-f-switch-between-https-ssh-and-github-cli)).

[⬆ Back to top](#contents)
