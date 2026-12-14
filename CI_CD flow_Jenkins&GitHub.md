# PAIMANA — Jenkins & GitHub Command Reference

---

## Table of Contents

1. [Jenkins](#1-jenkins)
   - [Start Jenkins with JDK 21](#start-jenkins-with-jdk-21)
   - [Fixing Jenkinsfile.txt → Jenkinsfile](#fixing-jenkinsfiletxt--jenkinsfile)
2. [Creating a New GitHub Repository](#2-creating-a-new-github-repository)
3. [Verify: Remote Linked, Committed, and Pushed Correctly](#3-verify-remote-linked-committed-and-pushed-correctly)
4. [Full Setup — Every New Project, Step by Step](#4-full-setup--every-new-project-step-by-step)
5. [Verification Commands](#5-verification-commands--use-before-every-commitpush)
6. [Day-to-Day Workflow](#6-day-to-day-workflow-after-initial-setup)
7. [Quick Reference — Command Purpose Table](#7-quick-reference--command-purpose-table)
   - [7.1 Create files of different types](#71-create-files-of-different-types)
      - [Copy a file in the same folder](#copy-a-file-in-the-same-folder)
   - [7.2 Branches and remotes](#72-branches-and-remotes)
      - [Creating a new branch](#creating-a-new-branch--create-switch-then-push)
      - [Switching between branches](#switching-between-branches)
      - [Renaming master to main](#renaming-master-to-main-and-pushing-it-as-a-new-branch)
      - [Renaming a branch that is already on GitHub](#renaming-a-branch-that-is-already-on-github)
      - [Checking how many branches the GitHub repo has](#checking-how-many-branches-the-github-repo-has)
      - [Pointing a project at a different GitHub repository](#pointing-a-project-at-a-different-github-repository)
   - [7.3 Push a project](#73-push-a-project)
      - [Before you push: stage, commit, check](#before-you-push-stage-commit-check)
      - [Staging a single file](#staging-a-single-file--why-quote-the-filename)
      - [Sync with GitHub (before pushing)](#sync-with-github-before-pushing)
      - [Push commands and options](#push-commands-and-options)
      - [Push safety](#push-safety)
      - [Push methods: HTTPS, SSH and GitHub CLI](#push-methods-https-ssh-and-github-cli)
         - [Where each part of the address comes from](#where-each-part-of-the-address-comes-from)
         - [When to use HTTPS](#when-to-use-https)
         - [When to use SSH](#when-to-use-ssh)
            - [Create an SSH key and add it to GitHub](#create-an-ssh-key-and-add-it-to-github-once-per-pc)
            - [Difference between SSH port 22 and port 443](#difference-between-ssh-port-22-and-port-443)
            - [From commit to push over SSH](#from-commit-to-push-over-ssh)
            - [Checks when an SSH push fails](#checks-when-an-ssh-push-fails)
         - [When to use GitHub CLI](#when-to-use-github-cli)
         - [Switch between HTTPS, SSH and GitHub CLI](#switch-between-https-ssh-and-github-cli)
         - [How to push from now on](#how-to-push-from-now-on)
   - [7.4 Command options explained (-u, -m, --force, …)](#74-command-options-explained--u--m---force-)
      - [Easily confused options](#easily-confused-options)
      - [Git options used in this file](#git-options-used-in-this-file)
      - [SSH options](#ssh-options)
      - [Command Prompt options vs PowerShell options](#command-prompt-options--vs-powershell-options--)
      - [Playwright options](#playwright-options-npx-playwright-test)
8. [Troubleshooting: Fixing a Hijacked Parent Remote](#8-troubleshooting-fixing-a-hijacked-parent-remote)
9. [Undoing / Reverting Commits and Pushes](#9-undoing--reverting-commits-and-pushes)
   - [Remove specific files/folders](#remove-specific-filesfolders-from-tracking-without-deleting-them-locally)
10. [Deleting a GitHub Repository](#10-deleting-a-github-repository)
11. [Recovery Path — Repo Has Wrong Content Baked Into History](#11-recovery-path--repo-has-wrong-content-baked-into-history)
12. [Isolating One Project from a Shared Parent Folder](#12-isolating-one-project-from-a-shared-parent-folder)
13. [Push Rejected — "fetch first"](#13-push-rejected--fetch-first)
   - [Conflict: same file on both sides with different content](#conflict-same-file-on-both-sides-with-different-content)
14. [Merge Conflicts — Other Scenarios and How to Fix Each](#14-merge-conflicts--other-scenarios-and-how-to-fix-each)
   - [Which state am I in?](#which-state-am-i-in)
   - [Quick lookup — message to scenario](#quick-lookup--message-to-scenario)
   - [1 — Both sides edited the same lines](#scenario-1--both-sides-edited-the-same-lines)
   - [2 — Both sides created the same new file](#scenario-2--both-sides-created-the-same-new-file)
   - [3 — Edited on one side, deleted on the other](#scenario-3--edited-on-one-side-deleted-on-the-other)
   - [4 — Binary file](#scenario-4--binary-file-screenshot-excel-jar-pdf)
   - [5 — Whole file conflicts (line endings)](#scenario-5--the-whole-file-conflicts-after-a-one-line-change-line-endings)
   - [6 — Several files conflict at once](#scenario-6--several-files-conflict-at-once)
   - [7 — Pull refused: local changes would be overwritten](#scenario-7--pull-refused-your-local-changes-would-be-overwritten-by-merge)
   - [8 — Conflict during a rebase pull](#scenario-8--conflict-during-a-rebase-pull)
   - [9 — Conflict when merging a branch locally](#scenario-9--conflict-when-merging-a-branch-locally)
   - [10 — Conflict on a GitHub pull request](#scenario-10--conflict-on-a-github-pull-request)
   - [11 — Conflict markers got committed by mistake](#scenario-11--conflict-markers-got-committed-by-mistake)
   - [Backing out — abort](#backing-out--abort-and-return-to-before-the-pull)
15. [Issues and how to fix them](#15-issues-and-how-to-fix-them)
   - [15.1 Summary of issues](#151-summary-of-issues)
   - [15.2 Before you start: go to the project (mandatory)](#152-before-you-start-go-to-the-project-mandatory)
   - [15.3 Detailed fixes (paimanaUAT_launchBrowsers)](#153-detailed-fixes-paimanauat_launchbrowsers)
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

Every section below ends with a **⬆ Back to top** link.

---

## 1. Jenkins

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

```bat
REM Stage only this file for the next commit
git add Jenkinsfile
REM Save the staged changes as one commit with this message
git commit -m "Add Jenkinsfile"
REM Upload your new commits to the linked GitHub branch
git push
```

[⬆ Back to top](#table-of-contents)

---

## 2. Creating a New GitHub Repository

Go to **github.com → New repository**

| Field | Value |
|---|---|
| Repository name | `paimana_1point1` |
| Visibility | **Private** |
| Add README | Off |
| Add .gitignore | None |
| Add license | None |

Leave README/.gitignore/license off whenever you already have local commits — GitHub creating its own copy causes a conflict on first push.

[⬆ Back to top](#table-of-contents)

---

## 3. Verify: Remote Linked, Committed, and Pushed Correctly

Run these checks any time after a push — don't assume it worked just because no error appeared.

| Check | Command | Expected result |
|---|---|---|
| Is a remote linked? | `git remote -v` | Shows your GitHub URL for both `(fetch)` and `(push)` — **not empty, not someone else's repo** |
| Was the commit saved? | `git log --oneline` | Shows your commit message at the top — confirms it's not still sitting unstaged |
| Is upstream tracking set? | `git status` | Says `Your branch is up to date with 'origin/main'` — confirms the push actually linked this branch to GitHub, not just uploaded once |
| Did everything actually land on GitHub? | Refresh the repo page in your browser | File list matches what's in your project folder — no leftover files from a different project |

If `git remote -v` shows a URL that isn't yours, or `git status` doesn't mention `origin/main`, stop here — something is misconfigured, and pushing further will make it worse. See [Section 8](#8-troubleshooting-fixing-a-hijacked-parent-remote) if the URL points at the wrong repo.

[⬆ Back to top](#table-of-contents)

---

## 4. Full Setup — Every New Project, Step by Step

Run this exact sequence any time you start a new project and want it as its own GitHub repo. Create the empty repository on GitHub first ([Section 2](#2-creating-a-new-github-repository)).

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

Which address to use in step 7: [Push methods: HTTPS, SSH and GitHub CLI](#push-methods-https-ssh-and-github-cli).

**Rename to `master` instead**, if you want consistency with an older repo:

```bat
REM Rename the current branch to master (-M = even if that name already exists)
git branch -M master
REM Upload master to GitHub and link it (-u), so a plain "git push" works next time
git push -u origin master
```

Check your current branch name first if unsure:

```bat
REM List local branches; * marks the one you are on
git branch
```

After step 9, run the checks in [Section 3](#3-verify-remote-linked-committed-and-pushed-correctly) above to confirm everything actually landed.

[⬆ Back to top](#table-of-contents)

---

## 5. Verification Commands — Use Before Every Commit/Push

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

[⬆ Back to top](#table-of-contents)

---

## 6. Day-to-Day Workflow (After Initial Setup)

Once `origin` and upstream tracking are set (Section 4), every change is the same routine. 🔴 = mandatory, 🟢 = check.

**Command Prompt** (`D:\...>`):

```bat
REM 🔴 1. Go to the project folder (cd /d also switches the drive)
cd /d D:\Projects\paimanaUAT_login
REM 🟢 2. Check what changed; make sure .env and node_modules are NOT listed
git status
REM 🔴 3. Stage everything that changed
git add .
REM 🔴 4. Save it as one commit with a message saying what changed
git commit -m "what changed"
REM 🔴 5. Upload to the linked GitHub branch (over HTTPS or SSH, whatever origin uses)
git push
REM 🟢 6. Check: "Your branch is up to date with 'origin/<branch>'"
git status
```

**PowerShell** (`PS D:\...>`):

```powershell
# 🔴 1. Go to the project folder (cd also switches the drive)
cd D:\Projects\paimanaUAT_login
# 🟢 2. Check what changed; make sure .env and node_modules are NOT listed
git status
# 🔴 3. Stage everything that changed
git add .
# 🔴 4. Save it as one commit with a message saying what changed
git commit -m "what changed"
# 🔴 5. Upload to the linked GitHub branch (over HTTPS or SSH, whatever origin uses)
git push
# 🟢 6. Check: "Your branch is up to date with 'origin/<branch>'"
git status
```

If `git push` times out or is refused: [How to push from now on](#how-to-push-from-now-on).

No `-u origin main` needed again: upstream is already remembered.

[⬆ Back to top](#table-of-contents)

---

## 7. Quick Reference — Command Purpose Table

Four parts, in the order you use them:

| Part | Covers |
|---|---|
| [7.1 Create files](#71-create-files-of-different-types) | Empty or starter files of any type: `.ts`, `.js`, `.java`, `.xml`, `.json`, `.md`, `.env`, `.gitignore`, `Jenkinsfile`, `.bat`, folders |
| [7.2 Branches and remotes](#72-branches-and-remotes) | Create, name, rename, switch, verify and count branches; link, check and change the GitHub URL |
| [7.3 Push a project](#73-push-a-project) | Stage, commit, everyday push, first push, sync with GitHub, push options (`-u`, `--force`, `--force-with-lease`, `--dry-run`, …), then push methods (HTTPS, SSH, GitHub CLI): which to use and how to switch |
| [7.4 Command options explained](#74-command-options-explained--u--m---force-) | What `-u`, `-m`, `-M`, `-d`, `--force`, `--soft`, `/d`, `-Force` and the other options in this file mean |

All commands are for **Command Prompt** (`D:\...>`). Lines starting with `REM` are comments and can be pasted as-is. PowerShell versions are given where the command differs.

### 7.1 Create files of different types

#### Which command creates which file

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

#### Create files step by step (Command Prompt)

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

#### Notepad adds `.txt` by mistake

Notepad's *Save as type: Text Documents* turns `Jenkinsfile` into `Jenkinsfile.txt` and `.env` into `.env.txt`, and Jenkins / dotenv then can't find them. Either create the file with `type nul >` first and then open it with `notepad`, or choose **Save as type: All files (\*.\*)** in Notepad.

```bat
REM Show files whose name starts with "Jenkinsfile" or ".env" (/a = include hidden)
dir /a Jenkinsfile* .env*
REM Remove the .txt that Notepad added
ren Jenkinsfile.txt Jenkinsfile
ren .env.txt .env
REM Check: the names must be exactly Jenkinsfile and .env, nothing after them
dir /a Jenkinsfile .env
```

#### Copy a file in the same folder

Make a duplicate under a new name, for example to start a new test from an existing one.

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
copy *.spec.ts backup\
REM Check both files are there
dir
```

PowerShell (`PS D:\...>`):

```powershell
# Duplicate in the same folder; -Force = overwrite if the new name exists
Copy-Item .\paimanaUAT.spec.ts .\paimanaUAT_copy.spec.ts -Force
```

| Task | Command Prompt | PowerShell |
|---|---|---|
| Copy, ask before overwriting | `copy a.ts b.ts` | `Copy-Item a.ts b.ts` (overwrites silently) |
| Copy, overwrite without asking | `copy /Y a.ts b.ts` | `Copy-Item a.ts b.ts -Force` |
| Copy a whole folder with sub-folders | `xcopy /E /I tests tests_backup` | `Copy-Item tests tests_backup -Recurse` |
| Rename instead of copy | `ren a.ts b.ts` | `Rename-Item a.ts b.ts` |

A copied test file runs as an extra test: Playwright picks up every `*.spec.ts`. Give the copy a test title of its own, or delete it when no longer needed (`del paimanaUAT_copy.spec.ts`).

#### File names with spaces

```bat
REM Quotes keep a name with spaces together as ONE file name
type nul > "Collections and Arrays.md"
REM Without quotes, cmd would create a file called "Collections" and fail on the rest
```

### 7.2 Branches and remotes

#### Branch commands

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
| Link the current branch to its GitHub branch (no push) | `git branch -u origin/<branch-name>` |
| Show each branch's linked GitHub branch and ahead/behind count | `git branch -vv` |
| List or count the branches on GitHub | see [Checking how many branches](#checking-how-many-branches-the-github-repo-has) |
| Delete a local branch (already merged) | `git branch -d <branch-name>` |
| Delete a local branch (even if not merged) | `git branch -D <branch-name>` |
| Delete a branch on GitHub | `git push origin --delete <branch-name>` |

`-m` vs `-M`: both rename. `-M` also overwrites a branch that already has the new name; `-m` refuses, which is safer.

#### Creating a new branch — create, switch, then push

A new branch exists only on your machine until it is pushed. Three steps every time:

```bat
REM Create branch feature-login from the current commit and switch to it
git checkout -b feature-login
REM List local branches; * marks the one you are on
git branch
REM Upload feature-login to GitHub and link it (-u), so a plain "git push" works next time
git push -u origin feature-login
```

`git branch <branch-name>` on its own creates the branch but leaves you on the current one — switch to it with `git checkout <branch-name>` (or `git switch <branch-name>`) when ready.

Branch names can't contain spaces — use hyphens (`feature-login`) or slashes (`feature/login`).

#### Switching between branches

```bat
REM Commit (or stash) your changes first: switching with uncommitted edits can be refused
git status
REM Switch to an existing local branch
git switch main
REM Switch to a branch that exists only on GitHub: Git creates the local copy and links it
git fetch origin
git switch QA_Testing
REM Go back to the branch you were on before
git switch -
REM Confirm where you are
git branch --show-current
```

#### Renaming master to main and pushing it as a new branch

**Situation:** `git init` named your local branch `master`, but you want to push it as `main`. `git push origin main` fails because no local branch called `main` exists yet:

```
error: src refspec main does not match any
```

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

#### Renaming a branch that is already on GitHub

`git branch -m` renames **only your local branch**. It keeps tracking the old GitHub branch, so a plain `git push` then fails with *"The upstream branch of your current branch does not match the name of your current branch"*. Finish the rename like this:

```bat
REM 1. See the branch names first (renaming a name that doesn't exist gives "fatal: no branch named ...")
git branch
REM 2. Rename the local branch: git branch -m <old name> <new name>
git branch -m master launchbrowser
REM 3. Create the new name on GitHub and link to it (-u); from now on plain "git push" works
git push -u origin launchbrowser
REM 4. Check: should show [origin/launchbrowser], not [origin/master]
git branch -vv
```

Optional: remove the old name from GitHub. First make the new branch the default (**GitHub → Settings → General → Default branch**), and update any CI workflow that lists the old name under `branches:`.

```bat
REM Delete the old branch on GitHub (your local branch is not affected)
git push origin --delete master
REM Refresh your list of GitHub branches so the deleted one disappears
git fetch --prune
```

| Want | Command |
|---|---|
| New name on GitHub too (recommended) | `git push -u origin <new-name>` |
| Keep pushing into the old GitHub branch | `git push origin HEAD:<old-name>` (type it every time) |
| Re-link without pushing (branch already on GitHub) | `git branch -u origin/<new-name>` |

#### Checking how many branches the GitHub repo has

`git branch` on its own lists **local** branches only — it says nothing about what's on GitHub. Use these instead:

| Command | What it shows |
|---|---|
| `git branch -r` | Remote branches as of your **last fetch** — each listed as `origin/<name>` |
| `git branch -a` | Local **and** remote branches together — local ones plain, remote ones prefixed `remotes/origin/` |
| `git ls-remote --heads origin` | Asks GitHub **right now** for every branch it has, one per line — no fetch needed, always current |
| `git ls-remote --heads origin \| find /c "refs/heads/"` | Same query, but prints just the **number** of branches (Windows CMD). In Git Bash use `\| wc -l` instead |

`git branch -r` can be stale — a branch deleted on GitHub still shows up until you refresh the list:

```bat
REM Refresh the remote-branch list and drop branches deleted on GitHub
git fetch --prune
REM List GitHub's branches as of the last fetch
git branch -r
```

`git ls-remote --heads origin` never has this problem because it talks to GitHub directly, so it's the one to trust when the exact number matters.

**Browser check:** open the repo on github.com — the count is shown next to the branch dropdown (e.g. **3 Branches**). Click it to see every branch, who last committed to it, and how far ahead/behind the default branch it is.

#### Remote commands

| When | Command |
|---|---|
| Check which GitHub URL is linked | `git remote -v` |
| Link to GitHub (first time) | `git remote add origin <url>` |
| Change the URL (another repo, or HTTPS ↔ SSH: [Switch](#switch-between-https-ssh-and-github-cli)) | `git remote set-url origin <new-url>` |
| Remove the link | `git remote remove origin` |
| Show details: URL, branches, what is ahead/behind | `git remote show origin` |

`git remote set-url origin <url>` = `git remote remove origin` + `git remote add origin <url>` in one step. A project linked to the wrong repo: [Section 8](#8-troubleshooting-fixing-a-hijacked-parent-remote).

#### Pointing a project at a different GitHub repository

Use `set-url` to change where `origin` points, without removing and re-adding it. First create the new, empty repository on GitHub ([Section 2](#2-creating-a-new-github-repository)).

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

### 7.3 Push a project

#### Before you push: stage, commit, check

| When | Command |
|---|---|
| See what changed (staged / unstaged / untracked) | `git status` |
| Stage all changes | `git add .` |
| Stage one specific file | `git add "filename.ext"` — e.g. `git add "playwright.config.ts"` |
| Stage multiple specific files | `git add "file1.ts" "file2.ts"` |
| Unstage a file (keep the change) | `git restore --staged "file.ts"` |
| Commit staged changes | `git commit -m "message"` |

More checks (`git diff`, `git log`, `git ls-files`, …): [Section 5](#5-verification-commands--use-before-every-commitpush).

#### Staging a single file — why quote the filename

Quotes matter whenever a filename has spaces or special characters — common in this project set (e.g. `"Coolections and Arrays"`). Without quotes, CMD treats each space-separated word as a *separate* argument and Git tries to stage files that don't exist.

```bat
REM Stage only this file for the next commit (quotes protect spaces in names)
git add "Jenkinsfile"
REM Stage only the Playwright config
git add "playwright.config.ts"
REM Stage one file deep in the source tree (forward slashes work on Windows too)
git add "src/main/java/com/paimana/pages/HomePage.java"
```

Quotes are optional for simple filenames with no spaces, but using them every time removes the guesswork.

#### Sync with GitHub (before pushing)

| When | Command |
|---|---|
| Download GitHub's commits without changing your files | `git fetch origin` |
| See commits GitHub has that you don't | `git log --oneline main..origin/main` |
| See commits you have that GitHub doesn't | `git log --oneline origin/main..main` |
| Merge GitHub's commits into your local branch | `git pull --no-rebase origin main` |
| Park uncommitted edits / bring them back | `git stash` / `git stash pop` |

#### Push commands and options

Every option used in this file, and the ones that are easy to mix up: [7.4 Command options explained](#74-command-options-explained--u--m---force-).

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

#### Push safety

| Command | Safe? | Use when |
|---|---|---|
| `git push` / `git push -u origin <branch>` | ✅ | Always the normal way |
| `git push --dry-run` | ✅ | Checking before a risky push |
| `git push --force-with-lease` | ⚠️ | Only after rewriting **your own** commits (e.g. `git commit --amend`) on a branch nobody else uses |
| `git push --force` | ⛔ | Almost never. Never on `main` / `master`, never to get past "fetch first" ([Section 13](#13-push-rejected--fetch-first)) |

#### Push methods: HTTPS, SSH and GitHub CLI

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

##### Where each part of the address comes from

| Part | Value here | Where to find it | Mandatory? |
|---|---|---|---|
| Owner | `ShivamPandit1213` | Your GitHub user name: top left of the repo page (`ShivamPandit1213 / Playwright_7Dec2026`) | 🔴 Mandatory |
| Repository | `Playwright_7Dec2026` | The repo name next to the owner | 🔴 Mandatory |
| `.git` at the end | `.git` | Added by GitHub in the HTTPS and SSH addresses | 🟢 Optional (Git works without it) |
| Address type | `https://github.com/...` or `git@github.com:...` | **Code** → **Local** → **HTTPS** or **SSH** tab → copy button | 🔴 Mandatory (pick one) |
| Branch | `launchbrowser` | On your PC: `git branch --show-current`. On GitHub: the branch dropdown (shows `master`, the default) or the **Branches** page | 🔴 Mandatory for the first push (`-u`) and for one-time pushes to a URL |
| Remote name | `origin` | The short name your project uses for the address: `git remote -v` | 🔴 Mandatory (Git creates it with `git remote add origin <url>`) |

Check what your project uses right now:

**Command Prompt** (`D:\...>`):

```bat
REM Show the address origin points to: https://... = HTTPS, git@github.com:... = SSH
git remote -v
REM Show the branch you are on (this is the branch that gets pushed)
git branch --show-current
REM Show which GitHub branch it is linked to, e.g. [origin/launchbrowser]
git branch -vv
```

**PowerShell** (`PS D:\...>`):

```powershell
# Show the address origin points to: https://... = HTTPS, git@github.com:... = SSH
git remote -v
# Show the branch you are on (this is the branch that gets pushed)
git branch --show-current
# Show which GitHub branch it is linked to, e.g. [origin/launchbrowser]
git branch -vv
```

##### When to use HTTPS

**Use it when:** you are on a new PC, on office or public Wi-Fi that blocks SSH (like the Wi-Fi where both SSH ports timed out), or you don't have an SSH key yet. It works on almost any network because it is the same connection websites use (port 443).

| What you need | Mandatory? |
|---|---|
| The HTTPS address (from **Code** → **HTTPS**) | 🔴 Mandatory |
| A GitHub sign-in. Git Credential Manager (installed with Git for Windows) opens the browser the first time and remembers you | 🔴 Mandatory |
| A Personal Access Token instead of the browser (GitHub → **Settings** → **Developer settings** → **Personal access tokens**). Your GitHub **password does not work** for Git | 🟢 Optional (only if the browser sign-in doesn't appear) |

**One-time push over HTTPS** (doesn't change your project's settings):

**Command Prompt** (`D:\...>`):

```bat
REM 🔴 Push the launchbrowser branch to this address, this time only.
REM origin keeps its old address; the first time a browser window asks you to sign in
git push https://github.com/ShivamPandit1213/Playwright_7Dec2026.git launchbrowser
```

**PowerShell** (`PS D:\...>`):

```powershell
# 🔴 Push the launchbrowser branch to this address, this time only.
# origin keeps its old address; the first time a browser window asks you to sign in
git push https://github.com/ShivamPandit1213/Playwright_7Dec2026.git launchbrowser
```

**Always use HTTPS** (change the project's address permanently): see [SSH → HTTPS](#ssh--https).

##### When to use SSH

**Use it when:** you push often from your own PC, SSH isn't blocked on the network, and you don't want sign-in prompts. Needs an SSH key once; after that there is nothing to type. Some networks block port 22, port 443 or both: see [Difference between SSH port 22 and port 443](#difference-between-ssh-port-22-and-port-443).

| What you need | Mandatory? |
|---|---|
| The SSH address (from **Code** → **SSH**) | 🔴 Mandatory |
| An SSH key on your PC: `id_ed25519` (private) and `id_ed25519.pub` (public) in `%USERPROFILE%\.ssh` (Command Prompt) = `$HOME\.ssh` (PowerShell) | 🔴 Mandatory |
| The `.pub` key added on GitHub: **Settings** → **SSH and GPG keys** → **New SSH key** | 🔴 Mandatory |
| `%USERPROFILE%\.ssh\config` (Command Prompt) = `$HOME\.ssh\config` (PowerShell) that sends SSH over port 443 | 🟢 Optional (only if port 22 is blocked on your network) |

No key yet? [Create an SSH key and add it to GitHub](#create-an-ssh-key-and-add-it-to-github-once-per-pc) first.

**Always use SSH** (change the project's address permanently): see [HTTPS → SSH](#https--ssh).

###### Create an SSH key and add it to GitHub (once per PC)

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

Never share or upload `id_ed25519` (the file without `.pub`): it is your private key.

###### Difference between SSH port 22 and port 443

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

**Command Prompt** (`D:\...>`):

```bat
REM Test port 22 (ignores the port-443 block in .ssh\config for this test only)
ssh -T -o HostName=github.com -o Port=22 git@github.com
REM Test port 443 (GitHub's backup address)
ssh -T -p 443 git@ssh.github.com
REM "Hi ShivamPandit1213! You've successfully authenticated" = that port works on this network
REM "Connection timed out" / "Connection reset" = that port is blocked here
```

**PowerShell** (`PS D:\...>`):

```powershell
# Test port 22 (ignores the port-443 block in .ssh\config for this test only)
ssh -T -o HostName=github.com -o Port=22 git@github.com
# Test port 443 (GitHub's backup address)
ssh -T -p 443 git@ssh.github.com
# "Hi ShivamPandit1213! You've successfully authenticated" = that port works on this network
# "Connection timed out" / "Connection reset" = that port is blocked here
```

**One push over a chosen port, without editing the config** (🟢 Optional):

**Command Prompt** (`D:\...>`):

```bat
REM Push over port 22 this time only
git -c core.sshCommand="ssh -o HostName=github.com -o Port=22" push
REM Push over port 443 this time only
git -c core.sshCommand="ssh -o HostName=ssh.github.com -o Port=443" push
```

**PowerShell** (`PS D:\...>`):

```powershell
# Push over port 22 this time only
git -c core.sshCommand="ssh -o HostName=github.com -o Port=22" push
# Push over port 443 this time only
git -c core.sshCommand="ssh -o HostName=ssh.github.com -o Port=443" push
```

**Choose the port with `.ssh\config`** (🟢 Optional: only needed for port 443). The file is `%USERPROFILE%\.ssh\config` in Command Prompt and `$HOME\.ssh\config` in PowerShell:

**Command Prompt** (`D:\...>`):

```bat
REM Open the SSH config in Notepad
notepad %USERPROFILE%\.ssh\config
```

**PowerShell** (`PS D:\...>`):

```powershell
# Open the SSH config in Notepad
notepad $HOME\.ssh\config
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

###### From commit to push over SSH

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

The same steps as commands, for Command Prompt and PowerShell: [6. Day-to-Day Workflow](#6-day-to-day-workflow-after-initial-setup).

###### Checks when an SSH push fails

Run them top to bottom; the first one without the good answer is the problem.

| # | Step | Command (same in Command Prompt and PowerShell unless two are shown) | Good answer | If not |
|---|---|---|---|---|
| 1 | Is the remote SSH? | `git remote -v` | `git@github.com:...` | `git remote set-url origin git@github.com:ShivamPandit1213/Playwright_7Dec2026.git` |
| 2 | Is the config file allowed? | Command Prompt: `icacls "%USERPROFILE%\.ssh\config"`<br>PowerShell: `icacls "$HOME\.ssh\config"` | Only `SHIVAM\shiva:(F)` (SYSTEM / Administrators also OK) | [Issue 13](#issue-13-bad-owner-or-permissions-on-sshconfig) |
| 3 | Does SSH reach GitHub (current config)? | `ssh -T git@github.com` | `Hi ShivamPandit1213! You've successfully authenticated…` | Steps 4 and 5 |
| 4 | Test port 22 | `ssh -T -o HostName=github.com -o Port=22 git@github.com` | Same "Hi …" message | Port 22 blocked on this network |
| 5 | Test port 443 | `ssh -T -p 443 git@ssh.github.com` | Same "Hi …" message | Port 443 SSH blocked on this network |

Whichever port test answers "Hi …" is the one to use on that network (turn the port-443 block in `.ssh\config` off or on to match). If neither works, push over HTTPS, which uses the normal website connection:

**Command Prompt** (`D:\...>`):

```bat
REM 🔴 One push over HTTPS (browser sign-in the first time)
git push https://github.com/ShivamPandit1213/Playwright_7Dec2026.git launchbrowser
```

**PowerShell** (`PS D:\...>`):

```powershell
# 🔴 One push over HTTPS (browser sign-in the first time)
git push https://github.com/ShivamPandit1213/Playwright_7Dec2026.git launchbrowser
```

##### When to use GitHub CLI

**Use it when:** you want to get the repository onto a new PC in one step, sign in from the terminal, or work with pull requests (for example the **Compare & pull request** banner on GitHub) without opening the browser. It doesn't push by itself: after cloning, you still run `git push`.

| What you need | Mandatory? |
|---|---|
| GitHub CLI installed (`gh --version` prints a version) | 🔴 Mandatory |
| Signed in: `gh auth login` (choose **GitHub.com**, then **HTTPS** or **SSH**, then **Login with a web browser**) | 🔴 Mandatory |
| The `owner/repo` name (from **Code** → **GitHub CLI**) | 🔴 Mandatory for `gh repo clone` |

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
git push
REM 🟢 Open a pull request for the current branch (asks for title and target branch)
gh pr create
```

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

##### Switch between HTTPS, SSH and GitHub CLI

Your project uses **one** address at a time, stored under the name `origin`. Switching only changes that address: your files, commits and branch stay the same. GitHub CLI isn't an address. It sets which of the two (HTTPS or SSH) `gh` uses and can sign Git in for HTTPS.

**Which one to switch to:**

| Situation | Switch to | Why |
|---|---|---|
| `ssh -T git@github.com` and `ssh -T -p 443 git@ssh.github.com` both time out | HTTPS | SSH blocked on both ports; HTTPS uses the normal website connection |
| You want no sign-in prompts and SSH works on the network | SSH | The key logs you in; nothing to type |
| Port 22 blocked, but `ssh -T -p 443 git@ssh.github.com` answers "Hi …" | SSH over port 443 | Turn on the port-443 block in `.ssh\config` (see [When to use SSH](#when-to-use-ssh)) |
| You use `gh` and want it (and HTTPS pushes) to use your `gh` sign-in | GitHub CLI settings | `gh` clones with the protocol you choose and can sign Git in |

**Step 0 (🟢 Optional, recommended): see what you use now** with `git remote -v`: `https://...` = HTTPS, `git@github.com:...` = SSH ([more checks](#where-each-part-of-the-address-comes-from)).

###### SSH → HTTPS

| What you need | Mandatory? |
|---|---|
| The HTTPS address (**Code** → **Local** → **HTTPS**) | 🔴 Mandatory |
| A GitHub sign-in in the browser the first time (or a Personal Access Token) | 🔴 Mandatory |

**Command Prompt** (`D:\...>`):

```bat
REM 🔴 1. Point origin at the HTTPS address
git remote set-url origin https://github.com/ShivamPandit1213/Playwright_7Dec2026.git
REM 🟢 2. Check: both lines start with https://
git remote -v
REM 🔴 3. Push; a browser sign-in window appears the first time only
git push
```

**PowerShell** (`PS D:\...>`):

```powershell
# 🔴 1. Point origin at the HTTPS address
git remote set-url origin https://github.com/ShivamPandit1213/Playwright_7Dec2026.git
# 🟢 2. Check: both lines start with https://
git remote -v
# 🔴 3. Push; a browser sign-in window appears the first time only
git push
```

`Everything up-to-date` also counts as success: Git reached GitHub and had nothing new to send.

###### HTTPS → SSH

| What you need | Mandatory? |
|---|---|
| The SSH address (**Code** → **Local** → **SSH**) | 🔴 Mandatory |
| An SSH key on this PC, with the `.pub` key added on GitHub (once per PC: [Create an SSH key](#create-an-ssh-key-and-add-it-to-github-once-per-pc)) | 🔴 Mandatory |
| SSH not blocked on this network (test in step 1) | 🔴 Mandatory |

**Command Prompt** (`D:\...>`):

```bat
REM 🔴 1. Test SSH first: "Hi ShivamPandit1213!..." = works. Timed out = stay on HTTPS
ssh -T git@github.com
REM 🟢    If that timed out, test port 443 too
ssh -T -p 443 git@ssh.github.com
REM 🔴 2. Point origin at the SSH address
git remote set-url origin git@github.com:ShivamPandit1213/Playwright_7Dec2026.git
REM 🟢 3. Check: both lines start with git@github.com:
git remote -v
REM 🔴 4. Push as usual
git push
```

**PowerShell** (`PS D:\...>`):

```powershell
# 🔴 1. Test SSH first: "Hi ShivamPandit1213!..." = works. Timed out = stay on HTTPS
ssh -T git@github.com
# 🟢    If that timed out, test port 443 too
ssh -T -p 443 git@ssh.github.com
# 🔴 2. Point origin at the SSH address
git remote set-url origin git@github.com:ShivamPandit1213/Playwright_7Dec2026.git
# 🟢 3. Check: both lines start with git@github.com:
git remote -v
# 🔴 4. Push as usual
git push
```

Test SSH **before** step 2. Otherwise `git push` just hangs and times out on a network that blocks SSH.

###### GitHub CLI: choose HTTPS or SSH

GitHub CLI doesn't change `origin` in a project you already have (use SSH → HTTPS or HTTPS → SSH above for that). It decides which address `gh repo clone` writes into **new** clones, and it can act as Git's sign-in for HTTPS.

🔴 Mandatory first: GitHub CLI installed and `gh auth login` done ([When to use GitHub CLI](#when-to-use-github-cli)).

**Command Prompt** (`D:\...>`):

```bat
REM 🟢 Make gh use HTTPS for new clones (write "ssh" instead of "https" for SSH)
gh config set git_protocol https
REM 🟢 Let git use your gh sign-in for HTTPS pushes (no separate browser sign-in)
gh auth setup-git
REM 🟢 Check the account and protocol gh uses
gh auth status
```

**PowerShell** (`PS D:\...>`):

```powershell
# 🟢 Make gh use HTTPS for new clones (write "ssh" instead of "https" for SSH)
gh config set git_protocol https
# 🟢 Let git use your gh sign-in for HTTPS pushes (no separate browser sign-in)
gh auth setup-git
# 🟢 Check the account and protocol gh uses
gh auth status
```

###### Switch summary

| From → To | Command (same in Command Prompt and PowerShell) | Mandatory first |
|---|---|---|
| SSH → HTTPS | `git remote set-url origin https://github.com/ShivamPandit1213/Playwright_7Dec2026.git` | Nothing (browser sign-in on the first push) |
| HTTPS → SSH | `git remote set-url origin git@github.com:ShivamPandit1213/Playwright_7Dec2026.git` | SSH key on GitHub; `ssh -T git@github.com` answers "Hi …" |
| SSH port 22 → port 443 | Turn on the port-443 block in `.ssh\config` | `ssh -T -p 443 git@ssh.github.com` answers "Hi …" |
| One push only, without switching | `git push https://github.com/ShivamPandit1213/Playwright_7Dec2026.git launchbrowser` | Nothing |
| `gh` clones → HTTPS / SSH | `gh config set git_protocol https` / `gh config set git_protocol ssh` | `gh auth login` |

##### How to push from now on

1. 🔴 **First try a plain push.** It uses whatever `origin` is set to (HTTPS or SSH) and, for SSH, your `.ssh\config`:

   **Command Prompt** (`D:\...>`):

   ```bat
   REM Push the current branch to its linked GitHub branch
   git push
   ```

   **PowerShell** (`PS D:\...>`):

   ```powershell
   # Push the current branch to its linked GitHub branch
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

   **Command Prompt** (`D:\...>`):

   ```bat
   REM Should say "Your branch is up to date with 'origin/launchbrowser'"
   git status
   ```

   **PowerShell** (`PS D:\...>`):

   ```powershell
   # Should say "Your branch is up to date with 'origin/launchbrowser'"
   git status
   ```

   On GitHub: **Branches** page → `launchbrowser` shows "Updated just now".

### 7.4 Command options explained (`-u`, `-m`, `--force`, …)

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

#### Easily confused options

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

#### Git options used in this file

| Command | Option | Example command | What the option means in this example |
|---|---|---|---|
| `git push` | `-u` | `git push -u origin launchbrowser` | `-u` = set upstream, `origin` = your GitHub repository, `launchbrowser` = the branch<br>**Result:** pushes `launchbrowser` and links it to GitHub's `launchbrowser`; next time plain `git push` is enough |
| | `--force` | `git push --force origin main` | `--force` = overwrite<br>**Result:** ⛔ GitHub's `main` becomes a copy of yours; commits only on GitHub are deleted |
| | `--force-with-lease` | `git push --force-with-lease` | `--force-with-lease` = overwrite only if safe<br>**Result:** ⚠️ overwrites the linked GitHub branch only if nobody pushed to it since your last fetch |
| | `--dry-run` | `git push --dry-run` | `--dry-run` = **rehearsal**<br>**Result:** shows which commits would go to which branch; uploads nothing |
| | `-v` | `git push -v` | `-v` = **verbose**<br>**Result:** prints the address and every step of the push, to see where it fails |
| | `--all` | `git push --all origin` | `--all` = **every branch**<br>**Result:** pushes all local branches to GitHub at once, not just the current one |
| | `--tags` | `git push --tags` | `--tags` = **version labels**<br>**Result:** pushes your tags (such as `v1.0`) to GitHub |
| | `--delete` | `git push origin --delete master` | `--delete` = **remove on GitHub**<br>`master` = the GitHub branch<br>**Result:** deletes `master` on GitHub; your local branches are not touched |
| | `HEAD:master` | `git push origin HEAD:master` | `HEAD` = your current commit<br>`:master` = into GitHub's `master`<br>**Result:** pushes your current branch into GitHub's `master`, even though your branch has another name |
| `git commit` | `-m` | `git commit -m "Add projectinfo.html"` | `-m` = **message**<br>**Result:** saves the staged changes as a commit called "Add projectinfo.html" |
| | `--amend` | `git commit --amend -m "Better message"` | `--amend` = **replace the last commit**<br>**Result:** the last commit is replaced by one with the message "Better message" (plus any newly staged changes). Only before pushing |
| `git add` | `.` | `git add .` | `.` = **this folder** and everything in it<br>**Result:** stages every new, changed and deleted file in this folder and its sub-folders |
| `git branch` | `-m` | `git branch -m master launchbrowser` | `-m` = rename, `master` = old name, `launchbrowser` = new name<br>**Result:** renames your local branch; GitHub's branch keeps its old name until you push the new one |
| | `-d` | `git branch -d feature-login` | `-d` = delete (safe)<br>**Result:** deletes the local `feature-login` only if its work is merged |
| | `-u` | `git branch -u origin/launchbrowser` | `-u` = set upstream, `origin/launchbrowser` = GitHub's branch<br>**Result:** links the current branch to it, without pushing |
| | `-a` | `git branch -a` | `-a` = **all**<br>**Result:** lists your local branches and GitHub's (`remotes/origin/...`) together |
| | `-vv` | `git branch -vv` | `-vv` = extra verbose<br>**Result:** each branch's last commit and linked GitHub branch; `ahead 1` = one commit waiting to be pushed |
| | `--show-current` | `git branch --show-current` | `--show-current` = only the current branch<br>**Result:** prints just its name, e.g. `launchbrowser` |
| `git switch` | `-c` | `git switch -c feature-login` | `-c` = create, `feature-login` = new branch<br>**Result:** creates `feature-login` and switches to it |
| | `-` | `git switch -` | `-` = **previous branch**<br>**Result:** switches back to the branch you were on just before |
| `git checkout` | `-b` | `git checkout -b feature-login` | `-b` = new branch<br>**Result:** same as `git switch -c feature-login` |
| | `-- .` | `git checkout -- .` | `--` = what follows are files, `.` = this folder<br>**Result:** ⛔ throws away all uncommitted changes; files go back to the last commit |
| `git status` | `-sb` | `git status -sb` | `-s` = short, `-b` = branch<br>**Result:** `## launchbrowser...origin/launchbrowser` on the first line, then one short line per changed file |
| | `--short` | `git status --short` | `--short` = one line per file<br>**Result:** `??` = new file, `M` = modified, `A` = staged new file; nothing printed = nothing to commit |
| `git log` | `--oneline` | `git log --oneline` | `--oneline` = one line per commit<br>**Result:** short hash + message, e.g. `2089734 update multiple files…` |
| | `-3` | `git log --oneline -3` | `-3` = only **3** commits<br>**Result:** shows the last 3 commits, newest first |
| | `main..origin/main` | `git log --oneline main..origin/main` | `A..B` = commits in B that are not in A<br>**Result:** commits that GitHub's `main` has and your `main` doesn't (what a pull would bring) |
| `git pull` | `--no-rebase` | `git pull --no-rebase origin main` | `--no-rebase` = merge, `origin main` = GitHub's `main`<br>**Result:** downloads GitHub's `main` and joins it with yours in one merge commit |
| | `-X ignore-space-at-eol` | `git pull --no-rebase -X ignore-space-at-eol origin main` | `-X` = a merge setting, `ignore-space-at-eol` = ignore line endings<br>**Result:** merges while ignoring CRLF/LF differences, so only real changes conflict |
| `git fetch` | `--prune` | `git fetch --prune` | `--prune` = **clean up**<br>**Result:** downloads GitHub's branch list and removes branches deleted on GitHub from `git branch -r` |
| `git remote` | `-v` | `git remote -v` | `-v` = verbose<br>**Result:** shows `origin`'s address for fetch and push, e.g. `https://github.com/ShivamPandit1213/Playwright_7Dec2026.git` |
| `git rm` | `-r --cached` | `git rm -r --cached node_modules` | `-r` = **whole folder**, `--cached` = tracking only<br>**Result:** `node_modules` leaves Git (and GitHub after the next push) but stays on your PC |
| `git restore` | `--staged` | `git restore --staged app.ts` | `--staged` = staging area<br>**Result:** unstages `app.ts`; your edits stay |
| `git reset` | `--soft HEAD~1` | `git reset --soft HEAD~1` | `--soft` = keep changes, `HEAD~1` = one commit back<br>**Result:** undoes the last commit; its changes stay staged |
| | `--hard` | `git reset --hard 4523a37` | `--hard` = reset files too, `4523a37` = target commit<br>**Result:** ⛔ branch and files go back to `4523a37`; everything after is deleted |
| `git merge` | `--abort` | `git merge --abort` | `--abort` = **cancel**<br>**Result:** cancels the half-finished merge/pull; every file goes back to before the pull |
| `git rebase` | `--abort` | `git rebase --abort` | `--abort` = cancel<br>**Result:** your branch goes back to how it was before the rebase |
| | `--continue` | `git rebase --continue` | `--continue` = **go on**<br>**Result:** after fixing and `git add`-ing a conflicted file, continues with the next commit |
| `git diff` | `--name-only --diff-filter=U` | `git diff --name-only --diff-filter=U` | `--name-only` = only file names, `--diff-filter=U` = only **unmerged** files<br>**Result:** lists the files still in conflict |
| `git grep` | `-n` | `git grep -n "<<<<<<<"` | `-n` = **line numbers**, `"<<<<<<<"` = the text<br>**Result:** finds leftover conflict markers in tracked files, with file and line number |
| `git show` | `--stat` | `git show --stat origin/main` | `--stat` = **file summary**, `origin/main` = GitHub's latest `main` commit<br>**Result:** lists the files that commit changed and how many lines |
| `git ls-remote` | `--heads` | `git ls-remote --heads origin` | `--heads` = **branches only** (no tags), `origin` = your GitHub repository<br>**Result:** asks GitHub right now which branches it has |
| `git rev-parse` | `--show-toplevel` | `git rev-parse --show-toplevel` | `--show-toplevel` = the **root folder**<br>**Result:** prints the repository's root, e.g. `D:/Projects/paimanaUAT_launchBrowsers`; a parent folder = wrong repo |
| `git config` | `--global` | `git config --global core.autocrlf true` | `--global` = **every repository** on this PC, `core.autocrlf true` = convert line endings automatically<br>**Result:** stops the "LF will be replaced by CRLF" warnings everywhere |
| `git init` | `-b main` | `git init -b main` | `-b main` = first **branch** name<br>**Result:** creates a new repository whose first branch is `main` instead of `master` |
| `git` | `-c` | `git -c core.sshCommand="ssh -o HostName=github.com -o Port=22" push` | `-c` = setting for this one command, `HostName=github.com -o Port=22` = server and port<br>**Result:** this one push goes over port 22, ignoring the port-443 block in `.ssh\config` |

#### SSH options

| Command | Option | Example command | What the option means in this example |
|---|---|---|---|
| `ssh` | `-T` | `ssh -T git@github.com` | `-T` = **no terminal** (test only), `git@github.com` = GitHub's SSH user and server<br>**Result:** GitHub replies `Hi ShivamPandit1213! You've successfully authenticated` and closes |
| | `-p` | `ssh -T -p 443 git@ssh.github.com` | `-p 443` = **port** 443, `ssh.github.com` = GitHub's backup SSH server<br>**Result:** tests the login over port 443 |
| | `-o` | `ssh -T -o HostName=github.com -o Port=22 git@github.com` | `-o` = **one setting**, `HostName=github.com` = server, `Port=22` = port<br>**Result:** tests port 22, overriding `.ssh\config` for this test only |
| `ssh-keygen` | `-t` | `ssh-keygen -t ed25519` | `-t` = key **type**, `ed25519` = modern type GitHub recommends<br>**Result:** creates an ed25519 key pair |
| | `-C` | `-C "your-github-email@example.com"` | `-C` = **comment** (label)<br>**Result:** your e-mail is stored in the key, so you recognise it on GitHub |
| | `-f` | `-f "%USERPROFILE%\.ssh\id_ed25519"` | `-f` = **file**<br>**Result:** saves the private key as `id_ed25519` and the public key as `id_ed25519.pub` in your `.ssh` folder |
| | `-N` | `-N ""` (PowerShell 5.1: `-N '""'`) | `-N` = new **passphrase**, `""` = empty<br>**Result:** no passphrase, so `git push` never asks for one |

#### Command Prompt options (`/`) vs PowerShell options (`-`)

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

#### Playwright options (`npx playwright test`)

| Option | Example command | What the option means in this example |
|---|---|---|
| `--headed` | `npx playwright test --headed` | `--headed` = **show** the browser<br>**Result:** runs all tests with visible browser windows (default: hidden) |
| `--project` | `npx playwright test --project=chromium` | `--project=chromium` = only the `chromium` project in `playwright.config.ts`<br>**Result:** runs the tests in Chromium only |
| `--workers` | `npx playwright test --workers=1` | `--workers=1` = **1** test at a time<br>**Result:** only one browser open at once (slow PC, Jenkins) |
| `--timeout` | `npx playwright test --timeout=90000` | `--timeout=90000` = 90000 ms = **90 seconds** per test<br>**Result:** each test gets 90 s instead of the limit in `playwright.config.ts` |
| `--reporter` | `npx playwright test --reporter=list` | `--reporter=list` = **list** output<br>**Result:** prints each test with ✓ or ✘ as it finishes |

[⬆ Back to top](#table-of-contents)

---

## 8. Troubleshooting: Fixing a Hijacked Parent Remote

**Symptom:** you run `git push` inside a project subfolder, but GitHub shows files from *other* projects too — or a `git status` inside your project shows paths prefixed with `../`.

**Cause:** the subfolder never had its own `.git`. Git walked up the directory tree and found a `.git` in a *parent* folder instead, so every command has actually been operating on the parent repo — which may contain many unrelated projects.

**Check first — is this your problem?**

```bat
REM Go into the project folder; git works on the repo it finds from here
cd <project-folder>
REM Print the repo's root folder: must be THIS project, not a parent
git rev-parse --show-toplevel
```

If this prints the *parent* folder's path instead of your project's own path, you've found the cause.

**Fix — clean the parent, then give the project its own repo:**

```bat
REM Go into the PARENT folder that owns the unwanted .git
cd <parent-folder>
REM Show which GitHub URL origin points to (fetch and push); empty = not linked
git remote -v
REM Unlink the GitHub URL (local commits are untouched)
git remote remove origin
```

`git remote -v` after removal should print **nothing** — confirms it's cleared. Then set up the project folder properly using [Section 4](#4-full-setup--every-new-project-step-by-step) above.

[⬆ Back to top](#table-of-contents)

---

## 9. Undoing / Reverting Commits and Pushes

### Remove specific files/folders from tracking without deleting them locally

Use this when a commit accidentally included the wrong folder (e.g. a sibling project nested inside) — the most common cause of the "wrong content" problem in this doc.

```bat
REM Stop tracking this folder/file in Git (the files stay on disk)
git rm -r --cached <folder-or-file>
REM Save the staged changes as one commit with this message
git commit -m "Remove folder from tracking"
REM Upload your new commits to the linked GitHub branch
git push
```

### Safest — revert the last commit with a new commit

Keeps history intact. Safe even if others have already pulled the bad commit.

```bat
REM Create a NEW commit that undoes the last one (history kept, safe)
git revert HEAD
REM Upload your new commits to the linked GitHub branch
git push
```

### Rewrite history — reset to an earlier commit, then force-push

Only do this if certain no one else has pulled the bad commits. This overwrites GitHub's history.

```bat
REM Show commit history, one line per commit, newest first
git log --oneline
REM DANGER: move back to that commit and throw away everything after it
git reset --hard <commit-hash-to-go-back-to>
REM DANGER: overwrite GitHub's history with yours (only if nobody else pulled it)
git push --force
```

### Undo the last local commit before it's pushed

Uncommits but keeps changes staged, ready to recommit correctly.

```bat
REM Undo the last local commit; its changes stay staged
git reset --soft HEAD~1
```

### Discard all local uncommitted changes

```bat
REM DANGER: discard ALL uncommitted changes in this folder
git checkout -- .
```

[⬆ Back to top](#table-of-contents)

---

## 10. Deleting a GitHub Repository

Use when a repo was created by mistake or ended up with the wrong content (e.g. it inherited files from a parent folder's `.git`).

1. Open the repo on GitHub → **Settings** (top nav)
2. Scroll to the bottom → **Danger Zone**
3. Click **Delete this repository**
4. Type the full name to confirm: `owner/repo-name`
5. Click **I understand the consequences, delete this repository**

There is no undo. Only delete a repo you're certain you want gone — if in doubt, make it private instead.

[⬆ Back to top](#table-of-contents)

---

## 11. Recovery Path — Repo Has Wrong Content Baked Into History

If a repo's commit history already contains the wrong files (rather than just the working directory), delete-and-recreate is simpler than surgical fixes.

| Step | Command / Action |
|---|---|
| 1 | Delete the repo on GitHub (Settings → Danger Zone) |
| 2 | Create a new empty repo, same name, no README/gitignore/license |
| 3–11 | Run [Section 4](#4-full-setup--every-new-project-step-by-step) steps 1–9 in the project folder |

[⬆ Back to top](#table-of-contents)

---

## 12. Isolating One Project from a Shared Parent Folder

Use this when the parent folder (e.g. `JavaSelenium`) has an old `.git` that all subfolders have been inheriting from, and you want **only one specific subfolder** — such as `PAIMANA_PlaywrightMavenJavaSelenium` — to have its own clean, independent repo.

**Symptom:** `git status` inside the parent folder lists dozens of unrelated project folders, and `git rev-parse --show-toplevel` from inside your target subfolder prints the *parent's* path instead of its own.

### Step 1 — Remove everything else from the parent repo first

Before touching your target project, stop the parent repo from tracking every other folder in it. This step actually involves **three different fixes layered together** — each solves a different part of the problem, and skipping any one of them leaves the mess half-solved.

| Option | What it undoes | What it leaves behind | Use when |
|---|---|---|---|
| **Unstage** — `git restore --staged <folder>` | Removes files from the "about to commit" list | Files are still **tracked** — Git still watches them and will offer to re-stage them next time something changes | A folder shows under "Changes to be committed" and you don't want it committed |
| **Remove** — `git rm -r --cached <folder>` | Stops Git from tracking the folder entirely | Files stay safely on disk, but move into the "untracked" list in `git status` | You want Git to stop watching a folder for good, without deleting anything |
| **Ignore** — add to `.gitignore` | Stops untracked folders from ever reappearing in `git status` | Nothing — this is the permanent fix | You never want this folder tracked again, by accident or otherwise |

None of the three alone is sufficient here — **use all three, in this order**:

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

```bat
REM Show which GitHub URL origin points to (fetch and push); empty = not linked
git remote -v
```

Should print nothing. If it shows a URL, remove it:

```bat
REM Unlink the GitHub URL (local commits are untouched)
git remote remove origin
```

Commit the cleanup:

```bat
REM Stage the updated .gitignore
git add .gitignore
REM Save the staged changes as one commit with this message
git commit -m "Ignore unrelated project folders, keep only PAIMANA_PlaywrightMavenJavaSelenium"
```

The parent repo itself is not being deleted here — just cleared of everything except optionally your target project, or left entirely unused going forward.

**Confirm the cleanup worked:**

```bat
REM Show staged, unstaged and untracked files (paths must not start with ../)
git status
```

Should now show only `.gitignore` and your target folder — nothing else.

### Step 2 — Give the target project its own independent repo

```bat
REM Go into the project folder; git works on the repo it finds from here
cd C:\Users\shiva\OneDrive\JavaSelenium\PAIMANA_PlaywrightMavenJavaSelenium
REM Check this folder has its own hidden .git folder ("File Not Found" = no repo here yet)
dir /a:h .git
```

If this says **File Not Found**, the folder has no repo of its own yet — proceed.

```bat
REM Create a new, empty Git repository (.git) in THIS folder
git init
REM Check this folder has its own hidden .git folder ("File Not Found" = no repo here yet)
dir /a:h .git
REM Print the repo's root folder: must be THIS project, not a parent
git rev-parse --show-toplevel
```

`git rev-parse` must now print **this project's own path**, not the parent's. This is the check that confirms isolation actually worked.

### Step 3 — Stage, verify, and commit only this project

```bat
REM Stage every new and changed file in this folder
git add .
REM Show staged, unstaged and untracked files (paths must not start with ../)
git status
```

Every path listed must start with `src/`, `suites/`, `pom.xml`, etc. — **no `../`** prefix anywhere. If `../` appears, `git init` did not run in the right folder — go back to Step 2.

```bat
REM Save the staged changes as one commit with this message
git commit -m "Initial commit: PAIMANA Playwright Java Maven project"
```

### Step 4 — Delete the old GitHub repo and create a fresh one

The existing `PAIMANA_PlaywrightMavenJavaSelenium` repo on GitHub has the wrong content baked into its history — delete and recreate rather than trying to fix it in place.

1. github.com → open the repo → **Settings** → **Danger Zone** → **Delete this repository** → type the name to confirm
2. **New repository** → same name → Private → no README/gitignore/license

### Step 5 — Link and push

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

### Step 6 — Verify

```bat
REM Show commit history, one line per commit, newest first
git log --oneline
REM Show staged, unstaged and untracked files (paths must not start with ../)
git status
```

`git status` should say `Your branch is up to date with 'origin/master'`. Refresh the GitHub page — the file list should show **only** `src`, `suites`, `pom.xml`, `README.md`, `.classpath`, `.project`, `.settings`, `.gitignore`.

### Summary table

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

### Avoiding this problem for every future project

Unstage / Remove / Ignore are **repair tools** — used once, to fix a mistake that already happened. They are not meant to be an ongoing workflow. `.gitignore` in the parent folder has no effect on a subfolder that already has its own `.git` — Git stops looking at parent folders the moment it finds one in the current directory.

**The rule that prevents needing this section again:** the moment a new project folder is created, before writing any code:

```bat
REM Go into the project folder; git works on the repo it finds from here
cd <new-project-folder>
REM Create a new, empty Git repository (.git) in THIS folder
git init
REM Print the repo's root folder: must be THIS project, not a parent
git rev-parse --show-toplevel
```

If that last command prints the new folder's own path (not the parent's), the project is fully isolated — Unstage, Remove, and Ignore will never be needed for it again.

[⬆ Back to top](#table-of-contents)

---

## 13. Push Rejected — "fetch first"

**Symptom:** `git push` fails with:

```
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to 'https://github.com/...'
hint: Updates were rejected because the remote contains work that you do not
hint: have locally.
```

**Cause:** the branch on GitHub has a commit your local repo doesn't have. It got there without you — a README added or a file edited on the github.com website, a branch or pull request merged in the browser, or a push from another machine. Git refuses the push because accepting it would erase that commit. This is a safety feature, not a problem with your project.

**Why `git status` still said "up to date with 'origin/main'":** that line compares your branch to your *last-fetched snapshot* of GitHub, not to GitHub itself. The snapshot only refreshes when you run `git fetch` or `git pull` — the same staleness problem as `git branch -r` in [Section 7](#checking-how-many-branches-the-github-repo-has).

**Check first — is this your problem?**

```bat
REM Ask GitHub right now which branches exist and which commit each is on
git ls-remote --heads origin
REM Show the commit your local snapshot THINKS GitHub's main is on
git log --oneline -1 origin/main
```

The first shows the commit GitHub's `main` is *actually* on; the second shows the commit your local snapshot *thinks* it's on. If the two hashes differ, this is the cause.

Real example from `paimana_1point1`: `ls-remote` showed `main` at `4523a37`, local `origin/main` was at `b080ba4`, and `4523a37` appeared nowhere in `git log` — a commit existed on GitHub that had never been downloaded.

### Fix — download the missing commit, merge it into yours, then push

Lines starting with `REM` are comments: Command Prompt ignores them, so the whole block can be pasted as-is.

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

```bat
REM Print the file's content in the window to check it
type README.md
```

Then finish the merge — same in all three cases:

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

Other kinds of conflict — a file deleted on one side, binary files, line endings, several files at once, rebase, branch merges, GitHub pull requests — are in [Section 14](#14-merge-conflicts--other-scenarios-and-how-to-fix-each).

**Never use `git push --force` to get past this error.** It would delete the GitHub commit from the branch — and you don't know what that commit was until step 2 shows you.

**The one-line rule:** `push` is only allowed when your branch already contains every commit the remote has. `fetch` downloads the missing commit, `pull` adds it to your branch, and then `push` goes through.

### Summary table

| Step | Command | Purpose |
|---|---|---|
| 1 | `git ls-remote --heads origin` vs `git log --oneline -1 origin/main` | Confirm GitHub is ahead of your local snapshot |
| 2 | `git fetch origin` | Download the missing commit(s) — your files are untouched |
| 3 | `git log --oneline main..origin/main` | See exactly what GitHub has that you don't |
| 4 | `git pull --no-rebase origin main` | Merge it into your local branch |
| 5 | `git checkout --ours <file>` (keep local) **or** `git checkout --theirs <file>` (keep GitHub's) **or** edit by hand → `git add <file>` → `git commit -m "..."` | Only if step 4 reported a conflict |
| 6 | `git push` | Now succeeds |

[⬆ Back to top](#table-of-contents)

---

## 14. Merge Conflicts — Other Scenarios and How to Fix Each

[Section 13](#conflict-same-file-on-both-sides-with-different-content) covers the case already hit once — the same file changed on both sides. This section is the full list: every other way a conflict shows up during `pull` / `merge` / `rebase`, what the message means, and the exact commands to get out of it.

**The pattern is the same in every scenario:**

| Step | What to do | Command |
|---|---|---|
| 1 | Fix each conflicted file — edit by hand, or pick a side | hand-edit · `git checkout --ours <file>` · `git checkout --theirs <file>` · `git rm <file>` |
| 2 | Tell Git that file is done | `git add <file>` (or `git rm <file>` if the answer is "delete it") |
| 3 | Finish the operation you were in the middle of | merge or pull → `git commit` · rebase → `git rebase --continue` · stash pop → `git stash drop` |
| 4 | Push | `git push` |
| Escape hatch | Give up and put everything back exactly as it was | `git merge --abort` or `git rebase --abort` |

As in Section 13, lines starting with `REM` are comments that Command Prompt ignores.

### Which state am I in?

Run `git status` — its first lines say exactly what Git is waiting for:

| `git status` says | Meaning | Finish with |
|---|---|---|
| `Unmerged paths:` then `both modified` / `both added` / `deleted by us` / `deleted by them` | A conflict still needs resolving | Fix the file, then `git add <file>` (or `git rm <file>`) |
| `All conflicts fixed but you are still merging.` | Every file is resolved; the merge just needs its commit | `git commit -m "..."` |
| `You are currently rebasing` / `interactive rebase in progress` | The conflict happened during a rebase | `git add <file>` → `git rebase --continue` |
| `Your branch is ahead of 'origin/main' by N commits.` | Done locally, not pushed yet | `git push` |

### Quick lookup — message to scenario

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

### Scenario 1 — Both sides edited the same lines

```
CONFLICT (content): Merge conflict in src/main/resources/config.properties
```

**Cause:** the file already existed, and the same lines were changed locally and on GitHub in different ways.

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

Full detail, including the `ours` / `theirs` naming trap and how to get the dropped version back: [Section 13](#conflict-same-file-on-both-sides-with-different-content).

### Scenario 2 — Both sides created the same new file

```
CONFLICT (add/add): Merge conflict in README.md
```

**Cause:** you created a file locally, and a file with the same name was created on GitHub (typically on the website) with different content. Git has no common starting point to merge from, so it usually flags the whole file.

Resolution is identical to Scenario 1 — pick a side with `--ours` / `--theirs`, or hand-merge. The worked example with real output is in [Section 13](#conflict-same-file-on-both-sides-with-different-content).

### Scenario 3 — Edited on one side, deleted on the other

```
CONFLICT (modify/delete): suites/env-check.xml deleted in HEAD and modified in 4523a37.
Version 4523a37 of suites/env-check.xml left in tree.
```

**Cause:** one side deleted the file, the other changed it. `deleted in HEAD` = you deleted it locally and GitHub edited it; `deleted in 4523a37` = the reverse. Git leaves the edited version in your folder and asks which you meant. There are no markers to edit — the choice is keep or delete.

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

### Scenario 4 — Binary file (screenshot, Excel, jar, PDF)

```
warning: Cannot merge binary files: screenshots/login.png (HEAD vs. 4523a37)
CONFLICT (content): Merge conflict in screenshots/login.png
```

**Cause:** both sides changed a file that isn't text, so Git can't put markers inside it — there is nothing to hand-merge. Common in test projects: screenshots, `.xlsx` test data, `.jar`, `.pdf`.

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

### Scenario 5 — The whole file conflicts after a one-line change (line endings)

**Symptom:** you changed one or two lines, but the conflict markers wrap the **entire** file — every line looks different. `git diff` shows `^M` at the ends of lines. Usually preceded by warnings like `CRLF will be replaced by LF the next time Git touches it`.

**Cause:** one side saved the file with Windows line endings (CRLF), the other with Unix (LF), so Git sees every line as changed. The content is the same — only the invisible end-of-line characters differ.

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

### Scenario 6 — Several files conflict at once

```
CONFLICT (content): Merge conflict in pom.xml
CONFLICT (content): Merge conflict in Jenkinsfile
CONFLICT (add/add): Merge conflict in README.md
Automatic merge failed; fix conflicts and then commit the result.
```

**Cause:** nothing special — one pull, several files touched on both sides. Each file is resolved on its own (whichever scenario above applies to it); the merge is finished **once**, after all of them.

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

### Scenario 7 — Pull refused: "Your local changes would be overwritten by merge"

```
error: Your local changes to the following files would be overwritten by merge:
        src/main/resources/config.properties
Please commit your changes or stash them before you merge.
Aborting
```

**Cause:** not a conflict yet. Git stopped *before* merging because you have uncommitted edits in a file the incoming commit also changes, and merging would destroy them. Nothing has been touched.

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

### Scenario 8 — Conflict during a rebase pull

If you ever use `git pull --rebase` instead of `--no-rebase`, a conflict looks like this:

```
CONFLICT (content): Merge conflict in Jenkinsfile
error: could not apply e2c1786... Update suite's testng file
hint: Resolve all conflicts manually, mark them as resolved with
hint: "git add/rm <conflicted_files>", then run "git rebase --continue".
```

**Cause:** a rebase replays your commits one at a time on top of GitHub's and stops at the first one that clashes. Two things differ from a merge:

1. **`--ours` and `--theirs` are swapped.** During a rebase Git stands on GitHub's commit and applies yours on top, so `--ours` = **GitHub's** version and `--theirs` = **your** version — the reverse of Section 13. Hand-merging avoids the trap: the `<<<<<<< HEAD` side is GitHub's, the `>>>>>>>` side is yours.
2. **Finish with `git rebase --continue`, not `git commit`.**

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

### Scenario 9 — Conflict when merging a branch locally

Merging a branch (`git checkout main` → `git merge QA_Testing`) can conflict exactly like a pull:

```
Auto-merging suites/smoke.xml
CONFLICT (content): Merge conflict in suites/smoke.xml
Automatic merge failed; fix conflicts and then commit the result.
```

**Cause:** same mechanics — a pull *is* a fetch followed by a merge. Here **ours** = the branch you are standing on (`main`), **theirs** = the branch being merged in (`QA_Testing`).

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

### Scenario 10 — Conflict on a GitHub pull request

**Symptom:** on github.com the pull request shows **"This branch has conflicts that must be resolved"** and the Merge button is disabled.

**Cause:** `main` moved on after the branch was created — `QA_Testing` was branched, then `main` received new commits — and both touched the same lines. GitHub won't merge until someone chooses.

**Option A — in the browser (simple text conflicts):** click **Resolve conflicts** → GitHub opens the file with the same `<<<<<<<` / `=======` / `>>>>>>>` markers → edit, delete the markers → **Mark as resolved** → **Commit merge**. The PR becomes mergeable. GitHub refuses this route for binary files or large conflicts — use Option B.

**Option B — locally (any conflict, including binary):** bring `main` into the branch, fix it there, push the branch — the PR updates itself.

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

### Scenario 11 — Conflict markers got committed by mistake

**Symptom:** a file on GitHub shows `<<<<<<< HEAD` / `=======` / `>>>>>>>` lines, or the build fails with a strange parse error (Maven on `pom.xml`, Jenkins on `Jenkinsfile`, TestNG on a suite XML).

**Cause:** `git add .` was run while a file still contained markers, so the half-resolved file was committed and pushed as-is.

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

### Backing out — abort and return to before the pull

Any time a conflict is more than you want to deal with right now:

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

### Conflict summary table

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

[⬆ Back to top](#table-of-contents)

---

## 15. Issues and how to fix them

All issues in one place, each listed once. Find the message you see in the **Issue** column, read the cause, run the fix. The **More** column links to the full walkthrough.

Commands are for **Command Prompt** (`REM` comments) and **PowerShell** (`#` comments). Where a command is the same in both, it is shown once with `REM` comments (PowerShell users: type only the command lines).

### 15.1 Summary of issues

**Fix needed?** 🔴 **Mandatory** = the command or test fails until you fix it. 🟢 **Optional** = everything still works; fix it only if you want to. ⚪ = not an error.

| Cause | How to fix | Fix needed? | Issue (what you see) | More |
|---|---|---|---|---|
| No local branch called `main` (usually it's `master`), or nothing committed yet | `git branch` → `git branch -m master main` → `git push -u origin main`; if no commit yet: `git add .` → `git commit -m "Initial commit"` first | 🔴 Mandatory | `error: src refspec main does not match any` | [7.2](#renaming-master-to-main-and-pushing-it-as-a-new-branch) |
| The branch you try to rename doesn't exist | `git branch` to see the real names, then `git branch -m <existing> <new>` | 🔴 Mandatory | `fatal: no branch named 'main'` (on `git branch -m`) | [7.2](#renaming-a-branch-that-is-already-on-github), [Issue 4](#issue-4-fatal-no-branch-named-main) |
| Local branch renamed with `git branch -m`; it still tracks the old GitHub branch | `git push -u origin <new-name>` (or `git push origin HEAD:<old-name>`) | 🔴 Mandatory | `fatal: The upstream branch of your current branch does not match the name of your current branch` | [7.2](#renaming-a-branch-that-is-already-on-github), [Issue 5](#issue-5-upstream-name-doesnt-match-after-a-rename) |
| Branch never pushed with `-u` | `git push -u origin main` | 🔴 Mandatory | `fatal: The current branch main has no upstream branch` | [7.3](#73-push-a-project) |
| GitHub has a commit you don't (your branch is behind) | `git fetch origin` → `git pull --no-rebase origin main` → `git push` | 🔴 Mandatory | `! [rejected] main -> main (fetch first)` / `! [rejected] ... (non-fast-forward)` | [13](#13-push-rejected--fetch-first) |
| Branch doesn't exist locally or on GitHub | `git branch -a` to see names; `git fetch origin` first; or create it: `git switch -c main` | 🔴 Mandatory | `error: pathspec 'main' did not match any file(s) known to git` (on switch) | [7.2](#switching-between-branches) |
| Uncommitted edits when switching branch | `git add .` → `git commit -m "..."`, or `git stash` → switch → `git stash pop` | 🔴 Mandatory | `error: Your local changes ... would be overwritten by checkout` | [7.2](#switching-between-branches) |
| Deleting the branch you are on | `git switch <other-branch>` first, then `git branch -d main` | 🔴 Mandatory | `error: Cannot delete branch 'main' checked out` | — |
| Checked out a commit, not a branch | `git switch main` (or keep the work: `git switch -c new-branch`) | 🔴 Mandatory (before you commit) | `You are in 'detached HEAD' state` | — |
| `git remote add` run twice | `git remote set-url origin <url>` | 🔴 Mandatory | `error: remote origin already exists` | [7.2](#remote-commands) |
| No remote linked yet | `git remote add origin <url>` | 🔴 Mandatory | `fatal: 'origin' does not appear to be a git repository` | [7.2](#remote-commands) |
| Wrong URL, wrong account, or repo not created | Check `git remote -v`; create the repo on GitHub; fix with `git remote set-url origin <url>` | 🔴 Mandatory | `remote: Repository not found` | [2](#2-creating-a-new-github-repository) |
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
| Git name/e-mail not set | `git config user.name "Your Name"` and `git config user.email "you@example.com"` (add `--global` for all repos) | 🔴 Mandatory | `Author identity unknown` / `Please tell me who you are` | — |
| No changes since the last commit | Nothing to do; just `git push` if commits are waiting | ⚪ Nothing to do | `nothing to commit, working tree clean` | — |
| New file not yet committed | `git add <file>` → `git commit -m "Add <file>"` → `git push` | 🔴 Mandatory (to get it on GitHub) | `?? <file>` in `git status --short` | [Issue 10](#issue-10-commit-a-new-file-already-done) |
| File name with spaces not quoted | `git add "Collections and Arrays"` | 🔴 Mandatory | `pathspec 'Collections' did not match any files` | [7.3](#staging-a-single-file--why-quote-the-filename) |
| Notepad added `.txt` | `ren Jenkinsfile.txt Jenkinsfile` / `ren .env.txt .env` | 🔴 Mandatory | `Jenkinsfile.txt` / `.env.txt` in the folder | [7.1](#notepad-adds-txt-by-mistake) |
| Not in `.gitignore` | `echo .env>> .gitignore`; if already committed: `git rm -r --cached .env` → commit → push, and change the passwords | 🔴 Mandatory (secrets!) | `.env` or `node_modules` shows in `git status` | [9](#9-undoing--reverting-commits-and-pushes) |
| Project has no `.git`; a parent folder's repo is used | `git rev-parse --show-toplevel`, then fix the parent and `git init` in the project | 🔴 Mandatory | `git status` shows paths starting with `../`, or GitHub shows files from other projects | [8](#8-troubleshooting-fixing-a-hijacked-parent-remote), [12](#12-isolating-one-project-from-a-shared-parent-folder) |
| Line-ending conversion on Windows | Harmless. To silence it: `git config --global core.autocrlf true`; to make it consistent for everyone: `.gitattributes` with `* text=auto` | 🟢 Optional (harmless) | `warning: LF will be replaced by CRLF` | [14](#scenario-5--the-whole-file-conflicts-after-a-one-line-change-line-endings), [Issue 8](#issue-8-lf-will-be-replaced-by-crlf) |
| Same file changed on both sides | Pick a side (`git checkout --ours <file>` / `--theirs <file>`) or edit by hand → `git add <file>` → `git commit` → `git push` | 🔴 Mandatory | `CONFLICT (content)` / `(add/add)` / `(modify/delete)` | [13](#conflict-same-file-on-both-sides-with-different-content), [14](#conflict-summary-table) |
| Git Bash commands pasted into Windows PowerShell 5.1 | Use the Command Prompt or PowerShell version (translation table) | 🔴 Mandatory | `The token '&&' is not a valid statement separator` / `'which'`, `'head'`, `'cat'` not recognized / `python - <<'EOF'` errors | [Issue 9](#issue-9-bash-commands-dont-work-in-powershell-or-command-prompt) |
| The workflow runs only on `main` and `master` | Add your branch to both `branches:` lines in `.github\workflows\playwright.yml` | 🟢 Optional | GitHub Actions (CI) didn't run for the push | [Issue 11](#issue-11-make-ci-run-on-launchbrowser-optional) |
| `goto(..., { waitUntil: 'domcontentloaded' })` continues as soon as the HTML arrives, and the title is already in it | After `goto`, add `await page.waitForLoadState('load', { timeout: 30_000 }).catch(...)` | 🔴 Mandatory (already in the spec) | Playwright test passes, but the browser closes before the page finishes loading | [Issues 1–3](#issues-13-page-load-and-slow-browsers) |
| A widget on the UAT site never finishes loading in Firefox | Keep the 30 s cap with `.catch(...)`: a warning instead of a failure | 🔴 Mandatory (keep the `.catch`) | Firefox: `page 'load' event not fired within 30s` | [Issues 1–3](#issues-13-page-load-and-slow-browsers) |
| UAT site slow; the per-test limit is 60 s | `npx playwright test --timeout=90000`, or `timeout: 90_000` in `playwright.config.ts` | 🟢 Optional (only if it times out) | Chromium sometimes takes about 47 s | [Issues 1–3](#issues-13-page-load-and-slow-browsers) |
| Leftovers from a spec-file rename | Find with `findstr /n "paimanadev laptopScreen" playwright.config.ts tests\*.ts`, then edit | 🟢 Optional | Comments still say `paimanadev.spec.ts`; unused `laptopScreen`; one mis-indented line | [Issue 12](#issue-12-find-leftover-names-and-unused-code-optional) |

### 15.2 Before you start: go to the project (mandatory)

Used by the detailed fixes in 15.3 (project `D:\Projects\paimanaUAT_launchBrowsers`, repo `ShivamPandit1213/Playwright_7Dec2026`, branch `launchbrowser`).

```bat
REM Command Prompt: go to the project folder. /d also switches the drive (e.g. from C: to D:)
cd /d D:\Projects\paimanaUAT_launchBrowsers
```

```powershell
# PowerShell: go to the project folder (no /d needed; PowerShell switches drives by itself)
cd D:\Projects\paimanaUAT_launchBrowsers
```


### 15.3 Detailed fixes (paimanaUAT_launchBrowsers)

Every step is marked 🔴 **Mandatory** (needed to fix the issue) or 🟢 **Optional** (a check, a shortcut or an alternative).

#### Issues 1–3: page load and slow browsers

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

**Step 2 (🟢 Optional): check it** (same in both shells):

```bat
REM Run every browser project with visible windows; --reporter=list prints each test as it finishes
npx playwright test --headed --reporter=list
REM Run only Chromium, visible
npx playwright test --project=chromium --headed
REM Open the HTML report of the last run in your browser
npx playwright show-report
```

**Step 3 (🟢 Optional, only if Chromium times out** with `Test timeout of 60000ms exceeded`**): allow more time**

```bat
REM Allow 90 s per test for THIS run only (overrides "timeout" in playwright.config.ts)
npx playwright test --timeout=90000
```

🟢 Optional: to make it permanent, in `playwright.config.ts` change `timeout: 60_000` to `timeout: 90_000`.


#### Issue 4: `fatal: no branch named 'main'`

The branch you rename must exist (same in both shells).

**Step 1 (🔴 Mandatory): see the real branch names, then rename an existing one**

```bat
REM List local branches; * marks the one you are on. Only these names can be renamed
git branch
REM Rename an EXISTING branch: git branch -m <existing name> <new name>
git branch -m launchbrowser loginOnPage
```

**Step 2 (🟢 Optional): check the new name**

```bat
REM List the branches again; the new name should be there
git branch
```


#### Issue 5: upstream name doesn't match after a rename

`git branch -m` renames only the local branch; it still points at the old GitHub branch (same in both shells).

**Step 1 (🔴 Mandatory): choose ONE option**

```bat
REM Option A (recommended): create a branch with the SAME name on GitHub and link to it (-u).
REM After this, a plain "git push" works on this branch
git push -u origin launchbrowser

REM Option B: push into GitHub's master instead.
REM HEAD = your current commit; you must type this every time
git push origin HEAD:master
```

**Step 2 (🟢 Optional): check the link**

```bat
REM Each branch, its last commit and the GitHub branch it tracks,
REM e.g.  * launchbrowser 573331f [origin/launchbrowser]
git branch -vv
```

🟢 Optional: re-link without pushing (only if the branch already exists on GitHub):

```bat
REM Make the current branch track origin/launchbrowser (-u = set upstream)
git branch -u origin/launchbrowser
```


#### Issues 6–7: SSH port 22 blocked → use port 443

**Step 1 (🔴 Mandatory): does the SSH config file exist?**

```bat
REM Command Prompt: show the file if it exists, otherwise print NOT FOUND
if exist "%USERPROFILE%\.ssh\config" (type "%USERPROFILE%\.ssh\config") else (echo NOT FOUND)
```

```powershell
# PowerShell: show the file if it exists, otherwise print NOT FOUND
if (Test-Path "$HOME\.ssh\config") { Get-Content "$HOME\.ssh\config" } else { "NOT FOUND" }
```

**Step 2 (🔴 Mandatory if Step 1 printed NOT FOUND; skip it otherwise): create it**

```bat
REM Command Prompt: write the 4 lines into %USERPROFILE%\.ssh\config.
REM The brackets group the echo commands; ">" sends their output into the file.
REM No space before each "&", or a trailing space ends up in the file
(echo Host github.com& echo     HostName ssh.github.com& echo     Port 443& echo     User git)> "%USERPROFILE%\.ssh\config"
```

```powershell
# PowerShell: write the 4 lines into $HOME\.ssh\config.
# `n = new line inside the text. -Encoding ascii: PowerShell 5.1 could otherwise
# save the file in a format SSH can't read
Set-Content -Path "$HOME\.ssh\config" -Encoding ascii -Value "Host github.com`n    HostName ssh.github.com`n    Port 443`n    User git"
```

What the 4 lines mean:

```text
Host github.com              ← applies to every git@github.com:... address
    HostName ssh.github.com  ← GitHub's server that accepts SSH on port 443
    Port 443                 ← use port 443 (usually open) instead of 22 (blocked)
    User git                 ← GitHub's SSH user is always "git"
```

**Step 3 (🟢 Optional, recommended): test the login.** Success: `Hi ShivamPandit1213! You've successfully authenticated`. If it hangs, press **Ctrl+C** and try again.

```bat
REM Command Prompt: try the GitHub login 3 times (/L = count from 1, step 1, up to 3)
for /L %i in (1,1,3) do ssh -T git@github.com
```

```powershell
# PowerShell: try the GitHub login 3 times
1..3 | ForEach-Object { ssh -T git@github.com }
```

**Step 4 (🔴 Mandatory): push.**

```bat
REM Upload the branch (same in both shells)
git push
```

**🟢 Optional: other ways to avoid port 22** (use one of these instead of Steps 1–2; same in both shells):

```bat
REM Put port 443 directly in THIS repo's URL (no config file needed)
git remote set-url origin ssh://git@ssh.github.com:443/ShivamPandit1213/Playwright_7Dec2026.git
REM Or switch this repo to HTTPS (sign in through the browser pop-up or a token)
git remote set-url origin https://github.com/ShivamPandit1213/Playwright_7Dec2026.git
REM Check which URL the repo now uses (fetch and push)
git remote -v
```


#### Issue 8: `LF will be replaced by CRLF`

Harmless: no action needed.

**🟢 Optional: stop the warnings** (same in both shells):

```bat
REM Git stores files with LF and gives Windows CRLF on checkout, without warning about it.
REM --global = for every repository on this PC
git config --global core.autocrlf true
```


#### Issue 9: Bash commands don't work in PowerShell or Command Prompt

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


#### Issue 10: commit a new file (already done)

For next time (same in both shells). **All 3 steps 🔴 Mandatory**, in this order:

```bat
REM 1. Stage the new file for the next commit
git add projectinfo.html
REM 2. Save it as a commit with a message
git commit -m "Add projectinfo.html"
REM 3. Upload it; plain "git push" works because the branch is linked to origin/launchbrowser
git push
```


#### Issue 11: make CI run on `launchbrowser` (optional)

The whole issue is 🟢 Optional. If you do it, all steps below are needed.

**Step 1: open the workflow**

```bat
REM Open the GitHub Actions workflow in Notepad (same in both shells)
notepad .github\workflows\playwright.yml
```

**Step 2: edit it.** In the file, change **both** `branches:` lines (under `push:` and `pull_request:`):

```yaml
# Run the workflow for pushes / pull requests on these branches
branches: [ main, master, launchbrowser ]
```

**Step 3: save, then commit and push**

```bat
REM Stage the changed workflow
git add .github\workflows\playwright.yml
REM Commit it
git commit -m "Run CI on launchbrowser"
REM Upload; GitHub Actions now starts for this branch (see the repo's Actions tab)
git push
```


#### Issue 12: find leftover names and unused code (optional)

The whole issue is 🟢 Optional (tests pass without it). If you do it, all steps below are needed.

**Step 1: find the leftovers**

```bat
REM Command Prompt: list every line (with its number, /n) that still mentions
REM paimanadev or laptopScreen, in the config and all test files
findstr /n "paimanadev laptopScreen" playwright.config.ts tests\*.ts
```

```powershell
# PowerShell: same search; | means "either word"
Select-String -Path playwright.config.ts, tests\*.ts -Pattern "paimanadev|laptopScreen"
```

**Step 2: edit them**

1. Change `paimanadev.spec.ts` to `paimanaUATLaunch.spec.ts` in those comments.
2. Delete the unused `laptopScreen` block from `playwright.config.ts`.
3. Open `tests\fixtures.ts` in VS Code and press **Shift+Alt+F** to fix the indentation.

**Step 3: re-test, then commit and push**

```bat
REM Re-run the tests to make sure nothing broke (same in both shells)
npx playwright test
REM Stage, commit and upload the clean-up
git add .
git commit -m "Clean up comments and unused config"
git push
```


#### Issue 13: Bad owner or permissions on `.ssh\config`

```text
Bad permissions. Try removing permissions for user: UNKNOWN\\UNKNOWN (S-1-5-21-4035315360-2231493544-1683330682-1003) on file C:/Users/shiva/.ssh/config.
Bad owner or permissions on C:\\Users\\shiva/.ssh/config
```

**Cause:** the file's permissions still list an account that no longer exists. `ssh` typed in a shell is Windows' own OpenSSH, which refuses a config that any other account can access. `git push` uses Git's own `ssh.exe`, which doesn't check this, so the error shows only with `ssh -T`.

**Step 1 (🔴 Mandatory): make yourself the owner and give only your account access, in this order.** Each line must print `Successfully processed 1 files; Failed processing 0 files`.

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

**Step 2 (🟢 Optional): check**

```bat
REM Only your user should be listed (SYSTEM / Administrators are also OK); same in both shells
icacls "%USERPROFILE%\.ssh\config"
REM Test the login again
ssh -T git@github.com
```

PowerShell: use `icacls "$HOME\.ssh\config"` for the first line.

🟢 Optional: if `ssh -T` then reports `UNPROTECTED PRIVATE KEY FILE`, run Step 1 on `id_ed25519` instead of `config`.


#### Issue 14: Connection reset on port 443 (SSH)

```text
Connection reset by 20.207.73.83 port 443
fatal: Could not read from remote repository.
```

**Cause:** `.ssh\config` sends SSH to GitHub over port 443, and this network cuts that connection. HTTPS uses the same port but is a different protocol, so `git push https://...` still works.

**Step 1 (🟢 Optional): is anything waiting to be pushed?** Run `git branch -vv`: no `ahead N` after `[origin/launchbrowser]` = nothing to push.

**Step 2 (🔴 Mandatory): test both SSH ports:** [Difference between SSH port 22 and port 443](#difference-between-ssh-port-22-and-port-443).

**Step 3 (🔴 Mandatory): push with the way that works:** [How to push from now on](#how-to-push-from-now-on). On the network where both ports were blocked, the fix was switching to HTTPS ([SSH → HTTPS](#ssh--https)).

[⬆ Back to top](#table-of-contents)
