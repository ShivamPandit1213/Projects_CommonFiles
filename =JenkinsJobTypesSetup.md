# Jenkins Job Setup Guide: Playwright Freestyle Job, Step by Step

Follow the steps in order, top to bottom. Each step says **where** to go in Jenkins, **what to enter** (with sample data), **why**, and **how to check** it worked. Reference material for the other Jenkins job types is in the appendices at the end.

## AM / PM times

Jenkins uses a 24-hour clock, so there is no AM/PM. For a PM time, add 12 to the hour.

| Time | Hour value | Schedule line (every day) |
| :--- | :---: | :--- |
| 11:00 AM | 11 | `0 11 * * *` |
| 12:00 noon | 12 | `0 12 * * *` |
| 1:00 PM | 13 | `0 13 * * *` |
| 3:30 PM | 15 | `30 15 * * *` |
| 6:00 PM | 18 | `0 18 * * *` |
| 11:30 PM | 23 | `30 23 * * *` |
| 12:00 midnight | 0 | `0 0 * * *` |

---

## Contents

Grouped by what you want to do. Click any line to jump to it.

- **1. Before you start**
    - [AM / PM times](#am--pm-times) — 24-hour clock for schedules
    - [How to Read This Guide](#how-to-read-this-guide) — what ✅ ⚠️ 🔶 ⬜ mean
    - [Sample Data Used Throughout](#sample-data-used-throughout) — names, URLs and values used in every example
- **2. Step-by-step: Playwright Freestyle job (Steps 1–20)**
    - [Part A: One-Time Jenkins Setup](#part-a-one-time-jenkins-setup) — Steps 1–6: machine, start Jenkins, plugins, Git credential, e-mail, report JavaScript
        - [Step 1: Check the Machine](#step-1-check-the-machine)
        - [Step 2: Start Jenkins](#step-2-start-jenkins)
        - [Step 3: Install Plugins](#step-3-install-plugins)
        - [Step 4: Add the Git Credential](#step-4-add-the-git-credential)
            - [Option A: HTTPS with a personal access token](#option-a-https-with-a-personal-access-token)
            - [Option B: SSH key (use when HTTPS to GitHub is blocked)](#option-b-ssh-key-use-when-https-to-github-is-blocked)
        - [Step 5: Set Up Email](#step-5-set-up-email)
        - [Step 6: Allow the Report's JavaScript (if not done in Step 2)](#step-6-allow-the-reports-javascript-if-not-done-in-step-2)
    - [Part B: Prepare the Project](#part-b-prepare-the-project) — Steps 7–8: make the Playwright project Jenkins-ready
        - [Step 7: Make the Project Jenkins-Ready](#step-7-make-the-project-jenkins-ready)
        - [Step 8: Know What the Build Will Run](#step-8-know-what-the-build-will-run)
    - [Part C: Create the Freestyle Job](#part-c-create-the-freestyle-job) — Steps 9–17: every section of the job form, worked example
        - [Step 9: Create the Job](#step-9-create-the-job)
        - [Step 10: General](#step-10-general)
        - [Step 11: Source Code Management](#step-11-source-code-management)
        - [Step 12: Triggers](#step-12-triggers)
        - [Step 13: Environment](#step-13-environment)
        - [Step 14: Build Steps](#step-14-build-steps)
        - [Step 15: Post-build Action: Publish HTML Reports](#step-15-post-build-action-publish-html-reports)
        - [Step 16: Post-build Action: E-mail Notification](#step-16-post-build-action-e-mail-notification)
        - [Step 17: Save](#step-17-save)
    - [Part D: Run and Verify](#part-d-run-and-verify) — Steps 18–20: first build, report, later changes
        - [Step 18: Run the First Build](#step-18-run-the-first-build)
        - [Step 19: Open the Report](#step-19-open-the-report)
        - [Step 20: Change the Tests Later](#step-20-change-the-tests-later)
- **3. When something goes wrong**
    - [Part E: Troubleshooting](#part-e-troubleshooting) — fix the first error in the console
        - [E.1 Checkout Problems](#e1-checkout-problems)
        - [E.2 Build Step Problems](#e2-build-step-problems)
        - [E.3 Test Run Problems](#e3-test-run-problems)
        - [E.4 Report Problems](#e4-report-problems)
        - [E.5 Email Problems](#e5-email-problems)
        - [E.6 Other Job Types](#e6-other-job-types)
- **4. Job types (reference)**
    - [Appendix A: Choosing a Job Type](#appendix-a-choosing-a-job-type) — which of the six job types to use
    - [Appendix B: Freestyle Project (All Fields)](#appendix-b-freestyle-project-all-fields) — every Freestyle field explained
        - [1. General](#1-general)
        - [2. Source Code Management](#2-source-code-management)
        - [3. Build Triggers](#3-build-triggers)
        - [4. Build Environment](#4-build-environment)
        - [5. Build Steps](#5-build-steps)
        - [6. Post-build Actions](#6-post-build-actions)
        - [7. Save and Test](#7-save-and-test)
    - [Appendix C: Pipeline](#appendix-c-pipeline) — job defined by a Jenkinsfile
        - [1. General](#1-general-1)
        - [2. Build Triggers](#2-build-triggers)
        - [3. Pipeline Definition (the core section)](#3-pipeline-definition-the-core-section)
            - [Option A — Pipeline script](#option-a--pipeline-script)
            - [Option B — Pipeline script from SCM (recommended)](#option-b--pipeline-script-from-scm-recommended)
        - [4. Sample Jenkinsfile](#4-sample-jenkinsfile)
        - [5. Save and Test](#5-save-and-test)
    - [Appendix D: Multibranch Pipeline](#appendix-d-multibranch-pipeline) — one job per branch / pull request
        - [1. General](#1-general-2)
        - [2. Branch Sources](#2-branch-sources)
        - [3. Build Configuration](#3-build-configuration)
        - [4. Scan Multibranch Pipeline Triggers](#4-scan-multibranch-pipeline-triggers)
        - [5. Orphaned Item Strategy](#5-orphaned-item-strategy)
        - [6. Other Sections](#6-other-sections)
        - [7. Save](#7-save)
    - [Appendix E: Organization Folder](#appendix-e-organization-folder) — every repo of a GitHub organisation
        - [1. General](#1-general-3)
        - [2. Projects (Repository Sources)](#2-projects-repository-sources)
        - [3. Project Recognizers](#3-project-recognizers)
        - [4. Scan Organization Triggers](#4-scan-organization-triggers)
        - [5. Orphaned Item Strategy & Child Strategies](#5-orphaned-item-strategy--child-strategies)
        - [6. Save](#6-save)
    - [Appendix F: Multi-configuration Project (Matrix)](#appendix-f-multi-configuration-project-matrix) — same build across browsers / OS / JDK
        - [1. General, Source Code Management, Build Triggers, Build Environment](#1-general-source-code-management-build-triggers-build-environment)
        - [2. Configuration Matrix (the core section)](#2-configuration-matrix-the-core-section)
        - [3. Build Steps](#3-build-steps)
        - [4. Post-build Actions](#4-post-build-actions)
        - [5. Save and Test](#5-save-and-test-1)
    - [Appendix G: Folder](#appendix-g-folder) — group jobs and scope credentials
        - [1. Configuration](#1-configuration)
        - [2. Folder-scoped Credentials (after saving)](#2-folder-scoped-credentials-after-saving)
        - [3. Add Jobs](#3-add-jobs)
    - [Appendix K: Mandatory Fields for Every Job Type (Quick Reference)](#appendix-k-mandatory-fields-for-every-job-type-quick-reference) — what you must enter, select, paste or attach
        - [K.1 Overview: all job types side by side](#k1-overview-all-job-types-side-by-side)
        - [K.2 Freestyle project](#k2-freestyle-project)
        - [K.3 Pipeline](#k3-pipeline)
        - [K.4 Multibranch Pipeline](#k4-multibranch-pipeline)
        - [K.5 Organization Folder](#k5-organization-folder)
        - [K.6 Multi-configuration project (Matrix)](#k6-multi-configuration-project-matrix)
        - [K.7 Folder](#k7-folder)
        - [K.8 Options that make other fields mandatory (all job types)](#k8-options-that-make-other-fields-mandatory-all-job-types)
        - [K.9 Credentials: what to enter, paste or attach](#k9-credentials-what-to-enter-paste-or-attach)
        - [K.10 One-time Jenkins setup (Part A)](#k10-one-time-jenkins-setup-part-a)
- **5. Pipelines and schedules**
    - [Appendix I: The Same Job as a Pipeline](#appendix-i-the-same-job-as-a-pipeline) — Part C rewritten as a Jenkinsfile
    - [Appendix H: Cron Schedule Cheat Sheet](#appendix-h-cron-schedule-cheat-sheet) — Build periodically / Poll SCM schedules
- **6. Credentials**
    - [Appendix J: Credential Types (All Six Explained)](#appendix-j-credential-types-all-six-explained) — what each credential type holds and how to use it
        - [J.1 Overview](#j1-overview)
        - [J.2 Fields common to every type](#j2-fields-common-to-every-type)
        - [J.3 Using credentials in a build step (bindings)](#j3-using-credentials-in-a-build-step-bindings)
        - [J.4 Username with password](#j4-username-with-password)
        - [J.5 GitHub App](#j5-github-app)
        - [J.6 SSH Username with private key](#j6-ssh-username-with-private-key)
        - [J.7 Secret file](#j7-secret-file)
        - [J.8 Secret text](#j8-secret-text)
        - [J.9 Certificate](#j9-certificate)
        - [J.10 Which type should I create?](#j10-which-type-should-i-create)
        - [J.11 Rules for credentials](#j11-rules-for-credentials)
- **7. Build steps: Command Prompt, Playwright and Selenium**
    - [Appendix L: Command Prompt vs Jenkins "Execute Windows batch command"](#appendix-l-command-prompt-vs-jenkins-execute-windows-batch-command) — why the same commands behave differently
        - [L.1 The differences at a glance](#l1-the-differences-at-a-glance)
        - [L.2 The same run, side by side](#l2-the-same-run-side-by-side)
        - [L.3 What is mandatory in a Jenkins batch step](#l3-what-is-mandatory-in-a-jenkins-batch-step)
        - [L.4 Making a failure stop the step](#l4-making-a-failure-stop-the-step)
        - [L.5 Turning a working Command Prompt command into a Jenkins step](#l5-turning-a-working-command-prompt-command-into-a-jenkins-step)
        - [L.6 "Works in Command Prompt, fails in Jenkins": quick lookup](#l6-works-in-command-prompt-fails-in-jenkins-quick-lookup)
        - [L.7 In a Pipeline (bat steps)](#l7-in-a-pipeline-bat-steps)
    - [Appendix N: Execute Windows batch command, Playwright vs Selenium](#appendix-n-execute-windows-batch-command-playwright-vs-selenium) — setup, code and flow side by side
        - [N.1 Execute Windows batch command for Playwright](#n1-execute-windows-batch-command-for-playwright)
        - [N.2 Execute Windows batch command for Selenium](#n2-execute-windows-batch-command-for-selenium)
        - [N.3 Side by side](#n3-side-by-side)
        - [N.4 Rules that are the same for both](#n4-rules-that-are-the-same-for-both)
- **8. Selenium**
    - [Appendix M: Selenium Sample (Java + Maven + TestNG)](#appendix-m-selenium-sample-java--maven--testng) — complete Selenium project and job
        - [M.1 Sample data for this appendix](#m1-sample-data-for-this-appendix)
        - [M.2 Playwright vs Selenium on Jenkins](#m2-playwright-vs-selenium-on-jenkins)
        - [M.3 Project files](#m3-project-files)
        - [M.4 Test code](#m4-test-code)
        - [M.5 Run locally first (Command Prompt)](#m5-run-locally-first-command-prompt)
        - [M.6 One-time Jenkins setup for Java projects](#m6-one-time-jenkins-setup-for-java-projects)
        - [M.7 Freestyle job for Selenium](#m7-freestyle-job-for-selenium)
        - [M.8 The same job as a Pipeline (Jenkinsfile)](#m8-the-same-job-as-a-pipeline-jenkinsfile)
        - [M.9 Running every browser: Multi-configuration (Matrix) job](#m9-running-every-browser-multi-configuration-matrix-job)
        - [M.10 Mandatory checklist: Selenium Freestyle job](#m10-mandatory-checklist-selenium-freestyle-job)
        - [M.11 Command Prompt vs Jenkins for Maven](#m11-command-prompt-vs-jenkins-for-maven)
        - [M.12 Selenium on Jenkins: errors and fixes](#m12-selenium-on-jenkins-errors-and-fixes)

---

## How to Read This Guide

Jenkins enforces very few fields when you click **Save**. Many fields become required only once you switch on a related option, and a job saved with nothing configured runs but does nothing useful. Each field is labelled:

| Label | Meaning |
|---|---|
| ✅ **Mandatory** | Jenkins won't save, or the step can't work, without it. |
| ⚠️ **Conditionally mandatory** | Required once you enable its parent option (e.g. ticking *Use SMTP Authentication* makes *User Name* required). |
| 🔶 **Practically required** | Jenkins saves without it, but the job fails or does nothing useful. |
| ⬜ **Optional** | Improves safety, speed or housekeeping. |

For a one-page list of what is mandatory in every job type, see [Appendix K](#appendix-k-mandatory-fields-for-every-job-type-quick-reference).

Field names match Jenkins **2.568** on Windows. Labels can differ slightly in other versions or with other plugins.

---

## Sample Data Used Throughout

Replace these with your own values. Everything else in the guide uses them.

| Item | Sample value |
|---|---|
| Jenkins URL | `http://localhost:8080/` |
| Jenkins home folder | `C:\Users\shiva\.jenkins` |
| Job name | `Paimana_Dev` |
| GitHub repository | `https://github.com/<owner>/Paimana_Dev.git` (HTTPS) or `git@github.com:<owner>/Paimana_Dev.git` (SSH) |
| Branch | `master` |
| Credential ID | `github-shivam` (HTTPS token) or `github-ssh` (SSH key) |
| Project stack | Node 24, `@playwright/test`, JavaScript |
| Report folder | `playwright-report` |
| Parallel workers | `4` |
| Email recipients | `qa-team@example.com` |
| Mail server | `smtp.gmail.com`, port `587`, TLS |
| Portal under test | `https://iigdev.uatnegd.online` |

---

## Part A: One-Time Jenkins Setup

Do these once per Jenkins installation. Every job after that reuses them.

### Step 1: Check the Machine

**Where:** a PowerShell window on the PC that runs Jenkins.

```powershell
# Java version: Jenkins itself runs on Java; expect 21.x
java -version
# Node.js version: npm/npx come with it; expect v24.x for this project
node -v
# Git version: Jenkins checks code out with git.exe; any recent version is fine
git --version
# Can this PC open a connection to GitHub on port 443? Expect "TcpTestSucceeded : True"
Test-NetConnection github.com -Port 443
```

| Check | Expected | Why |
|---|---|---|
| `java -version` | `21.x` | Jenkins itself runs on Java. |
| `node -v` | `v24.x` | The build step runs `npm`/`npx`; they must be on `PATH` for the Windows user that starts Jenkins. |
| `git --version` | prints a version | The job checks code out with `git.exe`. |
| `Test-NetConnection` | `TcpTestSucceeded : True` | Jenkins must reach GitHub, or checkout fails (see [Part E](#part-e-troubleshooting)). |

### Step 2: Start Jenkins

**Where:** PowerShell or Command Prompt, in the folder containing `jenkins.war`.

```bat
REM java                                              : start the Java runtime
REM -Dhudson.model.DirectoryBrowserSupport.CSP=""       : empty Content Security Policy, so the
REM                                                       Playwright HTML report's JavaScript can run
REM -jar jenkins.war                                    : run Jenkins from the jenkins.war file
REM                                                       (dashboard at http://localhost:8080/)
java -Dhudson.model.DirectoryBrowserSupport.CSP="" -jar jenkins.war
```

| Part | Sample value | Status | Why |
|---|---|---|---|
| `-Dhudson.model.DirectoryBrowserSupport.CSP=""` | empty | ⬜ Optional (needed for Playwright reports) | Jenkins normally blocks JavaScript in archived HTML. The Playwright report is a JavaScript app, so without this it shows a **blank page**. Fine for a personal Jenkins; on a shared one see [Part E → Report](#e4-report-problems). |
| `-jar jenkins.war` | — | ✅ Mandatory | Starts Jenkins on port 8080. |

**Run it in your logged-in desktop session**, not as a Windows service. Headed (visible) browser runs need a desktop; a Jenkins service has none and must run tests headless.

> The console line `Running as SYSTEM` in build logs is Jenkins's internal permission identity, not the Windows account. Builds run as the Windows user who started Jenkins.

**Check:** `http://localhost:8080/` opens the Jenkins dashboard.

### Step 3: Install Plugins

**Where:** **Manage Jenkins → Plugins → Available plugins**. Search, tick, then **Install**.

| Plugin | Status | Gives you |
|---|---|---|
| Git | ✅ Mandatory | *Source Code Management → Git* |
| HTML Publisher | ✅ Mandatory | *Post-build → Publish HTML reports* |
| Mailer | 🔶 Practically required | *Post-build → E-mail Notification* and the SMTP settings |
| Timestamper | ⬜ Optional | *Add timestamps to the Console Output* |
| Build Timeout | ⬜ Optional | *Terminate a build if it's stuck* |
| Workspace Cleanup | ⬜ Optional | *Delete workspace before build starts* |
| Credentials Binding | ⬜ Optional | *Use secret text(s) or file(s)* |

**Check:** **Installed plugins** lists them; restart Jenkins if asked.

### Step 4: Add the Git Credential

**Where:** either of these opens the same **Add Credentials** dialog:

- **Manage Jenkins → Credentials → System → Global credentials (unrestricted) → Add Credentials**, or
- inside a job: **Configure → Source Code Management → Credentials → + Add → Jenkins**.

The dialog first asks you to **Select a type of credential** (six types), then **Next**, then shows the fields for that type. All six types are explained in [Appendix J](#appendix-j-credential-types-all-six-explained).

**Which type works for Git?** Only three types appear in the job's Git **Credentials** dropdown:

| Repository URL starts with | Credential type to create |
|---|---|
| `https://github.com/...` | **Username with password** (password = personal access token), or **GitHub App** |
| `git@github.com:...` | **SSH Username with private key** |

*Secret text*, *Secret file* and *Certificate* never appear in the Git dropdown; they are for build steps ([Appendix J](#appendix-j-credential-types-all-six-explained)).

**Pick by what your network allows.** Run in PowerShell on the Jenkins PC:

```powershell
# Ask GitHub for the repo's branch list over HTTPS.
# Lists refs/heads/master → HTTPS works → use Option A
git ls-remote https://github.com/<owner>/Paimana_Dev.git

# Log in to GitHub over SSH (no shell is opened).
# Prints "Hi <user>! You've successfully authenticated" → SSH works → use Option B
ssh -T git@github.com
```

If HTTPS fails with `Failed to connect to github.com port 443 ... Could not connect to server` but SSH says `Hi <user>!` (SSH sent over port 443 by `%USERPROFILE%\.ssh\config`), use **Option B**.

#### Option A: HTTPS with a personal access token

First create a token on GitHub: **Settings → Developer settings → Personal access tokens**. A fine-grained token with **Contents: Read-only** on the repository is enough (or a classic token with the `repo` scope). Copy it straight away; GitHub shows it only once.

In the dialog choose **Username with password → Next**:

| Field | Sample value | Status | Why |
|---|---|---|---|
| Scope | Global | ✅ Mandatory | *Global* = jobs can use it. *System* is only for Jenkins internals; jobs can't see it. |
| Username | your GitHub username | ✅ Mandatory (for Git) | Account that owns the token. Jenkins saves a blank one, but checkout then fails. |
| Treat username as secret | ☐ unticked | ⬜ Optional | Ticked: the username is masked in logs (`****`). Leave unticked for Git. |
| Password | the personal access token | ✅ Mandatory (for Git) | GitHub rejects your account password for Git; use the token. |
| ID | `github-shivam` | ⬜ Optional (strongly recommended) | Stable name to pick in jobs and Jenkinsfiles. Left blank, Jenkins generates a random UUID. **Can't be changed later.** |
| Description | `GitHub PAT for paimana repos` | ⬜ Optional (recommended) | The text shown in the Credentials dropdown. |

Repository URL in the job (Step 11): `https://github.com/<owner>/Paimana_Dev.git`.

#### Option B: SSH key (use when HTTPS to GitHub is blocked)

**Before you start** (once per PC, see the Playwright guide, section 1.11):

1. An SSH key exists: `dir %USERPROFILE%\.ssh` shows `id_ed25519` and `id_ed25519.pub`.
2. The public key is on GitHub: **Settings → SSH and GPG keys** (all your repos), or the repo's **Settings → Deploy keys** with *Allow write access* unticked (that repo only, read-only: safer for Jenkins).
3. `%USERPROFILE%\.ssh\config` sends SSH over port 443 (`Host github.com` / `Hostname ssh.github.com` / `Port 443` / `User git`). Git in Jenkins reads this file because Jenkins runs as your Windows user (Step 2).
4. `ssh -T git@github.com` prints `Hi <user>!`. This also saves GitHub's host key in `%USERPROFILE%\.ssh\known_hosts`, which Jenkins checks.

Show the **private** key so you can copy it:

```bat
REM Print the PRIVATE key file to the screen so you can copy it into Jenkins.
REM %USERPROFILE% = C:\Users\<you>; the file WITHOUT .pub is the private key
type %USERPROFILE%\.ssh\id_ed25519
```

In the dialog choose **SSH Username with private key → Next**:

| Field | Sample value | Status | Why |
|---|---|---|---|
| Scope | Global | ✅ Mandatory | Jobs can use it. |
| ID | `github-ssh` | ⬜ Optional (strongly recommended) | Stable name; can't be changed later. |
| Description | `GitHub SSH key (port 443)` | ⬜ Optional (recommended) | Shown in the dropdown. |
| Username | `git` | ✅ Mandatory (for Git) | GitHub's SSH user is always `git`, not your GitHub name. |
| Treat username as secret | ☐ unticked | ⬜ Optional | Leave unticked. |
| Private Key → **Enter directly** → **Add** | the whole content of `id_ed25519`, from `-----BEGIN OPENSSH PRIVATE KEY-----` to `-----END OPENSSH PRIVATE KEY-----` | ✅ Mandatory | Proves the identity. Paste the file **without** `.pub`. |
| Passphrase | *(blank)* | ⚠️ Conditionally mandatory | Only if the key was created with a passphrase. |

> The private key is like a password: paste it only into Jenkins. Never into chat, email or Git.

Repository URL in the job (Step 11): `git@github.com:<owner>/Paimana_Dev.git`.

**Host key check (SSH only).** **Manage Jenkins → Security → Git Host Key Verification Configuration → Host Key Verification Strategy**:

| Strategy | Status | Use |
|---|---|---|
| Known hosts file | ⬜ Optional (default, recommended) | Uses `%USERPROFILE%\.ssh\known_hosts`. Works once `ssh -T git@github.com` has run as the same Windows user. |
| Accept first connection | ⬜ Optional | Trusts and saves the key on the first checkout. Use if the error below appears. |
| No verification | ⬜ Optional (not recommended) | Skips the check entirely. |

**Check:** in the job, pick the credential; the red *Failed to connect to repository* message under Repository URL disappears (click outside the field or **Apply**). The credential list shows your ID (`github-shivam` or `github-ssh`).

### Step 5: Set Up Email

Skip this step if you won't use e-mail notifications. If you add the E-mail Notification action without it, Jenkins tries a mail server on your own PC and every failed build ends with `Couldn't connect to host, port: localhost, 25`.

**Where:** **Manage Jenkins → System**.

**5a. Jenkins Location**

| Field | Sample value | Status | Why |
|---|---|---|---|
| Jenkins URL | `http://localhost:8080/` | 🔶 Practically required | Used for links in emails and build notifications. Jenkins saves without it, but links then break. |
| System Admin e-mail address | `jenkins@example.com` (or your Gmail address) | 🔶 Practically required | The "From" address. Many mail servers reject mail without one; Gmail requires it to match the login account. |

**5b. E-mail Notification**

| Field | Sample value | Status | Why |
|---|---|---|---|
| SMTP server | `smtp.gmail.com` | ✅ Mandatory | Mail server Jenkins sends through. Blank means `localhost`. |
| Default user e-mail suffix | `@example.com` | ⬜ Optional | Turns Jenkins user names into addresses. |
| Advanced → Use SMTP Authentication | ✅ ticked | ⚠️ Conditionally mandatory | Gmail requires login. |
| ↳ User Name | `yourname@gmail.com` | ⚠️ Conditionally mandatory | The sending account. |
| ↳ Password | 16-character app password | ⚠️ Conditionally mandatory | Gmail rejects your normal password. Create one at **Google Account → Security → App passwords**; that option only appears once **2-Step Verification** is on. |
| Advanced → Use TLS | ✅ ticked | ⚠️ Conditionally mandatory | Encryption Gmail expects on port 587. |
| Advanced → SMTP Port | `587` | ⚠️ Conditionally mandatory | `587` for TLS, `465` for SSL. |
| Test configuration by sending test e-mail → Test e-mail recipient | `qa-team@example.com` | ⬜ Optional (recommended) | Click **Test configuration** to prove it works before a real build fails. |

Click **Save**.

**Check:** the test shows *Email was successfully sent* and the mail arrives.

### Step 6: Allow the Report's JavaScript (if not done in Step 2)

If you started Jenkins without the `-D...CSP=""` option, set it at runtime. It lasts until Jenkins restarts.

**Where:** **Manage Jenkins → Script Console** (`http://localhost:8080/manage/script`).

1. The **Console** box holds a sample line (`println(Jenkins.instance.pluginManager.plugins)`). Click inside, press **Ctrl+A**, then **Delete**.
2. Paste and click **Run**:

   ```groovy
   // Set Jenkins's Content Security Policy for archived files to empty,
   // so the Playwright report's JavaScript is allowed to run (until Jenkins restarts)
   System.setProperty("hudson.model.DirectoryBrowserSupport.CSP", "")
   // Read the setting back and print it; "CSP is now: []" means it is empty
   println("CSP is now: [" + System.getProperty("hudson.model.DirectoryBrowserSupport.CSP") + "]")
   ```

**Check:** the result reads `CSP is now: []`.

---

## Part B: Prepare the Project

Jenkins builds whatever is in the Git repository, so the project must already handle running on Jenkins.

### Step 7: Make the Project Jenkins-Ready

**Where:** your project folder, e.g. `C:\Users\shiva\OneDrive\JavaSelenium\Paimana_Dev`.

**7a. `package.json` scripts** (needs `cross-env` in devDependencies). JSON doesn't allow comments, so each line is explained in the table under the block.

```json
"scripts": {
  "test": "playwright test",
  "test:headed": "cross-env HEADLESS=false playwright test",
  "test:headless": "cross-env HEADLESS=true playwright test"
}
```

| Script | Why |
|---|---|
| `test:headed` | Visible, maximized browser windows, even when Jenkins sets `CI`. Use this instead of Playwright's `--headed` flag (see below). |
| `test:headless` | No windows; use when nobody watches the run or Jenkins runs as a service. |

**7b. `playwright.config.js`: headless and workers switches**

```js
/** Headless or visible windows. Priority: HEADLESS env var > CI > visible. */
function resolveHeadless() {
  // Read the HEADLESS variable (set by cross-env or Jenkins), remove spaces, make it lower case.
  // "?." means: if HEADLESS isn't set, value is undefined instead of an error
  const value = process.env.HEADLESS?.trim().toLowerCase();
  // HEADLESS=true → run without windows
  if (value === 'true') return true;
  // HEADLESS=false → show browser windows
  if (value === 'false') return false;
  // Any other non-empty value is a typo: stop with a clear message
  if (value) throw new Error(`HEADLESS must be 'true' or 'false', got '${process.env.HEADLESS}'`);
  // HEADLESS not set: headless when CI is set (build server), visible otherwise.
  // "!!" turns the text into true/false
  return !!process.env.CI;
}

/**
 * Number of parallel workers. Priority: WORKERS env var > CI (1) > Playwright's default.
 * WORKERS can be a whole number (4) or a percentage of CPU cores (50%).
 */
function resolveWorkers() {
  // Read the WORKERS variable and remove stray spaces (batch "set" keeps trailing spaces)
  const value = process.env.WORKERS?.trim();
  // Not set: 1 worker on CI, otherwise undefined = Playwright chooses (half the CPU cores)
  if (!value) return process.env.CI ? 1 : undefined;
  // Digits followed by % (e.g. "50%"): Playwright accepts this as text
  if (/^\d+%$/.test(value)) return value;
  // Digits only (e.g. "4"): convert the text "4" to the number 4, which Playwright requires
  if (/^\d+$/.test(value)) return Number(value);
  // Anything else (e.g. "four", "4x"): stop with a clear message
  throw new Error(
    `WORKERS must be a number like 4 or a percentage like 50%, got '${process.env.WORKERS}'`,
  );
}

export default defineConfig({
  // How many tests run at the same time (from the function above)
  workers: resolveWorkers(),
  // Retry each failed test twice on CI, never on your PC
  retries: process.env.CI ? 2 : 0,
  // "list" prints progress in the console; "html" writes playwright-report/ (not opened automatically)
  reporter: [['list'], ['html', { open: 'never' }]],
  // Headless or visible, from the function above. Your other "use" settings stay as they are
  use: { headless: resolveHeadless() /* ...rest unchanged */ },
  // ...rest of your config unchanged (testDir, projects, etc.)
});
```

**Why these are needed on Jenkins**

| Problem without it | Cause |
|---|---|
| Tests run one at a time on Jenkins (`Running 7 tests using 1 worker`) | Playwright's default template has `workers: process.env.CI ? 1 : undefined`, and the Jenkins build has `CI` set. |
| `config.workers must be a number or percentage` | Environment variables are always text. Playwright accepts the number `4` or the text `"50%"`, but not the text `"4"`. `resolveWorkers()` converts it. |
| Headed windows too big, running off the screen | With `CI` set the config assumed headless and used a fixed 1920×1080 page, while `--headed` forced windows open anyway. On a 1920×1080 screen at 125% scaling only 1536×816 is usable. `HEADLESS=false` tells the config, so it maximizes windows to the real screen. |

**7c. Test locally, then push**

```powershell
# Clean install of the exact package versions in package-lock.json (same as Jenkins will do)
npm ci
# Run all tests without windows; they should all pass before you push
npm run test:headless
# Stage every change, including new and deleted files
git add -A
# Save the staged changes as a commit with a message
git commit -m "Make project Jenkins-ready"
# Upload the commit to GitHub's master branch, where Jenkins fetches from
git push origin master
```

**Check:** the commit appears on GitHub.

### Step 8: Know What the Build Will Run

The job in Part C runs exactly this, in the Jenkins workspace (`C:\Users\shiva\.jenkins\workspace\Paimana_Dev`):

```bat
REM Run 4 tests in parallel (read by resolveWorkers() in the config). No spaces around "="
set WORKERS=4
REM Install the exact package versions from package-lock.json into the workspace
REM ("call" is required before npm/npx in a batch file, or the step stops after this line)
call npm ci
REM Download the browsers that match this Playwright version (quick if already downloaded)
call npx playwright install
REM Run the "test:headed" script from package.json: all tests, visible maximized windows.
REM This is the last line, so its exit code decides SUCCESS (0) or FAILURE (not 0)
call npm run test:headed
```

| Line | Why |
|---|---|
| `set WORKERS=4` | Four tests run in parallel. Read by `resolveWorkers()`. |
| `call npm ci` | Installs the exact versions from `package-lock.json`, including new ones pushed to Git (e.g. `cross-env`). |
| `call npx playwright install` | Makes sure browser builds match the Playwright version. Quick when already cached. |
| `call npm run test:headed` | Runs all tests in visible, maximized windows. |
| `call` on each npm/npx line | `npm` and `npx` are `.cmd` files; without `call`, Windows ends the batch step after the first one. |

**Batch-file rules that bite:** Jenkins saves the step as a `.bat` file.

- A single `%` starts a variable name, so `set WORKERS=50%` arrives as `50`, which means **50 workers**. Write `set WORKERS=50%%` for half the CPU cores.
- `set` keeps trailing spaces: `set WORKERS=4 ` stores `4 ` (the config's `.trim()` copes, but avoid it).

---

## Part C: Create the Freestyle Job

This part creates a **Freestyle project**, the classic job type configured entirely through Jenkins's web form. For a Selenium (Java + Maven + TestNG) project, see [Appendix M](#appendix-m-selenium-sample-java--maven--testng). Every field below uses the sample data; for the full list of Freestyle fields, including ones not used here, see [Appendix B](#appendix-b-freestyle-project-all-fields).

### Step 9: Create the Job

**Where:** Dashboard → **New Item**.

| Field | Sample value | Status | Why |
|---|---|---|---|
| Enter an item name | `Paimana_Dev` | ✅ Mandatory | Job URL (`/job/Paimana_Dev/`) and workspace folder name. Avoid spaces. |
| Item type | Freestyle project | ✅ Mandatory | UI-configured job, no Jenkinsfile. Can't be changed later. |
| Copy from | *(blank)*, or an existing job | ⬜ Optional | Clones another job's settings. |

Click **OK**. The configure page opens with sections **General, Source Code Management, Triggers, Environment, Build Steps, Post-build Actions** in the left menu.

### Step 10: General

| Field | Sample value | Status | Why |
|---|---|---|---|
| Description | `Playwright UI + API tests for PAIMANA dev` | ⬜ Optional | Explains the job to others. |
| Discard old builds | ✅ ticked | ⬜ Optional (recommended) | Stops logs and reports filling the disk. |
| ↳ Strategy → Max # of builds to keep | `20` | ⚠️ Conditionally mandatory (this or *Days to keep*) | Retention rule. |
| This project is parameterized | ☐ unticked (see variant below) | ⬜ Optional | Asks for inputs when you start a build. |
| Execute concurrent builds if necessary | ☐ unticked | ⬜ Optional | Two builds at once would fight over the same workspace and screen. |
| Advanced → Retry Count | `3` | ⬜ Optional (recommended) | Retries the Git checkout after a brief network blip. |

**Variant: choose headed/headless and workers per build.** Tick *This project is parameterized* and add:

| Parameter | Name | Sample value | Why |
|---|---|---|---|
| Choice Parameter | `RUN_MODE` | Choices (one per line): `headed`, `headless` | First choice is the default. |
| String Parameter | `WORKERS` | Default Value `4` | Becomes an environment variable automatically. |

Then in Step 14 use `call npm run test:%RUN_MODE%` and drop the `set WORKERS=4` line. **Build Now** becomes **Build with Parameters**.

### Step 11: Source Code Management

| Field | Sample value | Status | Why |
|---|---|---|---|
| SCM | Git | 🔶 Practically required | The tests live in GitHub. |
| Repository URL | `https://github.com/<owner>/Paimana_Dev.git`, or `git@github.com:<owner>/Paimana_Dev.git` when HTTPS is blocked | ⚠️ Conditionally mandatory (once Git is chosen) | Where to fetch the code. The URL type must match the credential type (Step 4). |
| Credentials | `github-shivam` (HTTPS) or `github-ssh` (SSH), from Step 4 | ⚠️ Conditionally mandatory (private repo; always for SSH) | Authenticates the fetch. Pick the **Git** credential, not a portal login or other credential; check its Description in the dropdown. |
| Branches to build → Branch Specifier | `*/master` | ⚠️ Conditionally mandatory | Must match the real branch; the default `*/master` fails on repos that use `main`. |
| Repository browser | (Auto) | ⬜ Optional | Links commits to GitHub's web UI. |
| Additional Behaviours | *(none)* | ⬜ Optional | e.g. *Clean before checkout*. |

**Check:** no red error appears under Repository URL after you pick the credential. A red *Failed to connect* message means Jenkins can't reach or log in to the repo.

### Step 12: Triggers

All optional. With none, the job runs only when you click **Build Now**.

| Trigger | Sample value | Why |
|---|---|---|
| Poll SCM → Schedule | `H/15 * * * *` | Checks GitHub every ~15 minutes and builds only if there's a new commit. Works with a local Jenkins. |
| Build periodically → Schedule | `H 2 * * 1-5` | Nightly run on weekdays around 2 AM, even without changes. |
| GitHub hook trigger for GITScm polling | ☐ unticked | Needs GitHub to reach your Jenkins over the internet; `localhost` isn't reachable without a tunnel. |
| Trigger builds remotely → Authentication Token | `paimana-run-7f3k` | Lets a script start the build via a URL. |

Cron format: [Appendix H](#appendix-h-cron-schedule-cheat-sheet).

### Step 13: Environment

| Field | Sample value | Status | Why |
|---|---|---|---|
| Delete workspace before build starts | ☐ unticked | ⬜ Optional | Forces a full clone every build. `npm ci` already gives a clean `node_modules`. |
| Use secret text(s) or file(s) | ☐ (later, for login tests) | ⬜ Optional (🔶 practically required if tests need the git-ignored env file) | Injects secrets as masked environment variables. |
| ↳ Bindings → Secret file | Variable `ENV_FILE`, Credentials: `PAIMANA env file (dev)` | ⚠️ Conditionally mandatory | Gives the build the git-ignored `env\.env.dev` ([Appendix J.7](#j7-secret-file)). |
| ↳ Bindings → Username and password (separated) | Username Variable `PAIMANA_USERNAME`, Password Variable `PAIMANA_PASSWORD`, Credentials: a stored portal login | ⚠️ Conditionally mandatory | How future login tests get credentials without putting them in Git. |
| Add timestamps to the Console Output | ✅ ticked | ⬜ Optional | Shows which step is slow. |
| Terminate a build if it's stuck | ✅ ticked | ⬜ Optional (recommended) | Stops a run where a browser hangs. |
| ↳ Time-out strategy → Absolute → Timeout minutes | `30` | ⚠️ Conditionally mandatory | Limit for the whole build. |
| ↳ Time-out actions | Abort the build | ⬜ Optional | Default action. |
| With Ant | ☐ unticked | ⬜ Optional | Not used by Node projects. |

### Step 14: Build Steps

**Where:** **Add build step → Execute Windows batch command**.

| Field | Sample value | Status | Why |
|---|---|---|---|
| Command | see block | ✅ Mandatory | The actual work. Without it the build "succeeds" with no tests run. |
| Advanced → ERRORLEVEL to set build unstable | *(blank)* | ⬜ Optional | Blank: any non-zero exit code (failed tests) fails the build. |

```bat
REM Run 4 tests in parallel (read by resolveWorkers() in the config). No spaces around "="
set WORKERS=4
REM Install the exact package versions from package-lock.json into the workspace
REM ("call" is required before npm/npx in a batch file, or the step stops after this line)
call npm ci
REM Download the browsers that match this Playwright version (quick if already downloaded)
call npx playwright install
REM Run the "test:headed" script from package.json: all tests, visible maximized windows.
REM This is the last line, so its exit code decides SUCCESS (0) or FAILURE (not 0)
call npm run test:headed
```

Line-by-line reasons are in [Step 8](#step-8-know-what-the-build-will-run). How this differs from typing the same commands in Command Prompt, and which parts are mandatory: [Appendix L](#appendix-l-command-prompt-vs-jenkins-execute-windows-batch-command). Playwright and Selenium batch steps side by side: [Appendix N](#appendix-n-execute-windows-batch-command-playwright-vs-selenium).

**Variant: the project reads git-ignored env files.** With the *Secret file* binding from Step 13 (`ENV_FILE`), copy the file into place before the tests:

```bat
REM Run 4 tests in parallel (read by resolveWorkers() in the config)
set WORKERS=4
REM Create the "env" folder if the checkout doesn't have it (it's git-ignored)
if not exist env mkdir env
REM Copy the secret file from Jenkins (path in %ENV_FILE%, shown as **** in the log)
REM to where the config reads it. /Y = overwrite without asking
copy /Y "%ENV_FILE%" env\.env.dev
REM Install the exact package versions from package-lock.json
call npm ci
REM Download browsers matching this Playwright version
call npx playwright install
REM Run all tests with visible windows; last line = build result
call npm run test:headed
```

Without it, the build stops with `BASE_URL is missing in env/.env.dev` (or a similar error from your config).

### Step 15: Post-build Action: Publish HTML Reports

**Where:** **Add post-build action → Publish HTML reports → Add**.

| Field | Sample value | Status | Why |
|---|---|---|---|
| HTML directory to archive | `playwright-report` | 🔶 Practically required | The folder Playwright's `html` reporter writes. Blank archives the whole workspace, including `node_modules`. |
| Index page[s] | `index.html` | ✅ Mandatory | Page opened by the report link. |
| Index page title[s] (Optional) | `Playwright Results` | ⬜ Optional | Tab label inside the report viewer. |
| Report title | `Playwright Report` | ⬜ Optional | Link name in the job's left menu (`/job/Paimana_Dev/Playwright_20Report/`). |

**Publishing options** (click the dropdown):

| Option | Sample value | Status | Why |
|---|---|---|---|
| Keep past HTML reports | ✅ ticked | ⬜ Optional (recommended) | One report per build, so older runs stay viewable. |
| Always link to last build | ☐ unticked | ⬜ Optional | Unticked: the job-level link shows the last *successful* build's report. Tick it to see failed runs' reports from the job page. |
| Allow missing report | ✅ ticked | ⬜ Optional (recommended) | No extra error when tests never ran (e.g. checkout or config failure). |
| Include files | `**/*` | ⬜ Optional | Keep the default; the report needs its `data/` and `trace/` subfolders. |
| Escape underscores in Report Title | ✅ ticked (default) | ⬜ Optional | Leave as is. |
| Number of workers | `0` (default) | ⬜ Optional | Copy threads; `0` is fine for small reports. |

### Step 16: Post-build Action: E-mail Notification

**Where:** **Add post-build action → E-mail Notification**. Needs [Step 5](#step-5-set-up-email).

| Field | Sample value | Status | Why |
|---|---|---|---|
| Recipients | `qa-team@example.com you@example.com` | ⚠️ Conditionally mandatory | Space-separated, not commas. Blank means nobody gets mail. |
| Send e-mail for every unstable build | ✅ ticked (default) | ⬜ Optional | Unticked: only the first unstable build in a row emails. |
| Send separate e-mails to individuals who broke the build | ☐ unticked | ⬜ Optional | Also mails commit authors, but only those who are Jenkins users; others are skipped with `Not sending mail to unregistered user <address>`. |

This action mails only when a build **fails**, becomes **unstable**, or **returns to stable**. Passing builds in a row send nothing.

> For HTML emails, attachments or mail on every build, use **Editable Email Notification** (Email Extension plugin) instead.

### Step 17: Save

Click **Save** (or **Apply** to stay on the page).

**Check:** the job page `http://localhost:8080/job/Paimana_Dev/` shows **Build Now**, **Workspace**, **Configure**, and (after the first build) **Playwright Report**.

---

## Part D: Run and Verify

### Step 18: Run the First Build

1. Click **Build Now** (or **Build with Parameters** → pick values → **Build**).
2. Click the new build number (e.g. **#1**) → **Console Output**.

**Sample of a good console log**, with what each part proves:

```text
Checking out Revision 471f068... (refs/remotes/origin/master)     ← Step 11 works
Commit message: "Make project Jenkins-ready"                      ← latest push was built
C:\Users\shiva\.jenkins\workspace\Paimana_Dev>set WORKERS=4       ← value arrived intact
C:\Users\shiva\.jenkins\workspace\Paimana_Dev>call npm ci
added 89 packages, and audited 90 packages in 12s
> paimana-dev@1.0.0 test:headed
> cross-env HEADLESS=false playwright test
Running 7 tests using 4 workers                                   ← parallel, not 1 worker
  7 passed (20.1s)
[htmlpublisher] Archiving HTML reports...
[htmlpublisher] Archiving at BUILD level ...\playwright-report    ← BUILD = Keep past reports on
Finished: SUCCESS
```

Browser windows open maximized on the screen while the tests run.

### Step 19: Open the Report

1. On the job page (or a specific build's page), click **Playwright Report**.
2. Press **Ctrl+F5** the first time.

**Check:** the Playwright report lists all tests with pass/fail, durations and browsers. A bar with only **Back to Paimana_Dev**, **Playwright Results** and **Zip** and nothing below means Jenkins is blocking the report's JavaScript: do [Step 6](#step-6-allow-the-reports-javascript-if-not-done-in-step-2), then see [E.4](#e4-report-problems).

### Step 20: Change the Tests Later

Jenkins builds GitHub, not your local folder. After any change:

```powershell
# Run all tests locally without windows first; push only if they pass
npm run test:headless
# Stage every change (new, changed and deleted files)
git add -A
# Save the staged changes as a commit
git commit -m "Describe the change"
# Upload to GitHub; Jenkins builds what is on GitHub, not your local folder
git push origin master
```

Then **Build Now**, or wait for Poll SCM. The console's `Commit message:` line confirms which commit was built.

---

## Part E: Troubleshooting

**Read the console from the top and fix the first error.** One failure usually causes more errors further down. Example chain from a real build:

1. `config.workers must be a number or percentage` → tests never start.
2. `Build step 'Execute Windows batch command' marked build as failure`.
3. `Specified HTML directory ... playwright-report does not exist` → no report, because no tests ran.
4. `Couldn't connect to host, port: localhost, 25` → the failure email can't be sent (separate issue: Step 5 not done).

Fixing 1 removes 2 and 3; 4 needs Step 5.

### E.1 Checkout Problems

| Console message | Cause | Fix |
|---|---|---|
| `Failed to connect to github.com:443 after 21136 ms: Could not connect to server` | The PC can't reach GitHub: network drop, VPN change, firewall, or a proxy `git.exe` doesn't know. Not a login problem. | See the steps below. |
| `Authentication failed` / `403` | Wrong or expired token, or token lacks access to the repo | Update the credential's password with a new token (Step 4). |
| `Couldn't find any revision to build` | Branch Specifier doesn't match (e.g. `*/master` on a `main` repo) | Fix Step 11. |
| Red text under Repository URL: `Failed to connect to repository : Command "git.exe ls-remote -h -- https://github.com/..." returned status code 128 ... Could not connect to server` | Jenkins's Git can't reach GitHub over HTTPS (network/proxy). Not a credential problem | If `ssh -T git@github.com` works, switch to SSH: [Step 4, Option B](#option-b-ssh-key-use-when-https-to-github-is-blocked) and an `git@github.com:...` URL. Otherwise the steps below. |
| `Authentication failed` right after picking a credential | Wrong credential selected (e.g. a portal login) or wrong type for the URL | Pick the Git credential (check the Description); HTTPS URL → token credential, `git@` URL → SSH credential. |
| `Permission denied (publickey)` | The public key isn't on GitHub, or the `.pub` file was pasted instead of the private key | Add the `.pub` key on GitHub; paste the file **without** `.pub` into Jenkins. |
| `invalid privatekey` / `Load key ... invalid format` | Partial key pasted | Paste the whole private key, including the `BEGIN` and `END` lines. |
| `No ED25519 host key is known for [ssh.github.com]:443 and you have requested strict checking` / `Host key verification failed` | GitHub's host key isn't in `known_hosts` for the Windows user running Jenkins | Run `ssh -T git@github.com` once as that user, or **Manage Jenkins → Security → Git Host Key Verification Configuration → Accept first connection**. |
| `Connection reset by ... port 22` | Network blocks SSH port 22 | `%USERPROFILE%\.ssh\config` with `Hostname ssh.github.com` / `Port 443` (Step 4, Option B). |

**Steps for `Failed to connect`:**

| # | Command / action | Meaning |
|---|---|---|
| 1 | `Test-NetConnection github.com -Port 443` | `True`: the network path is open. |
| 2 | `git ls-remote https://github.com/<owner>/Paimana_Dev.git` | Lists branches: git works now, the failure was temporary. Rebuild. |
| 3 | Open https://www.githubstatus.com | Rules out a GitHub outage. |
| 4 | `netsh winhttp show proxy` | Browsers use the Windows proxy automatically; `git.exe` doesn't. |
| 5 | `git config --global http.proxy http://HOST:PORT` | Applies to Jenkins too (same Windows user). Or set `HTTPS_PROXY` under **Manage Jenkins → System → Global properties → Environment variables**. |
| 6 | Toggle VPN; allow `git.exe` in firewall/antivirus | Build in whichever state makes step 2 work. |

> **Manage Jenkins → Plugins → Advanced → HTTP Proxy** only affects plugin downloads, not Git checkout. **Retry Count** (Step 10) rides out short blips.

### E.2 Build Step Problems

| Console message / symptom | Cause | Fix |
|---|---|---|
| Only `npm ci` runs, then the step ends | Missing `call` before `npm`/`npx` | Prefix each line with `call`. |
| `'npm' is not recognized` | Node isn't on `PATH` for the Windows user running Jenkins | Install Node for that user or add it to `PATH`, then restart Jenkins. |
| `Executable doesn't exist at ...ms-playwright...` | Browsers don't match the Playwright version | Add `call npx playwright install` (Step 14). |
| `config.workers must be a number or percentage` | Config passes `WORKERS` text straight to Playwright | Use `resolveWorkers()` (Step 7b) and push. |
| Console shows `set WORKERS=50` though you typed `50%` | `%` is special in `.bat` files | `set WORKERS=50%%`, or a whole number like `4`. |
| `HEADLESS must be 'true' or 'false'` | Typo in `HEADLESS` | Use exactly `true` or `false`. |
| `BASE_URL is missing in env/.env.dev` | Env files are git-ignored, so the checkout doesn't have them | Secret file credential + copy step ([Appendix J.7](#j7-secret-file), Step 14 variant). |
| Secret shows in the log as `****` | Normal: Jenkins masks bound credentials | Nothing to do. |

### E.3 Test Run Problems

| Symptom | Cause | Fix |
|---|---|---|
| `Running 7 tests using 1 worker` | `CI` is set on Jenkins and the config's default is 1 worker | `set WORKERS=4` + `resolveWorkers()`, or `call npm run test:headed -- --workers=4` (the `--` passes the option through npm). |
| Windows oversized / off-screen | `--headed` flag used while `CI` is set | Use `npm run test:headed` (`HEADLESS=false`), not `--headed`. |
| Headed browsers never appear / tests hang | Jenkins runs as a Windows service (no desktop) | Use `test:headless`, or start Jenkins from your logged-in session (Step 2). |
| Firefox times out on `page.goto` | A third-party font never finishes, so Firefox's `load` event never fires | Navigate with `waitUntil: 'domcontentloaded'`. |
| Old code is tested | Changes weren't pushed | Step 20. |

**Choosing a worker count**

| Value | When |
|---|---|
| `1` | Tests share data that can't change at the same time (e.g. one test user). |
| `2`–`4` | Jenkins on a desktop PC; browsers share CPU and memory with everything else. |
| `50%%` (in a batch step) | A dedicated build machine. |

### E.4 Report Problems

| Symptom | Cause | Fix |
|---|---|---|
| Report link shows only *Back to …*, *Playwright Results*, *Zip* | Jenkins's Content Security Policy blocks the report's JavaScript | Step 2 (permanent) or Step 6 (until restart), then **Ctrl+F5**. No rebuild needed. |
| `Specified HTML directory '...\playwright-report' does not exist` | Tests didn't run, so no report | Fix the first error; tick **Allow missing report**. |
| Report shows an older run | Last build aborted/failed; the job-level link shows the last successful build | Open the specific build's **Playwright Report**, or tick *Always link to last build*. |
| Whole workspace archived | *HTML directory to archive* blank | Set `playwright-report` (Step 15). |

**Blocked or empty?** A Playwright report keeps its results inside `index.html`, so a blank page doesn't mean missing data.

| Check | Result | Meaning |
|---|---|---|
| Blank report page → **F12 → Console** | Errors like *Refused to execute inline script because it violates the following Content Security Policy directive* | Data is there; CSP blocks it. |
| Job page → **Workspace → playwright-report** | `index.html` of several hundred KB | Report written correctly. A `data` folder appears only when tests saved screenshots/traces. |
| Same place | No folder or tiny `index.html` | Report not written: the run failed to start or was aborted. |
| Build icon is a grey slash | Build aborted | Playwright writes the report only at the end of a run. |

**Other ways to view it**

- **Zip** (top right of the report page) → unzip → `npx playwright show-report <unzipped-folder>`.
- On a shared Jenkins, instead of turning the CSP off, an administrator can set **Manage Jenkins → System → Serve resource files from another domain → Resource Root URL** (a second hostname for the same Jenkins). Check the Jenkins documentation on *Configuring Content Security Policy* first.

> **Security trade-off:** with the CSP off, any HTML a build archives can run scripts while you're logged in. Acceptable on a personal Jenkins building only your own repositories.

### E.5 Email Problems

| Console message | Cause | Fix |
|---|---|---|
| `Couldn't connect to host, port: localhost, 25` | No SMTP server set | Step 5. |
| `535 ... Username and Password not accepted` | Normal Gmail password used | Use an app password (Step 5b). |
| `Not sending mail to unregistered user <address>` | *Send separate e-mails to individuals…* ticked; commit author isn't a Jenkins user | Harmless; untick the option if not needed. |
| No email after a passing build | By design | Mail only on fail, unstable, or back to stable. |

### E.6 Other Job Types

| Problem | Cause | Fix |
|---|---|---|
| Multibranch shows no branches | No Jenkinsfile at Script Path, or a branch filter excludes them | Check the **Scan Multibranch Pipeline Log**. |
| Pipeline job settings keep resetting | Jenkinsfile `options`/`parameters`/`triggers` overwrite UI settings after each run | Change them in the Jenkinsfile. |
| `Scripts not permitted to use method...` | Groovy sandbox blocks a method | Approve under **Manage Jenkins → In-process Script Approval**, or rewrite the step. |
| Job never runs automatically | No trigger, or webhook can't reach Jenkins | Use Poll SCM for a local Jenkins. |

---

## Appendix A: Choosing a Job Type

| Job Type | Best for | Configuration lives in |
|---|---|---|
| **Freestyle Project** | Simple, single-purpose tasks (run a script, trigger a deploy) | Jenkins UI |
| **Pipeline** | Multi-stage CI/CD for one branch of one repo | Jenkinsfile (inline or in repo) |
| **Multibranch Pipeline** | One repo with many branches / pull requests | Jenkinsfile in each branch |
| **Organization Folder** | Every repo in a GitHub org / Bitbucket team / GitLab group | Jenkinsfile in each repo |
| **Multi-configuration (Matrix)** | Running the same build across many combinations (OS × JDK × browser) | Jenkins UI |
| **Folder** | Grouping and organizing other jobs, scoping credentials | Jenkins UI |

**Quick rule:** for new projects, prefer **Pipeline** or **Multibranch Pipeline** so the build definition is version-controlled alongside the code.

What each type requires you to fill in: [Appendix K](#appendix-k-mandatory-fields-for-every-job-type-quick-reference).

---

## Appendix B: Freestyle Project (All Fields)

> For a complete worked example with sample values (Playwright on Windows), follow [Part C](#part-c-create-the-freestyle-job). This appendix lists **every** common Freestyle field, including ones that example doesn't use (Maven/Gradle steps, artifacts, JUnit, downstream jobs).

**What it is:** The classic, UI-driven job type. You configure source code, triggers, build steps and post-build actions through form fields.

**Use when:** You need a quick, simple job such as running a shell script, a scheduled cleanup, or a one-step deployment.

### 1. General

| Field | Status | Purpose |
|---|---|---|
| Description | ⬜ Optional | Explains what the job does. Shown on the job page; helps other team members. |
| Discard old builds | ⬜ Optional (recommended) | Deletes old build records and artifacts to save disk space. |
| ↳ Days to keep builds / Max # of builds to keep | ⚠️ Conditionally mandatory (at least one) | Defines the retention rule. Without a value, nothing is discarded. |
| This project is parameterized | ⬜ Optional | Lets users supply inputs (branch name, environment, version) when starting a build. |
| ↳ Parameter **Name** | ⚠️ Conditionally mandatory | Variable name used in build steps (e.g. `$ENVIRONMENT`). |
| ↳ Default Value / Choices / Description | ⬜ Optional | Pre-filled value, list of allowed values, and help text. |
| Disable this project | ⬜ Optional | Stops new builds from running without deleting the job. |
| Execute concurrent builds if necessary | ⬜ Optional | Allows multiple builds of this job to run at the same time. Leave off if builds share resources. |
| Restrict where this project can be run | ⬜ Optional | Pins the job to specific agents. |
| ↳ Label Expression | ⚠️ Conditionally mandatory | Agent label(s) to run on, e.g. `linux && docker`. |

**Advanced (click "Advanced" under General):**

| Field | Status | Purpose |
|---|---|---|
| Quiet period | ⬜ Optional | Seconds to wait before starting, so several quick commits trigger one build. |
| Retry Count | ⬜ Optional | How many times to retry an SCM checkout that fails. |
| Block build when upstream project is building | ⬜ Optional | Prevents running against half-built dependencies. |
| Use custom workspace → Directory | ⚠️ Conditionally mandatory | Overrides the default workspace path. |

### 2. Source Code Management

| Field | Status | Purpose |
|---|---|---|
| SCM type (None / Git) | ⬜ Optional | Choose **Git** to pull code; **None** for jobs that don't need a repository. |
| ↳ Repository URL | ⚠️ Conditionally mandatory | Where to clone from, e.g. `https://github.com/org/repo.git`. |
| ↳ Credentials | ⚠️ Conditionally mandatory (private repos) | Username/token or SSH key used to access the repository. Public repos can use *- none -*. |
| ↳ Branches to build (Branch Specifier) | ⚠️ Conditionally mandatory | Branch to check out. Default is `*/master`; change to `*/main` if your repo uses `main`. |
| ↳ Repository browser | ⬜ Optional | Adds links from Jenkins changes to your Git web UI. |
| ↳ Additional Behaviours | ⬜ Optional | Extras like *Clean before checkout*, *Shallow clone*, *Checkout to a sub-directory*. |

### 3. Build Triggers

All triggers are optional; without any, the job only runs when started manually.

| Field | Status | Purpose |
|---|---|---|
| Trigger builds remotely | ⬜ Optional | Allows triggering via a URL (e.g. from scripts). |
| ↳ Authentication Token | ⚠️ Conditionally mandatory | Secret token that must be included in the trigger URL. |
| Build after other projects are built | ⬜ Optional | Chains this job after upstream jobs. |
| ↳ Projects to watch | ⚠️ Conditionally mandatory | Names of the upstream jobs. |
| ↳ Trigger only if build is stable / unstable / fails | ⬜ Optional | Controls which upstream result starts this job. |
| Build periodically | ⬜ Optional | Runs on a fixed schedule (nightly builds, cleanups). |
| ↳ Schedule | ⚠️ Conditionally mandatory | Cron expression, e.g. `H 2 * * *` (see [Appendix H](#appendix-h-cron-schedule-cheat-sheet)). |
| GitHub hook trigger for GITScm polling | ⬜ Optional | Builds immediately when GitHub sends a webhook. Requires a webhook configured in GitHub. |
| Poll SCM | ⬜ Optional | Jenkins checks the repo for changes on a schedule and builds only if something changed. |
| ↳ Schedule | ⚠️ Conditionally mandatory | Cron expression for how often to poll, e.g. `H/5 * * * *`. |

### 4. Build Environment

| Field | Status | Purpose |
|---|---|---|
| Delete workspace before build starts | ⬜ Optional | Guarantees a clean build with no leftovers from previous runs. |
| Use secret text(s) or file(s) | ⬜ Optional | Injects credentials as environment variables, masked in logs. |
| ↳ Binding → Variable + Credentials | ⚠️ Conditionally mandatory | Variable name to expose and which stored credential to use. |
| Add timestamps to the Console Output | ⬜ Optional | Prefixes each log line with a time, useful for spotting slow steps. |
| Terminate a build if it's stuck | ⬜ Optional | Aborts builds that hang beyond a time limit. |
| ↳ Time-out strategy + Timeout minutes | ⚠️ Conditionally mandatory | Defines when a build is considered stuck. |

### 5. Build Steps

| Field | Status | Purpose |
|---|---|---|
| Add build step | 🔶 Practically required | The actual work of the job. Without at least one step, the build succeeds but does nothing. |
| ↳ Execute shell → Command | ⚠️ Conditionally mandatory | Shell commands run on Linux/macOS agents. |
| ↳ Execute Windows batch command → Command | ⚠️ Conditionally mandatory | Batch commands run on Windows agents. |
| ↳ Invoke top-level Maven targets → Goals | ⚠️ Conditionally mandatory | Maven goals, e.g. `clean install`. Maven version is also selected here. |
| ↳ Invoke Gradle script → Tasks | ⚠️ Conditionally mandatory | Gradle tasks, e.g. `clean build`. |

Example shell step:

```bash
# Clean install of the exact versions in package-lock.json
npm ci
# Run the "test" script from package.json
npm test
# Run the "build" script from package.json (e.g. compile or bundle the app)
npm run build
```

### 6. Post-build Actions

| Field | Status | Purpose |
|---|---|---|
| Archive the artifacts | ⬜ Optional | Saves build outputs (JARs, ZIPs, reports) with the build record. |
| ↳ Files to archive | ⚠️ Conditionally mandatory | Ant-style pattern, e.g. `target/*.jar` or `dist/**`. |
| Publish JUnit test result report | ⬜ Optional | Shows test results and trends on the job page. |
| ↳ Test report XMLs | ⚠️ Conditionally mandatory | Path pattern to JUnit XML files, e.g. `**/target/surefire-reports/*.xml`. |
| Build other projects | ⬜ Optional | Triggers downstream jobs after this one. |
| ↳ Projects to build | ⚠️ Conditionally mandatory | Names of downstream jobs. |
| E-mail Notification | ⬜ Optional | Emails people when builds fail or recover. |
| ↳ Recipients | ⚠️ Conditionally mandatory | Space-separated email addresses. |

### 7. Save and Test

1. Click **Save**.
2. Click **Build Now** (or **Build with Parameters** if parameterized).
3. Open the build number → **Console Output** to verify the result.

---

## Appendix C: Pipeline

**What it is:** A job whose entire process (checkout, build, test, deploy) is defined in code using a **Jenkinsfile** written in Groovy-based Pipeline syntax.

**Use when:** You need multi-stage CI/CD for a single branch and want the build logic version-controlled.

### 1. General

Same options as the Freestyle job (Step 10) (Description, Discard old builds, Parameterized, Disable, concurrent builds). All ⬜ Optional. Pipeline-specific additions:

| Field | Status | Purpose |
|---|---|---|
| Do not allow concurrent builds | ⬜ Optional | Prevents overlapping runs. Can also be set in the Jenkinsfile with `options { disableConcurrentBuilds() }`. |
| Pipeline speed/durability override | ⬜ Optional | Trades crash resilience for speed. Leave at default unless you have performance issues. |

> Most General settings can instead be declared inside the Jenkinsfile (`options {}`, `parameters {}`, `triggers {}`). Settings in the Jenkinsfile overwrite the UI after the first run.

### 2. Build Triggers

Same as the Freestyle job (Step 12): *Build periodically*, *Poll SCM*, *GitHub hook trigger*, *Trigger builds remotely*, *Build after other projects*. All ⬜ Optional, with the same conditionally mandatory sub-fields (Schedule, Token, Projects to watch).

### 3. Pipeline Definition (the core section)

| Field | Status | Purpose |
|---|---|---|
| Definition | ✅ Mandatory | Chooses where the pipeline code comes from: **Pipeline script** (typed into Jenkins) or **Pipeline script from SCM** (Jenkinsfile in your repo). |

#### Option A — Pipeline script

| Field | Status | Purpose |
|---|---|---|
| Script | 🔶 Practically required | The pipeline code itself. An empty script fails at runtime. |
| Use Groovy Sandbox | ⬜ Optional (keep enabled) | Runs the script with security restrictions. Disabling it requires administrator script approval. |
| Pipeline Syntax (link) | — | Opens the Snippet Generator, which writes step syntax for you. |

#### Option B — Pipeline script from SCM (recommended)

| Field | Status | Purpose |
|---|---|---|
| SCM | ⚠️ Conditionally mandatory | Source control type, usually **Git**. |
| ↳ Repository URL | ⚠️ Conditionally mandatory | Repo containing the Jenkinsfile. |
| ↳ Credentials | ⚠️ Conditionally mandatory (private repos) | Access to the repository. |
| ↳ Branch Specifier | ⚠️ Conditionally mandatory | Branch to read the Jenkinsfile from (e.g. `*/main`). |
| Script Path | ⚠️ Conditionally mandatory | Path to the Jenkinsfile in the repo. Default `Jenkinsfile`; change if it lives elsewhere (e.g. `ci/Jenkinsfile`). |
| Lightweight checkout | ⬜ Optional | Reads only the Jenkinsfile instead of cloning the whole repo first. Faster; leave enabled. |

### 4. Sample Jenkinsfile

```groovy
// Start of a Declarative Pipeline (mandatory root block)
pipeline {
    // Run on any available Jenkins machine (agent)
    agent any

    // Job-wide settings
    options {
        // Prefix every console line with the time (Timestamper plugin)
        timestamps()
        // Keep only the last 20 builds, to save disk space
        buildDiscarder(logRotator(numToKeepStr: '20'))
    }

    // The ordered phases of the build
    stages {
        stage('Checkout') {
            // Fetch the same repository and commit the Jenkinsfile came from
            steps { checkout scm }
        }
        stage('Build') {
            // Linux/macOS shell: install packages, then run the "build" script
            // ("&&" = run the second command only if the first succeeded)
            steps { sh 'npm ci && npm run build' }
        }
        stage('Test') {
            // Run the "test" script from package.json
            steps { sh 'npm test' }
        }
    }

    // Runs after all stages
    post {
        // Always: publish JUnit XML results; don't fail if none exist
        always  { junit allowEmptyResults: true, testResults: 'reports/*.xml' }
        // Only when the build failed: print a message in the console
        failure { echo 'Build failed!' }
    }
}
```

| Jenkinsfile block | Status | Purpose |
|---|---|---|
| `pipeline {}` | ✅ Mandatory | Root of every Declarative Pipeline. |
| `agent` | ✅ Mandatory | Where the pipeline runs (`any`, a label, or a Docker image). |
| `stages {}` with at least one `stage` | ✅ Mandatory | Ordered phases of the build. |
| `steps {}` inside each stage | ✅ Mandatory | Commands executed in that stage. |
| `options`, `environment`, `parameters`, `triggers`, `post` | ⬜ Optional | Settings, variables, inputs, schedules and cleanup/notification actions. |

### 5. Save and Test

Click **Save** → **Build Now**. The **Stage View** on the job page shows each stage's status and duration.

---

## Appendix D: Multibranch Pipeline

**What it is:** A container job that scans a repository, finds every branch (and optionally pull request) containing a Jenkinsfile, and automatically creates a Pipeline job for each one.

**Use when:** Your team works with feature branches and pull requests and you want each one built automatically.

### 1. General

| Field | Status | Purpose |
|---|---|---|
| Display Name | ⬜ Optional | Friendlier name shown in the UI (the item name stays in the URL). |
| Description | ⬜ Optional | Explains the project. |
| Disable | ⬜ Optional | Pauses scanning and building of all branches. |

### 2. Branch Sources

| Field | Status | Purpose |
|---|---|---|
| Add source | 🔶 Practically required | Where to discover branches from: **Git**, **GitHub**, **Bitbucket**, **GitLab**. Without a source, no branches are found. |

**For a GitHub source:**

| Field | Status | Purpose |
|---|---|---|
| Credentials | 🔶 Practically required | GitHub username + personal access token (or GitHub App). Needed for private repos and strongly recommended for public ones to avoid API rate limits. |
| Repository HTTPS URL | ⚠️ Conditionally mandatory | The repository to scan, e.g. `https://github.com/org/repo`. |
| Behaviours → Discover branches | ⬜ Optional (added by default) | Which branches to build (e.g. exclude branches that are also PRs). |
| Behaviours → Discover pull requests from origin | ⬜ Optional (added by default) | Builds PRs opened from branches in the same repo. |
| Behaviours → Discover pull requests from forks | ⬜ Optional (added by default) | Builds PRs from forks; the *Trust* setting controls whose Jenkinsfile changes are trusted. |
| Behaviours → Filter by name (with wildcards) | ⬜ Optional | Include/exclude branches, e.g. include `main develop feature/*`. |
| Property strategy | ⬜ Optional | Applies properties to branches, e.g. suppress automatic builds for certain branches. |

**For a plain Git source:**

| Field | Status | Purpose |
|---|---|---|
| Project Repository | ⚠️ Conditionally mandatory | Repository URL. |
| Credentials | ⚠️ Conditionally mandatory (private repos) | Repository access. |
| Behaviours | ⬜ Optional | Discover branches / tags, filter by name, etc. |

### 3. Build Configuration

| Field | Status | Purpose |
|---|---|---|
| Mode | ✅ Mandatory (default: *by Jenkinsfile*) | How each branch's pipeline is defined. |
| Script Path | ✅ Mandatory (default: `Jenkinsfile`) | Path of the Jenkinsfile in each branch. Only branches containing this file become jobs. |

### 4. Scan Multibranch Pipeline Triggers

| Field | Status | Purpose |
|---|---|---|
| Periodically if not otherwise run | ⬜ Optional (recommended) | Rescans the repo to detect new/deleted branches if webhooks are missed. |
| ↳ Interval | ⚠️ Conditionally mandatory | How often to rescan, e.g. `1 hour` or `1 day`. |

> With webhooks configured, new commits trigger builds instantly. The periodic scan is a safety net.

### 5. Orphaned Item Strategy

| Field | Status | Purpose |
|---|---|---|
| Discard old items | ⬜ Optional (enabled by default) | Removes jobs for branches deleted from the repo. |
| ↳ Days to keep old items / Max # of old items to keep | ⬜ Optional | How long jobs for deleted branches remain. Blank means delete immediately. |

### 6. Other Sections

| Field | Status | Purpose |
|---|---|---|
| Appearance → Icon | ⬜ Optional | Cosmetic. |
| Health metrics | ⬜ Optional | Controls how the folder's weather icon is calculated. |
| Properties → Pipeline Libraries | ⬜ Optional | Shared libraries available to all branches. |

### 7. Save

Clicking **Save** automatically runs **Scan Multibranch Pipeline Now**. Check **Scan Multibranch Pipeline Log** to confirm which branches were found and which were skipped (and why).

---

## Appendix E: Organization Folder

**What it is:** Scans an entire GitHub organization, Bitbucket team/project, or GitLab group, and creates a Multibranch Pipeline for every repository that contains a Jenkinsfile.

**Use when:** You want every repo in an organization onboarded to CI automatically, without creating jobs one by one.

### 1. General

| Field | Status | Purpose |
|---|---|---|
| Display Name / Description | ⬜ Optional | Friendly name and explanation. |

### 2. Projects (Repository Sources)

| Field | Status | Purpose |
|---|---|---|
| Repository Sources | ✅ Mandatory | Platform type: GitHub Organization, Bitbucket Team/Project, or GitLab Group. |

**For GitHub Organization:**

| Field | Status | Purpose |
|---|---|---|
| API endpoint | ⬜ Optional | Leave default for github.com; set for GitHub Enterprise. |
| Credentials | 🔶 Practically required | Token or GitHub App with read access to the org's repos. Anonymous scanning hits rate limits quickly and can't see private repos. |
| Owner | ✅ Mandatory | Organization or user name to scan, e.g. `my-company`. |
| Behaviours → Discover branches / pull requests | ⬜ Optional (added by default) | Same purpose as in Multibranch. |
| Behaviours → Filter by name (with regular expression / wildcards) | ⬜ Optional | Limit which repositories are included. |

### 3. Project Recognizers

| Field | Status | Purpose |
|---|---|---|
| Pipeline Jenkinsfile | ✅ Mandatory (default) | Decides which repos become jobs: only those containing the Jenkinsfile. |
| ↳ Script Path | ✅ Mandatory (default `Jenkinsfile`) | Expected location of the Jenkinsfile in each repo. |

### 4. Scan Organization Triggers

| Field | Status | Purpose |
|---|---|---|
| Periodically if not otherwise run → Interval | ⬜ Optional (recommended) | Rescans the organization to find new or removed repos. |

### 5. Orphaned Item Strategy & Child Strategies

| Field | Status | Purpose |
|---|---|---|
| Orphaned Item Strategy | ⬜ Optional | Removes jobs for deleted repositories. |
| Child Orphaned Item Strategy | ⬜ Optional | Removes jobs for deleted branches inside each repo. |
| Automatic branch project triggering → Branch names to build automatically | ⬜ Optional | Regex for which branches build automatically after scanning (default `.*` = all). |

### 6. Save

Save triggers an organization scan. Review **Scan Organization Log** to see which repos were recognised.

---

## Appendix F: Multi-configuration Project (Matrix)

**What it is:** A UI-configured job that runs the same build steps across every combination of defined variables ("axes"), e.g. 3 JDK versions × 2 operating systems = 6 builds.

**Use when:** You need compatibility testing across platforms, versions or browsers. (In Pipelines, the equivalent is the `matrix {}` directive.)

**Requires:** Matrix Project plugin.

### 1. General, Source Code Management, Build Triggers, Build Environment

Same fields and rules as [Part C](#part-c-create-the-freestyle-job).

### 2. Configuration Matrix (the core section)

| Field | Status | Purpose |
|---|---|---|
| Add axis | 🔶 Practically required | Defines a variable to vary. Without axes, there is no matrix and only one configuration runs. |
| ↳ **User-defined Axis** → Name | ⚠️ Conditionally mandatory | Variable name used in build steps, e.g. `BROWSER`. |
| ↳ **User-defined Axis** → Values | ⚠️ Conditionally mandatory | Space-separated values, e.g. `chrome firefox edge`. |
| ↳ **Agents** / **Label expression** axis → Name + nodes/labels | ⚠️ Conditionally mandatory | Runs each combination on different agents (e.g. `linux`, `windows`). |
| ↳ **JDK** axis | ⚠️ Conditionally mandatory | Picks JDK installations configured under **Tools**. |
| Combination Filter | ⬜ Optional | Groovy expression to skip invalid combinations, e.g. `!(OS == "linux" && BROWSER == "edge")`. |
| Run each configuration sequentially | ⬜ Optional | Runs combinations one after another instead of in parallel (saves resources). |
| Execution Strategy → Touchstone builds | ⬜ Optional | Runs a subset first; if it fails, the remaining combinations are skipped. |

### 3. Build Steps

| Field | Status | Purpose |
|---|---|---|
| Add build step | 🔶 Practically required | Runs once per combination. Reference axis values as variables. |

Example:

```bash
# Print which combination this run is ($BROWSER and $JDK_VERSION come from the matrix axes)
echo "Testing on $BROWSER with Java $JDK_VERSION"
# Run Maven tests, passing the browser as a system property (-Dbrowser=chrome, etc.)
mvn test -Dbrowser=$BROWSER
```

### 4. Post-build Actions

Same as the Freestyle job (Steps 15–16). Test reports are aggregated across all combinations on the parent job page.

### 5. Save and Test

Click **Build Now**. The job page shows a grid with the result of each combination.

---

## Appendix G: Folder

**What it is:** A container used to organize jobs into groups, similar to a directory. It does not build anything itself.

**Use when:** You have many jobs and want to group them by team, product or environment, or restrict credentials and permissions to a subset of jobs.

### 1. Configuration

| Field | Status | Purpose |
|---|---|---|
| Display Name | ⬜ Optional | Friendly name shown in the UI. |
| Description | ⬜ Optional | Explains what the folder contains. |
| Health metrics | ⬜ Optional | How the folder's weather icon summarizes its jobs. |
| Properties → Pipeline Libraries | ⬜ Optional | Shared libraries available only to jobs inside this folder. |

### 2. Folder-scoped Credentials (after saving)

1. Open the folder → **Credentials** → **Folder** store → **Global credentials** → **Add Credentials**.
2. Credentials added here are visible only to jobs inside this folder, which is safer than global credentials.

### 3. Add Jobs

Open the folder and click **New Item**; jobs created there live inside it. Existing jobs can be moved via the job's **Move** option.

---

## Appendix H: Cron Schedule Cheat Sheet

Used by **Build periodically**, **Poll SCM** and the `triggers {}` block. Format:

```
MINUTE  HOUR  DAY-OF-MONTH  MONTH  DAY-OF-WEEK
(0-59)  (0-23)   (1-31)     (1-12)   (0-7, 0 and 7 = Sunday)
```

`H` means "a hashed value" chosen per job, which spreads load so all jobs don't start at the same minute. Prefer `H` over fixed numbers.

| Expression | Meaning |
|---|---|
| `H/15 * * * *` | Every 15 minutes |
| `H * * * *` | Once every hour |
| `H 2 * * *` | Once a day, sometime between 2:00 and 2:59 AM |
| `H 9 * * 1-5` | Weekdays, around 9 AM |
| `H 0 * * 0` | Weekly on Sunday, around midnight |
| `@daily` / `@weekly` / `@midnight` | Shortcut aliases |

---

## Appendix I: The Same Job as a Pipeline

The Freestyle job from Part C, written as a Jenkinsfile. Commit it as `Jenkinsfile` at the repository root, then create a **Pipeline** job ([Appendix C](#appendix-c-pipeline)) with **Definition: Pipeline script from SCM**, the same repository, credential and branch, and **Script Path** `Jenkinsfile`.

```groovy
// Start of a Declarative Pipeline (mandatory root block)
pipeline {
    // Run on any available Jenkins machine (here: your Windows PC)
    agent any

    // Job-wide settings (replace the Freestyle checkboxes)
    options {
        // Time on every console line (Timestamper plugin)
        timestamps()
        // Keep only the last 20 builds (= Discard old builds → 20)
        buildDiscarder(logRotator(numToKeepStr: '20'))
        // Abort the build after 30 minutes (= Terminate a build if it's stuck)
        timeout(time: 30, unit: 'MINUTES')
        // Never run two builds of this job at the same time
        disableConcurrentBuilds()
    }

    // Environment variables for every step (= set WORKERS=4)
    environment {
        // 4 tests in parallel; read by resolveWorkers() in the config
        WORKERS = '4'
    }

    // The ordered phases (shown as columns in Stage View)
    stages {
        stage('Install') {
            steps {
                // Windows batch: install exact package versions (no "call" needed: one command per bat)
                bat 'npm ci'
                // Download browsers matching this Playwright version
                bat 'npx playwright install'
            }
        }
        stage('Test') {
            steps {
                // Run all tests with visible windows; a non-zero exit code fails the build
                bat 'npm run test:headed'
            }
        }
    }

    // Runs after the stages
    post {
        // Always, even when tests failed: archive the HTML report
        always {
            publishHTML(target: [
                reportDir            : 'playwright-report', // folder Playwright writes the report to
                reportFiles          : 'index.html',        // page opened by the report link
                reportName           : 'Playwright Report', // link name in the job's left menu
                keepAll              : true,                // keep a report for every build
                alwaysLinkToLastBuild: false,               // job link shows the last successful build
                allowMissing         : true,                // no extra error if tests never ran
            ])
        }
        // Only when the build failed: send an e-mail (needs the SMTP setup from Step 5)
        failure {
            mail to: 'qa-team@example.com',
                 // e.g. "FAILED: Paimana_Dev #12"
                 subject: "FAILED: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                 // Link straight to the build's console log
                 body: "See ${env.BUILD_URL}console"
        }
    }
}
```

| Freestyle field (Part C) | Jenkinsfile equivalent |
|---|---|
| Discard old builds → 20 | `buildDiscarder(logRotator(numToKeepStr: '20'))` |
| Add timestamps | `timestamps()` |
| Terminate a build if it's stuck → 30 min | `timeout(time: 30, unit: 'MINUTES')` |
| `set WORKERS=4` | `environment { WORKERS = '4' }` |
| Execute Windows batch command | one `bat '...'` per command; `call` isn't needed because each `bat` is its own script |
| Publish HTML reports | `publishHTML(...)` in `post { always { } }` |
| E-mail Notification | `mail` in `post { failure { } }` |

Inside `bat '...'`, the `%%` rule from Step 8 still applies. Checkout happens automatically (`checkout scm`) because the Jenkinsfile comes from Git.

---

## Appendix J: Credential Types (All Six Explained)

Jenkins stores secrets as **credentials**, encrypted inside the Jenkins home folder. Jobs refer to a credential by its **ID**, so the secret itself never appears in the job configuration, in Git or (masked as `****`) in the console log.

**Where:** **Manage Jenkins → Credentials → System → Global credentials (unrestricted) → Add Credentials**, or **+ Add → Jenkins** next to any Credentials dropdown. The dialog asks **Select a type of credential**, then **Next**.

### J.1 Overview

| Type | Holds | Typical use with Playwright | Appears in Git dropdown? | Used in a build step via |
|---|---|---|---|---|
| Username with password | A user name + a password or token | GitHub over HTTPS (token), portal login, HTTP Basic Auth | Yes | Binding *Username and password (separated)* |
| GitHub App | A GitHub App's ID + private key | Organisation-wide GitHub access, Multibranch / Organization Folder scanning | Yes (HTTPS URLs) | Mostly SCM only |
| SSH Username with private key | User `git` + an SSH private key | GitHub over SSH (`git@github.com:...`) | Yes | Binding *SSH User Private Key* |
| Secret file | A whole file | The git-ignored `env\.env.dev`, a saved login (`storageState`), a service-account JSON | No | Binding *Secret file* |
| Secret text | One secret string | An API token, a webhook URL, one password | No | Binding *Secret text* |
| Certificate | A client certificate + its private key | Portals that require a client certificate (mutual TLS) | No | Binding *Certificate* |

### J.2 Fields common to every type

| Field | Status | Purpose |
|---|---|---|
| Scope | ✅ Mandatory (default *Global*) | **Global**: available to jobs and agents. **System**: only for Jenkins itself (e.g. email, agent connections); jobs can't see it. Choose Global for everything in this guide. |
| ID | ⬜ Optional (strongly recommended) | Short, stable name used by jobs and Jenkinsfiles, e.g. `github-shivam`. Blank → random UUID. **Can't be changed after saving**; you would have to recreate the credential. |
| Description | ⬜ Optional (recommended) | Text shown in dropdowns. Describe what it is, not the secret itself (e.g. `PAIMANA dev portal login`). |

To change a secret later: **Credentials →** click the credential **→ Update**. Jobs keep working because the ID stays the same.

### J.3 Using credentials in a build step (bindings)

Git checkout uses credentials directly. Build steps get them through **bindings** (Credentials Binding plugin, Step 3):

**Where:** job **Configure → Environment → Use secret text(s) or file(s) → Bindings → Add**.

| Binding | Fields | What the build gets |
|---|---|---|
| Secret text | Variable, Credentials | `%VARIABLE%` = the secret |
| Secret file | Variable, Credentials | `%VARIABLE%` = path of a temporary copy of the file (deleted after the build) |
| Username and password (separated) | Username Variable, Password Variable, Credentials | Two variables |
| Username and password (conjoined) | Variable, Credentials | One variable: `username:password` |
| SSH User Private Key | Key File Variable, Passphrase Variable, Username Variable, Credentials | Path of a temporary key file + passphrase + user |
| Certificate | Keystore Variable, Password Variable, Alias Variable, Credentials | Path of a temporary keystore + password + alias |

Every field in a binding is ⚠️ Conditionally mandatory once you add that binding (Variable names and Credentials), except *Passphrase Variable* and *Alias Variable*, which are ⬜ Optional.

In a Windows batch step write `%VARIABLE%`; in Playwright code `process.env.VARIABLE`. Jenkins replaces the value with `****` in the console log.

> **Priority with dotenv:** dotenv does not overwrite variables that already exist. A variable set by a Jenkins binding therefore wins over the same name in `env\.env.dev`, so Jenkins can supply the real secrets while the file supplies the rest.

### J.4 Username with password

**What it is:** a user name and a password (or token).

| Field | Status | Purpose |
|---|---|---|
| Scope / ID / Description | see J.2 | |
| Username | 🔶 Practically required | Jenkins saves a blank one, but anything that logs in then fails. |
| Treat username as secret | ⬜ Optional | Masks the user name in logs too. Leave unticked unless the user name itself is sensitive. |
| Password | 🔶 Practically required | The password or token. For GitHub over HTTPS it **must** be a personal access token. |

**Configure (GitHub):** see [Step 4, Option A](#option-a-https-with-a-personal-access-token).

**Configure (portal login for tests):** Username `test_user`, Password the portal password, ID `paimana-dev-login`, Description `PAIMANA dev portal login (tests)`. Then in the job: **Environment → Use secret text(s) or file(s) → Add → Username and password (separated)**:

| Field | Sample value |
|---|---|
| Username Variable | `APP_USER` |
| Password Variable | `APP_PASS` |
| Credentials | `PAIMANA dev portal login (tests)` |

Tests read `process.env.APP_USER` and `process.env.APP_PASS`, exactly as locally. Don't use `USERNAME` as a variable name on Windows: it already holds the Windows login.

For a site behind a browser sign-in pop-up (HTTP Basic Auth), bind a second credential to `BASIC_USER` / `BASIC_PASS` and use them in `httpCredentials` in the Playwright config.

### J.5 GitHub App

**What it is:** a login that belongs to an app installed on your GitHub account or organisation, not to a person. Higher API rate limits, survives people leaving, and access is limited to the repositories you choose.

**Needs:** the **GitHub Branch Source** plugin. Without it, this type isn't listed. It connects over **HTTPS**, so it does not help when HTTPS to GitHub is blocked (use SSH, J.6).

**Use when:** Multibranch Pipeline or Organization Folder jobs (Appendices D, E), or a team Jenkins. For a single personal repo, Option A or B in Step 4 is simpler.

**Configure, part 1: on GitHub**

1. **Settings → Developer settings → GitHub Apps → New GitHub App**.
2. **GitHub App name:** e.g. `shivam-jenkins` (must be unique on GitHub). **Homepage URL:** any URL, e.g. your repo URL.
3. **Webhook:** untick **Active** (a `localhost` Jenkins can't receive webhooks).
4. **Repository permissions:** *Contents* → Read-only (Metadata becomes Read-only automatically). Optional: *Commit statuses* → Read and write, to show build results on GitHub.
5. **Where can this GitHub App be installed?** *Only on this account* → **Create GitHub App**.
6. Note the **App ID** at the top of the app page.
7. **Private keys → Generate a private key**: a `.pem` file downloads.
8. **Install App** (left menu) → your account → **Only select repositories** → pick `Paimana_Dev` → **Install**.

**Configure, part 2: in Jenkins** (choose **GitHub App → Next**)

| Field | Sample value | Status | Purpose |
|---|---|---|---|
| Scope / ID / Description | Global / `github-app` / `GitHub App shivam-jenkins` | see J.2 | |
| App ID | `1234567` | ✅ Mandatory | From step 6. |
| Key | content of the `.pem` file | ✅ Mandatory | The app's private key. |
| Owner | *(blank)* or `<owner>` | ⬜ Optional | Needed only if the app is installed on more than one account/organisation. |
| API endpoint | *(default)* | ⬜ Optional | Change only for GitHub Enterprise Server. |

Click **Test Connection**: success shows the remaining API rate limit. If Jenkins rejects the key format, convert it to PKCS#8 and paste the converted file:

```bat
REM openssl pkcs8              : convert a private key to the PKCS#8 format Jenkins expects
REM -topk8                      : output PKCS#8
REM -inform PEM / -outform PEM  : input and output are text (PEM) files
REM -in downloaded-key.pem      : the key downloaded from GitHub
REM -out converted-key.pem      : the new file to paste into Jenkins
REM -nocrypt                    : don't add a password to the converted key
openssl pkcs8 -topk8 -inform PEM -outform PEM -in downloaded-key.pem -out converted-key.pem -nocrypt
```

`openssl` comes with Git for Windows (`C:\Program Files\Git\usr\bin\openssl.exe`).

In the job: Repository URL `https://github.com/<owner>/Paimana_Dev.git`, Credentials `GitHub App shivam-jenkins`.

### J.6 SSH Username with private key

**What it is:** the user name `git` plus an SSH private key. Git uses it for `git@github.com:...` URLs.

| Field | Status | Purpose |
|---|---|---|
| Scope / ID / Description | see J.2 | |
| Username | 🔶 Practically required (for GitHub: `git`) | The SSH user. GitHub ignores everything except `git`. |
| Treat username as secret | ⬜ Optional | Leave unticked. |
| Private Key → Enter directly | ✅ Mandatory | Full private key, including the `BEGIN` and `END` lines. |
| Passphrase | ⚠️ Conditionally mandatory | Only if the key has one. |

**Configure:** see [Step 4, Option B](#option-b-ssh-key-use-when-https-to-github-is-blocked).

**A separate key just for Jenkins (recommended):**

```bat
REM Create a new key used only by Jenkins:
REM   -t ed25519        key type (modern, short, secure)
REM   -C "..."          a label stored in the key, to recognise it on GitHub
REM   -f "..."          where to save it (two files: jenkins_ed25519 and jenkins_ed25519.pub)
REM   -N ""             empty passphrase, so Jenkins can use it without typing one
ssh-keygen -t ed25519 -C "jenkins-paimana" -f "%USERPROFILE%\.ssh\jenkins_ed25519" -N ""
REM Copy the PUBLIC key (.pub) to the clipboard ("| clip"); add it on GitHub as a read-only Deploy key
type %USERPROFILE%\.ssh\jenkins_ed25519.pub | clip
REM Print the PRIVATE key (no .pub) to paste into the Jenkins credential
type %USERPROFILE%\.ssh\jenkins_ed25519
```

A deploy key gives read access to **one** repository only; GitHub won't accept the same key as a deploy key on two repos or as both an account key and a deploy key.

**In build steps:** binding *SSH User Private Key* (Key File Variable `SSH_KEY`) gives the path of a temporary key file, e.g. for `scp -i "%SSH_KEY%" ...`.

### J.7 Secret file

**What it is:** a whole file, stored encrypted. During a build Jenkins writes a temporary copy and gives you its path.

| Field | Status | Purpose |
|---|---|---|
| Scope / ID / Description | see J.2 | |
| File → Choose File | ✅ Mandatory | The file to store. To replace it later: **Update → Choose File**. |

**Typical Playwright use: the env file.** `env\.env.dev` is in `.gitignore`, so the Jenkins checkout doesn't have it, and the config stops with `BASE_URL is missing in env/.env.dev`. Store the file in Jenkins instead:

1. **Add Credentials → Secret file → Next.** File: your local `env\.env.dev`. ID: `paimana-env-dev`. Description: `PAIMANA env file (dev)`.
2. Job **→ Environment → Use secret text(s) or file(s) → Add → Secret file**: Variable `ENV_FILE`, Credentials `PAIMANA env file (dev)`.
3. **Build Steps**: copy it into place before the tests (see the variant in [Step 14](#step-14-build-steps)):

   ```bat
   REM Create the "env" folder if it doesn't exist (the checkout doesn't have it: git-ignored)
   if not exist env mkdir env
   REM Copy the secret file (its temporary path is in %ENV_FILE%) to env\.env.dev; /Y = overwrite
   copy /Y "%ENV_FILE%" env\.env.dev
   ```

Other uses: a saved login (`playwright\.auth\user.json`), a service-account JSON, a `.npmrc` with a registry token.

> Delete the copied file at the end of the build if the workspace is shared: add `del env\.env.dev` as the last line, or tick **Delete workspace before build starts**.

### J.8 Secret text

**What it is:** one secret string.

| Field | Status | Purpose |
|---|---|---|
| Scope / ID / Description | see J.2 | |
| Secret | ✅ Mandatory | The value, e.g. an API token. |

**Configure:** **Add Credentials → Secret text → Next**. Secret: the token. ID: `paimana-api-token`. Description: `PAIMANA API token (dev)`.

**Use:** job **→ Environment → Use secret text(s) or file(s) → Add → Secret text**: Variable `API_TOKEN`, Credentials `PAIMANA API token (dev)`. In tests: `process.env.API_TOKEN`, e.g. in an API test header `Authorization: Bearer ${process.env.API_TOKEN}`.

Also used for: a Slack or Teams webhook URL, the *Trigger builds remotely* token, one password where no user name is needed.

Not for Git checkout, and not for non-secret settings such as `BASE_URL` (put those in the env file or a plain job parameter).

### J.9 Certificate

**What it is:** a client certificate and its private key, for servers that ask the browser for a certificate (mutual TLS). Some government and banking portals use this. Most sites don't; skip this type unless a site asks you to choose a certificate.

| Field | Status | Purpose |
|---|---|---|
| Scope / ID / Description | see J.2 | |
| Certificate source | ✅ Mandatory | **Upload PKCS#12 certificate** (a `.p12` / `.pfx` file) or **PEM encoded** (certificate + private key as text). The options shown depend on the Jenkins version. |
| ↳ Upload → File | ⚠️ Conditionally mandatory | The `.p12` / `.pfx` file. |
| ↳ PEM → Certificates and Private key | ⚠️ Conditionally mandatory | Paste the `-----BEGIN CERTIFICATE-----` block(s) and the `-----BEGIN PRIVATE KEY-----` block. |
| Password | ⚠️ Conditionally mandatory | The file's password, if it has one (most `.pfx` files do). Jenkins shows a warning under the file if the password is wrong. |

**Use with Playwright:** job **→ Environment → Use secret text(s) or file(s) → Add → Certificate**: Keystore Variable `CERT_FILE`, Password Variable `CERT_PASS`. Then in `playwright.config.ts`:

```ts
use: {
  // Send the client certificate to this site only
  clientCertificates: [{
    origin: 'https://secure-portal.example.gov.in',
    pfxPath: process.env.CERT_FILE!,      // path of the temporary keystore from Jenkins
    passphrase: process.env.CERT_PASS!,   // its password
  }],
},
```

### J.10 Which type should I create?

| I need to… | Create |
|---|---|
| Check out a GitHub repo, HTTPS works | Username with password (token) |
| Check out a GitHub repo, HTTPS blocked | SSH Username with private key (+ port 443 SSH config) |
| Check out many repos of an organisation, Multibranch scanning | GitHub App |
| Give tests a portal user name and password | Username with password → binding *separated* (`APP_USER` / `APP_PASS`) |
| Give tests the whole git-ignored env file | Secret file → copy to `env\.env.dev` |
| Give tests one token | Secret text |
| Open a site that asks for a client certificate | Certificate |

### J.11 Rules for credentials

- One credential per secret, per environment (`paimana-dev-login`, `paimana-prod-login`), with a clear Description.
- Use read-only tokens and deploy keys for checkout; Jenkins never needs to push.
- Never `echo` a secret in a build step to "check" it; the mask can be bypassed (e.g. printing it character by character).
- When someone leaves or a secret may have leaked: change it at the source (GitHub, the portal), then **Update** the credential.
- Credentials created inside a **Folder** (Appendix G) are visible only to jobs in that folder.

## Appendix K: Mandatory Fields for Every Job Type (Quick Reference)

What you **must** fill in for each job type, and how: type a value, choose from a list, tick a box, paste text or attach a file. Optional fields are left out; see Part C and Appendices B to G for them.

**Action legend**

| Action | Meaning |
|---|---|
| **Enter** | Type a value into a text box |
| **Select** | Choose from a dropdown, radio button or list |
| **Tick** | Tick a checkbox |
| **Paste** | Paste multi-line text (a script, a key) |
| **Attach** | Upload a file with *Choose File* |
| **Commit** | Put a file in the Git repository (not in Jenkins) |

**Status legend:** ✅ Mandatory · ⚠️ Conditionally mandatory (only once you choose its parent option) · 🔶 Practically required (Jenkins saves without it, but the job does nothing useful) · — not part of this job type.

### K.1 Overview: all job types side by side

| What must be provided | Freestyle | Pipeline | Multibranch Pipeline | Organization Folder | Multi-configuration (Matrix) | Folder |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Item name (New Item) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Item type (New Item) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| SCM: Git selected | 🔶 | — | — | — | 🔶 | — |
| Pipeline → Definition | — | ✅ | — | — | — | — |
| Pipeline script (typed in Jenkins) | — | ⚠️ | — | — | — | — |
| Repository URL | ⚠️ | ⚠️ | ⚠️ | — | ⚠️ | — |
| Owner (organisation / user) | — | — | — | ✅ | — | — |
| Credentials (private repo) | ⚠️ | ⚠️ | 🔶 | 🔶 | ⚠️ | — |
| Branch Specifier | ⚠️ | ⚠️ | — (branches are discovered) | — | ⚠️ | — |
| Branch Sources → Add source | — | — | 🔶 | — | — | — |
| Repository Sources | — | — | — | ✅ | — | — |
| Script Path (Jenkinsfile location) | — | ⚠️ | ✅ (default `Jenkinsfile`) | ✅ (default `Jenkinsfile`) | — | — |
| `Jenkinsfile` committed in the repo | — | ⚠️ | ✅ | ✅ | — | — |
| Build step with a command | 🔶 | — | — | — | 🔶 | — |
| Configuration Matrix: axis name + values | — | — | — | — | 🔶 | — |
| Anything else | — | — | — | — | — | Nothing: the name is enough |

### K.2 Freestyle project

| Section | Field | Status | Action | Sample value |
|---|---|---|---|---|
| New Item | Enter an item name | ✅ | Enter | `Paimana_Dev` |
| New Item | Item type | ✅ | Select | Freestyle project |
| Source Code Management | SCM | 🔶 | Select | Git |
| ↳ Git | Repository URL | ⚠️ (Git selected) | Enter | `git@github.com:<owner>/Paimana_Dev.git` |
| ↳ Git | Credentials | ⚠️ (private repo, always for SSH) | Select | `github-ssh` |
| ↳ Git | Branch Specifier | ⚠️ (Git selected) | Enter | `*/master` |
| Build Steps | Add build step | 🔶 | Select | Execute Windows batch command |
| ↳ Execute Windows batch command | Command | ⚠️ (step added) | Paste | `call npm ci` … (Step 14) |
| Post-build Actions | Publish HTML reports → HTML directory to archive | ⚠️ (action added) | Enter | `playwright-report` |
| ↳ Publish HTML reports | Index page[s] | ⚠️ (action added) | Enter | `index.html` |
| Post-build Actions | E-mail Notification → Recipients | ⚠️ (action added) | Enter | `qa-team@example.com` |

### K.3 Pipeline

| Section | Field | Status | Action | Sample value |
|---|---|---|---|---|
| New Item | Enter an item name | ✅ | Enter | `Paimana_Dev_Pipeline` |
| New Item | Item type | ✅ | Select | Pipeline |
| Pipeline | Definition | ✅ | Select | Pipeline script from SCM |
| **If "Pipeline script":** | Script | ⚠️ | Paste | the Jenkinsfile content (Appendix I) |
| **If "Pipeline script from SCM":** | SCM | ⚠️ | Select | Git |
| ↳ | Repository URL | ⚠️ | Enter | `git@github.com:<owner>/Paimana_Dev.git` |
| ↳ | Credentials | ⚠️ (private repo) | Select | `github-ssh` |
| ↳ | Branch Specifier | ⚠️ | Enter | `*/master` |
| ↳ | Script Path | ⚠️ (default filled) | Enter | `Jenkinsfile` |
| Git repository | `Jenkinsfile` at that path | ⚠️ (from SCM) | Commit | file from Appendix I |

### K.4 Multibranch Pipeline

| Section | Field | Status | Action | Sample value |
|---|---|---|---|---|
| New Item | Enter an item name | ✅ | Enter | `Paimana_Branches` |
| New Item | Item type | ✅ | Select | Multibranch Pipeline |
| Branch Sources | Add source | 🔶 | Select | Git (or GitHub) |
| ↳ Git source | Project Repository | ⚠️ (source added) | Enter | `git@github.com:<owner>/Paimana_Dev.git` |
| ↳ GitHub source | Repository HTTPS URL | ⚠️ (source added) | Enter | `https://github.com/<owner>/Paimana_Dev` |
| ↳ either source | Credentials | 🔶 (GitHub source) / ⚠️ (private Git repo) | Select | `github-ssh` or `github-app` |
| Build Configuration | Mode | ✅ (default) | Select | by Jenkinsfile |
| Build Configuration | Script Path | ✅ (default) | Enter | `Jenkinsfile` |
| Git repository | `Jenkinsfile` in **each** branch to build | ✅ | Commit | file from Appendix I |
| Scan Multibranch Pipeline Triggers | Interval | ⚠️ (if *Periodically* ticked) | Select | `1 hour` |

### K.5 Organization Folder

| Section | Field | Status | Action | Sample value |
|---|---|---|---|---|
| New Item | Enter an item name | ✅ | Enter | `Shivam_Org` |
| New Item | Item type | ✅ | Select | Organization Folder |
| Projects | Repository Sources | ✅ | Select | GitHub Organization |
| ↳ GitHub Organization | Owner | ✅ | Enter | `<owner>` |
| ↳ GitHub Organization | Credentials | 🔶 | Select | `github-app` (or a token credential) |
| Project Recognizers | Pipeline Jenkinsfile → Script Path | ✅ (default) | Enter | `Jenkinsfile` |
| Git repositories | `Jenkinsfile` in each repo to build | ✅ | Commit | file from Appendix I |
| Scan Organization Triggers | Interval | ⚠️ (if *Periodically* ticked) | Select | `1 day` |

### K.6 Multi-configuration project (Matrix)

| Section | Field | Status | Action | Sample value |
|---|---|---|---|---|
| New Item | Enter an item name | ✅ | Enter | `Paimana_Matrix` |
| New Item | Item type | ✅ | Select | Multi-configuration project (needs the Matrix Project plugin) |
| Source Code Management | Repository URL / Credentials / Branch Specifier | Same as Freestyle (K.2) | Enter / Select | same as K.2 |
| Configuration Matrix | Add axis | 🔶 | Select | User-defined Axis |
| ↳ User-defined Axis | Name | ⚠️ (axis added) | Enter | `BROWSER` |
| ↳ User-defined Axis | Values | ⚠️ (axis added) | Enter | `chrome edge firefox webkit` (space-separated) |
| ↳ Agents / Label expression axis | Name + nodes / labels | ⚠️ (axis added) | Enter / Tick | `NODE`, tick the agents |
| ↳ JDK axis | JDK installations | ⚠️ (axis added) | Tick | the JDKs under **Tools** |
| Build Steps | Command | 🔶 | Paste | `call npx playwright test --project=%BROWSER%` |

### K.7 Folder

| Section | Field | Status | Action | Sample value |
|---|---|---|---|---|
| New Item | Enter an item name | ✅ | Enter | `PAIMANA` |
| New Item | Item type | ✅ | Select | Folder |
| *(everything else)* | — | ⬜ Optional | — | — |

### K.8 Options that make other fields mandatory (all job types)

These fields become mandatory **only after** you tick or add the option in the first column.

| When you tick / add… | You must then fill… | Action | Sample value | Job types |
|---|---|---|---|---|
| Discard old builds | Days to keep builds **or** Max # of builds to keep | Enter | `20` | All except Folder |
| This project is parameterized → Add Parameter | Name (and Choices for a Choice Parameter) | Enter | `RUN_MODE`; `headed` / `headless` | Freestyle, Pipeline, Matrix |
| Restrict where this project can be run | Label Expression | Enter | `windows` | Freestyle, Matrix |
| Advanced → Use custom workspace | Directory | Enter | `D:\ci\paimana` | Freestyle, Matrix |
| Trigger builds remotely | Authentication Token | Enter | `paimana-run-7f3k` | Freestyle, Pipeline, Matrix |
| Build after other projects are built | Projects to watch | Enter | `Paimana_API` | Freestyle, Pipeline, Matrix |
| Build periodically | Schedule | Enter | `H 2 * * 1-5` | Freestyle, Pipeline, Matrix |
| Poll SCM | Schedule | Enter | `H/15 * * * *` | Freestyle, Pipeline, Matrix |
| Use secret text(s) or file(s) → Add binding | Variable name(s) + Credentials | Enter + Select | `ENV_FILE` + `PAIMANA env file (dev)` | Freestyle, Matrix (Pipeline: `withCredentials` in the Jenkinsfile) |
| Terminate a build if it's stuck | Time-out strategy + Timeout minutes | Select + Enter | Absolute, `30` | Freestyle, Matrix (Pipeline: `timeout()` in the Jenkinsfile) |
| Add build step | The step's command / goals / tasks | Paste / Enter | batch commands | Freestyle, Matrix |
| Archive the artifacts | Files to archive | Enter | `playwright-report/**` | Freestyle, Matrix |
| Publish JUnit test result report | Test report XMLs | Enter | `results.xml` | Freestyle, Matrix |
| Publish HTML reports | HTML directory to archive + Index page[s] | Enter | `playwright-report` + `index.html` | Freestyle, Matrix (Pipeline: `publishHTML`) |
| Build other projects | Projects to build | Enter | `Paimana_Deploy` | Freestyle, Matrix |
| E-mail Notification | Recipients | Enter | `qa-team@example.com` | Freestyle, Matrix (Pipeline: `mail`) |
| Periodically if not otherwise run | Interval | Select | `1 hour` | Multibranch, Organization Folder |

### K.9 Credentials: what to enter, paste or attach

Every type also needs **Scope** (✅, Select: *Global*). **ID** and **Description** are ⬜ Optional but recommended. Details in [Appendix J](#appendix-j-credential-types-all-six-explained).

| Credential type | Must provide | Action | Sample value |
|---|---|---|---|
| Username with password | Username | Enter | GitHub user name / `test_user` |
| | Password | Enter | personal access token / portal password |
| GitHub App | App ID | Enter | `1234567` |
| | Key | Paste | content of the app's `.pem` file |
| SSH Username with private key | Username | Enter | `git` |
| | Private Key → Enter directly | Paste | content of `id_ed25519` (not `.pub`) |
| | Passphrase | Enter (⚠️ only if the key has one) | — |
| Secret file | File | Attach | `env\.env.dev` |
| Secret text | Secret | Enter | API token |
| Certificate | Certificate source | Select | Upload PKCS#12 certificate |
| | File (PKCS#12) **or** Certificates + Private key (PEM) | Attach / Paste | `client.pfx` |
| | Password | Enter (⚠️ if the file has one) | the `.pfx` password |

### K.10 One-time Jenkins setup (Part A)

| Where | Must provide | Status | Action | Sample value |
|---|---|---|---|---|
| Plugins | Git, HTML Publisher | ✅ | Tick + Install | — |
| Plugins | Mailer | 🔶 (for e-mail) | Tick + Install | — |
| Credentials | One Git credential | 🔶 (private repo) | see K.9 | `github-ssh` |
| System → Jenkins Location | Jenkins URL | 🔶 | Enter | `http://localhost:8080/` |
| System → E-mail Notification | SMTP server | ⚠️ (if e-mail is used) | Enter | `smtp.gmail.com` |
| ↳ Use SMTP Authentication | User Name + Password | ⚠️ (when ticked) | Enter | Gmail address + app password |
| ↳ Use TLS + SMTP Port | Port | ⚠️ (when ticked) | Tick + Enter | `587` |
| Start command or Script Console | Report CSP setting | ⚠️ (to view Playwright reports) | Enter / Paste | `-Dhudson.model.DirectoryBrowserSupport.CSP=""` |

## Appendix L: Command Prompt vs Jenkins "Execute Windows batch command"

The same commands behave differently when you type them in **Command Prompt (cmd)** and when Jenkins runs them in an **Execute Windows batch command** build step. Jenkins saves the step as a temporary `.bat` file (`jenkins1234567890.bat`) and runs it with `cmd /c call ...`, so **batch-file rules** apply, not typing rules. Most "works on my PC, fails on Jenkins" problems come from the differences below.

### L.1 The differences at a glance

| Topic | Command Prompt (you type it) | Jenkins batch step | What to do in Jenkins |
|---|---|---|---|
| **Starting folder** | Wherever you `cd` to, e.g. `D:\Projects\paimana` | Always the job workspace, e.g. `C:\Users\shiva\.jenkins\workspace\Playwright_7Dec2026` | Don't `cd` to your local folder. Use relative paths (`.env`, `tests\...`) |
| **Which code** | Your local files, **including unsaved, uncommitted and unpushed changes** | A fresh checkout from GitHub: **only what you pushed** | `git push` before **Build Now**; check the `Commit message:` line in the console |
| **`node_modules`** | Already installed (you ran `npm install` once) | **Missing**: it's in `.gitignore`, so the checkout doesn't have it | `call npm ci` first. Without it: `Cannot find module '@playwright/test'` |
| **Git-ignored files** (`.env`, `env\.env.*`, `playwright\.auth\*.json`) | Present on your PC | **Missing** from the checkout | Store as a *Secret file* credential and `copy` it into place (Appendix J.7) |
| **Browsers** | Downloaded in `%LOCALAPPDATA%\ms-playwright` | Same folder if Jenkins runs as your Windows user | `call npx playwright install` (fast when already cached) |
| **`npm` / `npx` lines** | Work without `call` | Without `call`, the step **stops after the first** `npm`/`npx` line, because they are `.cmd` files | Put `call` before every `npm` and `npx` |
| **`%` sign** | A single `%` is usually kept as typed | A single `%` starts a variable: `set WORKERS=50%` becomes `50` | Write `%%` for a literal `%` (`50%%`, `%%40` in URLs) |
| **Variables** | `%USERNAME%`, `%USERPROFILE%`, anything you `set` | The same, **plus** Jenkins's own: `%WORKSPACE%`, `%BUILD_NUMBER%`, `%JOB_NAME%`, `%BUILD_URL%`, and credential bindings | Read bindings as `%VARIABLE%`; Playwright code reads `process.env.VARIABLE` |
| **Secrets** | Typed or read from your local `.env` | From credential bindings; shown as `****` in the log | Never `echo` a secret; never put it in the command text |
| **`CI` variable** | Usually not set | May be set by your Jenkins setup (check with `echo %CI%` in a step) | If set, configs using `process.env.CI` switch to headless, 1 worker and retries; override with `HEADLESS` / `WORKERS` (Step 7b) |
| **Questions / prompts** | You answer them (`Y/N`, `yes/no`, wizards) | Nobody can answer: the build **hangs** until it times out | Only non-interactive commands: `npm ci`, not `npm init playwright`; no `pause`, no `set /p` |
| **Errors in the middle** | You see them and stop | The step **keeps going** to the next line | Add `\|\| exit /b 1` after lines that must not fail (L.4) |
| **Pass / fail** | You read the output | The build result = **exit code of the LAST line** (0 = SUCCESS, anything else = FAILURE) | The test command must be the last line, or exit explicitly |
| **Visible browser (`--headed`)** | Opens on your desktop | Opens only if Jenkins was started from your logged-in desktop session; as a Windows service there is no screen | Start Jenkins from your session (Step 2), or run headless |
| **Output** | In the window | **Console Output** of the build | Read it from the top; fix the first error |
| **HTML report** | `npx playwright show-report` | Archived by the *Publish HTML reports* post-build action | Step 15 |
| **Time limit** | None | *Terminate a build if it's stuck* (Step 13) | Set it, so a hung browser doesn't block Jenkins |
| **Comments** | `::` or `REM` | `::` or `REM` (both work in batch) | — |
| **Windows user** | You | The user who started Jenkins (`Running as SYSTEM` in the log is Jenkins's internal identity, not the Windows account) | Same user → same `PATH`, `.ssh`, git settings and browser cache |

### L.2 The same run, side by side

**Command Prompt (your PC):**

```bat
:: 1. Go to the project
cd /d D:\Projects\paimana
:: 2. Packages already installed once with npm install, .env already in the folder
:: 3. Run the test
npx playwright test --project=chromium --headed
```

**Jenkins: Execute Windows batch command** (the step that passed in this guide's worked example):

```bat
REM Copy the .env file stored in Jenkins (Secret file binding; its temporary path is in %ENV_FILE%,
REM shown as **** in the log) to the workspace root, where playwright.config.ts reads it.
REM /Y = overwrite an existing .env without asking
copy /Y "%ENV_FILE%" .env
REM Install the exact package versions from package-lock.json into node_modules
REM ("call" is required before npm/npx in a batch file, or the step stops after this line)
call npm ci
REM Download the browsers that match this Playwright version (quick if already downloaded)
call npx playwright install
REM Run the tests: only the "chromium" project from the config, with visible windows.
REM Last line, so its exit code is the build result: 0 = all passed = SUCCESS, otherwise FAILURE
call npx playwright test --project=chromium --headed
```

| Line in Jenkins | Equivalent on your PC | Why Jenkins needs it |
|---|---|---|
| *(no `cd`)* | `cd /d D:\Projects\paimana` | Jenkins already starts in the workspace, where the checkout is |
| `copy /Y "%ENV_FILE%" .env` | *(nothing: `.env` is already there)* | `.env` is git-ignored, so the checkout lacks it; the *Secret file* binding provides it |
| `call npm ci` | *(nothing: you installed once)* | `node_modules` is git-ignored too |
| `call npx playwright install` | *(nothing: browsers already downloaded)* | Safety net after a Playwright version change |
| `call npx playwright test ...` | `npx playwright test ...` | Same command, plus `call` |

### L.3 What is mandatory in a Jenkins batch step

| Item | Status | Why | Example |
|---|---|---|---|
| `call` before every `npm` / `npx` line | ✅ Mandatory | Otherwise only the first `npm`/`npx` line runs | `call npm ci` |
| `call npm ci` (or `call npm install`) before the tests | ✅ Mandatory | The checkout has no `node_modules` | `call npm ci` |
| `package-lock.json` committed in Git | ✅ Mandatory for `npm ci` | `npm ci` refuses to run without it | `git add package-lock.json` |
| The test command | ✅ Mandatory | Without it the build "succeeds" with no tests run | `call npx playwright test` |
| Test command (or an explicit `exit`) as the **last** line | ✅ Mandatory | The last line's exit code decides SUCCESS/FAILURE | Don't put `del .env` or `echo done` after the tests |
| Copy the git-ignored env file into place | ⚠️ Conditionally mandatory | Needed when `playwright.config.ts` reads `.env` or `env\.env.*` | `copy /Y "%ENV_FILE%" .env` |
| Copy target matches the config's dotenv path | ⚠️ Conditionally mandatory | Wrong place → `injected env (0)` and empty pages | Check with `findstr /n "dotenv" playwright.config.ts` |
| `%%` for a literal `%` | ⚠️ Conditionally mandatory | Only when the command contains `%` | `set WORKERS=50%%` |
| `call npx playwright install` | 🔶 Practically required | First build, and after every Playwright upgrade | `call npx playwright install` |
| `\|\| exit /b 1` after setup lines | ⬜ Optional (recommended) | Stops at a failed install instead of running tests on a broken setup | `call npm ci \|\| exit /b 1` |
| No `cd` to a local folder, no `pause`, no prompts | ✅ Mandatory | A local path skips the checkout; `pause` and prompts hang the build | — |

### L.4 Making a failure stop the step

A batch step does **not** stop when a line fails; it runs the next line, and only the last line's exit code counts. So a failed `npm ci` followed by a test run that happens to exit 0 would still show SUCCESS, and a passing test followed by a failing `del` would show FAILURE.

```bat
:: Stop the step (and fail the build) as soon as a setup line fails.
:: "||" runs the right-hand part only if the left-hand command failed;
:: "exit /b 1" ends the batch step with error code 1 (= build FAILURE)

:: Put the env file in place; stop if the copy fails
copy /Y "%ENV_FILE%" .env || exit /b 1
:: Install packages; stop if npm ci fails (e.g. no package-lock.json)
call npm ci || exit /b 1
:: Install browsers; stop if the download fails
call npx playwright install || exit /b 1
:: Last line: its exit code is the build result (0 = all tests passed)
call npx playwright test --project=chromium --headed
```

`||` means "run the next part only if the previous command failed"; `exit /b 1` ends the step with failure code 1.

If you must clean up after the tests, keep the test result and return it at the end:

```bat
:: Run the tests
call npx playwright test --project=chromium --headed
:: Save the tests' exit code (0 = passed) before another command overwrites %ERRORLEVEL%
set TEST_RESULT=%ERRORLEVEL%
:: Clean up: delete the copied secret file from the workspace
del .env
:: End the step with the TESTS' exit code, not del's, so the build result is correct
exit /b %TEST_RESULT%
```

### L.5 Turning a working Command Prompt command into a Jenkins step

1. Remove any `cd` to your own folders; paths become relative to the workspace.
2. Push your latest changes; Jenkins builds GitHub, not your folder.
3. Add `call npm ci` (and `call npx playwright install`) before the tests.
4. For every git-ignored file the tests need, add a *Secret file* binding and a `copy` line (target path = what the config reads).
5. Put `call` before every `npm` and `npx`.
6. Double every literal `%`.
7. Remove anything interactive (`pause`, `set /p`, wizards, commands that ask `yes/no`).
8. Make the test command the last line, or use `|| exit /b 1` / `exit /b %TEST_RESULT%`.
9. Replace typed passwords with credential bindings (`%APP_USER%`, `%APP_PASS%`).
10. Run **Build Now** and read **Console Output** from the top.

### L.6 "Works in Command Prompt, fails in Jenkins": quick lookup

| Jenkins console shows | Cause (difference from L.1) | Fix |
|---|---|---|
| `Cannot find module '@playwright/test'` (with `npm-cache\_npx\...` in the stack) | No `node_modules` in the workspace; `npx` downloaded a temporary Playwright | `call npm ci` before the tests |
| Only the first `npm`/`npx` line runs, then the step ends | Missing `call` | `call` before each `npm`/`npx` |
| `injected env (0) from .env`, then empty title / page / login fails | Env file missing or copied to the wrong path | Secret file + `copy` to the path in the config's `dotenv.config(...)` |
| `BASE_URL is missing in env/.env.dev` | Same: git-ignored env file not provided | Same |
| `npm ci` error: *can only install with an existing package-lock.json* | `package-lock.json` not pushed | Commit and push it |
| Tests run old code | Changes not pushed | `git push`, check `Commit message:` in the console |
| `set WORKERS=50` though `50%` was typed | `%` rule in batch files | `50%%` |
| Build hangs until the timeout | A prompt or `pause` waiting for input, or headed browser without a desktop | Remove prompts; start Jenkins from your session or run headless |
| `'npm' is not recognized` | Node not on `PATH` for the Windows user running Jenkins, or Jenkins started before Node was installed | Install Node for that user; restart Jenkins |
| Tests passed but build is FAILURE (or the reverse) | The last line's exit code isn't the test result | L.4 |
| Runs headless / 1 worker on Jenkins, headed / 4 workers locally | `CI` is set on Jenkins | `HEADLESS` / `WORKERS` switches (Step 7b) |

### L.7 In a Pipeline (`bat` steps)

In a Jenkinsfile each `bat '...'` is its own small batch file, so:

| Freestyle batch step | Pipeline |
|---|---|
| One step, many lines | One `bat` per command (or a multi-line `bat '''...'''`) |
| `call` needed before `npm`/`npx` | Not needed when each `bat` holds one command; needed inside a multi-line `bat '''...'''` |
| `%%` for a literal `%` | Still `%%` inside `bat` |
| Failure of a middle line doesn't stop the step | Each `bat` that exits non-zero **stops the pipeline** at once |
| Secret file binding in **Environment** | `withCredentials([file(credentialsId: 'paimana-dotenv-dev', variable: 'ENV_FILE')]) { bat 'copy /Y "%ENV_FILE%" .env' }` |

## Appendix M: Selenium Sample (Java + Maven + TestNG)

The same Freestyle job as Part C, but for a **Selenium WebDriver** project written in Java, built with **Maven** and run with **TestNG**. Everything else in this guide (credentials, triggers, e-mail, troubleshooting order) applies unchanged.

### M.1 Sample data for this appendix

| Item | Sample value |
|---|---|
| Job name | `Paimana_Selenium` |
| Repository | `https://github.com/<owner>/Paimana_Selenium.git` |
| Stack | Java 21 (JDK), Maven 3.9, Selenium 4, TestNG 7 |
| Browsers | Chrome, Edge, Firefox installed on the Jenkins PC |
| Jenkins tool names | JDK `JDK21`, Maven `Maven3` |
| Login credential (Appendix J.4) | `paimana-dev-login` → variables `APP_USER`, `APP_PASS` |

### M.2 Playwright vs Selenium on Jenkins

| Topic | Playwright (Part C) | Selenium (this appendix) |
|---|---|---|
| Language / runner | TypeScript or JavaScript, `@playwright/test` | Java, TestNG (or JUnit) |
| Build tool | npm (`package.json`, `package-lock.json`) | Maven (`pom.xml`) |
| Must be installed on the Jenkins PC | Node.js | **JDK** and **Maven** (configured under **Manage Jenkins → Tools**) |
| Install dependencies | `call npm ci` | Automatic: Maven downloads them on `mvn test` into `%USERPROFILE%\.m2\repository` |
| Browsers | Downloaded by `npx playwright install` | Real installed Chrome / Edge / Firefox |
| Browser drivers | Not needed | `chromedriver` etc., downloaded automatically by **Selenium Manager** (Selenium 4.6+) on first use; needs internet once |
| Run command | `call npx playwright test` | `call mvn -B clean test` |
| Settings from the command line | Environment variables (`HEADLESS`, `WORKERS`) | Java system properties (`-Dbrowser=edge -Dheadless=true`) |
| Results file for Jenkins | `playwright-report\index.html` | `target\surefire-reports\TEST-*.xml` (JUnit format) + `emailable-report.html` |
| Post-build actions | Publish HTML reports | **Publish JUnit test result report** + Publish HTML reports + Archive the artifacts (screenshots) |
| Screenshots on failure | Built in (`screenshot: 'only-on-failure'`) | You write it (`BaseTest.tearDown`, M.4) |
| Failed tests make the build | FAILURE | FAILURE, or UNSTABLE (yellow) with `-Dmaven.test.failure.ignore=true` |

### M.3 Project files

**Folder layout**

```text
Paimana_Selenium/
├── pom.xml                         # Maven: dependencies, Java version, how to run tests
├── testng.xml                      # TestNG: which test classes form the suite
├── .gitignore                      # keeps target/ and .env out of Git
└── src/
    └── test/
        └── java/
            └── tests/
                ├── BaseTest.java       # opens and closes the browser for every test
                └── HomePageTest.java   # the actual test
```

**`.gitignore`**

```gitignore
# Maven build output: compiled classes, reports, screenshots (recreated on every run)
target/
# Local secrets
.env
# IDE files
.idea/
*.iml
.classpath
.project
.settings/
```

**`pom.xml`**

Check [Maven Central](https://central.sonatype.com) for the newest versions and update the three version numbers in `<properties>`.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- Root element of every Maven project file -->
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
  <!-- POM format version: always 4.0.0 -->
  <modelVersion>4.0.0</modelVersion>

  <!-- The project's identity: organisation, name, version -->
  <groupId>com.paimana</groupId>
  <artifactId>paimana-selenium</artifactId>
  <version>1.0.0</version>

  <properties>
    <!-- Compile for Java 21 (must match the JDK in Jenkins) -->
    <maven.compiler.release>21</maven.compiler.release>
    <!-- Read and write source files as UTF-8 (avoids garbled ₹ and Hindi text) -->
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <!-- Library versions in one place: update these to the latest -->
    <selenium.version>4.27.0</selenium.version>
    <testng.version>7.10.2</testng.version>
    <surefire.version>3.5.2</surefire.version>
  </properties>

  <dependencies>
    <!-- Selenium WebDriver for Java, including Selenium Manager (downloads browser drivers) -->
    <dependency>
      <groupId>org.seleniumhq.selenium</groupId>
      <artifactId>selenium-java</artifactId>
      <version>${selenium.version}</version>
      <!-- Needed only for tests, not for a shipped application -->
      <scope>test</scope>
    </dependency>
    <!-- TestNG: @Test, @BeforeMethod, assertions, suites -->
    <dependency>
      <groupId>org.testng</groupId>
      <artifactId>testng</artifactId>
      <version>${testng.version}</version>
      <scope>test</scope>
    </dependency>
  </dependencies>

  <build>
    <plugins>
      <!-- Surefire runs the tests during "mvn test" and writes target/surefire-reports -->
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-surefire-plugin</artifactId>
        <version>${surefire.version}</version>
        <configuration>
          <!-- Run the suite defined in testng.xml (instead of guessing test classes) -->
          <suiteXmlFiles>
            <suiteXmlFile>testng.xml</suiteXmlFile>
          </suiteXmlFiles>
        </configuration>
      </plugin>
    </plugins>
  </build>
</project>
```

**`testng.xml`**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- Tells TestNG which format this file uses -->
<!DOCTYPE suite SYSTEM "https://testng.org/testng-1.0.dtd">
<!-- One suite = one run. parallel="none": tests one at a time (each test opens its own browser) -->
<suite name="PAIMANA Suite" parallel="none">
  <!-- A named group of test classes; the name appears in the reports -->
  <test name="Smoke">
    <classes>
      <!-- Package + class name of each test class to run -->
      <class name="tests.HomePageTest"/>
    </classes>
  </test>
</suite>
```

For parallel runs use `parallel="classes" thread-count="2"`: each class then gets its own thread. Don't use `parallel="methods"` with the `BaseTest` below, because methods of one class share the same `driver` field.

### M.4 Test code

**`src/test/java/tests/BaseTest.java`**

```java
// The folder (package) this class lives in: src/test/java/tests
package tests;

// Selenium classes for the browser and its options
import org.openqa.selenium.OutputType;
import org.openqa.selenium.TakesScreenshot;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.chrome.ChromeOptions;
import org.openqa.selenium.edge.EdgeDriver;
import org.openqa.selenium.edge.EdgeOptions;
import org.openqa.selenium.firefox.FirefoxDriver;
import org.openqa.selenium.firefox.FirefoxOptions;
// TestNG: run code before/after each test, and read the test's result
import org.testng.ITestResult;
import org.testng.annotations.AfterMethod;
import org.testng.annotations.BeforeMethod;
// Java helpers for waiting times and file copying
import java.io.File;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardCopyOption;
import java.time.Duration;

// Every test class "extends BaseTest", so it gets a ready browser in "driver"
public class BaseTest {

    // The browser session; "protected" so test classes can use it
    protected WebDriver driver;
    // Address of the site under test
    protected String baseUrl;

    // Runs BEFORE every @Test method: open a browser
    @BeforeMethod
    public void setUp() {
        // Browser from -Dbrowser=... on the mvn command line; "chrome" if not given
        String browser = System.getProperty("browser", "chrome").toLowerCase();
        // Headless from -Dheadless=true/false; visible ("false") if not given
        boolean headless = Boolean.parseBoolean(System.getProperty("headless", "false"));
        // Site URL: -DbaseUrl=... first, then the BASE_URL environment variable, then a default
        baseUrl = System.getProperty("baseUrl",
                System.getenv().getOrDefault("BASE_URL", "https://iigdev.uatnegd.online/"));

        // Start the chosen browser. Selenium Manager finds or downloads the matching driver
        switch (browser) {
            case "edge" -> {
                // Microsoft Edge settings
                EdgeOptions options = new EdgeOptions();
                // Headless: no window; give it a Full HD page size
                if (headless) options.addArguments("--headless=new", "--window-size=1920,1080");
                // Visible: open maximized
                else options.addArguments("--start-maximized");
                // Launch Edge with these settings
                driver = new EdgeDriver(options);
            }
            case "firefox" -> {
                // Firefox settings
                FirefoxOptions options = new FirefoxOptions();
                // Headless: no window
                if (headless) options.addArguments("-headless");
                // Launch Firefox
                driver = new FirefoxDriver(options);
                // Firefox has no maximize flag: maximize after launch (works only when visible)
                if (!headless) driver.manage().window().maximize();
            }
            default -> {
                // Google Chrome settings (used for "chrome" and any unknown value)
                ChromeOptions options = new ChromeOptions();
                // Headless: no window, Full HD page size
                if (headless) options.addArguments("--headless=new", "--window-size=1920,1080");
                // Visible: open maximized
                else options.addArguments("--start-maximized");
                // Launch Chrome
                driver = new ChromeDriver(options);
            }
        }
        // When an element isn't there yet, keep looking for up to 10 seconds before failing
        driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(10));
    }

    // Runs AFTER every @Test method, even if the test failed (alwaysRun = true)
    @AfterMethod(alwaysRun = true)
    public void tearDown(ITestResult result) throws Exception {
        // If the test failed and a browser exists, save a screenshot for Jenkins to archive
        if (result.getStatus() == ITestResult.FAILURE && driver != null) {
            // Take a screenshot as a temporary file
            File shot = ((TakesScreenshot) driver).getScreenshotAs(OutputType.FILE);
            // Target folder target/screenshots (created if missing)
            Path dir = Path.of("target", "screenshots");
            Files.createDirectories(dir);
            // File name = test method name, e.g. hasTitle.png; overwrite an older one
            Files.copy(shot.toPath(), dir.resolve(result.getName() + ".png"),
                    StandardCopyOption.REPLACE_EXISTING);
        }
        // Close the browser and end the driver process (always, so no browsers are left open)
        if (driver != null) driver.quit();
    }
}
```

**`src/test/java/tests/HomePageTest.java`**

```java
// Same package as BaseTest
package tests;

// TestNG assertions and the @Test annotation
import org.testng.Assert;
import org.testng.annotations.Test;

// Inherits setUp() and tearDown() from BaseTest
public class HomePageTest extends BaseTest {

    // One test case; TestNG runs every method marked @Test
    @Test
    public void hasTitle() {
        // Open the site under test (baseUrl comes from BaseTest)
        driver.get(baseUrl);
        // Read the browser tab title
        String title = driver.getTitle();
        // Pass if the title contains "PAIMANA"; otherwise fail with the actual title in the message
        Assert.assertTrue(title.contains("PAIMANA"), "Unexpected title: " + title);
    }

    // Example of reading login details given by Jenkins (Appendix J.4 binding)
    @Test
    public void credentialsAreProvided() {
        // APP_USER / APP_PASS come from the Jenkins "Username and password (separated)" binding,
        // or from variables you set yourself when running locally
        String user = System.getenv("APP_USER");
        String pass = System.getenv("APP_PASS");
        // Fail early with a clear message if Jenkins didn't provide them
        Assert.assertNotNull(user, "APP_USER is not set");
        Assert.assertNotNull(pass, "APP_PASS is not set");
    }
}
```

**Site behind a browser sign-in pop-up (HTTP Basic Auth):** Selenium can't type into that pop-up. For Chrome and Edge, put the credentials in the URL, URL-encoding special characters (`@` → `%40`, `,` → `%2C`):

```java
// Build https://USER:PASSWORD@host/ from the Jenkins-provided variables
String authUrl = baseUrl.replace("https://",
        "https://" + java.net.URLEncoder.encode(System.getenv("BASIC_USER"), "UTF-8")
        + ":" + java.net.URLEncoder.encode(System.getenv("BASIC_PASS"), "UTF-8") + "@");
// Open the page already authenticated
driver.get(authUrl);
```

### M.5 Run locally first (Command Prompt)

```bat
REM Go to the project folder (where pom.xml is)
cd /d D:\Projects\Paimana_Selenium

REM Check Java and Maven are installed and on PATH
java -version
mvn -v

REM Run the suite in Chrome with a visible window.
REM clean = delete old target\ ; test = compile and run the tests
mvn clean test -Dbrowser=chrome -Dheadless=false

REM Same tests in Edge, headless
mvn clean test -Dbrowser=edge -Dheadless=true

REM Give the login details for this run only (set = this window only)
set APP_USER=test_user
set APP_PASS=your_password
mvn clean test
```

In **PowerShell**, put quotes around options that contain dots, or PowerShell splits them: `mvn clean test "-Dmaven.test.failure.ignore=true"`.

Push only when the tests pass locally:

```bat
REM Stage, commit and upload; Jenkins builds what is on GitHub
git add -A
git commit -m "Selenium smoke test"
git push origin master
```

### M.6 One-time Jenkins setup for Java projects

**Where:** **Manage Jenkins → Tools**.

| Section | Field | Sample value | Status | Why |
|---|---|---|---|---|
| JDK installations → Add JDK | Name | `JDK21` | ⚠️ Conditionally mandatory (to pick a JDK in jobs) | Name used in jobs and Jenkinsfiles |
| ↳ | Install automatically | ☐ unticked | ⬜ Optional | Untick to use the JDK already on the PC |
| ↳ | JAVA_HOME | `C:\Program Files\Java\jdk-21` | ⚠️ Conditionally mandatory (when not installing automatically) | Folder that contains `bin\java.exe` |
| Maven installations → Add Maven | Name | `Maven3` | ✅ Mandatory (for *Invoke top-level Maven targets* and `tools {}`) | Name used in jobs |
| ↳ | Install automatically | ✅ ticked, version `3.9.x` | ⬜ Optional | Jenkins downloads Maven itself (needs internet once) |
| ↳ | MAVEN_HOME | `C:\apache-maven-3.9.9` | ⚠️ Conditionally mandatory (when not installing automatically) | Folder that contains `bin\mvn.cmd` |

Click **Save**.

**Plugins** (**Manage Jenkins → Plugins**): **JUnit** (usually preinstalled) for test results; **HTML Publisher** (Step 3) for the TestNG HTML report. The **Maven Integration** plugin is not needed for the steps below.

### M.7 Freestyle job for Selenium

Create it like Part C (**New Item → `Paimana_Selenium` → Freestyle project**). Differences only:

**General**

| Field | Sample value | Status | Why |
|---|---|---|---|
| JDK | `JDK21` | ⬜ Optional (🔶 if several JDKs are installed) | Which Java compiles and runs the tests. Shown only once a JDK exists under **Tools** |
| This project is parameterized → Choice Parameter | Name `BROWSER`, Choices `chrome` / `edge` / `firefox` | ⬜ Optional | Pick the browser per build |
| ↳ Boolean Parameter | Name `HEADLESS`, Default unticked | ⬜ Optional | Visible or headless per build |

**Source Code Management:** same as Step 11, with the Selenium repository URL.

**Environment**

| Field | Sample value | Status | Why |
|---|---|---|---|
| Use secret text(s) or file(s) → Username and password (separated) | `APP_USER` / `APP_PASS`, Credentials `paimana-dev-login` | ⚠️ Conditionally mandatory (tests that log in) | The tests read them with `System.getenv(...)` |
| Terminate a build if it's stuck | Absolute, `30` minutes | ⬜ Optional (recommended) | A hung browser can't block Jenkins forever |

**Build Steps: choose ONE of the two options**

*Option 1: Invoke top-level Maven targets* (**Add build step → Invoke top-level Maven targets**)

| Field | Sample value | Status | Why |
|---|---|---|---|
| Maven Version | `Maven3` | ✅ Mandatory | The installation from M.6. (*Default* only works if `mvn` is on `PATH`) |
| Goals | `-B clean test -Dmaven.test.failure.ignore=true` | ✅ Mandatory | What Maven runs (each part explained in the batch version below) |
| Advanced → POM | `pom.xml` | ⬜ Optional | Only if `pom.xml` isn't in the repository root |
| Advanced → Properties | `browser=${BROWSER}`<br>`headless=${HEADLESS}` | ⬜ Optional | One `name=value` per line; passed as `-Dname=value`. `${...}` reads the build parameters |

*Option 2: Execute Windows batch command* (same as Part C, but with Maven)

```bat
REM -B          : batch mode = no colours and no questions (right for Jenkins logs)
REM clean       : delete the old target\ folder (old reports and screenshots)
REM test        : compile the code and run the TestNG suite from testng.xml
REM -Dbrowser   : browser from the build parameter BROWSER (chrome / edge / firefox)
REM -Dheadless  : true = no window, false = visible window
REM -Dmaven.test.failure.ignore=true : failed tests don't stop Maven; the JUnit
REM               publisher then marks the build UNSTABLE (yellow) instead of FAILURE
REM "call" is required because mvn is mvn.cmd; it's the last line, so it sets the result
call mvn -B clean test -Dbrowser=%BROWSER% -Dheadless=%HEADLESS% -Dmaven.test.failure.ignore=true
```

Without build parameters, write the values directly: `-Dbrowser=chrome -Dheadless=false`. Option 2 needs `mvn` on `PATH` for the Windows user running Jenkins (check with `mvn -v` in Command Prompt).

**Post-build Actions**

| Action → field | Sample value | Status | Why |
|---|---|---|---|
| Publish JUnit test result report → Test report XMLs | `target/surefire-reports/TEST-*.xml` | ✅ Mandatory once added (🔶 practically required) | Pass/fail per test and trend graphs on the job page. Surefire writes TestNG results in JUnit format here |
| ↳ Do not fail the build on empty test results | ✅ ticked | ⬜ Optional | No extra error when compilation failed and no tests ran |
| Archive the artifacts → Files to archive | `target/screenshots/*.png` | ⚠️ Conditionally mandatory once added | Keeps failure screenshots with the build |
| ↳ Advanced → Do not fail build if archiving returns nothing | ✅ ticked | ⬜ Optional | No screenshots when all tests pass |
| Publish HTML reports → HTML directory to archive | `target/surefire-reports` | ⚠️ Conditionally mandatory once added | TestNG's own HTML report |
| ↳ Index page[s] | `emailable-report.html` | ⚠️ Conditionally mandatory once added | One-page summary written by TestNG |
| ↳ Report title | `TestNG Report` | ⬜ Optional | Link name in the job menu |
| E-mail Notification | as Step 16 | ⬜ Optional | — |

**Check after Build Now:** the console ends with

```text
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0     ← TestNG summary from Surefire
[INFO] BUILD SUCCESS                                          ← Maven finished
Recording test results                                        ← JUnit publisher read TEST-*.xml
Finished: SUCCESS
```

The job page then shows **Test Result** and a **Test Result Trend** graph. With failed tests and `-Dmaven.test.failure.ignore=true` you'll see `Tests run: 2, Failures: 1` and `Finished: UNSTABLE`.

### M.8 The same job as a Pipeline (Jenkinsfile)

```groovy
// Declarative Pipeline for the Selenium project
pipeline {
    // Run on any available Jenkins machine
    agent any

    // Use the JDK and Maven installations from Manage Jenkins → Tools (M.6);
    // their bin folders are put on PATH for every step
    tools {
        jdk 'JDK21'
        maven 'Maven3'
    }

    // Inputs shown on "Build with Parameters"
    parameters {
        // First choice is the default
        choice(name: 'BROWSER', choices: ['chrome', 'edge', 'firefox'], description: 'Browser to test')
        // Unticked = visible windows
        booleanParam(name: 'HEADLESS', defaultValue: false, description: 'Run without windows')
    }

    // Job-wide settings
    options {
        // Time on every console line
        timestamps()
        // Abort after 30 minutes
        timeout(time: 30, unit: 'MINUTES')
        // Keep the last 20 builds
        buildDiscarder(logRotator(numToKeepStr: '20'))
    }

    stages {
        stage('Test') {
            steps {
                // Make the portal login available as APP_USER / APP_PASS for this block only
                withCredentials([usernamePassword(credentialsId: 'paimana-dev-login',
                                                  usernameVariable: 'APP_USER',
                                                  passwordVariable: 'APP_PASS')]) {
                    // Run Maven; double quotes so Groovy fills in ${params.*}.
                    // No "call" needed: each bat is its own small batch file
                    bat "mvn -B clean test -Dbrowser=${params.BROWSER} -Dheadless=${params.HEADLESS} -Dmaven.test.failure.ignore=true"
                }
            }
        }
    }

    // After the stage, whether tests passed or not
    post {
        always {
            // Read TestNG results (JUnit format); failed tests make the build UNSTABLE
            junit allowEmptyResults: true, testResults: 'target/surefire-reports/TEST-*.xml'
            // Keep failure screenshots with the build
            archiveArtifacts artifacts: 'target/screenshots/*.png', allowEmptyArchive: true
            // Publish TestNG's one-page HTML summary
            publishHTML(target: [
                reportDir   : 'target/surefire-reports',
                reportFiles : 'emailable-report.html',
                reportName  : 'TestNG Report',
                keepAll     : true,
                allowMissing: true,
            ])
        }
    }
}
```

### M.9 Running every browser: Multi-configuration (Matrix) job

**New Item → `Paimana_Selenium_Matrix` → Multi-configuration project** (Appendix F), with:

| Field | Sample value |
|---|---|
| Configuration Matrix → Add axis → User-defined Axis → Name | `BROWSER` |
| ↳ Values | `chrome edge firefox` |
| Build step → Execute Windows batch command | `call mvn -B clean test -Dbrowser=%BROWSER% -Dheadless=true -Dmaven.test.failure.ignore=true` |
| Post-build → Publish JUnit test result report | `target/surefire-reports/TEST-*.xml` |

Jenkins runs the build once per browser and shows a green/yellow/red grid. Use `-Dheadless=true` here: three visible browsers at once on one desktop get in each other's way.

### M.10 Mandatory checklist: Selenium Freestyle job

| # | Item | Status | Action | Sample value |
|---|---|---|---|---|
| 1 | JDK installed on the PC (and, for several JDKs, defined under **Tools**) | ✅ | Install / Enter | `C:\Program Files\Java\jdk-21` |
| 2 | Maven defined under **Tools** (Option 1) or `mvn` on `PATH` (Option 2) | ✅ | Enter / Tick | `Maven3` |
| 3 | `pom.xml`, `testng.xml` and test classes pushed to Git | ✅ | Commit | M.3, M.4 |
| 4 | Item name + type Freestyle | ✅ | Enter / Select | `Paimana_Selenium` |
| 5 | Repository URL + credential + branch | ⚠️ (Git chosen) | Enter / Select | Step 11 |
| 6 | Build step: Maven Version + Goals, **or** batch command with `call mvn ...` | ✅ | Select + Enter / Paste | `-B clean test` |
| 7 | Login binding `APP_USER` / `APP_PASS` | ⚠️ (tests log in) | Select + Enter | `paimana-dev-login` |
| 8 | Publish JUnit test result report → `target/surefire-reports/TEST-*.xml` | 🔶 | Enter | — |
| 9 | Browsers installed on the Jenkins PC | ✅ | Install | Chrome, Edge, Firefox |
| 10 | Internet the first time (Maven libraries, Selenium Manager drivers) | 🔶 | — | Cached afterwards in `%USERPROFILE%\.m2` and `%USERPROFILE%\.cache\selenium` |

### M.11 Command Prompt vs Jenkins for Maven

Appendix L applies; these points are specific to Maven:

| Topic | Command Prompt | Jenkins batch step |
|---|---|---|
| `mvn` line | `mvn clean test` | `call mvn -B clean test` (`call`: `mvn` is `mvn.cmd`; `-B`: no prompts/colours) |
| Installing dependencies | Automatic on `mvn test` | Same; nothing like `npm ci` is needed |
| `%` in `-D` values | Usually kept | Write `%%` |
| Test failure | You read `BUILD FAILURE` | Exit code ≠ 0 → build FAILURE; with `-Dmaven.test.failure.ignore=true` → UNSTABLE via the JUnit publisher |
| Settings | `-Dbrowser=edge` typed | From parameters: `-Dbrowser=%BROWSER%` (batch) or `${BROWSER}` (Maven *Properties* field) |

### M.12 Selenium on Jenkins: errors and fixes

| Console message | Cause | Fix |
|---|---|---|
| `'mvn' is not recognized` | Maven not on `PATH` for the Jenkins user | Use *Invoke top-level Maven targets* with `Maven3` (M.6), or add Maven's `bin` to `PATH` and restart Jenkins |
| `No compiler is provided in this environment. Perhaps you are running on a JRE rather than a JDK?` | Jenkins uses a JRE, or the wrong Java | Define `JDK21` under **Tools** and select it in the job (or `tools { jdk 'JDK21' }`) |
| `invalid target release: 21` / `release version 21 not supported` | Older JDK than `maven.compiler.release` | Use JDK 21, or lower the release number in `pom.xml` |
| `No tests to run` / `Tests run: 0` | `testng.xml` not found or lists the wrong class | Check `<suiteXmlFile>` path and `<class name="package.Class"/>` |
| `Could not resolve dependencies` / `Could not transfer artifact` | Maven can't download libraries (network, proxy) | Same network checks as Part E.1; proxy goes in `%USERPROFILE%\.m2\settings.xml` → `<proxies>` |
| `Unable to obtain driver for chrome` / `Selenium Manager failed` | First driver download blocked (network) | Retry when online; or download the matching driver and set `-Dwebdriver.chrome.driver=C:\drivers\chromedriver.exe` |
| `SessionNotCreatedException: This version of ChromeDriver only supports Chrome version …` | Old driver cached or forced via `webdriver.chrome.driver` | Remove the forced path; let Selenium Manager pick the right driver; update Selenium |
| `NoSuchElementException` only on Jenkins | Page slower on Jenkins, or headless window size smaller | Explicit waits (`WebDriverWait`); `--window-size=1920,1080` in headless |
| Browser windows never appear / build hangs | Jenkins runs as a Windows service (no desktop) | Start Jenkins from your session (Step 2) or `-Dheadless=true` |
| `There are test failures` + `BUILD FAILURE` | Tests failed and `maven.test.failure.ignore` is off | Expected; add `-Dmaven.test.failure.ignore=true` if you want UNSTABLE instead |
| `None of the test reports contained any result` | Wrong pattern, or tests never ran | `target/surefire-reports/TEST-*.xml`; fix the first error in the console |
| `APP_USER is not set` | Credential binding missing or variable names differ | Environment → Username and password (separated) with exactly `APP_USER` / `APP_PASS` |
| Many leftover `chrome.exe` / `chromedriver.exe` processes | `driver.quit()` not called after a crash | Keep `quit()` in `@AfterMethod(alwaysRun = true)`; end them in Task Manager |

## Appendix N: Execute Windows batch command, Playwright vs Selenium

Both projects use the same Jenkins build step, **Add build step → Execute Windows batch command**, but the setup before it, the commands inside it and what happens when it runs are different. This appendix puts them side by side.

### N.1 Execute Windows batch command for Playwright

**Setup (before the build step can work)**

| # | What | Where | Status |
|---|---|---|---|
| 1 | Node.js installed (`node -v`) | Jenkins PC | ✅ Mandatory |
| 2 | `package.json` + `package-lock.json` + `playwright.config.ts` + `tests\*.spec.ts` pushed | GitHub | ✅ Mandatory |
| 3 | Secret file credential with the project's `.env` | Manage Jenkins → Credentials (Appendix J.7) | ⚠️ If the config reads `.env` |
| 4 | Job → Environment → Use secret text(s) or file(s) → Secret file, Variable `ENV_FILE` | Job configuration | ⚠️ Same condition |
| 5 | Post-build → Publish HTML reports → `playwright-report` / `index.html` | Job configuration | 🔶 Practically required |

**Code (paste into the Command box)**

```bat
REM ===== Playwright: Execute Windows batch command =====

REM 1. Put the git-ignored .env in the workspace root, where playwright.config.ts reads it.
REM    %ENV_FILE% = temporary path of the Jenkins secret file (shown as **** in the log).
REM    /Y = overwrite without asking. "|| exit /b 1" = stop the build if the copy fails
copy /Y "%ENV_FILE%" .env || exit /b 1

REM 2. Install the exact npm packages from package-lock.json into node_modules
REM    ("call" is required: npm is npm.cmd, and without call the step ends here)
call npm ci || exit /b 1

REM 3. Download the browser builds that match this Playwright version
REM    (Playwright uses its own Chromium/Firefox/WebKit; fast when already cached)
call npx playwright install || exit /b 1

REM 4. Run the tests: "chromium" project from the config, visible windows.
REM    Last line: exit code 0 = all passed = SUCCESS, anything else = FAILURE
call npx playwright test --project=chromium --headed
```

**Flow (what happens when you click Build Now)**

```text
Build Now
  │
  ├─ 1. Checkout ............ git fetch + checkout into C:\Users\shiva\.jenkins\workspace\<job>
  │                           (no node_modules, no .env: both are git-ignored)
  ├─ 2. Bindings ............ Jenkins writes the secret file to a temp path → %ENV_FILE%
  ├─ 3. Batch step
  │     ├─ copy .env ........ "1 file(s) copied."
  │     ├─ npm ci ........... "added N packages"            → node_modules\ created
  │     ├─ playwright install  (quiet if browsers are cached)
  │     └─ playwright test .. "injected env (N) from .env"   → config loaded the variables
  │                           "Running X tests using Y workers"
  │                           "X passed"                     → writes playwright-report\
  ├─ 4. Result .............. exit code of the last line → SUCCESS / FAILURE
  └─ 5. Post-build .......... Publish HTML reports → "Playwright Report" link
```

### N.2 Execute Windows batch command for Selenium

**Setup (before the build step can work)**

| # | What | Where | Status |
|---|---|---|---|
| 1 | JDK installed (`java -version`), and Maven on `PATH` (`mvn -v`) for the user running Jenkins | Jenkins PC | ✅ Mandatory |
| 2 | Real browsers installed: Chrome / Edge / Firefox | Jenkins PC | ✅ Mandatory |
| 3 | `pom.xml` + `testng.xml` + `src\test\java\...` pushed | GitHub | ✅ Mandatory |
| 4 | Username and password binding → `APP_USER` / `APP_PASS` | Job → Environment (Appendix J.4) | ⚠️ If tests log in |
| 5 | Parameters `BROWSER` (Choice) and `HEADLESS` (Boolean) | Job → General → This project is parameterized | ⬜ Optional (else write the values in the command) |
| 6 | Post-build → Publish JUnit test result report → `target/surefire-reports/TEST-*.xml` | Job configuration | 🔶 Practically required |
| 7 | Post-build → Archive the artifacts → `target/screenshots/*.png` | Job configuration | ⬜ Optional (recommended) |

**Code (paste into the Command box)**

```bat
REM ===== Selenium (Java + Maven + TestNG): Execute Windows batch command =====

REM 1. Show which Java and Maven this build uses (helps when the build fails on versions)
java -version
call mvn -v || exit /b 1

REM 2. Build and run the tests in one command (Maven downloads libraries itself; no "npm ci" step):
REM    call     : required because mvn is mvn.cmd
REM    -B       : batch mode, no colours or questions
REM    clean    : delete the old target\ folder (old reports, screenshots)
REM    test     : compile the Java code and run the suite from testng.xml
REM    -Dbrowser=%BROWSER%   : browser from the build parameter (chrome / edge / firefox)
REM    -Dheadless=%HEADLESS% : true = no window, false = visible window
REM    -Dmaven.test.failure.ignore=true : failed tests don't fail Maven; the JUnit
REM               publisher then marks the build UNSTABLE (yellow) instead of FAILURE
REM    Last line: its exit code decides the build result
call mvn -B clean test -Dbrowser=%BROWSER% -Dheadless=%HEADLESS% -Dmaven.test.failure.ignore=true
```

Without build parameters, write the values directly: `-Dbrowser=chrome -Dheadless=false`.

**Flow (what happens when you click Build Now)**

```text
Build Now
  │
  ├─ 1. Checkout ............ git fetch + checkout into C:\Users\shiva\.jenkins\workspace\<job>
  │                           (no target\ folder: it's git-ignored)
  ├─ 2. Bindings ............ APP_USER / APP_PASS set as masked environment variables
  ├─ 3. Batch step
  │     ├─ java / mvn -v .... prints versions
  │     └─ mvn clean test
  │         ├─ downloads Selenium, TestNG into %USERPROFILE%\.m2 (first time only)
  │         ├─ compiles src\test\java → target\test-classes
  │         ├─ Surefire runs testng.xml
  │         │    └─ each @Test: BaseTest.setUp → Selenium Manager finds the driver
  │         │       (downloads chromedriver/msedgedriver/geckodriver the first time)
  │         │       → opens the real browser → test → screenshot if failed → quit
  │         └─ "Tests run: X, Failures: F" → writes target\surefire-reports\
  ├─ 4. Result .............. Maven exit code → SUCCESS (or FAILURE if compilation failed)
  └─ 5. Post-build .......... JUnit publisher reads TEST-*.xml → failed tests = UNSTABLE
                              Archive screenshots, publish emailable-report.html
```

### N.3 Side by side

| Topic | Playwright | Selenium |
|---|---|---|
| Runtime needed on the Jenkins PC | Node.js | JDK + Maven |
| Browsers used | Playwright's own builds (`npx playwright install`) | The installed Chrome / Edge / Firefox |
| Browser drivers | None | Downloaded automatically by Selenium Manager |
| Install dependencies | Separate line: `call npm ci` | Inside `mvn test` (no separate line) |
| Files Jenkins must provide | `.env` (secret file copy) | Usually none: login via environment variables |
| Where settings come from | `.env` file and environment variables (`HEADLESS`, `WORKERS`) | `-D` system properties (`-Dbrowser`, `-Dheadless`) and environment variables |
| Run command | `call npx playwright test --project=chromium --headed` | `call mvn -B clean test -Dbrowser=chrome -Dheadless=false` |
| Choose browser | `--project=chromium` / `chrome` / `edge` / `firefox` / `webkit` (from the config) | `-Dbrowser=chrome` / `edge` / `firefox` (read in `BaseTest`) |
| Visible / hidden | `--headed`, or `HEADLESS=false/true` | `-Dheadless=false/true` |
| Number of `call` lines | 3 (`npm ci`, `playwright install`, `playwright test`) | 1–2 (`mvn -v`, `mvn test`) |
| Output folder | `playwright-report\`, `test-results\` | `target\surefire-reports\`, `target\screenshots\` |
| Failed tests → build | FAILURE (red) | UNSTABLE (yellow) with `-Dmaven.test.failure.ignore=true`, else FAILURE |
| Main post-build action | Publish HTML reports (`playwright-report`, `index.html`) | Publish JUnit test result report (`target/surefire-reports/TEST-*.xml`) |
| Typical first error on Jenkins | `Cannot find module '@playwright/test'` (missing `npm ci`) | `'mvn' is not recognized` (Maven not on `PATH`) |
| Cache folders (reused between builds) | `%LOCALAPPDATA%\ms-playwright`, npm cache | `%USERPROFILE%\.m2\repository`, `%USERPROFILE%\.cache\selenium` |
| Full details | Part C, Appendix L | Appendix M |

### N.4 Rules that are the same for both

| Rule | Why |
|---|---|
| `call` before `npm`, `npx` and `mvn` | They are `.cmd` files; without `call` the step ends after the first one |
| No `cd` to your own folders | Jenkins already starts in the job's workspace |
| `%%` for a literal `%` | Batch-file rule |
| Test command on the last line (or `exit /b %RESULT%`) | The last line's exit code is the build result |
| `\|\| exit /b 1` after setup lines | Stops at the first broken setup line |
| No prompts, no `pause` | Nobody can answer; the build would hang |
| Secrets only through credential bindings | Masked as `****`; never typed into the command |
| Push before **Build Now** | Jenkins builds GitHub, not your local folder |

---

*End of guide.*
