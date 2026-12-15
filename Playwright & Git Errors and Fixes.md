# Playwright & Git: Errors and Fixes

Quick lookup: find the error message, read the cause, run the fix. All commands are for Windows Command Prompt and must be run **inside the project folder** (for example `D:\Projects\paimana`) unless stated otherwise.

Last updated: 7 December 2026

## Table of contents

1. [npm and Node.js](#1-npm-and-nodejs)
2. [Installing browsers](#2-installing-browsers)
3. [package.json](#3-packagejson)
4. [playwright.config.ts and environment files](#4-playwrightconfigts-and-environment-files)
5. [Maximize and window size](#5-maximize-and-window-size)
6. [Running tests](#6-running-tests)
7. [Recording with codegen](#7-recording-with-codegen)
8. [Windows and files](#8-windows-and-files)
9. [Git and GitHub](#9-git-and-github)

---

## 1. npm and Node.js

| Error | Cause | Fix |
| --- | --- | --- |
| `npm error enoent Could not read package.json` | Command run in a folder with no project (e.g. `D:\Projects`) | `cd` into the project folder |
| `'node' is not recognized` | Node.js not installed or not on PATH | `winget install OpenJS.NodeJS.LTS`, then close and reopen Command Prompt |
| `'playwright' is not recognized` / `npx` downloads a fresh copy | Packages not installed in this project | `npm install` (or `npm ci`) |
| `Requiring @playwright/test second time` | Two copies of Playwright loaded (run from a parent folder, or a stray install in the user folder) | Run from inside the project; delete `%USERPROFILE%\node_modules` if it exists |
| `Playwright Test did not expect test() to be called here` | Run from a parent folder, so tests from several projects loaded | `cd` into one project folder |
| `npm outdated` shows a row for `@playwright/test` | A newer version exists | `npm i -D @playwright/test@latest`, then `npx playwright install` |

## 2. Installing browsers

| Error | Cause | Fix |
| --- | --- | --- |
| `Executable doesn't exist at ...ms-playwright\...` | Browsers for this Playwright version not downloaded (common after an upgrade) | `npx playwright install` |
| `"chrome" is already installed on the system!` | Google Chrome is already on Windows | Nothing to do: Playwright uses it. To replace it with the latest: close Chrome, `npx playwright install --force chrome` |
| `npx playwright install chrome msedge` installs nothing for Edge | The command stops at the Chrome warning | Install Edge separately: `npx playwright install msedge` |
| Download fails or times out | Office proxy | `set HTTPS_PROXY=http://proxy-host:port`, then `npx playwright install` |
| Missing system libraries (Linux only) | OS dependencies not installed | `npx playwright install --with-deps` |

## 3. package.json

| Error | Cause | Fix |
| --- | --- | --- |
| `Error: Invalid package config ...\package.json` (`ERR_INVALID_PACKAGE_CONFIG`) | Broken JSON, usually a missing comma after the `"scripts": { ... }` block | Add the comma. Check with: `node -e "JSON.parse(require('fs').readFileSync('package.json','utf8'))"` (no output = valid) |
| Same error after pasting scripts | Two `"scripts"` blocks, a comma before `}`, or `//` comments | Keep one block, remove the trailing comma and comments (JSON allows no comments) |
| `__dirname is not defined` | `"type": "module"` in `package.json` | Use `"type": "commonjs"` |
| An argument after `npm run ...` is ignored | npm swallowed it | Put `--` before it: `npm run test:dev:chrome -- example.spec.ts` |

## 4. playwright.config.ts and environment files

| Error | Cause | Fix |
| --- | --- | --- |
| `Project(s) "chrome" not found. Available projects: "chromium", "firefox", "webkit"` | The default config is still in place (new config not saved) | Paste the new config, **Ctrl+S**; check with `findstr /n "msedge" playwright.config.ts` |
| `BASE_URL is missing in env/.env.dev` | Env file empty, wrong name, or wrong folder | Add `BASE_URL=https://...` to `env\.env.dev`; check with `type env\.env.dev` |
| `injected env (0)` in every line, and the first line too | Env file is empty or not found | Check the file name and that `ENV` matches (`ENV=dev` → `env\.env.dev`) |
| `injected env (0)` only in the worker lines | Normal: workers already received the variables from the main process | Nothing to do |
| Login uses your Windows user name | Windows already has a `USERNAME` variable; dotenv does not overwrite it | Rename to `APP_USER` / `APP_PASS` in the env file and the tests |
| `page.goto('/login')` fails with `Cannot navigate to invalid URL` | `baseURL` not set | Set `use: { baseURL: process.env.BASE_URL }` and fill `BASE_URL` |
| `net::ERR_CERT_AUTHORITY_INVALID` / `SSL` errors on dev or UAT | Self-signed certificate | `use: { ignoreHTTPSErrors: true }` (not on prod) |
| Browser sign-in pop-up blocks the tests | HTTP Basic Auth | `use: { httpCredentials: { username: process.env.BASIC_USER!, password: process.env.BASIC_PASS! } }` |

## 5. Maximize and window size

| Error | Cause | Fix |
| --- | --- | --- |
| `"deviceScaleFactor" option is not supported with null "viewport"` | `viewport: null` combined with `...devices['Desktop Chrome']` or `['Desktop Edge']` | For maximized projects use `{ browserName: 'chromium', channel: 'chrome', viewport: null, deviceScaleFactor: undefined, launchOptions: { args: ['--start-maximized'] } }` without a device preset |
| Chrome/Edge window not maximized | `viewport: null` missing, or set globally and overridden by a device preset | Put `viewport: null` + `--start-maximized` in each Chromium project |
| Chrome/Edge not maximized in a headless/CI run | `--start-maximized` only works headed | Use a fixed viewport on CI |
| Firefox or WebKit not maximized | They have no maximize option | Set a viewport that fits the screen (next row) |
| Firefox or WebKit window runs off the screen | The viewport is the page area only; the window adds ~150 px of bars and opens ~45 px from the left | `viewport: { width: availWidth - 70, height: availHeight - 170 }`. For 1920×1080 at 100%: `{ width: 1850, height: 860 }` |

Find your usable screen size: Chrome → **F12** → **Console** → `` `${screen.availWidth} x ${screen.availHeight}` ``.

| Windows scaling | Typical result | Firefox/WebKit viewport |
| --- | --- | --- |
| 100% | `1920 x 1032` | `{ width: 1850, height: 860 }` |
| 125% | `1536 x 816` | `{ width: 1466, height: 646 }` |
| 150% | `1280 x 672` | `{ width: 1210, height: 502 }` |

## 6. Running tests

| Error | Cause | Fix |
| --- | --- | --- |
| `Test timeout of 30000ms exceeded` (mostly Firefox/WebKit) | Too many headed browsers at once, or a slow browser start | Lower workers (`workers: 4` or `--workers=2`); give slow projects `timeout: 60_000`; run Firefox/WebKit with `headless: true` |
| `expect(locator).toBeVisible() failed ... element(s) not found` | The element isn't there yet, the page is slow, or the locator is wrong | Check the screenshot/video in `test-results\`; fix the locator with codegen's **Pick locator**; raise the timeout only if the page is genuinely slow: `toBeVisible({ timeout: 10_000 })` |
| `strict mode violation: ... resolved to N elements` | The locator matches several elements | Make it more specific (`getByRole` with `name`), or use `.first()`, `.nth(i)`, `.filter({ hasText })` |
| `No tests found` | Wrong folder, wrong `testDir`, or file not named `*.spec.ts` | `cd` to the project; check `testDir`; rename the file |
| `Error: test.only found` on CI | `test.only` committed, and `forbidOnly` is on | Remove `.only` |
| Test passes alone, fails with others | Tests share data or the same user | Unique data per test; or `test.describe.configure({ mode: 'serial' })` for that file; or `--workers=1` |
| Test passes only on retry (flaky) | Wrong waits, weak locators, slow server | Use web-first assertions and `waitForResponse`; no `waitForTimeout`; reproduce with `--repeat-each=20` |
| PC very slow during a run | Default workers = half the CPU cores, each with a visible browser | `workers: 4` in the config, or `--workers=2` |
| Dialog (alert/confirm) clicked Cancel automatically | No dialog handler | Register `page.once('dialog', d => d.accept())` **before** the click |
| New tab not found | Waited after the click | `const p = context.waitForEvent('page')` **before** the click, then `await p` |

## 7. Recording with codegen

| Error | Cause | Fix |
| --- | --- | --- |
| Browser sign-in pop-up blocks recording | HTTP Basic Auth (not a JavaScript pop-up) | Credentials in the URL: `npx playwright codegen "https://USER:PASSWORD@host/path"` |
| `Invalid URL`, or the wrong host opens | Special characters in the password, especially `@` | URL-encode them: `@`→`%40`, `,`→`%2C`, `:`→`%3A`, `#`→`%23`, `/`→`%2F`, `%`→`%25`, space→`%20`. Encode any password: `node -e "console.log(encodeURIComponent(process.argv[1]))" "PASSWORD"` |
| URL broken inside a `.bat` file | `%` read as a batch variable | Double each `%` (`%%40`) |
| Special characters cut the command | URL not quoted | Keep the URL in double quotes |
| "Your connection is not private" | Self-signed certificate | `--ignore-https-errors` |
| Each recording starts at the login page | Session not saved | `--save-storage=playwright\.auth\user.json` once, then `--load-storage=...` |
| Window too small | Codegen has no maximize flag | `--viewport-size="1920,1080"` |
| Long CSS locators like `div:nth-child(3) > span` | No accessible name or test id on the element | **Pick locator** on a nearby label/button, or ask developers for a `data-testid` |
| Recorded test fails at once on replay | It acts before the page or data has loaded | Add an assertion that the page has loaded before the next action |

## 8. Windows and files

| Error | Cause | Fix |
| --- | --- | --- |
| `.gitignore` (or other dot-file) not visible | Hidden in Explorer | **View > Show > Hidden items**, or `dir /a` |
| Edited file has no effect | Not saved, or saved as `name.ts.txt` / `config.txt` | Save with **Ctrl+S**; in Notepad's Save dialog choose **All files**; check with `dir` |
| Downloaded file named `playwright.config (1).ts` | A file with that name already existed in Downloads | Use the exact name in `copy`, or rename it |
| `running scripts is disabled on this system` | PowerShell execution policy | Use Command Prompt, or once in PowerShell: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` |
| `::` comments print errors in PowerShell | `::` is a Command Prompt comment only | Use `#` for comments in PowerShell |

## 9. Git and GitHub

| Error | Cause | Fix |
| --- | --- | --- |
| `Failed to connect to github.com port 443` (HTTPS URL) | Network blocks HTTPS Git to GitHub | Switch to SSH: `git remote set-url origin git@github.com:USER/REPO.git` |
| `Connection reset by ... port 22` / `kex_exchange_identification: read: Connection reset` / timed out on port 22 | Network blocks SSH port 22 | Add to `%USERPROFILE%\.ssh\config`: `Host github.com` / `Hostname ssh.github.com` / `Port 443` / `User git` |
| Still port 22 errors after adding the config | File saved as `config.txt` | Rename to `config` (no extension) |
| `Permission denied (publickey)` | No SSH key, or not added to (this) GitHub account | Create: `ssh-keygen -t ed25519 -C "email"`; copy: `type %USERPROFILE%\.ssh\id_ed25519.pub \| clip`; add on GitHub: **Settings > SSH and GPG keys** |
| `Are you sure you want to continue connecting (yes/no)?` | First connection to this host | Type `yes` |
| `ssh -T git@github.com` exits with code 1 but says `Hi USERNAME!` | Normal: GitHub gives no shell | Nothing to do: it works |
| GitHub shows the key as "Never used" | No successful connection yet | Run `ssh -T git@github.com` |
| `Repository not found` | Wrong URL, wrong account, or repo not created | Create the repo on GitHub; check `git remote -v` |
| `! [rejected] ... (fetch first)` | GitHub has commits you don't have | `git pull --rebase origin master`, then `git push` |
| `src refspec master does not match any` | Nothing committed yet, or the branch is `main` | Commit first; check with `git branch`; push `main` if that's the name |
| `fatal: not a git repository` | Outside the project, or `git init` not done | `cd` into the project, or `git init` |
| `remote origin already exists` | Remote added before | `git remote set-url origin git@github.com:USER/REPO.git` |
| Commits show the wrong name/e-mail (office vs personal) | Global identity used | Per repo: `git config user.name "Name"` and `git config user.email "email"` |
| Env file or password appears in `git status` | Not in `.gitignore` | Add `env/.env.*` and `playwright/.auth` to `.gitignore`; if already committed: `git rm --cached <file>` and **change the password** |
| `is not a git command` / `unknown option` | Typo | Check the spelling |
