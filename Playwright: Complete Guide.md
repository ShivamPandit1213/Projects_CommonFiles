# Playwright: Complete Guide, Command Reference and Fixes

| | |
| --- | --- |
| **For** | Testers on the PAIMANA (MoSPI) portal and related Playwright projects, beginner to expert |
| **Stack** | Node.js 22 / 24 / 26 (this PC: 26.14.0) · `@playwright/test` 1.63 in the projects, 1.65.2 latest · JavaScript, TypeScript and Java |
| **Portal** | https://iigdev.uatnegd.online (UAT, behind HTTP Basic Auth) |
| **Main repo** | https://github.com/ShivamPandit1213/PlaywrightProjectName |
| **Updated** | 15 December 2026 |

## How to read this file

- **Order.** Part 1 is the mandatory path from an empty PC to a first green test run: do it top to bottom. Parts 2 and 3 are references for everyday work and for errors. Parts 4 to 6 are for learning and interviews.
- **Mandatory / Optional.** Steps are marked. Mandatory means a later step fails without it.
- **Two shells.** Where a command differs between shells, the **PowerShell** block comes first and the **Command Prompt** block second. Commands such as `npx`, `npm`, `node` and `git` are identical in both shells, so tables show them once.
- **Comments.** In code blocks, lines starting with `#` (PowerShell) or `REM` (Command Prompt) explain the command below them. Type only the commands; if you paste a whole block, the comment lines are ignored.
- **Folder.** Every command runs **inside the project folder** (the one with `package.json` and `playwright.config.*`) unless a step says otherwise.
- **Placeholders.** Replace `<project-folder>`, `<password>`, `USER/REPO` and similar with your own values. No real password appears in this file; keep it that way when you edit it.

## Contents

Click any line to jump to it.

- [How to read this file](#how-to-read-this-file)
- [Part 1: Start here (mandatory flow)](#part-1-start-here-mandatory-flow)
    - [1.1 The overall flow](#11-the-overall-flow)
    - [1.2 Projects at a glance](#12-projects-at-a-glance)
    - [1.3 Check you are in the right folder](#13-check-you-are-in-the-right-folder)
    - [1.4 Prerequisites: Node.js, npm and npx](#14-prerequisites-nodejs-npm-and-npx)
        - [npm vs npx](#npm-vs-npx)
    - [1.5 Install and set up](#15-install-and-set-up)
        - [A. Existing project or fresh clone](#a-existing-project-or-fresh-clone)
        - [B. Brand-new project](#b-brand-new-project)
        - [C. Add Playwright to an existing Node project](#c-add-playwright-to-an-existing-node-project)
        - [D. Install commands: which one, when](#d-install-commands-which-one-when)
        - [E. Set up every project in one go](#e-set-up-every-project-in-one-go)
        - [F. Remove a stray install from your user folder](#f-remove-a-stray-install-from-your-user-folder)
    - [1.6 Health check script](#16-health-check-script)
    - [1.7 UAT portal: Basic Auth and the .env file](#17-uat-portal-basic-auth-and-the-env-file)
- [Part 2: Command reference](#part-2-command-reference)
    - [2.1 Execution commands](#21-execution-commands)
        - [Quick matrix](#quick-matrix)
        - [A. All tests in all files](#a-all-tests-in-all-files)
        - [B. Single file, multiple files, folders](#b-single-file-multiple-files-folders)
        - [C. Single test, multiple tests](#c-single-test-multiple-tests)
        - [D. Choose browsers](#d-choose-browsers)
        - [E. Combine: what + which tests + browsers + how](#e-combine-what--which-tests--browsers--how)
        - [F. Re-run and focus](#f-re-run-and-focus)
        - [Run options reference](#run-options-reference)
    - [2.2 Headless or headed, and window size](#22-headless-or-headed-and-window-size)
        - [Headless or headed](#headless-or-headed)
        - [Why maximizing fails on Jenkins, and the 1920×1080 fallback](#why-maximizing-fails-on-jenkins-and-the-19201080-fallback)
        - [Window size on your own laptop](#window-size-on-your-own-laptop)
    - [2.3 Another environment](#23-another-environment)
    - [2.4 Filter: run less](#24-filter-run-less)
    - [2.5 Debug a failing test](#25-debug-a-failing-test)
        - [Inside UI mode](#inside-ui-mode)
    - [2.6 Where a failed run leaves evidence](#26-where-a-failed-run-leaves-evidence)
    - [2.7 Record and explore (codegen)](#27-record-and-explore-codegen)
        - [Record a new test, step by step](#record-a-new-test-step-by-step)
        - [Record a site behind Basic Auth](#record-a-site-behind-basic-auth)
        - [Record as a logged-in user](#record-as-a-logged-in-user)
        - [Continue recording from inside a test](#continue-recording-from-inside-a-test)
        - [Codegen options](#codegen-options)
        - [Codegen tips](#codegen-tips)
        - [Explore without recording](#explore-without-recording)
    - [2.8 Reports, snapshots and CI-style runs](#28-reports-snapshots-and-ci-style-runs)
    - [2.9 Upgrade and clean up](#29-upgrade-and-clean-up)
        - [Check how far behind Playwright is](#check-how-far-behind-playwright-is)
        - [Upgrade Playwright in a project](#upgrade-playwright-in-a-project)
        - [Clean up](#clean-up)
    - [2.10 Git and CI](#210-git-and-ci)
        - [Everyday](#everyday)
        - [Push: which command, when](#push-which-command-when)
        - [First push to a new repository](#first-push-to-a-new-repository)
        - [Remote](#remote)
        - [CI](#ci)
    - [2.11 Jenkins jobs](#211-jenkins-jobs)
        - [Jenkins headless job](#jenkins-headless-job)
        - [Jenkins headed job](#jenkins-headed-job)
        - [Jenkins notes](#jenkins-notes)
    - [2.12 Java Maven project](#212-java-maven-project)
        - [Java prerequisites](#java-prerequisites)
        - [Java commands](#java-commands)
        - [New Java project](#new-java-project)
        - [TypeScript or JavaScript vs Java](#typescript-or-javascript-vs-java)
    - [2.13 PAIMANA TypeScript project](#213-paimana-typescript-project)
        - [PAIMANA files and structure](#paimana-files-and-structure)
        - [PAIMANA commands that differ](#paimana-commands-that-differ)
        - [Coming from Selenium](#coming-from-selenium)
        - [PAIMANA notes](#paimana-notes)
    - [2.14 Optional npm shortcuts](#214-optional-npm-shortcuts)
    - [2.15 Getting help on any command](#215-getting-help-on-any-command)
- [Part 3: Errors and fixes](#part-3-errors-and-fixes)
    - [3.1 Diagnosis order](#31-diagnosis-order)
    - [3.2 npm and Node.js](#32-npm-and-nodejs)
    - [3.3 Installing browsers](#33-installing-browsers)
    - [3.4 package.json](#34-packagejson)
    - [3.5 Config and environment files](#35-config-and-environment-files)
    - [3.6 Maximize and window size](#36-maximize-and-window-size)
    - [3.7 Running tests](#37-running-tests)
    - [3.8 Recording with codegen](#38-recording-with-codegen)
    - [3.9 Windows, PowerShell and files](#39-windows-powershell-and-files)
    - [3.10 Git, GitHub and OpenForge](#310-git-github-and-openforge)
    - [3.11 Java](#311-java)
- [Part 4: Learning guide (basic to expert)](#part-4-learning-guide-basic-to-expert)
    - [About Playwright](#about-playwright)
    - [Level 1: Basics](#level-1-basics)
        - [L1.1 Project structure](#l11-project-structure)
        - [L1.2 Your first test](#l12-your-first-test)
        - [L1.3 Using Playwright as a library (no test runner)](#l13-using-playwright-as-a-library-no-test-runner)
    - [Level 2: Core concepts](#level-2-core-concepts)
        - [L2.1 Locators: how to find elements](#l21-locators-how-to-find-elements)
        - [L2.2 Actions](#l22-actions)
        - [L2.3 Auto-waiting](#l23-auto-waiting)
        - [L2.4 Assertions](#l24-assertions)
        - [L2.5 Fixtures, hooks and grouping](#l25-fixtures-hooks-and-grouping)
        - [L2.6 Navigation and waiting for events](#l26-navigation-and-waiting-for-events)
    - [Level 3: Intermediate](#level-3-intermediate)
        - [L3.1 Page Object Model (POM)](#l31-page-object-model-pom)
        - [L3.2 Authentication: log in once, reuse everywhere](#l32-authentication-log-in-once-reuse-everywhere)
        - [L3.3 API testing](#l33-api-testing)
        - [L3.4 Network interception and mocking](#l34-network-interception-and-mocking)
        - [L3.5 Frames, new tabs, popups and dialogs](#l35-frames-new-tabs-popups-and-dialogs)
        - [L3.6 File upload and download](#l36-file-upload-and-download)
        - [L3.7 Test data and environments](#l37-test-data-and-environments)
    - [Level 4: Advanced](#level-4-advanced)
        - [L4.1 A production-grade playwright.config.ts](#l41-a-production-grade-playwrightconfigts)
        - [L4.2 Parallelism, workers and sharding](#l42-parallelism-workers-and-sharding)
        - [L4.3 Custom fixtures (the expert's main tool)](#l43-custom-fixtures-the-experts-main-tool)
        - [L4.4 Visual regression testing](#l44-visual-regression-testing)
        - [L4.5 Debugging toolkit](#l45-debugging-toolkit)
        - [L4.6 Reporters and test annotations](#l46-reporters-and-test-annotations)
        - [L4.7 Emulation](#l47-emulation)
    - [Level 5: Expert](#level-5-expert)
        - [L5.1 CI/CD with GitHub Actions (sharded)](#l51-cicd-with-github-actions-sharded)
        - [L5.2 A flakiness strategy](#l52-a-flakiness-strategy)
        - [L5.3 Framework architecture](#l53-framework-architecture)
        - [L5.4 Performance of the suite](#l54-performance-of-the-suite)
        - [L5.5 Accessibility testing](#l55-accessibility-testing)
        - [L5.6 Component testing (experimental)](#l56-component-testing-experimental)
        - [L5.7 AI agents, MCP and the CLI](#l57-ai-agents-mcp-and-the-cli)
        - [L5.8 Keeping up with releases](#l58-keeping-up-with-releases)
- [Part 5: Interview Q&A](#part-5-interview-qa)
    - [Basic](#basic)
    - [Intermediate](#intermediate)
    - [Advanced](#advanced)
    - [Scenario-based](#scenario-based)
- [Part 6: Cheat sheet, learning path and sources](#part-6-cheat-sheet-learning-path-and-sources)
    - [Cheat sheet](#cheat-sheet)
    - [Suggested 6-week learning path](#suggested-6-week-learning-path)
    - [Sources](#sources)

## Part 1: Start here (mandatory flow)

### 1.1 The overall flow

| Step | What | Mandatory / Optional | Section |
| --- | --- | --- | --- |
| 1 | Open a terminal **in the project folder** | Mandatory | [1.3](#13-check-you-are-in-the-right-folder) |
| 2 | Check Node.js, npm and npx | Mandatory, once per PC | [1.4](#14-prerequisites-nodejs-npm-and-npx) |
| 3 | Get the latest code: `git pull origin main` | Mandatory for an existing project | [1.5 A](#a-existing-project-or-fresh-clone) |
| 4 | Install packages: `npm ci` | Mandatory | [1.5 A](#a-existing-project-or-fresh-clone) |
| 5 | Install browsers: `npx playwright install` | Mandatory, first time and after every Playwright upgrade | [1.5 A](#a-existing-project-or-fresh-clone) |
| 6 | UAT portal only: Basic Auth login in `.env` | Mandatory for `iigdev.uatnegd.online` | [1.7](#17-uat-portal-basic-auth-and-the-env-file) |
| 7 | Run the health check | Optional, recommended | [1.6](#16-health-check-script) |
| 8 | See which tests would run: `npx playwright test --list` | Optional | [2.4](#24-filter-run-less) |
| 9 | Run the smoke tests on one browser | Mandatory | [2.1](#21-execution-commands) |
| 10 | Open the report | Optional; mandatory when a test fails | [2.8](#28-reports-snapshots-and-ci-style-runs) |
| 11 | Something failed: follow the diagnosis order | When needed | [3.1](#31-diagnosis-order) |
| 12 | Commit and push your changes | Mandatory when you changed tests | [2.10](#210-git-and-ci) |

The shortest correct daily run, once steps 1 to 6 are done:

```powershell
# 1. Go to the project folder
Set-Location C:\Users\shiva\Projects\PaimanaLogIn_Dev_FullScreen
# 2. Get the latest tests and config
git pull origin main
# 3. Install exactly the package versions in package-lock.json
npm ci
# 4. Smoke tests, Chromium only, 2 at a time (Basic Auth comes from .env)
npx playwright test --project=chromium -g "@smoke" --workers=2
# 5. Open the HTML report of that run
npx playwright show-report
```

```bat
REM 1. Go to the project folder (/d also switches drive)
cd /d C:\Users\shiva\Projects\PaimanaLogIn_Dev_FullScreen
REM 2. Get the latest tests and config
git pull origin main
REM 3. Install exactly the package versions in package-lock.json
npm ci
REM 4. Smoke tests, Chromium only, 2 at a time (Basic Auth comes from .env)
npx playwright test --project=chromium -g "@smoke" --workers=2
REM 5. Open the HTML report of that run
npx playwright show-report
```

### 1.2 Projects at a glance

Four projects share this guide. Commands are the same unless a row says otherwise.

| | PlaywrightProjectName (main) | PAIMANA_Playwright_1.1 | PaimanaLogIn_Dev_FullScreen | paimana-playwright-java |
| --- | --- | --- | --- | --- |
| Language | JavaScript (ES modules) | TypeScript | JavaScript | Java 17/21, Maven, TestNG |
| Folder | `C:\Users\shiva\OneDrive\JavaSelenium\PlaywrightProjectName` | `C:\Users\shiva\OneDrive\JavaSelenium\PAIMANA_Playwright_1.1` | `C:\Users\shiva\Projects\PaimanaLogIn_Dev_FullScreen` | `C:\Users\shiva\OneDrive\JavaSelenium\paimana-playwright-java` |
| Size | 3 tests × 3 browsers = 9 runs | 5 tests × 3 browsers = 15 runs | 8 UI tests × 3 browsers + 1 API test = 25 runs (7 `@smoke` on Chromium) | per test class |
| Config / build file | `playwright.config.js` | `playwright.config.ts` | `playwright.config.js` (Allure reporter, Basic Auth) | `pom.xml` |
| Tests live in | `tests/*.spec.js` | `tests/*.spec.ts` | `tests/ui/`, `tests/api/` | `src/test/java` |
| Show the browser | `HEADLESS=false` or `npm run test:headed` | `HEADED=1` | `--headed` | `-Dheadless=false` (only if wired) |
| Install dependencies | `npm ci` | `npm install` | `npm ci` | `mvn clean compile` |
| Run everything | `npm test` | `npx playwright test` | `npx playwright test` | `mvn test` |
| Report | `npm run report` | `npx playwright show-report` | `npx playwright show-report`; Allure raw results in `allure-results/` | `target/surefire-reports/` |
| CI | GitHub Actions + Jenkins | not set up | not set up | not set up |

Differences that look like contradictions but are not:

- **Headed switch:** `HEADLESS` belongs to the main project's config, `HEADED` to PAIMANA_Playwright_1.1. Each config reads only its own variable.
- **Test counts:** 9, 15 and 25 runs belong to different projects. If `npx playwright test --list` shows an unexpected count, you are in the wrong folder.
- **Playwright version:** the projects are on 1.63; the latest on npm is 1.65.2. Check a project with `npx --no-install playwright --version` ([1.5 A](#a-existing-project-or-fresh-clone)).
- **Basic Auth:** every project that opens `iigdev.uatnegd.online` needs the login from [1.7](#17-uat-portal-basic-auth-and-the-env-file).

### 1.3 Check you are in the right folder

**Mandatory, every time you open a terminal.** Each project has its own copy of Playwright in its own `node_modules`. Run from a parent folder (such as `Projects`) or from `C:\Users\shiva`, and Playwright loads the wrong copy or scans your whole profile (`EPERM ... WinSAT`, `did not expect test() to be called here`, `Requiring @playwright/test second time`).

```powershell
# Go to the project folder
Set-Location C:\Users\shiva\Projects\PaimanaLogIn_Dev_FullScreen
# Print the folder you are in now
Get-Location
# The config file must be listed; an error means wrong folder
dir playwright.config.*
# package.json must list @playwright/test
Select-String -Path package.json -Pattern '@playwright/test'
# Packages must be installed here; if missing, run: npm ci
dir node_modules\@playwright\test
# Must print False; True means a stray copy exists (section 1.5 F)
Test-Path "$env:USERPROFILE\node_modules"
```

```bat
REM Go to the project folder (/d also switches drive)
cd /d C:\Users\shiva\Projects\PaimanaLogIn_Dev_FullScreen
REM Print the folder you are in now
cd
REM The config file must be listed; "File Not Found" means wrong folder
dir playwright.config.*
REM package.json must list @playwright/test
findstr "@playwright/test" package.json
REM Packages must be installed here; if missing, run: npm ci
dir node_modules\@playwright\test
REM Must say "File Not Found"; if it lists files, see section 1.5 F
dir "%USERPROFILE%\node_modules"
```

Shortcut: open the project in File Explorer, click the address bar, type `cmd` (or `powershell`) and press Enter. The terminal opens already in that folder.

### 1.4 Prerequisites: Node.js, npm and npx

**Mandatory, once per PC.**

| Tool | Why | Version | Mandatory / Optional |
| --- | --- | --- | --- |
| Node.js (includes npm and npx) | Runs Playwright and installs packages | 22, 24 or 26 (this PC: 26.14.0). Playwright 1.65 dropped Node 20; projects still on 1.63 run on 20 but should move up | Mandatory |
| Git | Clone and push projects (OpenForge, GitHub) | Any recent | Mandatory |
| VS Code + "Playwright Test for VS Code" extension | Run, debug and record tests from the editor | Latest | Optional, recommended |
| JDK 17/21 + Apache Maven | Java project only | See [2.12](#212-java-maven-project) | Optional |

**Install or upgrade Node.js** (identical in both shells):

```powershell
# Install the newest Node.js LTS (includes npm and npx)
winget install OpenJS.NodeJS.LTS
# Later: upgrade to the newest LTS
winget upgrade OpenJS.NodeJS.LTS
```

```bat
REM Install the newest Node.js LTS (includes npm and npx)
winget install OpenJS.NodeJS.LTS
REM Later: upgrade to the newest LTS
winget upgrade OpenJS.NodeJS.LTS
```

Close **every** terminal (including those inside VS Code) after installing, then check:

```powershell
# Node.js version: should print v22.x, v24.x or v26.x
node -v
# npm version (comes with Node.js)
npm -v
# npx version (comes with npm)
npx -v
# Which node.exe is used; there should be ONE line. In PowerShell "where" is a different command, so use where.exe
where.exe node
# Global packages; Playwright should NOT be listed here
npm ls -g --depth=0
```

```bat
REM Node.js version: should print v22.x, v24.x or v26.x
node -v
REM npm version (comes with Node.js)
npm -v
REM npx version (comes with npm)
npx -v
REM Which node.exe is used; there should be ONE line
where node
REM Global packages; Playwright should NOT be listed here
npm ls -g --depth=0
```

Things to know:

- The Node installer reuses the folder of the previous install, even when the folder name holds an old version number (for example `C:\Program Files\node-v24.21.0-win-x64` containing Node 26). The name is only a label; `node -v` is the truth.
- If you rename that folder, `node` is no longer found (`'node' is not recognized`). Either rename it back, or edit the PATH entry: **Edit the system environment variables** > **Environment Variables** > **Path** > **Edit**. Then reopen the terminal. The next `winget upgrade` may install into the old name again, so check `where node` after each upgrade.
- After changing Node's major version (for example 24 to 26), run `npm ci` inside each project.

#### npm vs npx

`npm` installs and manages packages. `npx` runs a command from a package, using the project's own installed copy first. Rule: **npm to set up, npx to run.**

| | npm (Node Package Manager) | npx (Node Package eXecute) |
| --- | --- | --- |
| Main job | Install, update and remove packages; run `package.json` scripts | Run a command from a package |
| Changes `package.json`? | Yes, when installing | No |
| Needs the package installed first? | No, npm installs it | No; if missing, npx downloads it temporarily (and asks "Need to install the following packages"). That prompt usually means **wrong folder**: answer `n` |
| Which version runs? | Not applicable | The project's own version first |
| Typical Playwright use | `npm init playwright@latest`, `npm ci`, `npm i -D @playwright/test` | `npx playwright test`, `npx playwright codegen`, `npx playwright install` |

How npx finds a command: it looks in `node_modules\.bin` of the nearest folder, going upwards from where you are, that has a `package.json` or `node_modules`. From a parent folder it keeps going up and may find a stray copy in `C:\Users\shiva\node_modules`. That is why [1.3](#13-check-you-are-in-the-right-folder) comes first.

### 1.5 Install and set up

#### A. Existing project or fresh clone

**Mandatory, in this order.** After cloning, after switching branches, and whenever `node_modules` looks broken.

```powershell
# 1. Enter the project folder (section 1.3)
Set-Location C:\Users\shiva\OneDrive\JavaSelenium\PlaywrightProjectName
# 2. Confirm package.json and playwright.config.* are here
dir
# 3. Anything uncommitted? Commit or stash it before pulling
git status
# 4. Latest tests and config from the remote
git pull origin main
# 5. Exact package versions from package-lock.json
npm ci
# 6. Browsers that match this Playwright version (prints nothing if already there)
npx playwright install
# 7. Version this project uses (--no-install: never download a copy)
npx --no-install playwright --version
# 8. Which tests would run: 9 here, 15 in PAIMANA_Playwright_1.1, 25 in PaimanaLogIn_Dev_FullScreen
npx playwright test --list
# 9. Run the suite
npx playwright test
# 10. Open the report
npx playwright show-report
```

```bat
REM 1. Enter the project folder (section 1.3)
cd /d C:\Users\shiva\OneDrive\JavaSelenium\PlaywrightProjectName
REM 2. Confirm package.json and playwright.config.* are here
dir
REM 3. Anything uncommitted? Commit or stash it before pulling
git status
REM 4. Latest tests and config from the remote
git pull origin main
REM 5. Exact package versions from package-lock.json
npm ci
REM 6. Browsers that match this Playwright version (prints nothing if already there)
npx playwright install
REM 7. Version this project uses (--no-install: never download a copy)
npx --no-install playwright --version
REM 8. Which tests would run: 9 here, 15 in PAIMANA_Playwright_1.1, 25 in PaimanaLogIn_Dev_FullScreen
npx playwright test --list
REM 9. Run the suite
npx playwright test
REM 10. Open the report
npx playwright show-report
```

#### B. Brand-new project

**Optional: only for a new project, never inside an existing one.**

```powershell
# Go to the folder where you keep projects
Set-Location C:\Users\shiva\Projects
# Make a folder for the new project
mkdir pw-demo
# Enter it
Set-Location pw-demo
# Wizard: installs @playwright/test, writes the config, a sample test and a CI file, downloads browsers
npm init playwright@latest
# Run the sample test to confirm everything works
npx playwright test
```

```bat
REM Go to the folder where you keep projects
cd /d C:\Users\shiva\Projects
REM Make a folder for the new project
mkdir pw-demo
REM Enter it
cd pw-demo
REM Wizard: installs @playwright/test, writes the config, a sample test and a CI file, downloads browsers
npm init playwright@latest
REM Run the sample test to confirm everything works
npx playwright test
```

Suggested wizard answers: TypeScript (or JavaScript to match the main project), tests folder `tests`, GitHub Actions workflow yes, install browsers yes.

#### C. Add Playwright to an existing Node project

**Optional.** The commands are identical in both shells.

```powershell
# Add the test runner as a dev dependency
npm i -D @playwright/test@latest
# Download browsers for that version
npx playwright install
```

```bat
REM Add the test runner as a dev dependency
npm i -D @playwright/test@latest
REM Download browsers for that version
npx playwright install
```

#### D. Install commands: which one, when

| Command | Mandatory / Optional | What it does / when to use it |
| --- | --- | --- |
| `npm ci` | Mandatory | Installs exactly what `package-lock.json` says. Fails if `package.json` and the lock file disagree; then run `npm install` once and commit the updated lock file. |
| `npm install` | Optional | Resolves versions afresh and rewrites `package-lock.json`. Use only when you change dependencies on purpose (`npm install -D <package>`). |
| `npx playwright install` | Mandatory | Browser builds matching the installed `@playwright/test` version, into `%LOCALAPPDATA%\ms-playwright`. Once per machine and again after **every** Playwright upgrade. |
| `npx playwright install chromium` | Optional | Chromium only: quicker when Firefox and WebKit are never run locally. |
| `npx playwright install chrome` / `npx playwright install msedge` | Optional | Branded Google Chrome / Microsoft Edge, for `channel: 'chrome'` / `'msedge'`. Install them in two separate commands. |
| `npx playwright install --list` | Optional | Shows which browser builds are on this machine. |
| `npx playwright install --dry-run` | Optional | Shows what would be downloaded and where, without downloading. |
| `npx playwright install --force` | Optional | Re-download even if present, for a corrupted browser folder. |
| `npx playwright install --with-deps` / `npx playwright install-deps` | Optional | Linux and CI only: also installs OS libraries. Not needed on Windows. |
| `npx playwright install --only-shell` | Optional | Chromium headless shell only. Smaller download, for CI. |
| `git branch --set-upstream-to=origin/main main` | Optional, once | Links local `main` to `origin/main` so plain `git pull` and `git push` work ([2.10](#210-git-and-ci)). |
| `git pull origin main --allow-unrelated-histories` | Optional, fallback | Only when Git says "refusing to merge unrelated histories". |

#### E. Set up every project in one go

**Optional.** For each sub-folder of `Projects` that has a `package.json`: install its packages and its browsers.

```powershell
# Every sub-folder of Projects that contains a package.json
Get-ChildItem C:\Users\shiva\Projects -Directory | Where-Object { Test-Path (Join-Path $_.FullName 'package.json') } | ForEach-Object {
  # Show which project is being set up
  Write-Host "=== $($_.FullName) ==="
  # Enter it, install its packages and browsers, then come back
  Push-Location $_.FullName; npm install; npx playwright install; Pop-Location
# End of the loop
}
```

```bat
REM For each sub-folder with a package.json: show its name, enter it, install packages and browsers
for /d %P in (C:\Users\shiva\Projects\*) do @if exist "%P\package.json" (echo === %P === & cd /d "%P" && npm install && npx playwright install)
REM Go back to the Projects folder afterwards
cd /d C:\Users\shiva\Projects
```

In a `.bat` file, write `%%P` instead of `%P`.

#### F. Remove a stray install from your user folder

**Mandatory if `C:\Users\shiva\node_modules` exists.** It is left behind when `npm install` was once run in the user folder, and it is the usual cause of "second time" errors. Rename first (reversible), test a real project, then delete.

```powershell
# 1. What was installed there (for example allure-playwright)
Get-Content "$env:USERPROFILE\package.json"
# 2a. Rename the stray packages folder instead of deleting it, so it can be undone
Rename-Item "$env:USERPROFILE\node_modules" node_modules_OLD
# 2b. Rename its package.json
Rename-Item "$env:USERPROFILE\package.json" package.json.OLD
# 2c. Rename its lock file (an error here only means it does not exist)
Rename-Item "$env:USERPROFILE\package-lock.json" package-lock.json.OLD
# 3a. Go to a real project
Set-Location C:\Users\shiva\Projects\PaimanaLogIn_Dev_FullScreen
# 3b. Reinstall its own packages
npm ci
# 3c. Must show one version, from this project only; then run its tests
npm ls @playwright/test
# 4a. When the tests run: delete the old packages folder for good
Remove-Item -Recurse -Force "$env:USERPROFILE\node_modules_OLD"
# 4b. Delete the old package files
Remove-Item "$env:USERPROFILE\package.json.OLD", "$env:USERPROFILE\package-lock.json.OLD"
```

```bat
REM 1. What was installed there (for example allure-playwright)
type "%USERPROFILE%\package.json"
REM 2a. Rename the stray packages folder instead of deleting it, so it can be undone
ren "%USERPROFILE%\node_modules" node_modules_OLD
REM 2b. Rename its package.json
ren "%USERPROFILE%\package.json" package.json.OLD
REM 2c. Rename its lock file ("cannot find the file" only means it does not exist)
ren "%USERPROFILE%\package-lock.json" package-lock.json.OLD
REM 3a. Go to a real project
cd /d C:\Users\shiva\Projects\PaimanaLogIn_Dev_FullScreen
REM 3b. Reinstall its own packages
npm ci
REM 3c. Must show one version, from this project only; then run its tests
npm ls @playwright/test
REM 4a. When the tests run: delete the old packages folder for good
rmdir /s /q "%USERPROFILE%\node_modules_OLD"
REM 4b. Delete the old package files
del "%USERPROFILE%\package.json.OLD" "%USERPROFILE%\package-lock.json.OLD"
```

If a project needed a package from the stray copy (for example `allure-playwright`), install it in that project: `npm i -D allure-playwright`.

### 1.6 Health check script

**Optional, recommended** on a new PC or when "nothing works". Save the script inside the project folder and run it there. It checks the folder, Node.js, the project files, the Playwright version against the latest, and the stray copy.

PowerShell: save as `check-setup.ps1`, run with `powershell -ExecutionPolicy Bypass -File .\check-setup.ps1`

```powershell
# check-setup.ps1: run from INSIDE a Playwright project folder

# ---------- 1. Which folder am I in? ----------
Write-Host "=== Current folder ==="
# Print the current folder path
(Get-Location).Path

# ---------- 2. Is Node.js installed? ----------
Write-Host "`n=== Node.js and npm ==="
# Get-Command finds node on the PATH; nothing found means not installed
if (Get-Command node -ErrorAction SilentlyContinue) { node -v } else { Write-Host 'Node.js NOT installed' }
# npm.cmd avoids the "running scripts is disabled" block on npm.ps1
npm.cmd -v

# ---------- 3. Am I in a Playwright project folder? ----------
Write-Host "`n=== Project files ==="
# Every Node project has a package.json in its main folder
if (Test-Path package.json) { 'OK: package.json found' } else { 'MISSING: package.json - wrong folder?' }
# A Playwright project has playwright.config.ts or playwright.config.js
if (Test-Path playwright.config.*) { 'OK: playwright config found' } else { 'MISSING: playwright config - wrong folder?' }
# npm ci puts Playwright in node_modules; check it is there
if (Test-Path node_modules\@playwright\test) { 'OK: @playwright/test installed' } else { 'MISSING: @playwright/test - run npm ci' }

# ---------- 4. Which Playwright version? ----------
Write-Host "`n=== Playwright: installed vs latest ==="
# Version in THIS project; --no-install stops npx from downloading a copy
npx.cmd --no-install playwright --version
# Newest version published on npm (needs internet); compare with the line above
npm.cmd view @playwright/test version

# ---------- 5. Is there a stray copy in the user folder? ----------
Write-Host "`n=== Stray install in user folder ==="
# A node_modules folder in C:\Users\<you> is picked up when you run from the wrong folder
if (Test-Path "$env:USERPROFILE\node_modules") { "WARNING: $env:USERPROFILE\node_modules exists - see section 1.5 F" } else { 'OK: none' }
```

Command Prompt: save as `check-setup.bat`, then double-click it or run `check-setup.bat`

```bat
@echo off
REM "@echo off" (above) must be the FIRST line: it hides the commands and these comments

REM ---------- 1. Which folder am I in? ----------
REM Print a heading line
echo === Current folder ===
REM "cd" with nothing after it prints the current folder path
cd
REM Print an empty line between sections
echo.

REM ---------- 2. Is Node.js installed? ----------
echo === Node.js and npm ===
REM Print the Node.js version; "||" runs the second command only if the first fails
node -v || echo Node.js NOT installed
REM "call" is required before npm/npx in a .bat file, otherwise the script stops here
call npm -v
REM Print an empty line between sections
echo.

REM ---------- 3. Am I in a Playwright project folder? ----------
echo === Project files ===
REM Every Node project has a package.json in its main folder
if exist package.json (echo OK: package.json found) else (echo MISSING: package.json - wrong folder?)
REM A Playwright project has playwright.config.ts or playwright.config.js
if exist playwright.config.ts (echo OK: playwright.config.ts found) else if exist playwright.config.js (echo OK: playwright.config.js found) else (echo MISSING: playwright config - wrong folder?)
REM npm ci puts Playwright in node_modules; check it is there
if exist node_modules\@playwright\test (echo OK: @playwright/test installed) else (echo MISSING: @playwright/test - run npm ci)
REM Print an empty line between sections
echo.

REM ---------- 4. Which Playwright version? ----------
echo === Playwright: installed vs latest ===
REM Version in THIS project; --no-install stops npx from downloading a copy
call npx --no-install playwright --version
REM Newest version published on npm (needs internet); compare with the line above
call npm view @playwright/test version
REM Print an empty line between sections
echo.

REM ---------- 5. Is there a stray copy in the user folder? ----------
echo === Stray install in user folder ===
REM A node_modules folder in C:\Users\<you> is picked up when you run from the wrong folder
if exist "%USERPROFILE%\node_modules" (echo WARNING: %USERPROFILE%\node_modules exists - see section 1.5 F) else (echo OK: none)

REM Keep the window open until a key is pressed, so the results can be read
pause
```

What a healthy result looks like:

| Check | Good result | If not |
| --- | --- | --- |
| Node.js | v22, v24 or v26 | Install or upgrade ([1.4](#14-prerequisites-nodejs-npm-and-npx)) |
| Config file | One `playwright.config.*` found | Go to the right folder ([1.3](#13-check-you-are-in-the-right-folder)) |
| `@playwright/test` | Installed | `npm ci` |
| Installed vs latest | Same, or a known older version | Upgrade when tests pass ([2.9](#29-upgrade-and-clean-up)) |
| `npm ls @playwright/test` | One version only | Run from the project folder; remove the stray copy (1.5 F) |
| User-folder `node_modules` | None | [1.5 F](#f-remove-a-stray-install-from-your-user-folder) |

### 1.7 UAT portal: Basic Auth and the .env file

**Mandatory for `https://iigdev.uatnegd.online`.** Before the PAIMANA login page, the server shows a browser **"Sign in" pop-up** (HTTP Basic Authentication). It is not a JavaScript pop-up, and Playwright's browsers never display it. Without the credentials every test fails at once with `net::ERR_INVALID_AUTH_CREDENTIALS` (Chromium), an empty title or a missing `#login-email` (Firefox, WebKit), and `Expected: 200, Received: 401` in API tests.

**Step 1 (mandatory): pass the credentials in the config.** Inside `use: { ... }` of `playwright.config.ts` or `.js`:

```ts
use: {
  // Base URL so tests can call page.goto('/home')
  baseURL: 'https://iigdev.uatnegd.online',
  // Answers the server's Basic Auth pop-up, for browser tests AND the request (API) fixture
  httpCredentials: {
    // Values come from the .env file (step 2); '' avoids a crash when one is missing
    username: process.env.BASIC_AUTH_USER ?? '',
    password: process.env.BASIC_AUTH_PASS ?? '',
  },
},
```

The config must load `.env` at the top. In a TypeScript (CommonJS) config:

```ts
// Read variables from the .env file next to this config
import dotenv from 'dotenv';
// Build an absolute path to .env
import path from 'path';
// Load .env into process.env before the config below is read
dotenv.config({ path: path.resolve(__dirname, '.env') });
```

In a JavaScript ES-module config (`"type": "module"`), `__dirname` does not exist; use one line instead:

```js
// Load .env from the folder Playwright is started in (the project folder)
import 'dotenv/config';
```

If `dotenv` is missing: `npm i -D dotenv`.

**Step 2 (mandatory): create `.env` in the project folder.** Use the plain password here; `%40`-style encoding is only for URLs.

```ini
# Basic Auth login for the UAT server pop-up (ask the team for the values)
BASIC_AUTH_USER=admin
# The password exactly as it is, no quotes and no URL encoding
BASIC_AUTH_PASS=<password>
```

**Step 3 (mandatory): keep secrets out of Git.** Add to `.gitignore`:

```gitignore
# Local secrets: Basic Auth and other credentials
.env
# Environment files of projects that use an env/ folder
env/.env.*
# Saved login sessions (cookies, tokens)
playwright/.auth/
```

**Step 4: run.** Nothing extra is needed once `.env` exists. To try values without a `.env`, set them for this terminal only:

```powershell
# Basic Auth for this PowerShell window only
$env:BASIC_AUTH_USER = 'admin'
# Single quotes keep characters such as , and @ exactly as typed
$env:BASIC_AUTH_PASS = '<password>'
# Smoke tests, Chromium only, 2 at a time
npx playwright test --project=chromium -g "@smoke" --workers=2
```

```bat
REM Basic Auth for this Command Prompt window only (no spaces around =)
set BASIC_AUTH_USER=admin
REM The password exactly as it is
set BASIC_AUTH_PASS=<password>
REM Smoke tests, Chromium only, 2 at a time
npx playwright test --project=chromium -g "@smoke" --workers=2
```

One-line Command Prompt form: `set BASIC_AUTH_USER=admin&& set BASIC_AUTH_PASS=<password>&& npx playwright test --project=chromium -g "@smoke" --workers=2` (no space before `&&`, or the space becomes part of the value).

**Check:** if tests still say `ERR_INVALID_AUTH_CREDENTIALS`, the config does not read the variables:

```powershell
# Does the config contain httpCredentials and the variable names?
Select-String -Path playwright.config.* -Pattern 'httpCredentials','BASIC_AUTH','dotenv'
# Is the variable set in this window? Should print: admin
$env:BASIC_AUTH_USER
```

```bat
REM Does the config contain httpCredentials and the variable names?
findstr /n /i "httpCredentials BASIC_AUTH dotenv" playwright.config.*
REM Is the variable set in this window? Should print: admin
echo %BASIC_AUTH_USER%
```

Recording on this portal (codegen) needs the credentials too, in a different way: see [2.7](#27-record-and-explore-codegen).

## Part 2: Command reference

### 2.1 Execution commands

Every run is one command built from up to three parts, in any combination:

`npx playwright test` **[what: files, folders, lines]** **[which tests: -g title or tag]** **[which browsers: --project]** **[how: --headed, --workers …]**

| Mandatory / Optional | Before you run |
| --- | --- |
| Mandatory | Be in the project folder ([1.3](#13-check-you-are-in-the-right-folder)); otherwise you get `No tests found` or "second time" errors. |
| Mandatory (UAT portal) | Basic Auth login in `.env` ([1.7](#17-uat-portal-basic-auth-and-the-env-file)). |
| Optional, recommended | Add `--list` to any command below to see which tests it **would** run, without running them. |

The examples use PaimanaLogIn_Dev_FullScreen: files `tests/ui/home.spec.js`, `tests/ui/login/login.spec.js`, `tests/api/home.api.spec.js`; projects `chromium`, `firefox`, `webkit` (browsers) and `api` (no browser); tags `@smoke`, `@sanity`, `@regression`. Replace them with your own names; `npx playwright test --list` shows them. The commands are identical in PowerShell and Command Prompt; only the comment lines differ.

#### Quick matrix

| What to run | One browser | Several browsers | All browsers (every project in the config) |
| --- | --- | --- | --- |
| **All tests, all files** | `npx playwright test --project=chromium` | `npx playwright test --project=chromium --project=firefox` | `npx playwright test` |
| **One file** | `npx playwright test tests/ui/home.spec.js --project=chromium` | `npx playwright test tests/ui/home.spec.js --project=chromium --project=webkit` | `npx playwright test tests/ui/home.spec.js` |
| **Several files** | `npx playwright test tests/ui/home.spec.js tests/ui/login/login.spec.js --project=chromium` | add more `--project=` flags | `npx playwright test tests/ui/home.spec.js tests/ui/login/login.spec.js` |
| **One folder** | `npx playwright test tests/ui/login --project=chromium` | add more `--project=` flags | `npx playwright test tests/ui/login` |
| **One test (by line)** | `npx playwright test tests/ui/home.spec.js:18 --project=chromium` | add more `--project=` flags | `npx playwright test tests/ui/home.spec.js:18` |
| **One test (by title)** | `npx playwright test -g "MoSPI Admin can log in" --project=chromium` | add more `--project=` flags | `npx playwright test -g "MoSPI Admin can log in"` |
| **Several tests (by title)** | `npx playwright test -g "MoSPI Admin\|CPSE Nodal" --project=chromium` | add more `--project=` flags | `npx playwright test -g "MoSPI Admin\|CPSE Nodal"` |
| **By tag** | `npx playwright test --grep @smoke --project=chromium` | add more `--project=` flags | `npx playwright test --grep @smoke` |

In the table, `\|` is how a table shows `|`; type a plain `|` in the terminal.

#### A. All tests in all files

```powershell
# Every test in every file, on every project (browser) in the config
npx playwright test
# Same, but show the browser windows
npx playwright test --headed
# Same, one test at a time (slow PC, or tests that share data)
npx playwright test --workers=1
```

```bat
REM Every test in every file, on every project (browser) in the config
npx playwright test
REM Same, but show the browser windows
npx playwright test --headed
REM Same, one test at a time (slow PC, or tests that share data)
npx playwright test --workers=1
```

#### B. Single file, multiple files, folders

File and folder arguments are matched as text (in fact regular expressions) against each test file's path, so a part of a name is enough.

```powershell
# One file
npx playwright test tests/ui/home.spec.js
# Several files: list them with spaces in between
npx playwright test tests/ui/home.spec.js tests/ui/login/login.spec.js
# Every file in one folder (and its sub-folders)
npx playwright test tests/ui/login
# Several folders
npx playwright test tests/ui tests/api
# Every file whose path contains "home" (here: tests/ui/home.spec.js and tests/api/home.api.spec.js)
npx playwright test home
# Every file whose path contains "home" OR "login"
npx playwright test home login
```

```bat
REM One file
npx playwright test tests/ui/home.spec.js
REM Several files: list them with spaces in between
npx playwright test tests/ui/home.spec.js tests/ui/login/login.spec.js
REM Every file in one folder (and its sub-folders)
npx playwright test tests/ui/login
REM Several folders
npx playwright test tests/ui tests/api
REM Every file whose path contains "home" (here: tests/ui/home.spec.js and tests/api/home.api.spec.js)
npx playwright test home
REM Every file whose path contains "home" OR "login"
npx playwright test home login
```

#### C. Single test, multiple tests

| Way | Best for | Note |
| --- | --- | --- |
| `file:line` | One exact test | The line where `test(...)` starts (shown in error output, e.g. `home.spec.js:18:3`). A loop that creates several tests from one line runs **all** of them; use the title instead. |
| `-g "title"` (`--grep`) | One or several tests by name, including one case from a loop | Part of the title, not case-sensitive. A regular expression: `\|` means OR. |
| `--grep @tag` | A group of tests | Matches tags (`{ tag: '@smoke' }`) and title text. |
| `--grep-invert` | Everything except | Excludes matching tests. |
| `test.only(...)` in the code | Quick focus while writing | Temporary; remove before committing (CI fails on it). |

```powershell
# One test, by the line number where its test(...) starts
npx playwright test tests/ui/home.spec.js:18
# Two tests in the same file, by line numbers
npx playwright test tests/ui/home.spec.js:18 tests/ui/home.spec.js:28
# One test, by part of its title
npx playwright test -g "loads with the PAIMANA title"
# One case from a loop (all roles come from login.spec.js:12), by title
npx playwright test tests/ui/login/login.spec.js -g "MoSPI Admin can log in"
# Several tests by title: | means OR
npx playwright test -g "MoSPI Admin|CPSE Nodal|Sub-Admin"
# All tests with one tag
npx playwright test --grep @smoke
# Tests with either tag (OR)
npx playwright test --grep "@smoke|@sanity"
# Tests with both tags (AND)
npx playwright test --grep "(?=.*@smoke)(?=.*@regression)"
# Everything except one tag
npx playwright test --grep-invert @regression
# A tag, but leave out one test by title
npx playwright test --grep @smoke --grep-invert "Sub-Admin"
```

```bat
REM One test, by the line number where its test(...) starts
npx playwright test tests/ui/home.spec.js:18
REM Two tests in the same file, by line numbers
npx playwright test tests/ui/home.spec.js:18 tests/ui/home.spec.js:28
REM One test, by part of its title
npx playwright test -g "loads with the PAIMANA title"
REM One case from a loop (all roles come from login.spec.js:12), by title
npx playwright test tests/ui/login/login.spec.js -g "MoSPI Admin can log in"
REM Several tests by title: | means OR (keep the quotes, or Command Prompt treats | as a pipe)
npx playwright test -g "MoSPI Admin|CPSE Nodal|Sub-Admin"
REM All tests with one tag
npx playwright test --grep @smoke
REM Tests with either tag (OR)
npx playwright test --grep "@smoke|@sanity"
REM Tests with both tags (AND)
npx playwright test --grep "(?=.*@smoke)(?=.*@regression)"
REM Everything except one tag
npx playwright test --grep-invert @regression
REM A tag, but leave out one test by title
npx playwright test --grep @smoke --grep-invert "Sub-Admin"
```

#### D. Choose browsers

Each browser is a **project** in `playwright.config`; `--project` picks them by name. Without `--project`, every project runs, so one test runs once per browser (3 times with chromium, firefox and webkit). Projects run in parallel unless `--workers=1`.

```powershell
# One browser
npx playwright test --project=chromium
# Two browsers
npx playwright test --project=chromium --project=firefox
# All three browser projects, but not the api project
npx playwright test --project=chromium --project=firefox --project=webkit
# Only the API tests (the api project opens no browser)
npx playwright test --project=api
# Real Google Chrome / Microsoft Edge: only if the config has these projects (channel 'chrome' / 'msedge'); quote names with spaces
npx playwright test --project="Google Chrome" --project="Microsoft Edge"
# All projects, one test at a time, so the browsers run one after another
npx playwright test --workers=1
```

```bat
REM One browser
npx playwright test --project=chromium
REM Two browsers
npx playwright test --project=chromium --project=firefox
REM All three browser projects, but not the api project
npx playwright test --project=chromium --project=firefox --project=webkit
REM Only the API tests (the api project opens no browser)
npx playwright test --project=api
REM Real Google Chrome / Microsoft Edge: only if the config has these projects (channel 'chrome' / 'msedge'); quote names with spaces
npx playwright test --project="Google Chrome" --project="Microsoft Edge"
REM All projects, one test at a time, so the browsers run one after another
npx playwright test --workers=1
```

To add Chrome and Edge, put two projects in the config's `projects` list: `{ name: 'Google Chrome', use: { ...devices['Desktop Chrome'], channel: 'chrome' } }` and `{ name: 'Microsoft Edge', use: { ...devices['Desktop Edge'], channel: 'msedge' } }`, then install them once with `npx playwright install chrome` and `npx playwright install msedge` ([1.5 D](#d-install-commands-which-one-when)).

#### E. Combine: what + which tests + browsers + how

```powershell
# One test by title, Chromium only, browser visible
npx playwright test tests/ui/login/login.spec.js -g "MoSPI Admin can log in" --project=chromium --headed
# Smoke tests on Chromium and Firefox, 2 at a time
npx playwright test --grep @smoke --project=chromium --project=firefox --workers=2
# One folder, all browsers, stop at the first failure
npx playwright test tests/ui/login -x
# One test, step by step in the Inspector, Chromium only
npx playwright test tests/ui/home.spec.js:18 --project=chromium --debug
# Preview: which tests would the smoke + Chromium run pick? (runs nothing)
npx playwright test --grep @smoke --project=chromium --list
```

```bat
REM One test by title, Chromium only, browser visible
npx playwright test tests/ui/login/login.spec.js -g "MoSPI Admin can log in" --project=chromium --headed
REM Smoke tests on Chromium and Firefox, 2 at a time
npx playwright test --grep @smoke --project=chromium --project=firefox --workers=2
REM One folder, all browsers, stop at the first failure
npx playwright test tests/ui/login -x
REM One test, step by step in the Inspector, Chromium only
npx playwright test tests/ui/home.spec.js:18 --project=chromium --debug
REM Preview: which tests would the smoke + Chromium run pick? (runs nothing)
npx playwright test --grep @smoke --project=chromium --list
```

#### F. Re-run and focus

```powershell
# Only the tests that failed in the previous run
npx playwright test --last-failed
# Only test files changed since the last commit
npx playwright test --only-changed
# Run one test 5 times to prove it is stable
npx playwright test tests/ui/home.spec.js:18 --repeat-each=5
# Retry failures up to 2 times (a pass on retry is reported as flaky)
npx playwright test --retries=2
# Interactive: tick tests and browsers in a window, run with one click
npx playwright test --ui
```

```bat
REM Only the tests that failed in the previous run
npx playwright test --last-failed
REM Only test files changed since the last commit
npx playwright test --only-changed
REM Run one test 5 times to prove it is stable
npx playwright test tests/ui/home.spec.js:18 --repeat-each=5
REM Retry failures up to 2 times (a pass on retry is reported as flaky)
npx playwright test --retries=2
REM Interactive: tick tests and browsers in a window, run with one click
npx playwright test --ui
```

Without the terminal: change `test(` to `test.only(` (or `test.describe(` to `test.describe.only(`) and run `npx playwright test`; only those run. Remove `.only` before committing. In VS Code with the Playwright extension, the green ▶ next to a test runs just that test, and the Testing sidebar lets you tick the browser projects.

#### Run options reference

`npm run ...` commands exist only where `package.json` defines them (the main project, and any project that adds [2.14](#214-optional-npm-shortcuts)); `npx playwright ...` works in every project. All commands are identical in PowerShell and Command Prompt.

| Command | What it does / when to use it |
|---|---|
| `npm test` | = `npx playwright test`. The everyday run: 3 tests × 3 browsers = 9. Window or no window follows `DEFAULT_HEADLESS` in `playwright.config.js`. |
| `npm run test:headed` | Same run, browser windows always visible (Chromium maximized). Use it to watch what a test actually does. |
| `npm run test:headless` | Same run, no windows. Fastest; use before a commit. |
| `npm run test:chromium` | One browser only. The quickest feedback while writing a test. |
| `npm run report` | Opens `playwright-report/index.html` from the last run, with the attached full-page screenshot and any traces. |
| `npx playwright test --project=firefox`<br>`npx playwright test --project=webkit`<br>`npx playwright test --project=chromium --project=firefox` | Pick browsers by hand. webkit is Safari's engine. |
| `npx playwright test --workers=1` | One test at a time. Use when parallel runs interfere with each other or the laptop struggles with several browsers at once. |
| `npx playwright test --workers=50%` | Half the CPU cores. A middle ground on a busy laptop. |
| `npx playwright test --fully-parallel` | Also run tests **inside** one file in parallel (default: files in parallel, tests in a file one after another). |
| `npx playwright test --retries=2` | Retry failures. Separates flaky from broken: a test that passes on retry is reported as *flaky*, not *failed*. |
| `npx playwright test --repeat-each=5` | The opposite check: run every test 5 times to prove a green test is stable before trusting it. |
| `npx playwright test --last-failed` | Re-run only the tests that failed in the previous run. |
| `npx playwright test --only-changed` | Only test files changed since the last commit (uncommitted work). `--only-changed=main` compares against a branch instead. |
| `npx playwright test -x` | Stop at the first failure. Same as `--max-failures=1`. |
| `npx playwright test --max-failures=3` | Stop after 3 failures — saves time when the portal is down and everything will fail. |
| `npx playwright test --global-timeout=600000` | Abort the whole run after 10 minutes (milliseconds). |
| `npx playwright test -c other.config.js` | Use a different config file (`--config`). |

Flags stack, e.g. `npx playwright test tests/home.spec.js --project=chromium --headed`. The everyday smoke run on the UAT portal: `npx playwright test --project=chromium -g "@smoke" --workers=2` (Basic Auth from `.env`, [1.7](#17-uat-portal-basic-auth-and-the-env-file)).

### 2.2 Headless or headed, and window size

#### Headless or headed

Priority in the main project's `playwright.config.js` (`resolveHeadless()`), highest first:

1. **`CI` is set** (GitHub Actions, and Jenkins jobs that set it) → always headless: there is no screen.
2. **`HEADLESS` environment variable** → `true` or `false`, any case; any other value stops the run with `HEADLESS must be 'true' or 'false'`.
3. **`DEFAULT_HEADLESS`** → constant at the top of the config (currently `false` = windows visible).

| Task | PowerShell | Command Prompt |
| --- | --- | --- |
| Hide windows for this terminal | `$env:HEADLESS='true'` | `set HEADLESS=true` |
| Show windows for this terminal | `$env:HEADLESS='false'` | `set HEADLESS=false` |
| Print the current value (blank = not set) | `$env:HEADLESS` | `echo %HEADLESS%` |
| Back to `DEFAULT_HEADLESS` (do this when windows show or hide unexpectedly) | `Remove-Item Env:HEADLESS` | `set HEADLESS=` |
| Force windows for one run, any project | `npx playwright test --headed` | same |
| Main project: one run headed, Chromium maximized | `npm run test:headed` | same |
| PAIMANA_Playwright_1.1 only: visible browser | `$env:HEADED=1` | `set HEADED=1` |

#### Why maximizing fails on Jenkins, and the 1920×1080 fallback

- **Service mode (Session 0):** when Jenkins runs as a Windows Service, it has an isolated desktop with no real display; windows are clamped to about 1024×768 or hidden.
- **Interactive mode** (`java -jar jenkins.war`): windows appear on your desktop, but locking Windows (Win + L) suspends rendering and maximize calls fail.
- **Headless has no real window:** `--start-maximized` is ignored, so an explicit 1920×1080 viewport is used.

Reference sample. It follows the priority above: `CI` first, then `HEADLESS`, then the default. (Your real config also rejects invalid `HEADLESS` values instead of ignoring them.)

```javascript
// Playwright's config helper and the built-in device presets
import { defineConfig, devices } from '@playwright/test';

// Full-HD size used for headless runs and for Firefox/WebKit
const FULL_HD = { width: 1920, height: 1080 };
// Local default when neither CI nor HEADLESS is set: false = visible windows
const DEFAULT_HEADLESS = false;

// Decide headless or headed, in priority order
function resolveHeadless() {
  // 1. CI servers have no screen: always headless (beats HEADLESS)
  if (process.env.CI) return true;
  // 2. Read HEADLESS from the environment (Jenkins parameter or terminal)
  const fromEnv = process.env.HEADLESS?.trim().toLowerCase();
  // An explicit 'true' or 'false' wins over the default
  if (fromEnv === 'true') return true;
  if (fromEnv === 'false') return false;
  // 3. Nothing set: use the constant above
  return DEFAULT_HEADLESS;
}

// Work it out once, when the config loads
const HEADLESS = resolveHeadless();

// Window settings per browser engine
function getWindowSettings(browserName) {
  // Headless: fixed full-HD viewport on every engine
  if (HEADLESS) return { viewport: FULL_HD, launchOptions: {} };
  // Headed Chromium: no fixed viewport, maximize the real window
  if (browserName === 'chromium') {
    // null viewport = the page fills the maximized window; deviceScaleFactor must stay undefined
    return { viewport: null, deviceScaleFactor: undefined, launchOptions: { args: ['--start-maximized'] } };
  }
  // Headed Firefox and WebKit cannot maximize: fixed size instead
  return { viewport: FULL_HD, launchOptions: { args: ['--width=1920', '--height=1080'] } };
}

// The config itself
export default defineConfig({
  // Settings shared by all projects
  use: {
    // Result of resolveHeadless()
    headless: HEADLESS,
    // Record a trace only when a failed test is retried
    trace: 'on-first-retry',
    // Screenshot only for failed tests
    screenshot: 'only-on-failure',
  },
  // One project per browser; the window settings come AFTER the device preset so they win
  projects: [
    // Chromium (Chrome/Edge engine)
    { name: 'chromium', use: { ...devices['Desktop Chrome'], ...getWindowSettings('chromium') } },
    // Firefox
    { name: 'firefox', use: { ...devices['Desktop Firefox'], ...getWindowSettings('firefox') } },
    // WebKit (Safari engine)
    { name: 'webkit', use: { ...devices['Desktop Safari'], ...getWindowSettings('webkit') } },
  ],
});
```

#### Window size on your own laptop

Find your screen size first. In Chrome: reset zoom (**Ctrl + 0**), undock DevTools (**F12** > three dots > **Dock side** > **Undock into separate window**), maximize Chrome, then paste into the **Console**:

```js
// Page area of the browser window (Playwright calls this the viewport)
console.log('viewport:', window.innerWidth, 'x', window.innerHeight);
// Whole screen in CSS pixels, and the space left after the taskbar
console.log('screen:', screen.width, 'x', screen.height, '| available:', screen.availWidth, 'x', screen.availHeight);
// Windows display scaling: 1 = 100%, 1.25 = 125%, 1.5 = 150%
console.log('scale:', window.devicePixelRatio);
```

DevTools docked at the bottom makes the viewport height tiny, and Chrome zoom other than 100% changes the width; both give misleading numbers. **Settings > System > Display** shows the physical resolution and the scale: CSS size = resolution ÷ scale.

| Windows scaling (1920×1080 screen) | `screen.availWidth x availHeight` | Chromium: maximized page area | Firefox/WebKit: viewport that fits the screen |
| --- | --- | --- | --- |
| 100% | `1920 x 1032` | about `1920 x 945` | `{ width: 1850, height: 860 }` |
| 125% (this laptop) | `1536 x 816` | about `1536 x 730` | `{ width: 1466, height: 646 }` |
| 150% | `1280 x 672` | about `1280 x 585` | `{ width: 1210, height: 502 }` |

Rules behind the table: Chrome's tabs and address bar take about 85 px; a Firefox/WebKit window adds about 150 px of bars and opens about 45 px from the left, so their viewport is `availWidth - 70` by `availHeight - 170`.

Fixed size that matches this laptop (1920×1080 at 125%), for every browser and for headless runs. A device preset (`...devices['Desktop Chrome']`) sets its own 1280×720, so the size goes **after** it in each project:

```ts
// Page area of a maximized Chrome on a 1920x1080 laptop at 125% scaling
const laptopScreen = {
  // 1920 / 1.25 = 1536 wide; 864 high minus taskbar and Chrome bars = about 730
  viewport: { width: 1536, height: 730 },
  // Same sharpness as Windows 125% scaling
  deviceScaleFactor: 1.25,
};

// Inside defineConfig({ ... }): the laptop size goes after each device preset so it wins
projects: [
  // Chromium at laptop size
  { name: 'chromium', use: { ...devices['Desktop Chrome'], ...laptopScreen } },
  // Firefox at laptop size
  { name: 'firefox', use: { ...devices['Desktop Firefox'], ...laptopScreen } },
  // WebKit at laptop size
  { name: 'webkit', use: { ...devices['Desktop Safari'], ...laptopScreen } },
],
```

To check, add `console.log(await page.evaluate(() => `${innerWidth} x ${innerHeight} @ ${devicePixelRatio}`));` to any test and run it with `--project=chromium --headed`: it should print `1536 x 730 @ 1.25`.

| Goal | Setting | Works headless? |
| --- | --- | --- |
| Same size on every PC and in CI | Fixed `viewport` (+ `deviceScaleFactor`), as above | Yes |
| Real maximized Chrome/Edge window on your screen | `viewport: null`, `deviceScaleFactor: undefined`, `launchOptions: { args: ['--start-maximized'] }`, no device preset | No |
| Firefox/WebKit as large as the screen | Fixed viewport from the table above | Yes |
| Codegen window size | `--viewport-size="1536,730"` (1920,1080 runs off a 125% screen) | Not applicable |

### 2.3 Another environment

| Task | PowerShell | Command Prompt |
| --- | --- | --- |
| Point the same tests at another portal, then run | `$env:BASE_URL='https://other-env.example'; npm test` | `set BASE_URL=https://other-env.example&& npm test` |
| Check the current value | `$env:BASE_URL` | `echo %BASE_URL%` |
| Back to the dev portal | `Remove-Item Env:BASE_URL` | `set BASE_URL=` |

This works only when the config reads it: `baseURL: process.env.BASE_URL ?? 'https://iigdev.uatnegd.online'`. A config with a hard-coded `baseURL` ignores `BASE_URL`. Another portal may also need other Basic Auth values ([1.7](#17-uat-portal-basic-auth-and-the-env-file)).

### 2.4 Filter: run less

All commands are identical in PowerShell and Command Prompt.

| Command | What it does / when to use it |
|---|---|
| `npx playwright test tests/home.spec.js` | One file. |
| `npx playwright test tests/home.spec.js:12` | One test, by the line number of its `test(...)` call. |
| `npx playwright test home` | Every file whose path contains `home` (it's a pattern, not an exact name). |
| `npx playwright test -g "home page loads"` | By test title (substring, case-insensitive). |
| `npx playwright test --grep @smoke` | By tag. A tag exists only if a test declares it: `test('home page loads', { tag: '@smoke' }, async ({ page }) => ...)` |
| `npx playwright test --grep "@smoke|@login"` | Either tag (regular expression `|` = or). Keep the quotes in both shells. |
| `npx playwright test --grep-invert @slow` | Everything except a tag. |
| `npx playwright test --list` | Show which tests **would** run, without running them. First thing to try when a filter matches nothing or you see `No tests found`. |
| `npx playwright test --pass-with-no-tests` | Exit successfully when a filter matches nothing (default is to fail). Useful in scripts. |

### 2.5 Debug a failing test

| Command | What it does / when to use it |
|---|---|
| `npm run test:chromium -- tests/home.spec.js --headed` (main project)<br>`npx playwright test tests/home.spec.js --project=chromium --headed` (any project) | Narrow it down: one browser, one file, visible. The `--` passes the rest of the line through npm to Playwright. |
| `npx playwright test --debug` | Playwright Inspector: pause before every action, step through, see the locator being used. Best for "why does it not click / find it". |
| `npx playwright test tests/home.spec.js:12 --debug` | Debug just one test, by line number. Much faster than `--debug` on the whole suite. |
| `npx playwright test --ui` | UI mode: pick tests, watch them, time-travel through each step with the DOM and network. Best while writing a new test. |
| `npx playwright test --trace on` | Record a trace for every test (the config records one only on the first retry). |
| `npx playwright test --trace retain-on-failure` | Record for every test but keep the trace only for failures. Good default when hunting an intermittent failure. |
| `npx playwright show-trace test-results/<test-folder>/trace.zip`<br>`npx playwright show-trace` | Trace viewer (with a file picker when no path is given). A trace has every action, network call, console line and a screenshot per step: the most complete record of a failure, and shareable as one file. You can also drop a `trace.zip` onto https://trace.playwright.dev. |
| `npx playwright test --timeout=120000` | Give slow pages more time (milliseconds) for one run instead of editing the config. |
| `npx playwright test --reporter=line` | Compact one-line output. Useful in a narrow terminal or when pasting a log somewhere. |
| PowerShell: `$env:DEBUG='pw:api'; npx playwright test --project=chromium`<br>Command Prompt: `set DEBUG=pw:api&& npx playwright test --project=chromium` | Verbose log of every Playwright call. Use when a run hangs and you need to see the last thing it did. Afterwards: `Remove-Item Env:DEBUG` / `set DEBUG=`. |
| PowerShell: `$env:PWDEBUG='console'; npx playwright test --project=chromium --headed`<br>Command Prompt: `set PWDEBUG=console&& npx playwright test --project=chromium --headed` | Adds a `playwright` object to the browser DevTools console: try `playwright.$('text=Login')` or `playwright.inspect(...)` live on the page. Afterwards: `Remove-Item Env:PWDEBUG` / `set PWDEBUG=`. |

#### Inside UI mode

| Control | What it does / when to use it |
|---|---|
| Play triangle at top of the TESTS panel | Run everything. |
| Play button on a test row | Run just that test. |
| Eye icon | Watch mode: re-runs on file save. |
| Filter box | Type `@smoke` to filter by tag. |
| Actions panel | Lists every step; click one to time-travel. |
| Locator tab + target icon | Hover elements to generate locators. |
| Projects: chromium | Defaults to one browser; expand to add more. |

### 2.6 Where a failed run leaves evidence

| Location | What is there |
|---|---|
| `test-results/<test-name>/test-failed-1.png` | Screenshot at the moment of failure. |
| `test-results/<test-name>/error-context.md` | The page's accessibility tree at that moment (when present) — read it to find the right locator. |
| `test-results/<test-name>/trace.zip` | On a retry, or always with `--trace on`. |
| `playwright-report/index.html` | The HTML report (`npm run report`). Attachments such as the full-page screenshot from `home.spec.js` sit under each test. |

Both folders are rewritten on every run and are git-ignored. PaimanaLogIn_Dev_FullScreen also writes raw Allure results to `allure-results/`. Copy a file out before re-running if you want to keep it.

### 2.7 Record and explore (codegen)

Codegen opens two windows: a **browser**, where every click and fill is recorded, and the **Playwright Inspector**, which shows the generated code live. The terminal stays busy until you close the browser window; that is normal. The generated code is raw material for `pages/` and `tests/`, not a finished test.

#### Record a new test, step by step

| # | Mandatory / Optional | Command / action | What it does / when to use it |
| --- | --- | --- | --- |
| 1 | Mandatory | Be in the project folder ([1.3](#13-check-you-are-in-the-right-folder)) | From another folder npx offers to download a separate Playwright: answer `n`. |
| 2 | Mandatory, once | `npx playwright install chromium` | Codegen uses Chromium by default. Skip if [1.5 A](#a-existing-project-or-fresh-clone) is done. |
| 3 | Mandatory | `npx playwright codegen https://iigdev.uatnegd.online/home` | Start recording. On the UAT portal this fails with `ERR_INVALID_AUTH_CREDENTIALS` until you add the Basic Auth login: use the commands in [Record a site behind Basic Auth](#record-a-site-behind-basic-auth). Add `--ignore-https-errors` if the certificate is rejected. |
| 4 | Mandatory | Click, type, select in the browser | Each action appears in the Inspector. Act slowly: wait for each page to load before the next click. Click **and** type: a click alone records no `.fill()`. |
| 5 | Mandatory | Browser toolbar > **Assert visibility / Assert text / Assert value / Assert snapshot**, then click the element | This is how a recording gets `expect(...)` lines; without them it only proves nothing crashed. |
| 6 | Optional | Inspector > **Pick locator**, hover an element | Shows the locator Playwright would use (`getByRole`, `getByLabel`, `getByText`…). Copy it into a page object. |
| 7 | Optional | Inspector > **Record** button | Pause and resume recording, for example to scroll around without generating noise. |
| 8 | Optional | Inspector > **Target** dropdown | Output language. Keep **Test Runner (JavaScript)** for the JavaScript projects (= `--target=playwright-test`); TypeScript projects use the same code. |
| 9 | Optional | Start with `-o tests/new-flow.spec.js` instead of copying | Writes the code to a file as you record. The file is overwritten without asking on every run with the same `-o`. Safer: record to a scratch file and copy the useful parts. |
| 10 | Mandatory | Close the **browser window** | Ends the session and writes any `--save-storage` / `--save-har` files. Ctrl+C in the terminal can leave those files empty. |
| 11 | Mandatory | Clean up the code | Locators into a page object; `page.goto('/home')` instead of the full URL (uses `baseURL`); credentials from `process.env`; add a tag (`{ tag: '@smoke' }`); delete redundant clicks. |
| 12 | Mandatory | `npx playwright test tests/new-flow.spec.js --project=chromium --headed` | Watch it run once in one browser. |
| 13 | Optional, recommended | `npx playwright test tests/new-flow.spec.js --repeat-each=5` | Prove it is stable before committing, then run all browsers. |

#### Record a site behind Basic Auth

The browser "Sign in" pop-up of `iigdev.uatnegd.online` never appears in a Playwright browser, and codegen does **not** read `playwright.config` (so `httpCredentials` from [1.7](#17-uat-portal-basic-auth-and-the-env-file) does not help here). Two ways:

**Option 1 (quick): credentials in the URL.** Format `https://USER:PASSWORD@host/path`, always in double quotes. Special characters in the password must be URL-encoded:

| Character | Write it as | Character | Write it as |
| --- | --- | --- | --- |
| `@` | `%40` | `/` | `%2F` |
| `,` | `%2C` | `%` | `%25` |
| `:` | `%3A` | `&` | `%26` |
| `#` | `%23` | space | `%20` |

Encode any password with Node: `node -e "console.log(encodeURIComponent(process.argv[1]))" "<password>"`

```powershell
# Encoded password for this PowerShell window only (single quotes keep % and , as typed)
$env:BA_PASS = '<encoded-password>'
# Record on the portal; $() puts the variable into the URL
npx playwright codegen "https://admin:$($env:BA_PASS)@iigdev.uatnegd.online/home"
```

```bat
REM Encoded password for this Command Prompt window only
set BA_PASS=<encoded-password>
REM Record on the portal; %BA_PASS% is replaced by the value
npx playwright codegen "https://admin:%BA_PASS%@iigdev.uatnegd.online/home"
```

In a `.bat` file, double every `%` that belongs to the password (`%40` becomes `%%40`). Never save the real password in a file that goes into Git. If the URL form still says `ERR_INVALID_AUTH_CREDENTIALS` with the right password, use Option 2.

**Option 2 (reliable): record from a helper test** that uses the config's `httpCredentials`. Create `tests/record.spec.js` (or `.ts`), then run it headed and press **Record** in the Inspector:

```js
// tests/record.spec.js: a helper for recording, not a real test (do not commit it)
import { test } from '@playwright/test';

// One helper test; the config's httpCredentials answers the Basic Auth pop-up
test('record steps', async ({ page }) => {
  // Open the portal through baseURL from the config
  await page.goto('/home');
  // Stop here and open the Playwright Inspector; press Record and continue by hand
  await page.pause();
});
```

```powershell
# Run only the helper test, Chromium, visible (needs .env from section 1.7)
npx playwright test tests/record.spec.js --project=chromium --headed
```

```bat
REM Run only the helper test, Chromium, visible (needs .env from section 1.7)
npx playwright test tests/record.spec.js --project=chromium --headed
```

The PAIMANA login form also has a **CAPTCHA**, which changes on every load: a recording replays the text you typed and fails next time. Record the screens after login, and log in through the project's own login code (`readCaptcha()`) or a saved session.

#### Record as a logged-in user

Log in once, save the session, reuse it so later recordings start on the dashboard. On the UAT portal, add the Basic Auth URL form above to these commands.

| # | Mandatory / Optional | Command / action | What it does / when to use it |
| --- | --- | --- | --- |
| 1 | Mandatory | Add `playwright/.auth/` to `.gitignore` | The saved file holds live cookies and tokens. **Never commit it.** Check: `git check-ignore -v playwright/.auth/cpse.json` must print a rule. |
| 2 | Mandatory | `npx playwright codegen --save-storage=playwright/.auth/cpse.json https://iigdev.uatnegd.online/home` | Record with saving switched on. |
| 3 | Mandatory | Log in with **test** credentials and wait for the landing page | The session is captured from the state at the end. |
| 4 | Mandatory | **Close the browser window** | `cpse.json` is written only on close. |
| 5 | Mandatory | `dir playwright\.auth` | `cpse.json` must exist and not be 0 bytes. |
| 6 | Optional | `npx playwright codegen --load-storage=playwright/.auth/cpse.json https://iigdev.uatnegd.online/home` | Record further flows already logged in. |
| 7 | Optional | In a spec: `test.use({ storageState: 'playwright/.auth/cpse.json' });` | Tests in that file start logged in. Or set `storageState` under a project's `use:` in the config. |
| 8 | When needed | Repeat step 2 when recordings land on the login page again | Sessions expire. Permanent fix: a setup project that logs in on every run ([L3.2](#l32-authentication-log-in-once-reuse-everywhere)). |

To make one spec ignore a saved session (for example login-page tests): `test.use({ storageState: { cookies: [], origins: [] } });`

#### Continue recording from inside a test

| Mandatory / Optional | Command / action | What it does / when to use it |
| --- | --- | --- |
| Mandatory | Add `await page.pause();` in the test where recording should start | Stops the test there and opens the Inspector. |
| Mandatory | `npx playwright test tests/home.spec.js --project=chromium --headed` | Runs up to `page.pause()`; press **Record** in the Inspector and continue by hand. The test's own login and navigation do the setup. |
| Mandatory | Remove `page.pause()` before committing | Otherwise headless and CI runs hang until timeout. |

VS Code: the *Playwright Test for VS Code* extension has **Record new**, **Record at cursor** and **Pick locator** in the Testing sidebar: the same codegen, but the code lands in the open file.

#### Codegen options

`npx playwright codegen [options] [url]` — every option below also works with `npx playwright open`.

> **Quoting (both shells):** quote any value containing a comma or space (`"1536,730"`, `"iPhone 14"`). Unquoted, PowerShell treats the comma as an array separator and Playwright receives the wrong value. Write long commands on one line, or continue a line with a backtick `` ` `` in PowerShell and `^` in Command Prompt (never `\`). On the UAT portal, add the Basic Auth login to the URL ([above](#record-a-site-behind-basic-auth)).

**Output**

| Command | What it does / when to use it |
|---|---|
| `npx playwright codegen -o tests/login.spec.js <url>` | Write the code to a file (`--output`). |
| `npx playwright codegen --target=playwright-test <url>` | Language. Default for this project. Others: `javascript` (plain script, no test runner), `python`, `python-async`, `python-pytest`, `csharp`, `csharp-mstest`, `csharp-nunit`, `java`, `java-junit`. |
| `npx playwright codegen --test-id-attribute=data-qa <url>` | Which attribute `getByTestId` uses, if the portal uses `data-qa` / `data-test` instead of `data-testid`. |

**Browser**

| Command | What it does / when to use it |
|---|---|
| `npx playwright codegen -b firefox <url>` | Engine: `chromium` (`cr`), `firefox` (`ff`), `webkit` (`wk`). |
| `npx playwright codegen --channel=msedge <url>` | Branded browser: `chrome`, `msedge`, `chrome-beta`, `msedge-dev` … (install it first, [1.5 D](#d-install-commands-which-one-when)). |
| `npx playwright codegen --user-data-dir=.\.codegen-profile <url>` | Persistent profile: cookies, extensions and history survive between codegen runs. Git-ignore the folder. |
| `npx playwright codegen --timeout=10000 <url>` | Action timeout in milliseconds. |

**Session and network**

| Command | What it does / when to use it |
|---|---|
| `npx playwright codegen --save-storage=playwright/.auth/cpse.json <url>` | Save cookies + localStorage when the window closes. |
| `npx playwright codegen --load-storage=playwright/.auth/cpse.json <url>` | Start with a saved session. |
| `npx playwright codegen --save-har=network.har <url>` | Record all network traffic to a HAR file (for mocking with `page.routeFromHAR`). |
| `npx playwright codegen --save-har=api.har --save-har-glob="**/api/**" <url>` | Record only matching URLs. |
| `npx playwright codegen --ignore-https-errors <url>` | Accept self-signed / invalid certificates (common on UAT). |
| `npx playwright codegen --proxy-server=http://proxy:3128 <url>` | Route through a proxy. `--proxy-bypass=".internal.local"` for exceptions. |
| `npx playwright codegen --block-service-workers <url>` | Disable service workers, so network requests are visible/recordable. |

**Emulation**

| Command | What it does / when to use it |
|---|---|
| `npx playwright codegen --device="iPhone 14" <url>` | Mobile size, touch and user agent. Device names: `node -e "console.log(Object.keys(require('playwright-core').devices).join('\n'))"` |
| `npx playwright codegen --viewport-size="1536,730" <url>` | Exact page size. `"1536,730"` fits a 1920×1080 laptop at 125% scaling; `"1920,1080"` only fits a 100% screen ([2.2](#window-size-on-your-own-laptop)). |
| `npx playwright codegen --color-scheme=dark <url>` | `light` or `dark`. |
| `npx playwright codegen --geolocation="28.6139,77.2090" <url>` | Location (New Delhi here); grants the permission automatically. |
| `npx playwright codegen --lang=en-IN <url>` | Browser locale. |
| `npx playwright codegen --timezone="Asia/Kolkata" <url>` | Time zone. |
| `npx playwright codegen --user-agent="MyAgent/1.0" <url>` | Custom user agent. |

**Combined example** (one line):

```powershell
# Record logged in, accept the UAT certificate, laptop size, Indian time zone and locale, write to a file
npx playwright codegen --load-storage=playwright/.auth/cpse.json --ignore-https-errors --viewport-size="1536,730" --timezone="Asia/Kolkata" --lang=en-IN -o tests/new-flow.spec.js https://iigdev.uatnegd.online/home
```

```bat
REM Record logged in, accept the UAT certificate, laptop size, Indian time zone and locale, write to a file
npx playwright codegen --load-storage=playwright/.auth/cpse.json --ignore-https-errors --viewport-size="1536,730" --timezone="Asia/Kolkata" --lang=en-IN -o tests/new-flow.spec.js https://iigdev.uatnegd.online/home
```

#### Codegen tips

- **Click AND type.** Clicking alone records `.click()` with no `.fill()`.
- **`.first()` and `.nth(1)` in generated code** mean several elements matched the same name. Replace them with scoped locators; index positions break as soon as the page changes.
- **Prefer `getByRole()` over XPath.** Role locators survive layout and styling changes far better.
- **Captchas cannot be automated.** Ask the dev team to disable the CAPTCHA on UAT, or log in manually once with `--save-storage` and reuse it with `--load-storage`.
- **`-o` overwrites the file without asking.** Run it from the project folder or the path will not exist. Safer pattern: record to a scratch file (`-o codegen-output.js`), copy the useful parts into a real spec by hand, and git-ignore the scratch file.

#### Explore without recording

| Command | What it does / when to use it |
|---|---|
| `npx playwright open https://iigdev.uatnegd.online/home` | A browser with the Playwright inspector attached and no code generation — for exploring a page and trying locators. |
| `npx playwright open --load-storage=playwright/.auth/cpse.json https://iigdev.uatnegd.online/home` | Explore as the logged-in user. |
| `npx playwright screenshot https://iigdev.uatnegd.online/home home.png` | Quick screenshot from the command line. Add `--full-page`, `--wait-for-timeout=3000`, `--wait-for-selector="h1"` or `--device="iPhone 14"` as needed. |
| `npx playwright pdf https://iigdev.uatnegd.online/home home.pdf` | Save the page as PDF (Chromium only). |

### 2.8 Reports, snapshots and CI-style runs

All commands are identical in PowerShell and Command Prompt.

| Command | What it does / when to use it |
|---|---|
| `npx playwright test --reporter=list` | One line per test (default locally). |
| `npx playwright test --reporter=dot` | One character per test. Minimal. |
| `npx playwright test --reporter=html` | HTML report only. |
| `npx playwright test --reporter=json > results.json` | Machine-readable results. |
| `npx playwright test --reporter=junit > results.xml` | JUnit XML for Jenkins / Azure DevOps. |
| `npx playwright test --reporter=list,html` | Several reporters in one run. |
| `npx playwright show-report` | Same as `npm run report`. |
| `npx playwright show-report playwright-report --port 9323` | Pick the port (if 9323 is busy). Add `--host 0.0.0.0` to open it from another device on the network. |
| `npx playwright test --shard=1/3` | Run a third of the suite. Used to split CI across several machines (`2/3`, `3/3` on the others). |
| `npx playwright test --reporter=blob` then `npx playwright merge-reports --reporter=html ./blob-report` | Combine sharded results into one HTML report. |
| `npx playwright test --forbid-only` | Fail if a `test.only` is present — what CI does. Run it locally before pushing. |
| `npx playwright test --fail-on-flaky-tests` | Treat "passed on retry" as a failure. |
| `npx playwright test --output=results` | Write evidence to `results/` instead of `test-results/`. |
| `npx playwright test --quiet` | Hide the tests' own `console.log` output. |
| `npx playwright test --no-deps` | Skip dependency projects (e.g. an auth `setup` project) — only if you add one. |
| `npx playwright test --update-snapshots` | (`-u`) Rewrite screenshot baselines that changed — only after checking the change is intended. `=all`, `=changed`, `=missing`, `=none` control which. |
| `npx playwright test --ignore-snapshots` | Skip screenshot comparisons for one run. |

### 2.9 Upgrade and clean up

**Optional, and only when the tests pass on the current versions**, so a new failure clearly comes from the upgrade. Upgrade one thing at a time: Node.js first ([1.4](#14-prerequisites-nodejs-npm-and-npx)), then Playwright.

#### Check how far behind Playwright is

The commands are identical in both shells.

```powershell
# Version this project uses now
npx --no-install playwright --version
# Newest version on npm
npm view @playwright/test version
# Side-by-side comparison; no output means up to date
npm outdated @playwright/test
```

```bat
REM Version this project uses now
npx --no-install playwright --version
REM Newest version on npm
npm view @playwright/test version
REM Side-by-side comparison; no output means up to date
npm outdated @playwright/test
```

Example output from PaimanaLogIn_Dev_FullScreen:

```text
Package           Current  Wanted  Latest  Location                       Depended by
@playwright/test   1.63.0  1.65.2  1.65.2  node_modules/@playwright/test  allure-playwright
@playwright/test   1.63.0  1.65.2  1.65.2  node_modules/@playwright/test  PaimanaLogIn_Dev_FullScreen
```

| Column | Meaning |
| --- | --- |
| Current | Installed in `node_modules` now (1.63.0) |
| Wanted | Highest version the `package.json` range allows; `^1.63.0` allows any 1.x, so 1.65.2 |
| Latest | Newest version on npm (1.65.2) |
| Depended by | Who needs it. Two rows because the project and `allure-playwright` share one copy; it is not installed twice |

#### Upgrade Playwright in a project

Read the [release notes](https://playwright.dev/docs/release-notes) first: 1.65 has breaking changes and needs Node 22, 24 or 26.

```powershell
# 1. Upgrade the test runner, plus Allure so the two stay compatible (drop allure-playwright if unused)
npm i -D @playwright/test@latest allure-playwright@latest
# 2. Download the browsers this version needs (mandatory after every upgrade)
npx playwright install
# 3. Confirm the new version
npx --no-install playwright --version
# 4. Nothing should be listed now
npm outdated @playwright/test
# 5. Smoke tests on one browser to check nothing broke
npx playwright test --project=chromium -g "@smoke" --workers=2
```

```bat
REM 1. Upgrade the test runner, plus Allure so the two stay compatible (drop allure-playwright if unused)
npm i -D @playwright/test@latest allure-playwright@latest
REM 2. Download the browsers this version needs (mandatory after every upgrade)
npx playwright install
REM 3. Confirm the new version
npx --no-install playwright --version
REM 4. Nothing should be listed now
npm outdated @playwright/test
REM 5. Smoke tests on one browser to check nothing broke
npx playwright test --project=chromium -g "@smoke" --workers=2
```

Step 1 also updates `package.json` and `package-lock.json`: commit both, so teammates and CI get the same version with `npm ci`. If CI uses the Playwright Docker image, change its tag to match (for example `mcr.microsoft.com/playwright:v1.65.2-noble`).

**Roll back** if something breaks:

```powershell
# Back to the exact version that worked
npm i -D @playwright/test@1.63.0
# Browsers for that version
npx playwright install
```

```bat
REM Back to the exact version that worked
npm i -D @playwright/test@1.63.0
REM Browsers for that version
npx playwright install
```

#### Clean up

| Task | PowerShell | Command Prompt |
| --- | --- | --- |
| Which packages have newer versions | `npm outdated` | same |
| Must show exactly one version (two copies cause `did not expect test() to be called here`) | `npm ls @playwright/test` | same |
| Clear Playwright's compile cache (not the browsers), when an edit seems ignored | `npx playwright clear-cache` | same |
| Remove the browsers of this version (about 1 GB) | `npx playwright uninstall` | same |
| Remove browsers of **every** Playwright version on this PC | `npx playwright uninstall --all` | same |
| Reset a broken `node_modules` | `Remove-Item -Recurse -Force node_modules; npm ci` | `rmdir /s /q node_modules && npm ci` |
| Wipe old evidence and reports | `Remove-Item -Recurse -Force test-results, playwright-report` | `rmdir /s /q test-results playwright-report` |

Browsers that no installed Playwright version needs any more are removed automatically the next time `npx playwright install` runs. A side effect: an older project on the same PC may then print "Removing unused browser" or `Executable doesn't exist` and need its own `npx playwright install` again.

### 2.10 Git and CI

Git commands are identical in PowerShell and Command Prompt, for GitHub and for OpenForge.

#### Everyday

| Command | What it does / when to use it |
|---|---|
| `git status --short` | What changed: `M` modified, `D` deleted, `??` new. Long form: `git status`. |
| `git add -A` | Stage everything, including deletions. `git add .` does the same from the project root. **Not** `git add ..` — two dots is the parent folder, which is outside the repository. |
| `git commit -m "message"` | Record it. A push uploads **commits**, never loose changes — uncommitted work stays local however often you push. |
| `git push` | Upload the committed work — see [Push](#push-which-command-when) for which form to use. |
| `git pull` | Bring down changes from GitHub. |
| `git log --oneline -5` | Last five commits — is today's work in one? |
| `git diff` | Unstaged changes, line by line. |
| `git restore <file>` | Throw away local changes to one file. |
| `git check-ignore -v playwright/.auth/cpse.json` | Confirms the session file is ignored (prints the `.gitignore` rule). No output = it would be committed — fix `.gitignore` first. |

#### Push: which command, when

| Command | When | What happens |
|---|---|---|
| `git push` | Every day, once the branch is linked to GitHub (after its first `-u` push). | Uploads the new commits of the current branch to the branch it tracks. On a branch that is **not** linked yet it stops with `fatal: The current branch main has no upstream branch` and uploads nothing — even right after a successful commit. |
| `git push -u origin main` | The **first** push of a branch: a brand-new repository, or a new local branch GitHub has never seen. | Uploads the branch **and** links it (`-u` = `--set-upstream`), so plain `git push` and `git pull` work from then on. Confirms with `branch 'main' set up to track 'origin/main'`. Once per branch, not once per repository. |
| `git push --set-upstream origin main` | Same situation — this is the long spelling Git prints in the error message. | Identical to `-u`. |
| `git push origin main` | A one-off push you don't want to link, e.g. a throwaway branch. | Uploads, but the branch stays unlinked, so plain `git push` keeps failing. Prefer `-u` once. |
| `git push --dry-run` | Before a push you are unsure about. | Shows what would be uploaded; uploads nothing. |
| `git branch -vv` | To know in advance whether plain `git push` will work. | Lists local branches with the remote branch each one tracks, e.g. `main ... [origin/main]`. No bracket = not linked → use `-u`. |
| `git config --global push.autoSetupRemote true` | Once on this PC, if you'd rather never type `-u`. | Plain `git push` links a new branch automatically (the setting Git itself suggests in the error). |
| `git push --force-with-lease` | Only after you rewrote commits that were already pushed (`git commit --amend`, a rebase), and only on **your own** branch. | Replaces the remote branch with yours, but refuses if someone else pushed in between. Never on a shared `main`; never plain `--force`. |

A browser sign-in window may open on the first push to a repository: use the account that owns it. Every push to `main` also starts the GitHub Actions run (see [CI](#ci)).

#### First push to a new repository

In this order:

1. `git remote -v` — connected? Must print `origin` → the repo URL.
2. `git status --short` — anything listed here is **not** going up yet.
3. `git add -A` — stage it all. (Expect `LF will be replaced by CRLF` warnings on Windows; they are harmless — see [3.10](#310-git-github-and-openforge).)
4. `git commit -m "message"` — commit it. The summary line (`20 files changed, 652 insertions(+), 229 deletions(-)`) is your check that everything was included.
5. `git push -u origin main` — upload and link local `main` to GitHub `main`. From now on plain `git push` is enough.

#### Remote

The GitHub address this folder pushes to. The repository is https://github.com/ShivamPandit1213/PlaywrightProjectName.

| Command | What it does | Fails when |
|---|---|---|
| `git remote -v` | Show it. Empty output = no remote at all. | — |
| `git remote add origin <url>` | Connect. | `origin` already exists |
| `git remote set-url origin <url>` | Change. | there is no `origin` |
| `git remote remove origin` | Disconnect. | there is no `origin` |

`remove` and `set-url` print **nothing** on success. After any of them run `git remote -v` instead of repeating the command: a second `remove`, or a `set-url` after a `remove`, only says `No such remote 'origin'`. Names are exact — `origine` is not `origin`; Tab completes them.

#### CI

`.github/workflows/playwright.yml` runs on every push and pull request to `main`: `npm ci`, install browsers, `npx playwright test`, upload `playwright-report/`.

- `CI=true` there, so it is always headless, 1 worker, 2 retries, and a committed `test.only` fails the build (`forbidOnly`).
- Results: repository → **Actions** tab → the run → `playwright-report` artifact (download, unzip, open `index.html`).
- Fails on GitHub but passes here? First suspect: GitHub's servers cannot reach `iigdev.uatnegd.online` (private network / VPN).
- Tests that need a login: `playwright/.auth/cpse.json` and `.env` are not in the repository, so CI has no session and no Basic Auth. Store `BASIC_AUTH_USER` / `BASIC_AUTH_PASS` and test logins as repository **Secrets** (Settings → Secrets and variables → Actions) and log in from a setup project.
- Jenkins instead of GitHub Actions: see [2.11](#211-jenkins-jobs).

### 2.11 Jenkins jobs

Two jobs run the same suite of the main project. The **headless** job is the recommended default; the **headed** job needs Jenkins started interactively and an unlocked desktop ([2.2](#why-maximizing-fails-on-jenkins-and-the-19201080-fallback)).

#### Jenkins headless job

Runs in the background at 1920×1080, unaffected by screen locks or remote-desktop disconnects. Classic Windows jobs use an **Execute Windows batch command** step (Command Prompt). With the PowerShell plugin, use the PowerShell version instead.

```powershell
# Stop on PowerShell errors (git/npm/npx failures are caught by the exit code at the end)
$ErrorActionPreference = 'Stop'
# Go to the repository on the Jenkins machine
Set-Location C:\Users\shiva\Projects\PlaywrightBasic1
# Pull the latest committed code
git pull origin main
# Install exactly what package-lock.json says
npm ci
# Browser binaries for this Playwright version
npx playwright install
# Run browsers invisibly (read by resolveHeadless(), section 2.2)
$env:HEADLESS = 'true'
# Run the suite; the HTML report goes to playwright-report/ for the HTML Publisher
npx playwright test
# Pass Playwright's exit code to Jenkins so failed tests fail the build
exit $LASTEXITCODE
```

```bat
REM Go to the repository on the Jenkins machine
cd /d C:\Users\shiva\Projects\PlaywrightBasic1
REM Pull the latest committed code
git pull origin main
REM Install exactly what package-lock.json says ("call" so the batch continues after npm)
call npm ci
REM Browser binaries for this Playwright version
call npx playwright install
REM Run browsers invisibly (read by resolveHeadless(), section 2.2)
set HEADLESS=true
REM Run the suite; a non-zero exit code marks the build as failed
call npx playwright test
```

#### Jenkins headed job

Only when Jenkins runs interactively (`java -jar jenkins.war`) and windows should be visible. Same script with two lines changed: `CI` must be cleared, because `CI` beats `HEADLESS` ([2.2](#headless-or-headed)).

```powershell
# Clear CI so it does not force headless
Remove-Item Env:CI -ErrorAction SilentlyContinue
# Show the browsers on the interactive desktop; keep it unlocked while tests run
$env:HEADLESS = 'false'
```

```bat
REM Clear CI so it does not force headless
set CI=
REM Show the browsers on the interactive desktop; keep it unlocked while tests run
set HEADLESS=false
```

#### Jenkins notes

| Topic | Note |
| --- | --- |
| Folder name | `C:\Users\shiva\Projects\PlaywrightBasic1` and the workspace `PlaywrightBasic1_Headed` are Jenkins-side names. Renaming the GitHub repository to `PlaywrightProjectName` does not rename them, but the job's Git URL must be updated or the checkout fails. |
| `CI` beats `HEADLESS` | If the job sets `CI` (one worker and 2 retries in the log suggest it does), the headed job still runs headless until `CI` is cleared. |
| Reports | The job archives `playwright-report` with the HTML Publisher plugin (shown as "Playwright_20Report" in the log). |
| Firefox timeouts | The last headed run failed only on Firefox with `page.goto: Timeout 30000ms exceeded`; fix in [3.7](#37-running-tests). |
| UAT Basic Auth | Store `BASIC_AUTH_USER` / `BASIC_AUTH_PASS` as Jenkins credentials and expose them as environment variables; never in the job script. |

### 2.12 Java Maven project

`paimana-playwright-java`: Playwright for Java with TestNG. Java projects have no npm, so browsers are installed through a Maven command.

#### Java prerequisites

| Tool | Mandatory / Optional | Purpose |
| --- | --- | --- |
| JDK 17 or 21 (adoptium.net) | Mandatory | Playwright Java needs Java 8+, but match your other tools. |
| Apache Maven | Mandatory | Build tool: dependencies, compile, test. Bundled in most IDEs. |

#### Java commands

In PowerShell, put every `-D...` argument in quotes: PowerShell otherwise splits it at the first dot (`-Dmdep.outputFile` becomes `-Dmdep` + `.outputFile`).

```powershell
# Confirm the JDK and the version this shell uses
java -version
# Maven must report the SAME Java as java -version; if not, set JAVA_HOME (next line)
mvn -version
# Make Maven use this JDK for future terminals; close and reopen the terminal afterwards
setx JAVA_HOME "C:\Program Files\Java\jdk-21.0.12"
# Go to the project; Maven only works next to pom.xml
Set-Location C:\Users\shiva\OneDrive\JavaSelenium\paimana-playwright-java
# pom.xml must be listed
dir
# Latest code before building
git pull origin main
# Delete old output (target/), download dependencies, compile from scratch
mvn clean compile
# Java equivalent of "npx playwright install" (needs exec-maven-plugin in pom.xml)
mvn exec:java -e "-Dexec.mainClass=com.microsoft.playwright.CLI" "-Dexec.args=install"
# Fallback without exec-maven-plugin, step 1: write all dependency jars to cp.txt
mvn dependency:build-classpath "-Dmdep.outputFile=cp.txt"
# Fallback, step 2: run the Playwright CLI with that classpath
java -cp "target/classes;$(Get-Content cp.txt)" com.microsoft.playwright.CLI install
# Run every test class matching Surefire patterns (*Test.java); reports in target/surefire-reports/
mvn test
# One test class, for quick feedback
mvn test "-Dtest=LoginTest"
# A TestNG suite file (for example smoke), if configured in the pom
mvn test "-DsuiteXmlFile=suites/smoke.xml"
```

```bat
REM Confirm the JDK and the version this shell uses
java -version
REM Maven must report the SAME Java as java -version; if not, set JAVA_HOME (next line)
mvn -version
REM Make Maven use this JDK for future terminals; close and reopen the terminal afterwards
setx JAVA_HOME "C:\Program Files\Java\jdk-21.0.12"
REM Go to the project; Maven only works next to pom.xml
cd /d C:\Users\shiva\OneDrive\JavaSelenium\paimana-playwright-java
REM pom.xml must be listed
dir
REM Latest code before building
git pull origin main
REM Delete old output (target/), download dependencies, compile from scratch
mvn clean compile
REM Java equivalent of "npx playwright install" (needs exec-maven-plugin in pom.xml)
mvn exec:java -e -D exec.mainClass=com.microsoft.playwright.CLI -D exec.args="install"
REM Fallback without exec-maven-plugin, step 1: write all dependency jars to cp.txt
mvn dependency:build-classpath -Dmdep.outputFile=cp.txt
REM Fallback, step 2: run the Playwright CLI with that classpath (use %%i inside a .bat file)
for /f "delims=" %i in (cp.txt) do java -cp "target/classes;%i" com.microsoft.playwright.CLI install
REM Run every test class matching Surefire patterns (*Test.java); reports in target/surefire-reports/
mvn test
REM One test class, for quick feedback
mvn test -Dtest=LoginTest
REM A TestNG suite file (for example smoke), if configured in the pom
mvn test -DsuiteXmlFile=suites/smoke.xml
```

#### New Java project

```powershell
# Create the folder layout and a starter pom.xml without prompts
mvn archetype:generate "-DgroupId=com.paimana" "-DartifactId=paimana-playwright-java" "-DarchetypeArtifactId=maven-archetype-quickstart" "-DinteractiveMode=false"
# Enter the new project
Set-Location paimana-playwright-java
```

```bat
REM Create the folder layout and a starter pom.xml without prompts
mvn archetype:generate -DgroupId=com.paimana -DartifactId=paimana-playwright-java -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false
REM Enter the new project
cd paimana-playwright-java
```

Add inside `<dependencies>` in `pom.xml`, then run `mvn clean compile`, the browser install above, and `mvn test`. Use a Playwright for Java version that matches your other projects (check the latest on Maven Central):

```xml
<!-- Playwright for Java: browser automation API -->
<dependency>
  <!-- Publisher of the library -->
  <groupId>com.microsoft.playwright</groupId>
  <!-- Library name -->
  <artifactId>playwright</artifactId>
  <!-- Library version -->
  <version>1.48.0</version>
<!-- End of the Playwright dependency -->
</dependency>
<!-- TestNG: test framework (runs @Test methods, suites, groups) -->
<dependency>
  <!-- Publisher of the library -->
  <groupId>org.testng</groupId>
  <!-- Library name -->
  <artifactId>testng</artifactId>
  <!-- Library version -->
  <version>7.10.2</version>
  <!-- Needed only to compile and run tests -->
  <scope>test</scope>
<!-- End of the TestNG dependency -->
</dependency>
```

#### TypeScript or JavaScript vs Java

| Task | Playwright CLI | Maven | Purpose |
| --- | --- | --- | --- |
| Install libraries | `npm ci` / `npm install` | `mvn clean compile` | Download project dependencies. |
| Install browsers | `npx playwright install` | `mvn exec:java ... CLI install` | Download browser binaries. |
| Run all tests | `npx playwright test` | `mvn test` | Execute every test. |
| Run one test | `npx playwright test tests/home.spec.js` | `mvn test -Dtest=LoginTest` | One file or class. |
| Filter by tag | `npx playwright test --grep @smoke` | `mvn test -DsuiteXmlFile=suites/smoke.xml` | A tagged group. |
| One browser | `npx playwright test --project=chromium` | `mvn test -Dbrowser=chromium` (only if wired) | Single browser. |
| Headless / headed | `HEADLESS=true` / `false` ([2.2](#headless-or-headed)) | `-Dheadless=true` / `false` (only if wired) | Show or hide windows. |
| View report | `npx playwright show-report` | open `target/surefire-reports` | Inspect results. |

### 2.13 PAIMANA TypeScript project

`PAIMANA_Playwright_1.1`: Playwright + TypeScript end-to-end suite, 5 tests across 3 browsers = 15 runs. Everything in Parts 1 to 3 applies, with `.ts` instead of `.js`; this section lists only what is different.

#### PAIMANA files and structure

The project does not run without the first three rows; everything else is supporting code imported by the specs.

| File or folder | Purpose |
| --- | --- |
| `package.json` | Declares `@playwright/test` and holds the npm scripts. |
| `playwright.config.ts` | Browsers, `testDir`, `baseURL`, `httpCredentials`, reporters, timeouts. The runner reads it first; its location defines the project root. |
| `tests/*.spec.ts` | The tests (`api.spec.ts`, `example.spec.ts`, `home.spec.ts`). Without them the runner reports 0 tests. |
| `fixtures/` | Custom test fixtures (inject page objects into tests). |
| `pages/` | Page Object Model classes (`BasePage`, `HomePage`, `LoginPage`). |
| `test-data/` | Static test data (`users.json`). |
| `utils/` | Shared helpers. |
| `tsconfig.json` | TypeScript compiler options. |
| `.env` | Basic Auth and other secrets ([1.7](#17-uat-portal-basic-auth-and-the-env-file)). Never commit. |
| `node_modules/`, `test-results/`, `playwright-report/` | Generated; never commit. |

`testDir` is not always `tests`: PAIMANA uses `./tests`, but `playwright-learning` uses `./playwright`. If `--list` shows 0 tests, check `testDir` in the config.

#### PAIMANA commands that differ

Visible browser for one file on one browser. `HEADED=1` is PAIMANA's switch (not `HEADLESS`):

```powershell
# Go to the PAIMANA project
Set-Location C:\Users\shiva\OneDrive\JavaSelenium\PAIMANA_Playwright_1.1
# PAIMANA's own switch for a visible browser, for this window
$env:HEADED = 1
# One file, Chromium only
npx playwright test tests/home.spec.ts --project=chromium
# Back to headless
Remove-Item Env:HEADED
```

```bat
REM Go to the PAIMANA project
cd /d C:\Users\shiva\OneDrive\JavaSelenium\PAIMANA_Playwright_1.1
REM PAIMANA's own switch for a visible browser, for this window
set HEADED=1
REM One file, Chromium only
npx playwright test tests/home.spec.ts --project=chromium
REM Back to headless
set HEADED=
```

| Command | What it does / when to use it |
| --- | --- |
| `npx playwright test` | Headless, all 3 browsers (15 runs). |
| `npx playwright test --list` | Expect `Total: 15 tests in 3 files`. |
| `npx playwright test --grep @smoke` | Tags in this project: `@smoke`, `@regression`, `@api`. |
| `npx playwright test --project=chromium --grep @smoke --headed` | Smoke tests only, one browser, visible: a few seconds instead of about 20. Use for quick checks; run all 3 browsers before you commit. |
| `npm test`, `npm run test:ui`, `npm run test:smoke` | Only if the `scripts` section of `package.json` defines them ([2.14](#214-optional-npm-shortcuts)). |

#### Coming from Selenium

| Playwright | Selenium equivalent |
| --- | --- |
| `codegen` | Selenium IDE (record and generate code). |
| `test --ui` | Test runner GUI; no Selenium equivalent. |
| `show-trace` | Post-mortem debugging; no Selenium equivalent. |
| `open` | Element inspector, similar to browser DevTools. |
| `pages/` | Page Object Model, same concept. |
| Auto-waiting, web-first `expect` | Replaces `WebDriverWait` and explicit waits. |

#### PAIMANA notes

| Topic | Note |
| --- | --- |
| Browser cache is global | Browsers live in `%LOCALAPPDATA%\ms-playwright`, not per project. When a newer project downloads newer builds, an older project may print "Removing unused browser" and need `npx playwright install` again. |
| Node version | Playwright 1.65 supports Node.js 22, 24 and 26 (the even-numbered LTS lines); 1.63 also runs on 20. Odd-numbered releases such as 25 are not LTS; on an unexplained internal error, try the current LTS. |
| Chromium is not Chrome | Chromium is the open-source engine behind Chrome and Edge. For the real browsers, add projects with `channel: 'chrome'` or `channel: 'msedge'` and install them ([1.5 D](#d-install-commands-which-one-when)). |
| GitHub Actions | If `.github/workflows/playwright.yml` exists, tests run on every push once the repo is on GitHub. |
| The minimum you ever need | Go to `C:\Users\shiva\OneDrive\JavaSelenium\PAIMANA_Playwright_1.1`, then `npx playwright test`. |

### 2.14 Optional npm shortcuts

Add these lines inside the existing `"scripts": { ... }` block of `package.json`. JSON allows **no comments**, so each line is explained in the table below. Keep a comma after every line except the last one in the block, and do not add a second `"scripts"` block (that breaks `package.json`, see [3.4](#34-packagejson)).

```json
"test:smoke":     "playwright test --grep @smoke",
"test:ui":        "playwright test --ui",
"test:debug":     "playwright test --debug --project=chromium",
"test:failed":    "playwright test --last-failed",
"codegen":        "playwright codegen https://iigdev.uatnegd.online/home",
"codegen:login":  "playwright codegen --save-storage=playwright/.auth/cpse.json https://iigdev.uatnegd.online/home",
"codegen:authed": "playwright codegen --load-storage=playwright/.auth/cpse.json https://iigdev.uatnegd.online/home"
```

| Run it with | What it does |
| --- | --- |
| `npm run test:smoke` | Only tests tagged `@smoke`. |
| `npm run test:ui` | Opens UI mode. |
| `npm run test:debug` | Inspector, Chromium only. |
| `npm run test:failed` | Re-runs the tests that failed last time. |
| `npm run codegen` | Starts recording on the portal. On the UAT portal add the Basic Auth login ([2.7](#record-a-site-behind-basic-auth)); never put the password in `package.json`. |
| `npm run codegen:login` | Records and saves the login session to `playwright/.auth/cpse.json`. |
| `npm run codegen:authed` | Records starting from the saved session. |

To pass extra options through npm, put `--` first: `npm run test:smoke -- --project=chromium`.

### 2.15 Getting help on any command

Identical in both shells.

The exact options depend on the installed version; these print the authoritative list for the version installed in the current project.

| Command | Shows |
|---|---|
| `npx playwright --help` | All top-level commands (`test`, `codegen`, `open`, `install`, `show-report`, `show-trace`, `merge-reports`, `screenshot`, `pdf`, `clear-cache`, …). |
| `npx playwright test --help` | Every test runner option. |
| `npx playwright codegen --help` | Every codegen option. |
| `npx playwright install --help` | Browser install options and browser names. |

Docs: [Codegen](https://playwright.dev/docs/codegen) · [Command line](https://playwright.dev/docs/test-cli) · [Authentication](https://playwright.dev/docs/auth) · [Trace viewer](https://playwright.dev/docs/trace-viewer)

## Part 3: Errors and fixes

Find the error message, read the cause, run the fix. Commands run inside the project folder unless the fix says otherwise. Where the fix differs by shell, PowerShell is given first.

### 3.1 Diagnosis order

When anything fails, check in this order. The commands are identical in both shells.

| # | Mandatory / Optional | Command | Question it answers |
| --- | --- | --- | --- |
| 1 | Mandatory | `dir` | Right folder? `package.json` and `playwright.config.*` must be listed ([1.3](#13-check-you-are-in-the-right-folder)). |
| 2 | Mandatory | `npx --no-install playwright --version` | Is the package installed? If not: `npm ci`. |
| 3 | Mandatory | `npx playwright install` | Are the browsers present for this version? |
| 4 | Mandatory | `npx playwright test --list` | Does the path or filter match any test? |
| 5 | Mandatory | Open the portal URL in a normal browser | Is the site up and reachable (VPN, Basic Auth)? |
| 6 | Mandatory | `npx playwright test tests/home.spec.js --project=chromium --headed` | Watch one test, then read `test-results\` ([2.6](#26-where-a-failed-run-leaves-evidence)). |
| 7 | Optional | `npx playwright show-trace` or `npx playwright test --ui` | Step through exactly what happened. |

### 3.2 npm and Node.js

| Error | Cause | Fix |
| --- | --- | --- |
| `'node'` / `'npx'` / `'mvn'` is not recognized | Not installed, the terminal was not reopened after installing, or the Node folder was renamed | Install ([1.4](#14-prerequisites-nodejs-npm-and-npx)), then close and reopen the terminal. Renamed folder: rename it back or fix the PATH entry |
| `where node` shows an old folder name but `node -v` shows the new version | The installer reused the old folder | Nothing to do: the name is only a label |
| `npm error enoent Could not read package.json` | Run in a folder with no project (for example `Projects` or `C:\Users\shiva`) | `cd` into the project folder |
| `EPERM: operation not permitted, scandir ...\Temp\WinSAT` | Run from the user folder: Playwright scans the whole profile | `cd` into the project folder |
| `ENOENT: no such file or directory, open 'C:\Users\shiva\tests\login.spec.ts'` | Wrong folder, so `tests\` does not exist there | `cd` into the project folder |
| `'playwright' is not recognized` / `Cannot find module '@playwright/test'` / `npx` asks "Need to install the following packages" | Packages not installed in this project, or wrong folder | Answer `n`; `cd` to the project; `npm ci` |
| `Requiring @playwright/test second time` | Two copies of Playwright loaded: run from a parent folder, or a stray install in the user folder | Run from inside the project; remove `%USERPROFILE%\node_modules` ([1.5 F](#f-remove-a-stray-install-from-your-user-folder)) |
| `Playwright Test did not expect test() to be called here` | Run from a parent folder (tests of several projects loaded), two copies of `@playwright/test`, or a spec importing `test` from both `@playwright/test` and a fixtures file | `cd` into one project; import `test` from one place; `npm ls @playwright/test` must show one version |
| `npm ci`: `package.json and package-lock.json are not in sync` | The lock file drifted (`package.json` edited by hand) | `npm install` once, then commit `package-lock.json` |
| `npm outdated` lists `@playwright/test` | A newer version exists | Upgrade when tests pass ([2.9](#29-upgrade-and-clean-up)) |
| `npm install` reports vulnerabilities | Old dependencies | Optional: `npm audit` to read them; `npm audit fix` only when tests still pass afterwards |

### 3.3 Installing browsers

| Error | Cause | Fix |
| --- | --- | --- |
| `Executable doesn't exist at ...ms-playwright\chromium-xxxx\...` / `Looks like Playwright was just installed or updated` | Browsers for this Playwright version are not downloaded (new PC, upgrade, or another project removed them) | `npx playwright install` in this project |
| `"chrome" is already installed on the system!` | Google Chrome is already on Windows | Nothing to do: Playwright uses it. To replace it with the latest: close Chrome, then `npx playwright install --force chrome` |
| `npx playwright install chrome msedge` installs nothing for Edge | The command stops at the Chrome warning | Separately: `npx playwright install msedge` |
| Download fails or times out | Office proxy | PowerShell: `$env:HTTPS_PROXY='http://proxy-host:port'`; Command Prompt: `set HTTPS_PROXY=http://proxy-host:port`; then `npx playwright install` |
| Missing system libraries (Linux only) | OS dependencies not installed | `npx playwright install --with-deps` |

### 3.4 package.json

| Error | Cause | Fix |
| --- | --- | --- |
| `Error: Invalid package config ...\package.json` (`ERR_INVALID_PACKAGE_CONFIG`) | Broken JSON, usually a missing comma after the `"scripts": { ... }` block | Add the comma. Check: `node -e "JSON.parse(require('fs').readFileSync('package.json','utf8'))"` (no output = valid) |
| Same error after pasting scripts | Two `"scripts"` blocks, a comma before `}`, or `//` comments | Keep one block, remove the trailing comma and the comments (JSON allows no comments) |
| `Cannot use import statement outside a module` | A JavaScript ES-module project lost `"type": "module"` | Put `"type": "module"` back in `package.json` |
| `__dirname is not defined` | `"type": "module"` while the config uses `__dirname` | Either `"type": "commonjs"`, or replace the `dotenv.config({ path: ... __dirname ... })` lines with `import 'dotenv/config';` ([1.7](#17-uat-portal-basic-auth-and-the-env-file)) |
| An argument after `npm run ...` is ignored | npm took it for itself | Put `--` first: `npm run test:smoke -- --project=chromium` |

### 3.5 Config and environment files

| Error | Cause | Fix |
| --- | --- | --- |
| `net::ERR_INVALID_AUTH_CREDENTIALS` / API test `Expected: 200, Received: 401` / Firefox `Expected: "PAIMANA", Received: ""` | The server's Basic Auth pop-up gets no credentials | `httpCredentials` in the config + `BASIC_AUTH_USER` / `BASIC_AUTH_PASS` in `.env` ([1.7](#17-uat-portal-basic-auth-and-the-env-file)) |
| Still `ERR_INVALID_AUTH_CREDENTIALS` after `set BASIC_AUTH_...` | The config does not read those variables (no `httpCredentials`, other names, or `.env` not loaded) | Check with the commands at the end of [1.7](#17-uat-portal-basic-auth-and-the-env-file); use the same names in config and `.env` |
| `Project(s) "chrome" not found. Available projects: "chromium", "firefox", "webkit"` | The new config was not saved; the default is still in place | Paste the config, **Ctrl+S**; check with `findstr /n "msedge" playwright.config.ts` |
| `BASE_URL is missing in env/.env.dev` | Env file empty, wrong name or wrong folder | Add `BASE_URL=https://...` to `env\.env.dev`; check with `type env\.env.dev` |
| `injected env (0)` on every line, including the first | Env file empty or not found | Check the file name and that `ENV` matches (`ENV=dev` reads `env\.env.dev`) |
| `injected env (0)` only on the worker lines | Normal: workers already received the variables from the main process | Nothing to do |
| Login uses your Windows user name | Windows already has a `USERNAME` variable, and dotenv does not overwrite it | Rename to `APP_USER` / `APP_PASS` in the env file and the tests |
| `page.goto('/login')` fails with `Cannot navigate to invalid URL` | `baseURL` not set | `use: { baseURL: process.env.BASE_URL ?? 'https://iigdev.uatnegd.online' }` |
| `net::ERR_CERT_AUTHORITY_INVALID` / `SSL` errors on dev or UAT | Self-signed certificate | `use: { ignoreHTTPSErrors: true }` (never on prod); codegen: `--ignore-https-errors` |
| `HEADLESS must be 'true' or 'false', got 'yes'` | Typo in the variable | PowerShell: `$env:HEADLESS='true'` or `Remove-Item Env:HEADLESS`; Command Prompt: `set HEADLESS=true` or `set HEADLESS=` |
| Viewport setting has no effect | A device preset in the project (`...devices['Desktop Chrome']`) overrides the global `use` | Put the size in each project, after the preset ([2.2](#window-size-on-your-own-laptop)) |

### 3.6 Maximize and window size

| Error | Cause | Fix |
| --- | --- | --- |
| `"deviceScaleFactor" option is not supported with null "viewport"` | `viewport: null` combined with a device preset (`...devices['Desktop Chrome']` sets `deviceScaleFactor`) | For maximized projects: `{ browserName: 'chromium', channel: 'chrome', viewport: null, deviceScaleFactor: undefined, launchOptions: { args: ['--start-maximized'] } }`, without a device preset |
| Chrome/Edge window not maximized | `viewport: null` missing, or set globally and overridden by a device preset | Put `viewport: null` + `--start-maximized` in each Chromium project |
| Not maximized in a headless or CI run | `--start-maximized` only works headed | Use a fixed viewport ([2.2](#window-size-on-your-own-laptop)) |
| Firefox or WebKit not maximized | They have no maximize option | A fixed viewport that fits the screen |
| Firefox or WebKit window runs off the screen | The viewport is the page area only; the window adds about 150 px of bars | `{ width: availWidth - 70, height: availHeight - 170 }`; table in [2.2](#window-size-on-your-own-laptop) |
| Measured viewport looks wrong (for example `1920 x 309` on a 1536-wide screen) | DevTools docked at the bottom, or Chrome zoom not 100% | Ctrl + 0, undock DevTools, measure again |

### 3.7 Running tests

| Error | Cause | Fix |
| --- | --- | --- |
| `Error: No tests found` | Wrong folder, wrong `testDir`, wrong filter, or file not named `*.spec.ts` / `*.spec.js` | `npx playwright test --list` shows what Playwright sees; check `testDir`; rename the file |
| `Test timeout of 30000ms exceeded` (mostly Firefox/WebKit) | Too many headed browsers at once, or a slow browser start | `--workers=2` (or `workers: 4` in the config); `timeout: 60_000` for slow projects; Firefox/WebKit headless |
| `page.goto: Timeout 30000ms exceeded`, **Firefox only** | Firefox waits for the `load` event, and the slow UAT portal does not finish in 30 s | `this.page.goto(HomePage.PATH, { waitUntil: 'domcontentloaded', timeout: 60000 })`, or `navigationTimeout: 60000` under `use:` |
| `page.goto: Timeout` / `NS_ERROR_NET_TIMEOUT` / `ERR_CONNECTION_RESET` / `SSL connect error` | Portal slow, down or overloaded; VPN off; too many parallel browsers | Open the URL in a normal browser first; fewer workers (`--workers=2`); one browser (`--project=chromium`) |
| `net::ERR_NAME_NOT_RESOLVED` / `net::ERR_CONNECTION_REFUSED` | Wrong `BASE_URL`, or no network / VPN | Print it: PowerShell `$env:BASE_URL`, Command Prompt `echo %BASE_URL%` |
| `TimeoutError: locator.fill: Timeout 30000ms exceeded ... waiting for locator('#login-email')` | The page never loaded (often Basic Auth or network), or the locator changed | Check the screenshot in `test-results\` first; then fix access or the locator |
| `expect(locator).toBeVisible() failed ... element(s) not found` | The element is not there yet, the page is slow, or the locator is wrong | Check the screenshot; fix the locator with **Pick locator**; raise the timeout only for a genuinely slow page: `toBeVisible({ timeout: 10_000 })` |
| `toHaveURL ... Received: https://.../login` (or another unexpected page) | Redirected: session expired, maintenance page, changed route | Look at the screenshot before touching the test |
| `strict mode violation: ... resolved to N elements` | The locator matches several elements | More specific (`getByRole` with `name`), or `.first()`, `.nth(i)`, `.filter({ hasText })` |
| `Target page, context or browser has been closed` | The browser crashed, usually out of memory with many in parallel | `--workers=1` |
| Run hangs forever, no failure | A `page.pause()` left in a test | Search the tests for `page.pause` and remove it |
| `Error: test.only found` / `forbidOnly` fails on CI | `test.only` committed | Remove `.only`, commit, push |
| Test passes alone, fails with others | Tests share data or the same user | Unique data per test; `test.describe.configure({ mode: 'serial' })` for that file; or `--workers=1` |
| Test passes only on retry (flaky) | Wrong waits, weak locators, slow server | Web-first assertions and `waitForResponse`; no `waitForTimeout`; reproduce with `--repeat-each=20` ([L5.2](#l52-a-flakiness-strategy)) |
| PC very slow during a run | Default workers = half the CPU cores, each with a visible browser | `workers: 4` in the config, or `--workers=2` |
| Dialog (alert/confirm) clicked Cancel automatically | No dialog handler | `page.once('dialog', d => d.accept())` **before** the click |
| New tab not found | Waited after the click | `const p = context.waitForEvent('page')` **before** the click, then `await p` |
| Jenkins "headed" job runs without windows | `CI` is set in the job and beats `HEADLESS` | Clear it before the run ([2.11](#jenkins-headed-job)) |
| Browser windows tiny or missing on Jenkins | Jenkins runs as a Windows Service (Session 0, no display) | Use the headless job ([2.11](#jenkins-headless-job)) |
| Test fails on GitHub Actions, passes locally | GitHub's servers cannot reach `iigdev.uatnegd.online` (private network / VPN), or secrets missing | Run on Jenkins inside the network; store secrets in the CI, never in the repo |

### 3.8 Recording with codegen

| Error | Cause | Fix |
| --- | --- | --- |
| `net::ERR_INVALID_AUTH_CREDENTIALS` and codegen closes at once | The UAT Basic Auth pop-up (not a JavaScript pop-up); codegen ignores `playwright.config` | Credentials in the URL, or record from a helper test ([2.7](#record-a-site-behind-basic-auth)) |
| Still the same error with `admin:YOUR_PASSWORD@...` | The placeholder text was not replaced | Use the real password, URL-encoded |
| `Invalid URL`, or the wrong host opens | Special characters in the password, especially `@` | URL-encode them (`@`→`%40`, `,`→`%2C`…; table in [2.7](#record-a-site-behind-basic-auth)) |
| URL broken inside a `.bat` file | `%` read as a batch variable | Double each `%` (`%%40`) |
| Special characters cut the command | URL not quoted | Keep the URL in double quotes |
| "Your connection is not private" | Self-signed certificate | `--ignore-https-errors` |
| Each recording starts at the login page | Session not saved, or expired | `--save-storage=playwright/.auth/cpse.json` once, then `--load-storage=...` ([2.7](#record-as-a-logged-in-user)) |
| `cpse.json` missing or 0 bytes after `--save-storage` | Codegen stopped with Ctrl+C, or closed before login finished | Re-run, finish the login, wait for the landing page, then close the **browser window** |
| `Error reading storage state from playwright/.auth/cpse.json` / `ENOENT` | File not created, wrong path, or missing after a fresh clone (it is git-ignored) | `dir playwright\.auth`; record it again |
| `--load-storage` opens the login page anyway | Session expired, or the portal keeps it in `sessionStorage` (not saved) | Re-record; if it expires every time, log in from a setup project |
| CAPTCHA step fails on replay | CAPTCHA changes on every load | Never record the CAPTCHA; log in via the project's login code or a saved session; ask for a test-mode CAPTCHA on UAT |
| Window too small, or runs off the screen | Codegen has no maximize flag | `--viewport-size="1536,730"` on a 125% laptop, `"1920,1080"` on a 100% screen |
| Wrong viewport, device or location | An unquoted value with a comma (PowerShell splits it) | Quote it: `--viewport-size="1536,730"` |
| Long CSS locators like `div:nth-child(3) > span` or `#ctl00_...` | No role, label or test id on the element | **Pick locator** on a nearby labelled element, or ask developers for a `data-testid` |
| Recorded test fails at once, or passes once then fails | It acts before the page has loaded, or replays recorded data (unique names, dates) | Add an assertion that the page loaded; generate data in the test; check with `--repeat-each=5` |

### 3.9 Windows, PowerShell and files

| Error | Cause | Fix |
| --- | --- | --- |
| `npm.ps1 cannot be loaded because running scripts is disabled on this system` | PowerShell execution policy | Once: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`; or use Command Prompt; or call `npm.cmd` / `npx.cmd` |
| `where node` prints nothing in PowerShell | In PowerShell `where` is `Where-Object` | `where.exe node` |
| `'#' is not recognized` in Command Prompt | PowerShell comments pasted into Command Prompt | Use the Command Prompt block (comments with `REM`) |
| `::` comments print errors in PowerShell | `::` is a Command Prompt comment only | Use the PowerShell block (comments with `#`) |
| `'C:\Users\shiva' is not recognized as an internal or external command` | The prompt text was pasted along with the command | Type only what comes after the `>` |
| `.gitignore` (or another dot-file) not visible | Hidden in Explorer | **View > Show > Hidden items**, or `dir /a` (Command Prompt) / `dir -Force` (PowerShell) |
| Edited file has no effect | Not saved, or saved as `name.ts.txt` / `config.txt` | **Ctrl+S**; in Notepad's Save dialog choose **All files**; check with `dir` |
| Downloaded file named `playwright.config (1).ts` | A file with that name already existed in Downloads | Use the exact name when copying, or rename it |
| `EBUSY: resource busy or locked` | OneDrive syncs `test-results\` while Playwright writes to it | Pause OneDrive sync, or move the project out of OneDrive |
| Terminal looks frozen, no prompt returns | Normal: `codegen`, `open`, `show-report`, `show-trace` and `test --ui` wait until their window is closed | Close the window, or Ctrl+C then `Y` |
| `Port 9323 already in use` | An old report server is still running | Close it, or `npx playwright show-report --port 9324` |

### 3.10 Git, GitHub and OpenForge

| Error | Cause | Fix |
| --- | --- | --- |
| `fatal: not a git repository` | Outside the project, or `git init` not done | `cd` into the project, or `git init` |
| `fatal: ..: '..' is outside repository` | Typed `git add ..` (two dots = parent folder) | `git add .` or `git add -A` |
| `warning: ... LF will be replaced by CRLF` | Harmless line-ending conversion on Windows | Ignore it, or add `.gitattributes` with `* text=auto eol=lf`, then `git add --renormalize .` and commit |
| `fatal: The current branch main has no upstream branch` | First push of this branch | `git push -u origin main` once ([2.10](#push-which-command-when)) |
| `src refspec master does not match any` | Nothing committed yet, or the branch is `main` | Commit first; check with `git branch`; push `main` if that is the name |
| `! [rejected] ... (fetch first)` / `Updates were rejected because the remote contains work that you do not have` | The remote has commits you don't have (a README, or someone else pushed) | `git pull --rebase origin main`, then `git push` |
| `error: remote origin already exists` | Remote added before | `git remote -v` shows where; to change: `git remote set-url origin <url>` |
| `error: No such remote 'origin'` | Nothing to change or remove (an earlier `remove` already worked) | `git remote -v`; if empty: `git remote add origin <url>` |
| `Repository not found` | Wrong URL, wrong account, or repo not created | Create the repo; check `git remote -v` |
| Pushed, but GitHub shows old files | The changes were never committed; a push uploads commits only | `git status --short`, then `git add -A`, `git commit`, `git push` |
| `remote: Permission denied` / 403 on push (HTTPS) | Windows saved a different login | Control Panel > Credential Manager > Windows Credentials > remove the github.com entry; push again and sign in as the owner |
| `Failed to connect to github.com port 443` (HTTPS URL) | Network blocks HTTPS Git to GitHub | Switch to SSH: `git remote set-url origin git@github.com:USER/REPO.git` |
| `Connection reset by ... port 22` / `kex_exchange_identification: read: Connection reset` / timeout on port 22 | Network blocks SSH port 22 | Add to `%USERPROFILE%\.ssh\config`: `Host github.com`, `Hostname ssh.github.com`, `Port 443`, `User git` (one per line) |
| Still port 22 errors after adding the config | File saved as `config.txt` | Rename to `config` (no extension) |
| `Permission denied (publickey)` | No SSH key, or the key is not on this account | Create: `ssh-keygen -t ed25519 -C "email"`; copy: PowerShell `Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub \| Set-Clipboard`, Command Prompt `type %USERPROFILE%\.ssh\id_ed25519.pub \| clip`; add on GitHub: **Settings > SSH and GPG keys** |
| `Are you sure you want to continue connecting (yes/no)?` | First connection to this host | Type `yes` |
| `ssh -T git@github.com` exits with code 1 but says `Hi USERNAME!` | Normal: GitHub gives no shell | Nothing to do: it works |
| GitHub shows the key as "Never used" | No successful connection yet | `ssh -T git@github.com` |
| Commits show the wrong name or e-mail (office vs personal) | Global identity used | Per repository: `git config user.name "Name"` and `git config user.email "email"` |
| `.env`, `cpse.json` or a password appears in `git status` | Not in `.gitignore` | Add `.env`, `env/.env.*` and `playwright/.auth/` to `.gitignore` ([1.7](#17-uat-portal-basic-auth-and-the-env-file)). If already committed: `git rm --cached <file>`, commit, and **change that password** or log out that session |
| `is not a git command` / `unknown option` | Typo | Check the spelling |

### 3.11 Java

| Error | Cause and fix |
| --- | --- |
| `package does not exist` / `cannot find symbol` | Playwright dependency missing from `pom.xml`, or `mvn clean compile` not run. |
| `BUILD FAILURE ... Failed to delete target` | OneDrive is locking files. Pause sync or move the project out of OneDrive. |
| `'mvn'` is not recognized | Maven not installed, or the terminal was not reopened after installing. |
| `mvn -version` shows a different Java than `java -version` | Set `JAVA_HOME` ([2.12](#java-commands)) and reopen the terminal. |
| `Unknown lifecycle phase ".outputFile=cp.txt"` (or similar) in PowerShell | PowerShell split a `-D...` argument at the dot | Quote it: `"-Dmdep.outputFile=cp.txt"` |

## Part 4: Learning guide (basic to expert)

### About Playwright

Playwright is Microsoft's open-source framework for end-to-end testing and browser automation. One API drives Chromium (Chrome, Edge), Firefox and WebKit (Safari engine), headed or headless, on Windows, macOS and Linux.

The latest release on npm is 1.65.2 (checked with `npm view @playwright/test version`, December 2026); the 1.65 line was first published on 5 November 2026 ([TestDino release notes](https://testdino.com/blog/playwright-1-65-release)). It requires Node.js 22, 24 or 26; Node.js 20 is no longer tested ([release feed](https://releasebot.io/updates/categories/testing-frameworks)). The projects in this guide are on 1.63 ([1.2](#12-projects-at-a-glance)). Examples in this part use TypeScript with the `@playwright/test` runner. The same concepts apply to the Python, Java and .NET bindings.

**Why teams pick Playwright**

- **Auto-waiting:** actions wait for elements to be visible, stable, enabled and receiving events, which removes most manual sleeps.
- **Web-first assertions:** `expect(locator).toBeVisible()` retries until it passes or times out.
- **Isolation:** every test gets a fresh browser context, like a new incognito profile, created in milliseconds.
- **Built-in tooling:** codegen, UI mode, Trace Viewer, HTML reports, parallel runs, sharding and retries come in the box.
- **Beyond the UI:** API testing, network mocking, multiple tabs, iframes, file transfers and visual comparisons.

**How to use this part:** set up with Part 1 first, then work through Levels 1 to 5 in order, running each example. Then test yourself with Part 5 and keep the cheat sheet (Part 6) nearby. Install, run and record commands are in Parts 1 and 2 and are not repeated here.

### Level 1: Basics

At this level you know how a project is laid out, can read and write a first test, and can drive a browser from a script. Install: [1.5](#15-install-and-set-up). Run: [2.1](#21-execution-commands). Record: [2.7](#27-record-and-explore-codegen).

#### L1.1 Project structure

```text
pw-demo/
├── playwright.config.ts      # settings: browsers, timeouts, base URL, reporters
├── tests/                    # your test files live here
│   └── example.spec.ts       # file names must end in .spec.ts or .test.ts
├── tests-examples/           # a bigger sample test you can read and delete
├── playwright-report/        # HTML report, created after a run (don't commit)
├── test-results/             # traces, screenshots, videos of failures (don't commit)
└── .github/workflows/playwright.yml   # ready-made GitHub Actions pipeline
```

#### L1.2 Your first test

```ts
// tests/first.spec.ts
// Import `test` (to declare a test) and `expect` (to check results)
import { test, expect } from '@playwright/test';

// test(title, function). The runner hands us a fresh `page` (a new browser tab)
test('home page has a title and a Get started link', async ({ page }) => {
  // Open the website and wait for it to load
  await page.goto('https://playwright.dev/');

  // Check that the browser tab title contains the word "Playwright"
  await expect(page).toHaveTitle(/Playwright/);

  // Find the link the way a user sees it (a link whose text is "Get started") and click it
  await page.getByRole('link', { name: 'Get started' }).click();

  // Check that the next page shows a heading called "Installation"
  // (expect keeps retrying for up to 5 seconds until it appears)
  await expect(page.getByRole('heading', { name: 'Installation' })).toBeVisible();
});
```

Key ideas:

- `test` declares a test; `expect` makes assertions.
- `{ page }` is a **fixture**: the runner creates a fresh page for each test and closes it afterwards.
- Every browser call is asynchronous, so `await` each one. A missing `await` is the most common beginner bug.

#### L1.3 Using Playwright as a library (no test runner)

```ts
// Use the 'playwright' library directly, without the test runner
import { chromium } from 'playwright';

// Wrap the code in an async function so we can use await
(async () => {
  // Start a Chromium browser; headless: false shows the window on screen
  const browser = await chromium.launch({ headless: false });

  // Open a new tab
  const page = await browser.newPage();

  // Go to the website
  await page.goto('https://example.com');

  // Save a screenshot of the whole page, not just the visible part
  await page.screenshot({ path: 'example.png', fullPage: true });

  // Always close the browser, otherwise the script keeps running
  await browser.close();
})();
```

Use this style for scraping, scripts or PDF generation. Use `@playwright/test` for testing.

### Level 2: Core concepts

This level covers what every test depends on: locators, actions, assertions, auto-waiting, fixtures and hooks.

#### L2.1 Locators: how to find elements

A locator describes *how* to find an element. Playwright resolves it again every time it is used, so a locator never goes stale. Choose locators in this order of preference:

| Priority | Locator | Example |
| --- | --- | --- |
| 1 | Role (accessibility) | `page.getByRole('button', { name: 'Sign in' })` |
| 2 | Label | `page.getByLabel('Email')` |
| 3 | Placeholder | `page.getByPlaceholder('Search')` |
| 4 | Text | `page.getByText('Welcome back')` |
| 5 | Alt text / title | `page.getByAltText('logo')`, `page.getByTitle('Close')` |
| 6 | Test id | `page.getByTestId('submit-order')` (uses `data-testid`) |
| 7 | CSS / XPath (last resort) | `page.locator('#cart .item')`, `page.locator('//table/tr[2]')` |

Chaining and filtering:

```ts
// Narrow inside a container:
// 1) find all table rows, 2) keep only the row containing "Invoice #1042"
const row = page.getByRole('row').filter({ hasText: 'Invoice #1042' });
// 3) inside that row only, click the "Pay" button
await row.getByRole('button', { name: 'Pay' }).click();

// Filter by a child element: a product card that contains the text "In stock"
const card = page.locator('.product').filter({ has: page.getByText('In stock') });

// Pick one element when several match
await page.getByRole('listitem').nth(2).click();    // the third item (counting starts at 0)
await page.getByRole('listitem').first().click();   // the first item
// Check that exactly 5 list items exist
await expect(page.getByRole('listitem')).toHaveCount(5);

// .or(): match whichever of the two appears (useful when the UI has two versions)
const newBtn = page.getByRole('button', { name: 'New' }).or(page.getByText('Create'));
```

Locators are **strict**. If a locator matches several elements, an action on it fails. This catches ambiguous selectors early.

#### L2.2 Actions

```ts
// Type into a text box (clears any existing text first)
await page.getByLabel('Email').fill('user@test.com');
// Type one key at a time, 50 ms apart (for fields that react to each keystroke)
await page.getByLabel('Password').pressSequentially('s3cr3t', { delay: 50 });
// Tick a checkbox (does nothing if it is already ticked)
await page.getByRole('checkbox', { name: 'Remember me' }).check();
// Choose an option from a <select> dropdown
await page.getByLabel('Country').selectOption('India');
// Normal left click
await page.getByRole('button', { name: 'Submit' }).click();
// Move the mouse over an element (opens hover menus)
await page.getByText('Menu').hover();
// Double-click
await page.getByText('Row 1').dblclick();
// Right-click (opens the context menu)
await page.getByText('File').click({ button: 'right' });
// Press a keyboard shortcut (select all)
await page.keyboard.press('Control+A');
// Drag one element and drop it on another
await page.locator('#source').dragTo(page.locator('#target'));
```

#### L2.3 Auto-waiting

Before an action, Playwright runs **actionability checks**. The element must be attached, visible, stable (not animating), able to receive events (not covered) and enabled. It retries these checks until the action timeout. That is why `page.waitForTimeout(3000)` is almost never needed. Treat it as a code smell.

#### L2.4 Assertions

**Web-first (auto-retrying) assertions** take a locator or page and retry until they pass or hit `expect` timeout (default 5 s):

```ts
// Each of these retries until it passes or the 5-second expect timeout runs out
await expect(page.getByText('Saved')).toBeVisible();                     // element is shown
await expect(page.getByRole('button', { name: 'Pay' })).toBeEnabled();   // button can be clicked
await expect(page.getByLabel('Name')).toHaveValue('Ravi');               // input contains this value
await expect(page.locator('.price')).toHaveText('₹ 499');               // exact visible text
await expect(page.locator('.tag')).toHaveText(['New', 'Sale']);          // several elements, in order
await expect(page.locator('.alert')).toHaveClass(/error/);               // CSS class contains "error"
await expect(page).toHaveURL(/\/dashboard/);                             // address bar contains /dashboard
await expect(page.locator('.toast')).toBeHidden();                       // element is gone or invisible
```

**Generic (non-retrying) assertions** check plain values once:

```ts
// Read a plain value from the page first (this runs once, no retry)
const count = await page.locator('.item').count();
// Then check that plain value with a normal (non-retrying) assertion
expect(count).toBeGreaterThan(0);
// Same idea for an API response object you already have
expect(response.status()).toBe(200);
```

Useful modifiers:

- `expect.soft(...)` records a failure but lets the test continue.
- `expect(...).not.toBeVisible()` negates.
- `expect(locator).toBeVisible({ timeout: 10_000 })` overrides the timeout.
- `expect.poll(async () => fetchStatus()).toBe('done')` retries any async function.

#### L2.5 Fixtures, hooks and grouping

Built-in fixtures: `page`, `context`, `browser`, `browserName`, `request` (API client).

```ts
import { test, expect } from '@playwright/test';

// describe() groups related tests under one name in the report
test.describe('Cart', () => {
  // beforeEach runs before EVERY test in this group
  test.beforeEach(async ({ page }) => {
    await page.goto('/shop');   // relative path: uses baseURL from the config
  });

  test('adds an item', async ({ page }) => {
    // Click the first "Add to cart" button on the page
    await page.getByRole('button', { name: 'Add to cart' }).first().click();
    // The cart badge should now show 1
    await expect(page.getByTestId('cart-count')).toHaveText('1');
  });

  test.skip('coupon flow', async () => {});          // skipped: not run at all
  test.fixme('broken on Safari', async () => {});     // marked as known-broken, not run
  test('slow checkout', async ({ page }) => {
    test.slow();                                      // gives this test 3x the normal timeout
  });
});

// afterAll runs once, after all tests in this file finish (per worker process)
test.afterAll(async () => { /* cleanup, e.g. delete test data */ });
```

Other controls: `test.only` (focus, never commit it), `test.describe.serial` (run in order, stop on first failure), `test.describe.configure({ mode: 'parallel' })`, and tags such as `test('login @smoke', ...)` run with `--grep @smoke`.

#### L2.6 Navigation and waiting for events

```ts
// Open a page; continue once the HTML is parsed (don't wait for every image)
await page.goto('/login', { waitUntil: 'domcontentloaded' });
// Wait until the address bar changes to the dashboard (** matches anything)
await page.waitForURL('**/dashboard');

// Start listening for the API response BEFORE clicking,
// otherwise a fast response could arrive before we start waiting
const respPromise = page.waitForResponse('**/api/orders');
await page.getByRole('button', { name: 'Place order' }).click();
const resp = await respPromise;          // now wait for it to arrive
expect(resp.ok()).toBeTruthy();          // status code is 200-299
```

### Level 3: Intermediate

At this level you structure a suite and handle real-world flows: page objects, saved logins, API calls, mocked networks, frames, tabs and files.

#### L3.1 Page Object Model (POM)

```ts
// pages/LoginPage.ts
// A Page Object: one class that knows how to find and use the login page
import { Page, Locator, expect } from '@playwright/test';

export class LoginPage {
  // Locators for each element we use, declared once
  readonly email: Locator;
  readonly password: Locator;
  readonly submit: Locator;
  readonly error: Locator;

  // The constructor receives the test's page and sets up the locators
  constructor(private readonly page: Page) {
    this.email = page.getByLabel('Email');
    this.password = page.getByLabel('Password');
    this.submit = page.getByRole('button', { name: 'Sign in' });
    this.error = page.getByRole('alert');   // the red error message box
  }

  // Open the login page
  async goto() { await this.page.goto('/login'); }

  // One method for the whole "log in" action, reusable in any test
  async login(email: string, pwd: string) {
    await this.email.fill(email);
    await this.password.fill(pwd);
    await this.submit.click();
  }

  // Small helper: check the error box shows the given message
  async expectError(msg: string) { await expect(this.error).toHaveText(msg); }
}
```

```ts
// tests/login.spec.ts
import { test } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';   // our page object

test('rejects a wrong password', async ({ page }) => {
  const login = new LoginPage(page);           // wrap the test's page
  await login.goto();                          // open /login
  await login.login('user@test.com', 'wrong'); // try a bad password
  await login.expectError('Invalid credentials'); // the app must show an error
});
```

Rule of thumb: page objects hold locators and actions. Tests hold the assertions that express business intent, plus thin helpers like `expectError`.

#### L3.2 Authentication: log in once, reuse everywhere

Use a **setup project** that logs in and saves cookies and localStorage to a file. Other projects start already signed in.

```ts
// tests/auth.setup.ts
// Runs ONCE before the other tests: logs in and saves the session to a file
import { test as setup, expect } from '@playwright/test';
const authFile = 'playwright/.auth/user.json';   // where cookies + localStorage are saved

setup('authenticate', async ({ page }) => {
  await page.goto('/login');
  // Read credentials from environment variables, never hard-code them
  await page.getByLabel('Email').fill(process.env.USER_EMAIL!);
  await page.getByLabel('Password').fill(process.env.USER_PASSWORD!);
  await page.getByRole('button', { name: 'Sign in' }).click();
  // Make sure login really worked before saving
  await expect(page.getByText('Dashboard')).toBeVisible();
  // Save the logged-in state (cookies, localStorage) to the file
  await page.context().storageState({ path: authFile });
});
```

```ts
// playwright.config.ts (projects part)
projects: [
  // 1) The "setup" project runs only files ending in .setup.ts
  { name: 'setup', testMatch: /.*\.setup\.ts/ },
  {
    name: 'chromium',
    use: {
      ...devices['Desktop Chrome'],                 // Chrome window size, user agent, etc.
      storageState: 'playwright/.auth/user.json',   // start every test already logged in
    },
    dependencies: ['setup'],                        // run "setup" first
  },
],
```

Add `playwright/.auth` to `.gitignore`; the file holds live session tokens. For several roles, save one file per role (`admin.json`, `viewer.json`) and use `test.use({ storageState: '...' })` per file or describe block.

#### L3.3 API testing

```ts
import { test, expect } from '@playwright/test';

// `request` is a built-in API client: no browser is opened
test('create and fetch a project via API', async ({ request }) => {
  // Send a POST request with a JSON body and an auth header
  const create = await request.post('/api/projects', {
    data: { name: 'Metro Line 3', budgetCr: 1200 },
    headers: { Authorization: `Bearer ${process.env.API_TOKEN}` },
  });
  expect(create.status()).toBe(201);        // 201 = Created
  const { id } = await create.json();       // read the new project's id from the response

  // Fetch the same project back by id
  const get = await request.get(`/api/projects/${id}`);
  await expect(get).toBeOK();               // status is 200-299
  // The response must contain at least these fields (extra fields are allowed)
  expect(await get.json()).toMatchObject({ name: 'Metro Line 3' });
});
```

A common hybrid pattern seeds data through the API, checks it in the UI, then cleans up through the API. It is fast and keeps UI tests focused.

#### L3.4 Network interception and mocking

```ts
// MOCK: when the page calls /api/projects, return fake data instead of the real server
await page.route('**/api/projects', route =>
  route.fulfill({ status: 200, json: [{ id: 1, name: 'Mocked project' }] }));

// MODIFY: let the real request go through, then change the response
await page.route('**/api/user', async route => {
  const response = await route.fetch();     // call the real server
  const json = await response.json();
  json.role = 'admin';                      // pretend the user is an admin
  await route.fulfill({ response, json });  // send the edited response to the page
});

// FAIL: simulate a server error to test the app's error screen
await page.route('**/api/report', route => route.fulfill({ status: 500 }));
// BLOCK: skip images and fonts to make tests faster
await page.route('**/*.{png,jpg,woff2}', route => route.abort());

// REPLAY: answer API calls from a recorded HAR file (update: true re-records it)
await page.routeFromHAR('hars/api.har', { url: '**/api/**', update: false });
```

Register routes **before** the navigation or action that triggers the request.

#### L3.5 Frames, new tabs, popups and dialogs

```ts
// IFRAME: step inside the payment iframe, then find elements as usual
const frame = page.frameLocator('#payment-iframe');
await frame.getByLabel('Card number').fill('4242 4242 4242 4242');

// NEW TAB: start waiting for the new tab BEFORE clicking the link that opens it
const pagePromise = context.waitForEvent('page');
await page.getByRole('link', { name: 'Open report' }).click();
const newTab = await pagePromise;          // the new tab's Page object
await newTab.waitForLoadState();           // wait for it to finish loading
await expect(newTab).toHaveTitle(/Report/);

// POPUP: same idea for a window opened with window.open()
const popupPromise = page.waitForEvent('popup');
await page.getByText('Help').click();
const popup = await popupPromise;

// DIALOG: alert/confirm/prompt boxes are dismissed automatically unless you handle them.
// Here we register a one-time handler that clicks "OK"
page.once('dialog', d => d.accept());
await page.getByRole('button', { name: 'Delete' }).click();
```

#### L3.6 File upload and download

```ts
// UPLOAD: put a local file into an <input type="file">
await page.getByLabel('Attach file').setInputFiles('fixtures/report.pdf');
await page.getByLabel('Attach file').setInputFiles([]);   // remove the selected file

// DOWNLOAD: start waiting first, then click the button that triggers the download
const downloadPromise = page.waitForEvent('download');
await page.getByRole('button', { name: 'Export CSV' }).click();
const download = await downloadPromise;
// Check the file name the server suggested ends in .csv
expect(download.suggestedFilename()).toMatch(/\.csv$/);
// Save the file to the downloads folder so you can inspect it
await download.saveAs('downloads/' + download.suggestedFilename());
```

#### L3.7 Test data and environments

- Keep secrets in environment variables. Load them with `dotenv` in the config; never hard-code them.
- Data-driven tests: loop over an array and create one `test()` per item, giving each a unique title.

```ts
// Test data: one entry per case we want to check
const users = [
  { role: 'admin', canDelete: true },
  { role: 'viewer', canDelete: false },
];
// Create one separate test per entry; the title must be unique, so include the role
for (const u of users) {
  test(`delete button for ${u.role}`, async ({ page }) => {
    /* log in as u.role, then check the Delete button matches u.canDelete */
  });
}
```

### Level 4: Advanced

At this level you control how the suite runs: configuration, parallelism, custom fixtures, visual checks, debugging and reporting.

#### L4.1 A production-grade playwright.config.ts

```ts
import { defineConfig, devices } from '@playwright/test';
import 'dotenv/config';                  // loads variables from a .env file into process.env

export default defineConfig({
  testDir: './tests',                    // where to look for test files
  timeout: 30_000,                       // max time for one test: 30 s
  expect: { timeout: 5_000 },            // max time one expect() keeps retrying: 5 s
  fullyParallel: true,                   // run tests inside a file in parallel too
  forbidOnly: !!process.env.CI,          // on CI, fail if someone committed test.only
  retries: process.env.CI ? 2 : 0,       // retry failed tests twice on CI, never locally
  workers: process.env.CI ? 4 : undefined, // 4 parallel processes on CI; local = auto
  // Several reports at once: HTML for people, list for the console, JUnit for CI tools
  reporter: [['html', { open: 'never' }], ['list'], ['junit', { outputFile: 'results.xml' }]],

  // Settings shared by every test
  use: {
    baseURL: process.env.BASE_URL ?? 'http://localhost:3000', // page.goto('/x') uses this
    trace: 'on-first-retry',             // record a trace when a test is retried
    screenshot: 'only-on-failure',       // keep screenshots only for failed tests
    video: 'retain-on-failure',          // keep videos only for failed tests
    actionTimeout: 10_000,               // max time for one click/fill: 10 s
    locale: 'en-IN',                     // browser language and number format
    timezoneId: 'Asia/Kolkata',          // browser time zone (IST)
  },

  // Projects = the same tests run in different setups
  projects: [
    { name: 'setup', testMatch: /.*\.setup\.ts/ },  // login step, runs first
    { name: 'chromium', use: { ...devices['Desktop Chrome'] }, dependencies: ['setup'] },
    { name: 'firefox',  use: { ...devices['Desktop Firefox'] }, dependencies: ['setup'] },
    { name: 'webkit',   use: { ...devices['Desktop Safari'] }, dependencies: ['setup'] },
    { name: 'mobile',   use: { ...devices['Pixel 7'] }, dependencies: ['setup'] }, // phone emulation
  ],

  // Start the app automatically before the tests
  webServer: {
    command: 'npm run start',            // how to start the app
    url: 'http://localhost:3000',        // wait until this URL responds
    reuseExistingServer: !process.env.CI, // locally, reuse an app you already started
  },
});
```

#### L4.2 Parallelism, workers and sharding

- **Workers** are separate OS processes. By default, files run in parallel and tests inside a file run in order. `fullyParallel: true` also spreads tests within a file across workers.
- Each worker has its own browser. Tests never share a context unless you build that on purpose.
- **Sharding** splits the suite across machines:

```powershell
# Split the suite into 4 equal parts; each machine runs one part (blob reporter for merging)
npx playwright test --shard=1/4 --reporter=blob
# On machine 2, and so on up to 4/4
npx playwright test --shard=2/4 --reporter=blob
# Afterwards: copy every machine's blob-report into one folder and merge into one HTML report
npx playwright merge-reports --reporter html ./all-blob-reports
```

```bat
REM Split the suite into 4 equal parts; each machine runs one part (blob reporter for merging)
npx playwright test --shard=1/4 --reporter=blob
REM On machine 2, and so on up to 4/4
npx playwright test --shard=2/4 --reporter=blob
REM Afterwards: copy every machine's blob-report into one folder and merge into one HTML report
npx playwright merge-reports --reporter html ./all-blob-reports
```

Use `reporter: 'blob'` on the shards so that `merge-reports` can combine them.

#### L4.3 Custom fixtures (the expert's main tool)

Fixtures replace most `beforeEach` code. They are lazy, composable, typed and handle their own teardown.

```ts
// fixtures.ts
import { test as base, expect } from '@playwright/test';
import { LoginPage } from './pages/LoginPage';
import { DashboardPage } from './pages/DashboardPage';

// Describe the type of each custom fixture we are adding
type Fixtures = {
  loginPage: LoginPage;
  dashboard: DashboardPage;
  testProject: { id: number; name: string };
};

// base.extend() creates a new `test` that knows about our fixtures
export const test = base.extend<Fixtures>({
  // Page-object fixtures: build the object and hand it to the test with use()
  loginPage: async ({ page }, use) => { await use(new LoginPage(page)); },
  dashboard: async ({ page }, use) => { await use(new DashboardPage(page)); },

  // Data fixture with setup AND teardown in one place
  testProject: async ({ request }, use) => {
    // SETUP: create a project through the API with a unique name
    const res = await request.post('/api/projects', { data: { name: `pw-${Date.now()}` } });
    const project = await res.json();
    await use(project);                                   // the test runs here
    // TEARDOWN: runs after the test, even if the test failed
    await request.delete(`/api/projects/${project.id}`);
  },
});
// Re-export expect so tests import everything from one file
export { expect };
```

```ts
// tests/project.spec.ts
// Import from OUR fixtures file, not from '@playwright/test'
import { test, expect } from '../fixtures';

// Just name the fixtures you need: Playwright creates them (and cleans up) for you
test('project appears on dashboard', async ({ dashboard, testProject }) => {
  await dashboard.goto();
  // testProject was created by the fixture, so we know its name
  await expect(dashboard.projectRow(testProject.name)).toBeVisible();
});
```

Worker-scoped fixtures (`{ scope: 'worker' }`) are created once per worker, for example a database connection. `{ auto: true }` makes a fixture run for every test, for example to capture console errors.

#### L4.4 Visual regression testing

```ts
// Compare the page with a saved baseline image called dashboard.png
await expect(page).toHaveScreenshot('dashboard.png', {
  fullPage: true,                 // capture the whole scrollable page
  maxDiffPixelRatio: 0.01,        // allow up to 1% of pixels to differ
  // Cover parts that change on every run so they don't cause false failures
  mask: [page.locator('.timestamp'), page.locator('.avatar')],
  animations: 'disabled',         // stop CSS animations before capturing
});
// Compare just one element instead of the whole page
await expect(page.getByTestId('chart')).toHaveScreenshot();
```

The first run writes the baseline. Update baselines with `npx playwright test --update-snapshots`. Baselines depend on OS and browser, so generate them in the same Docker image CI uses.

For structure rather than pixels, use ARIA snapshots: `await expect(page.getByRole('navigation')).toMatchAriaSnapshot(...)`.

#### L4.5 Debugging toolkit

| Tool | When to use | How |
| --- | --- | --- |
| UI mode | Local development; time-travel through every step | `npx playwright test --ui` |
| Inspector | Step line by line, try locators live | `--debug` or `await page.pause()` |
| Trace Viewer | A CI failure you cannot reproduce: DOM snapshots, network, console, source | `npx playwright show-trace trace.zip`, or open it from the HTML report |
| VS Code extension | Run or debug from the editor, pick locators, set breakpoints | "Playwright Test for VS Code" |
| Verbose logs | Find out why an action is waiting | PowerShell `$env:DEBUG='pw:api'`, Command Prompt `set DEBUG=pw:api`, then `npx playwright test` ([2.5](#25-debug-a-failing-test)) |
| Console / network events | Catch app errors during tests | `page.on('console', ...)`, `page.on('requestfailed', ...)` |

#### L4.6 Reporters and test annotations

- Built-in reporters: `list`, `line`, `dot`, `html`, `json`, `junit`, `blob`, `github`.
- Add a custom reporter by implementing `onBegin`, `onTestEnd` and `onEnd`.
- `test.step('Add item to cart', async () => {...})` groups actions into readable steps in reports and traces.
- `testInfo.attach('payload', { body: JSON.stringify(data), contentType: 'application/json' })` attaches evidence to the report.
- `test.info().annotations.push({ type: 'issue', description: 'JIRA-123' })` links a test to a ticket.

#### L4.7 Emulation

```ts
// test.use() changes browser settings for the tests in this file or describe block
test.use({
  ...devices['iPhone 15'],                                  // screen size, touch, mobile user agent
  geolocation: { latitude: 28.6139, longitude: 77.2090 },   // pretend to be in New Delhi
  permissions: ['geolocation'],                             // allow location access without a prompt
  colorScheme: 'dark',                                      // dark mode
  offline: false,                                           // set true to test offline behaviour
});

// Freeze the browser clock at a fixed date and time (useful for date-based UI)
await page.clock.setFixedTime(new Date('2026-03-31T10:00:00+05:30'));
```

### Level 5: Expert

Expert work is less about API calls and more about building a suite a team can trust: reliable in CI, fast, maintainable and broad in what it covers.

#### L5.1 CI/CD with GitHub Actions (sharded)

```yaml
# .github/workflows/playwright.yml
name: e2e
on: [push, pull_request]            # run on every push and pull request

jobs:
  # JOB 1: run the tests, split across 4 parallel machines
  test:
    runs-on: ubuntu-latest
    # Official image with browsers pre-installed; keep the tag equal to your package version
    container: mcr.microsoft.com/playwright:v1.65.2-noble
    strategy:
      fail-fast: false                # let all shards finish even if one fails
      matrix: { shard: [1, 2, 3, 4] } # creates 4 copies of this job
    steps:
      - uses: actions/checkout@v4     # get the repository code
      - uses: actions/setup-node@v4
        with: { node-version: 22 }
      - run: npm ci                   # install exact versions from package-lock.json
      # Each copy runs its quarter of the suite and writes a "blob" report
      - run: npx playwright test --shard=${{ matrix.shard }}/4 --reporter=blob
        env:                          # secrets come from repo settings, not from code
          BASE_URL: ${{ secrets.BASE_URL }}
          USER_PASSWORD: ${{ secrets.USER_PASSWORD }}
      # Save the blob report even when tests fail (if: always())
      - uses: actions/upload-artifact@v4
        if: always()
        with: { name: blob-${{ matrix.shard }}, path: blob-report, retention-days: 7 }

  # JOB 2: combine the 4 blob reports into one HTML report
  merge:
    needs: test                       # wait for all test shards
    if: always()                      # merge even if some tests failed
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22 }
      - run: npm ci
      # Download every blob-* artifact into one folder
      - uses: actions/download-artifact@v4
        with: { path: all-blob-reports, pattern: blob-*, merge-multiple: true }
      - run: npx playwright merge-reports --reporter html ./all-blob-reports
      # Publish the final HTML report so you can download and open it
      - uses: actions/upload-artifact@v4
        with: { name: html-report, path: playwright-report }
```

The same pattern works on GitLab CI, Jenkins or Azure DevOps: use the official Docker image, pass secrets as environment variables, publish JUnit and HTML reports, and keep traces as artifacts. If your company Git is self-hosted (for example a GitLab-based forge), use its native CI file with the same steps.

#### L5.2 A flakiness strategy

A flaky test passes and fails on the same code. Root causes, in rough order of frequency:

1. **Shared state:** tests depend on each other's data. Fix: unique data per test (fixtures plus timestamps), API cleanup, no `describe.serial` chains.
2. **Wrong waits:** fixed sleeps or non-retrying checks such as `expect(await loc.isVisible()).toBe(true)`. Fix: web-first assertions, `waitForResponse`, `expect.poll`.
3. **Weak locators:** CSS tied to layout or auto-generated class names. Fix: roles, labels and test ids.
4. **Environment:** slow test servers, third-party scripts, animations. Fix: mock third parties with `page.route`, `animations: 'disabled'`, separate test environments.
5. **Time and randomness:** dates, time zones, A/B flags. Fix: `page.clock`, fixed `timezoneId`, feature-flag overrides.

Process: run with `--repeat-each=20 --workers=4` to reproduce. Read the trace from the first retry. Quarantine with a `@flaky` tag rather than ignoring it, and track the flaky rate as a metric. Retries are a safety net, not a fix; a test that passes only on retry still needs work.

#### L5.3 Framework architecture

```text
e2e/
├── playwright.config.ts # one config: projects per browser and environment
├── fixtures/            # base.extend: page objects, test data, API clients for tests
├── pages/               # page objects and shared components (Header, DataTable)
├── api/                 # typed API clients used to create and delete test data
├── data/                # factories that build fresh data (not static JSON dumps)
├── utils/               # date helpers, environment config, custom matchers
├── tests/
│   ├── smoke/           # @smoke: quick checks, under 5 minutes, run on every PR
│   ├── regression/      # full suite, run nightly on all browsers
│   └── api/             # API-only tests (no browser)
└── reporters/           # custom reporter, e.g. post results to Slack or a dashboard
```

Principles:

- Tests read like specs. Mechanics live in fixtures and page objects.
- Each test is independent and can run alone, in any order, in parallel.
- Prefer API setup over UI setup. Test each UI flow once through the UI, then shortcut it everywhere else.
- Add custom matchers with `expect.extend` for domain checks, for example `toHaveStatusBadge('Delayed')`.
- Run lint rules such as `eslint-plugin-playwright` to catch missing `await`, `page.waitForTimeout` and committed `test.only`.

#### L5.4 Performance of the suite

- Reuse auth with `storageState`. Logging in through the UI in every test is the biggest waste.
- Block analytics, fonts and images you don't assert on.
- Use `fullyParallel` plus sharding. Balance shards so no single slow file dominates.
- Run a smoke tag on PRs and the full matrix nightly.
- Measure page performance where it matters, for example with `page.evaluate(() => performance.getEntriesByType('navigation'))`.

#### L5.5 Accessibility testing

```ts
// Install first: npm i -D @axe-core/playwright
import AxeBuilder from '@axe-core/playwright';

test('dashboard has no serious a11y violations', async ({ page }) => {
  await page.goto('/dashboard');
  // Scan the page against WCAG 2.0 level A and AA rules
  const results = await new AxeBuilder({ page }).withTags(['wcag2a', 'wcag2aa']).analyze();
  // Keep only serious and critical problems; the test fails if any remain
  expect(results.violations.filter(v => ['serious', 'critical'].includes(v.impact!))).toEqual([]);
});
```

Role-based locators give you basic accessibility coverage for free: if `getByRole('button', { name: 'Save' })` cannot find the button, screen readers probably can't either.

#### L5.6 Component testing (experimental)

```ts
// Button.spec.tsx  (package: @playwright/experimental-ct-react)
import { test, expect } from '@playwright/experimental-ct-react';
import { Button } from './Button';   // the React component under test

test('calls onClick', async ({ mount }) => {
  let clicked = false;                // will flip to true when the button is clicked
  // mount() renders just this component in a real browser
  const c = await mount(<Button label="Save" onClick={() => (clicked = true)} />);
  await c.click();                    // click the rendered button
  expect(clicked).toBe(true);         // our onClick handler must have run
});
```

This mounts React, Vue or Svelte components in a real browser. It is still experimental; many teams use Vitest browser mode or Storybook tests for this layer instead.

#### L5.7 AI agents, MCP and the CLI

- **Playwright MCP** (`npx @playwright/mcp@latest`) lets AI assistants drive a browser through accessibility snapshots instead of screenshots. Use it to explore an app, reproduce bugs or draft tests.
- **playwright-cli** is a token-efficient command-line mode for agents, added in 1.58 ([release notes](https://overctrl-web.vercel.app/r/microsoft/playwright/releases/v1.58.0)).
- Treat AI-generated tests like codegen output: review locators, add meaningful assertions and keep them under your fixtures and conventions.

#### L5.8 Keeping up with releases

Playwright ships a minor version about every 4 to 8 weeks. Recent versions added test locks (1.63) and `locator.within()` plus shuffled runs (1.64) ([TestDino](https://testdino.com/blog/playwright-1-64-release)), and 1.65 brought Bun support and 11 breaking changes ([TestDino](https://testdino.com/blog/playwright-1-65-release)); 1.65.2 is the latest patch. Upgrade steps: [2.9](#29-upgrade-and-clean-up). Pin the exact version in `package.json`, keep the Docker image tag in step with it, and read the release notes before each upgrade.

## Part 5: Interview Q&A

These 32 questions go from basic to scenario-based. Try answering each one aloud before reading the answer.

### Basic

**Q1. What is Playwright and which browsers does it support?** A Node-based (also Python, Java, .NET) framework for end-to-end testing and automation. It drives Chromium, Firefox and WebKit through one API, plus branded Chrome and Edge through `channel`.

**Q2. How is Playwright different from Selenium?** Selenium talks to browsers through WebDriver, one HTTP command at a time. Playwright uses a persistent WebSocket connection with browser-specific protocols, so it is faster and can see network events. Playwright has built-in auto-waiting, web-first assertions, a test runner, parallelism, tracing and network mocking. Selenium needs extra libraries for most of these, but supports more languages and older browsers.

**Q3. How is it different from Cypress?** Cypress runs inside the browser; Playwright controls it from outside. So Playwright handles multiple tabs, multiple origins, iframes and several browsers, including Safari's WebKit, naturally, and it parallelises for free. Cypress has a polished interactive runner, but its parallel runs and some features depend on its paid cloud.

**Q4. What are Browser, BrowserContext and Page?** `Browser` is one browser process. `BrowserContext` is an isolated session inside it, with its own cookies, storage and cache, like an incognito window. `Page` is a single tab in a context. The test runner gives each test a new context, which is cheap and keeps tests isolated.

**Q5. What is auto-waiting?** Before an action, Playwright waits until the element is attached, visible, stable, enabled and not covered by another element. It retries until the action timeout, so manual sleeps are rarely needed.

**Q6. What's the difference between `locator()` and `$()` / `elementHandle`?** A locator is lazy and re-queries the DOM on every use, so it doesn't go stale and works with auto-waiting. An ElementHandle points to one specific node and can go stale. Handles are discouraged; use locators.

**Q7. Which locator should you prefer and why?** `getByRole` with an accessible name first, then `getByLabel`, `getByPlaceholder`, `getByText`, then `getByTestId`. CSS and XPath come last. User-facing locators survive refactors and reflect what users and assistive technology see.

**Q8. `fill()` vs `pressSequentially()`?** `fill()` sets the value in one go after clearing it; it is fast and right for most inputs. `pressSequentially()` types key by key and fires every keyboard event. Use it for autocomplete or input masks that react to each key.

**Q9. What does `npx playwright codegen` do?** It opens a browser and records your actions as test code with suggested locators. It's a starting point, not a finished test.

**Q10. Why do tests fail when you forget `await`?** Playwright calls return Promises. Without `await`, the test moves on before the action or assertion finishes. Assertions may never be checked, and the test may end while the browser is still working. ESLint's `no-floating-promises` rule catches this.

### Intermediate

**Q11. Web-first vs generic assertions?** Web-first assertions (`await expect(locator).toBeVisible()`) retry until a timeout. Generic assertions (`expect(value).toBe(5)`) check once. Writing `expect(await loc.isVisible()).toBe(true)` throws away the retry and causes flakiness.

**Q12. What is strict mode?** An action on a locator that matches more than one element throws an error. It forces precise locators. Use `.first()`, `.nth()` or `.filter()` only when you really mean "one of many".

**Q13. How do you handle authentication efficiently?** Log in once in a setup project, save `storageState` to a JSON file, and point other projects at it with `use.storageState` and `dependencies: ['setup']`. Use one file per role. Never commit the file.

**Q14. How do you mock an API?** Call `page.route(urlPattern, handler)` before the request happens. In the handler, `route.fulfill()` returns fake data, `route.abort()` blocks the request, `route.continue()` changes it, and `route.fetch()` modifies a real response. `routeFromHAR` replays recorded traffic.

**Q15. How do you handle a new tab?** Start waiting first: `const p = context.waitForEvent('page')`, then click, then `const newPage = await p`. If you wait after the click, you may miss the event.

**Q16. How do you work with iframes?** `page.frameLocator('iframe#pay').getByLabel('Card')`. Frame locators chain like normal locators and auto-wait for the frame.

**Q17. What is the Page Object Model and its pros and cons?** A class per page or component holds locators and actions. Pros: reuse, one place to fix a changed selector, readable tests. Cons: it can become a god class, or hide assertions so tests stop saying what they check. Keep page objects small and expose them through fixtures.

**Q18. How do you run tests across browsers and devices?** Define `projects` in the config with `devices['Desktop Firefox']`, `devices['iPhone 15']` and so on. Run all of them or select one with `--project`.

**Q19. How do you do API testing in Playwright?** Use the `request` fixture or `request.newContext()` to send GET, POST, PUT and DELETE, then assert on `status()`, `json()` and `toBeOK()`. It shares cookies with the browser context when you use `page.request`.

**Q20. `beforeEach` vs fixtures?** Hooks run for every test in scope, whether the test needs them or not, and teardown is separate. Fixtures run only when a test asks for them, compose with each other, are typed, and keep setup and teardown together around `use()`. Experts prefer fixtures.

### Advanced

**Q21. Explain workers, `fullyParallel` and sharding.** Workers are parallel processes on one machine. Files are spread across them; `fullyParallel` also spreads tests within a file. Sharding (`--shard=i/n`) splits the suite across machines. The blob reports are then combined with `merge-reports`.

**Q22. Test-scoped vs worker-scoped fixtures?** Test-scoped fixtures are created and torn down for each test, like `page`. Worker-scoped fixtures are created once per worker process and shared by its tests, for example a DB pool or an expensive login. Mutable state in worker fixtures can leak between tests, so use them carefully.

**Q23. How does the Trace Viewer help, and what trace setting would you use in CI?** It records each action with DOM snapshots before and after, network calls, console output, the source line and timing, so you can replay a CI failure offline. `trace: 'on-first-retry'` (or `retain-on-failure`) gives evidence without the cost of tracing every passing test.

**Q24. How do you make visual tests stable?** Generate baselines in the same Docker image as CI. Mask dynamic regions, disable animations and fix fonts, time and locale. Use a small `maxDiffPixelRatio`, and snapshot components rather than whole pages where you can.

**Q25. How do you test time-dependent features?** Use the clock API: `page.clock.setFixedTime()`, `page.clock.install()` with `runFor()`, or `fastForward()`. Set `timezoneId` and `locale` in the config.

**Q26. How do you retry an arbitrary async condition?** `await expect.poll(() => api.getStatus(id), { timeout: 30_000 }).toBe('done')`, or `await expect(async () => { ... }).toPass()` for a whole block.

**Q27. How do you extend `expect` with custom matchers?** Call `expect.extend({ async toHaveBadge(locator, text) { ... return { pass, message } } })`, then export that `expect` from your fixtures file, and add type declarations for TypeScript.

### Scenario-based

**Q28. A test passes locally but fails in CI 1 time in 10. How do you investigate?** Open the trace from the failed run. Reproduce with `--repeat-each=30 --workers=<CI count>`. Look for shared data, race conditions such as a click before a response arrives, non-retrying assertions, animations and CI being slower. Fix the root cause: wait for the specific response or state, use unique data, mock unstable dependencies. Tag it `@flaky` until fixed, and don't just raise retries.

**Q29. Your suite of 1,200 tests takes 90 minutes. How would you cut it to 15?** Measure first, using the HTML report's durations. Replace UI logins with `storageState` and UI data setup with API calls. Block third-party assets. Enable `fullyParallel` and shard across 6 to 8 machines. Split into a PR smoke set and a nightly full matrix. Remove duplicate coverage that unit or API tests already provide.

**Q30. A button only enables after a backend job completes, which can take up to 60 s. How do you wait?** Use `await expect(button).toBeEnabled({ timeout: 60_000 })`, or poll the job API with `expect.poll` and then assert on the UI. Never use `waitForTimeout(60000)`.

**Q31. The app uses OTP or CAPTCHA at login. How do you automate it?** You shouldn't beat these in tests (the PAIMANA login has a CAPTCHA). Ask for a test-environment bypass: a fixed OTP, a test-mode CAPTCHA key or an API that issues a session. Or log in once through a backdoor API and save `storageState`. For real OTP flows, read the code from a test mailbox or SMS API.

**Q32. How would you design a framework for a team of 10 testers across 3 apps?** Use a shared fixtures and utilities package, a page-object layer per app, and typed API clients for data. Use config projects per app, environment and browser, with environment-based config and secrets in the CI vault. Enforce lint rules and code review, tag tests by suite and owner, and run sharded CI with merged HTML reports. Track pass rate, flaky rate and duration on a dashboard, and document conventions in a README.

## Part 6: Cheat sheet, learning path and sources

### Cheat sheet

| Need | Code |
| --- | --- |
| Go to a page | `await page.goto('/path')` |
| Find by role | `page.getByRole('button', { name: 'Save' })` |
| Find by label / test id | `page.getByLabel('Email')`, `page.getByTestId('id')` |
| Narrow a match | `.filter({ hasText: 'x' })`, `.nth(i)`, `.first()` |
| Type / click / select | `.fill('v')`, `.click()`, `.selectOption('v')` |
| Assert visible / text | `await expect(loc).toBeVisible()`, `.toHaveText('x')` |
| Assert URL / title | `await expect(page).toHaveURL(/x/)`, `.toHaveTitle(/x/)` |
| Wait for an API call | `const r = page.waitForResponse('**/api/x'); await act; await r` |
| Mock an API | `await page.route('**/api/x', r => r.fulfill({ json }))` |
| iframe | `page.frameLocator('#f').getByText('x')` |
| New tab | `const p = context.waitForEvent('page'); await click; await p` |
| Upload / download | `.setInputFiles('f.pdf')`, `page.waitForEvent('download')` |
| Saved login | `use: { storageState: 'auth.json' }` |
| Basic Auth (UAT pop-up) | `use: { httpCredentials: { username: process.env.BASIC_AUTH_USER ?? '', password: process.env.BASIC_AUTH_PASS ?? '' } }` |
| Right folder? | `dir playwright.config.*` |
| Installed vs latest | `npx --no-install playwright --version`, `npm view @playwright/test version` |
| Screenshot compare | `await expect(page).toHaveScreenshot()` |
| Pause for debugging | `await page.pause()` |
| Run in UI mode | `npx playwright test --ui` |
| Reproduce flakiness | `npx playwright test --repeat-each=20` |
| Split across machines | `npx playwright test --shard=1/4` |

### Suggested 6-week learning path

1. **Week 1, basics:** Part 1 setup on your own PC, codegen, write 10 tests against a demo app such as `demo.playwright.dev/todomvc`, and learn the CLI flags.
2. **Week 2, core:** locators (role first), web-first assertions, hooks and tags. Rewrite your codegen tests by hand.
3. **Week 3, structure:** page objects, `storageState` auth, environment config with `.env`, data-driven tests.
4. **Week 4, beyond the UI:** API testing, `page.route` mocking, frames, tabs, files and dialogs.
5. **Week 5, scale:** custom fixtures, projects across browsers and mobile, Trace Viewer, visual tests, reporters.
6. **Week 6, production:** CI with Docker and sharding, a flakiness playbook, axe accessibility checks, lint rules, and a framework layout you could present in an interview.

Practice project: automate an end-to-end flow on a real app you know, covering login, create, search, edit, export and delete. Include API seeding, one mocked error state and a CI pipeline.

### Sources

- [Playwright docs](https://playwright.dev/docs/intro), [release notes](https://playwright.dev/docs/release-notes), [command line](https://playwright.dev/docs/test-cli), [codegen](https://playwright.dev/docs/codegen), [authentication](https://playwright.dev/docs/auth), [trace viewer](https://playwright.dev/docs/trace-viewer)
- [Node.js releases](https://nodejs.org/en/about/previous-releases)
- [Playwright 1.65 release guide (TestDino)](https://testdino.com/blog/playwright-1-65-release)
- [Playwright 1.64 release guide (TestDino)](https://testdino.com/blog/playwright-1-64-release)
- [Testing frameworks release feed (Releasebot)](https://releasebot.io/updates/categories/testing-frameworks)
- [Playwright 1.58 release notes](https://overctrl-web.vercel.app/r/microsoft/playwright/releases/v1.58.0)

Merged from three working files: "Playwright & Git: Errors and Fixes" (7 Dec 2026), "Playwright command reference" (21 Oct 2026) and "Playwright: Basic to Expert Guide" (latest version, including Level 0 and the per-project setup sections). Their contents now live in Parts 1 to 6; nothing was dropped except duplicates.
