# AI at CareCode: Development with Claude

This page tells you how to use Claude Code to develop HMIS. It covers the daily work: from an issue to a merged pull request (PR). Read the [Introduction](AI-at-CareCode-Introduction) page first. Read the [Security, Privacy and Confidentiality](AI-at-CareCode-Security-Privacy-and-Confidentiality) page before you start real work.

## Contents

1. [The main idea](#the-main-idea)
2. [Set up your computer](#set-up-your-computer)
3. [Start a session](#start-a-session)
4. [How to ask Claude](#how-to-ask-claude)
5. [The development flow, step by step](#the-development-flow-step-by-step)
6. [Skills you use every day](#skills-you-use-every-day)
7. [Agents: helpers for one task](#agents-helpers-for-one-task)
8. [Testing with Claude](#testing-with-claude)
9. [Reviews and the merge gate](#reviews-and-the-merge-gate)
10. [Hotfixes to a hospital](#hotfixes-to-a-hospital)
11. [Documents, wiki pages and videos](#documents-wiki-pages-and-videos)
12. [Check what Claude gives you](#check-what-claude-gives-you)
13. [Common mistakes](#common-mistakes)
14. [When Claude makes a mistake: improve the rules](#when-claude-makes-a-mistake-improve-the-rules)
15. [A demonstration you can repeat](#a-demonstration-you-can-repeat)
16. [Quick reference](#quick-reference)

## The main idea

- You are the developer. Claude is your assistant.
- Claude does the slow work: it reads code, finds the cause, writes the change, compiles, tests and writes the PR.
- You give the task, you answer the questions, and you check the result.
- The project files teach Claude our rules. You do not repeat the rules in each request.
- A change goes to `development` only after review and test. A person decides what goes to a hospital.

## Set up your computer

You need these on your computer:

| Item | Why |
|------|-----|
| Claude Code (terminal, VS Code or the desktop app) | The AI assistant |
| Git and the GitHub CLI (`gh`) | Branches, commits, PRs and issues |
| JDK 11 and Maven | Compile and package HMIS |
| Payara 5 | Run HMIS on your computer |
| MySQL with a local test database | Test data. Never a production database |
| The HMIS repository and the wiki repository | Code and documents |

Steps:

1. Clone the HMIS repository from `https://github.com/hmislk/hmis`.
2. Clone the wiki next to it: `https://github.com/hmislk/hmis.wiki`.
3. Open a terminal in the HMIS folder.
4. Type `claude` to start Claude Code.
5. Log in with your CareCode account when Claude Code asks.
6. Log in to GitHub with `gh auth login`.

Claude Code reads the setup from the repository. You get the same rules, skills, agents and hooks as all other developers. You do not copy them by hand.

Keep your local test database and your Payara settings on your computer only. Never put a password, a host name or an IP address in a project file. See the [security page](AI-at-CareCode-Security-Privacy-and-Confidentiality).

## Start a session

1. Open a terminal in the HMIS folder.
2. Type `claude`.
3. Claude reads `CLAUDE.md` and your memory notes.
4. Type your request in plain words.

Useful commands in a session:

| Command | What it does |
|---------|--------------|
| `/` | Shows the list of commands and skills |
| `/start-issue 12345` | Starts a skill by its name |
| `/clear` | Starts a new conversation in the same window |
| `/compact` | Makes the conversation shorter when it gets long |
| `Esc` | Stops Claude at once |
| `Shift+Tab` | Changes the mode, for example to Plan Mode |
| `! <command>` | Runs a command yourself, for example `! gh auth login` |

**Plan Mode.** In Plan Mode Claude reads and plans, but it does not change files. Use it for a large or unclear task. Read the plan, correct it, then let Claude do the work.

**Permissions.** Claude asks before an action that the settings do not allow. Read the request before you click "Yes". If you are not sure, click "No" and ask Claude why it needs the action.

## How to ask Claude

A good request saves time. Give Claude the same facts that you give a new team member.

Include:

- **The goal.** What must be different when the work is done?
- **The place.** The issue number, the page, the menu path or the file name.
- **The evidence.** The error message, a screenshot or the steps to repeat the problem.
- **The limits.** What must not change. For example: "Do not change the bill print."
- **The end point.** For example: "Stop after the plan" or "Open a PR".

Examples:

| Weak request | Good request |
|--------------|--------------|
| "Fix the pharmacy bug." | "Do issue #12345. The retail sale page shows a wrong total when a discount is given. Open a PR to development." |
| "Make the report faster." | "The Daily Stock Value report takes 2 minutes for one month. Find the slow query and propose a fix. Stop after the plan." |
| "Add a button." | "On the OPD bill search page, add a Reprint button for cancelled bills. Use the UI guidelines. Show me the plan first." |

More tips:

- Ask one task at a time. Start a new session for a new, unrelated task.
- Ask Claude to explain before it changes. For example: "Explain how a pharmacy GRN updates the stock. Do not change anything."
- When Claude asks a question, answer it. Claude asks only when a person must decide.
- If the result is wrong, say what is wrong. Do not just say "try again".

## The development flow, step by step

This is the normal flow for an issue. The `dev-issue` skill does all of it for you. You can also do each step yourself.

### 1. Read the issue

Ask Claude to read the issue and explain it:

> Read issue #12345 and tell me what the user wants. Find the related code.

Claude uses `gh issue view` and searches the code. It gives a short summary and the files that are related.

### 2. Start the branch

> /start-issue 12345

The skill does these steps:

1. Makes a new branch from `origin/development`.
2. Sets `persistence.xml` to your local database connection.
3. Assigns the issue to you.
4. Sets the issue status on the project board.

Rule: a branch always starts from `origin/development`. A PR always targets `development`, never `master`.

### 3. Find the cause

Claude reads the code, the database structure and the logs. For a bug, it finds the cause first. It does not guess a fix.

Ask for the evidence:

> Show me the line that causes the problem and explain why.

### 4. Agree the plan

For a small fix, Claude tells you the plan in a few lines. For a larger change, use Plan Mode.

Claude stops and asks you when the change touches:

- money (bills, payments, prices, stock value),
- clinical meaning,
- a workflow, a page design or a business process,
- production.

Claude decides small technical choices by itself and tells you what it chose.

### 5. Write the code

Claude writes the change and follows the project rules. Examples of rules that Claude follows:

- JPQL first. Native SQL only when JPQL is too slow.
- Save a new record with `create()`, not `edit()`.
- Use `TemporalType.TIMESTAMP` for date-time ranges.
- Do not "fix" spelling in column names. Some spelling mistakes are real database column names.
- Do not change a bean scope.
- A new table or column comes with its migration in the same PR.
- A changed page is also brought to the UI guidelines, in a separate commit.

You do not need to remember all the rules. Claude reads them from `CLAUDE.md` and `developer_docs`. But you must know that they exist, so that you can check the result.

### 6. Compile and deploy locally

Claude compiles with Maven and deploys to your local Payara. A change to an `.xhtml` page only does not need a compile.

### 7. Test in the application

Claude opens HMIS in a browser with Playwright. It logs in, selects the department and clicks through the menus, like a user. It never opens an inner page by its URL.

Claude then checks the database with a read-only query. It gives you a PASS or FAIL table with screenshots.

### 8. Commit and push

Claude commits with a clear message that includes `Closes #12345`. It adds only the files of the change. It never uses `git add .`.

After the push, Claude sets `persistence.xml` back to your local settings. This file is never part of the commit.

### 9. Open the PR

Claude checks that no other PR exists for the issue. Then it opens the PR to `development`. The PR text has:

- what changed and why,
- how it was tested,
- a **Production steps** section: configuration changes, migrations or other steps after deploy, or "none".

Before any text goes to GitHub, Claude checks it for hospital data. The repository is public.

### 10. Answer the review comments

CodeRabbit reviews each PR automatically. Ask Claude:

> /review-pr 26700

Claude reads each comment and checks it against the code. It fixes the valid comments. It replies to and closes the comments that are not correct, or that change the design.

## Skills you use every day

| You want to | Type |
|-------------|------|
| Start work on an issue | `/start-issue 12345` |
| Do an issue from start to PR | `/dev-issue 12345` |
| Test a change in the browser | `/playwright-e2e` |
| Answer CodeRabbit comments on a PR | `/review-pr 26700` |
| Review a PR and fix the problems | `/review-and-fix 26700` |
| Check if a PR is ready to merge | `/merge-gate 26700` |
| Send a fix to a hospital production branch | `/hotfix-deploy` |
| Clean up merged branches | `/cleanup-branches` |
| Make a training video | `/demo-video` |

Claude also uses guide skills by itself when the task needs them. For example: `ui-guidelines` for pages, `jsf-ajax` for AJAX updates, `dto-implementation` for reports, `pharmacy-dev` for pharmacy work and `app-configuration` for configuration options.

## Agents: helpers for one task

A session can give part of the work to an agent. The agent does the task and gives back a short report. Agents can run at the same time.

| Agent | Use it to |
|-------|-----------|
| `hmis-worker` | Make a code change and open the PR |
| `java-backend-developer` | Change Java code: entities, facades, controllers |
| `jsf-frontend-dev` | Change XHTML pages |
| `hmis-qa-verifier` | Test in the application and give PASS or FAIL |
| `hmis-rules-reviewer` | Check a PR against the project rules |
| `hmis-security-reviewer` | Check a PR that touches logins, privileges or APIs |
| `hmis-ux-reviewer` | Check a page change against the UI guidelines |
| `hmis-db-specialist` | Find a slow query or check data. Read-only |
| `hmis-domain-architect` | Give design advice on billing and finance. Read-only |
| `hmis-public-guard` | Check text before it goes to GitHub |
| `hmis-docs-writer` | Write a wiki page for users |

You can ask for an agent by name:

> Use the hmis-rules-reviewer agent to check PR 26700.

## Testing with Claude

- Test on your local computer with a local test database. Never test on production.
- Claude logs in with a shared local test user. It never changes your own login.
- Claude starts from the application home page and uses the menus.
- Agree the pass and fail criteria before the code. Each criterion says what to measure: a screen, a query or a number.
- One failed criterion fails the test.
- Ask for evidence: screenshots and the query results.
- A green compile is not a test. Ask Claude to show the change working in the application.

## Reviews and the merge gate

A PR is merged into `development` only when all of these are true:

1. A different team member reviewed the code and posted `REV OK` for the last commit.
2. The CI build is green.
3. CodeRabbit reviewed the last commit.
4. All review comments are answered and closed.
5. The application test passed, when the change needs one.

`/merge-gate 26700` checks all of this and writes the result on the PR.

Claude never merges into `master` or into a hospital branch (`*-production`, `*-staging`). A merge there deploys to the hospital. A person decides that.

## Hotfixes to a hospital

Sometimes a hospital needs a fix before the next release.

1. The fix goes to `development` first, through the normal flow.
2. Use `/hotfix-deploy` to copy the fix to the hospital branch, for example `<hospital>-production`.
3. The skill makes a branch that ends in `-hotfix` and opens a PR. It never merges.
4. Claude compares each changed method with `development`. Then it clicks the changed action once in the application.
5. A person reviews and merges the hotfix PR at an agreed time.

## Documents, wiki pages and videos

Claude also writes documents:

- **Wiki pages for users** go to the `hmis.wiki` repository. Claude copies menu paths and labels from the page code. It does not guess them.
- **Developer documents** go to `developer_docs` in the HMIS repository.
- **Training videos** with voice are made with `/demo-video`.

All text that people read uses Simplified Technical English: short sentences, active voice and simple words.

## Check what Claude gives you

You are responsible for the result. Before you accept a change, check:

- [ ] Does the change do what the issue asks, and nothing more?
- [ ] Did Claude find the cause, or did it only hide the symptom?
- [ ] Is there test evidence from the running application?
- [ ] Are only the right files in the commit?
- [ ] Is there no hospital data, password or host name in the code, the PR or the comments?
- [ ] Are money, clinical and workflow decisions made by a person?
- [ ] Is a migration included if the database changed?

Ask Claude to say what it read, what it ran and what it only assumed.

## Common mistakes

| Mistake | Do this |
|---------|---------|
| A long request with many unrelated tasks | One task per request. Use a new session for a new task |
| "Yes" to every permission request | Read the request first |
| Accept a fix without a test | Ask for the browser test and the evidence |
| Paste a password or a production record into the chat | Never. Use the credential tools and test data |
| Ask Claude to skip a hook or a rule | Never. Ask a senior developer if a rule blocks real work |
| Let the conversation get very long | Use `/compact`, or start a new session with a short handover |
| Work on two tasks in one folder at the same time | One task per folder. Use a second clone for a second task |

## When Claude makes a mistake: improve the rules

When Claude makes a mistake that a rule can prevent:

1. Fix the mistake.
2. Ask Claude: "What rule would prevent this?"
3. Add a short rule to `CLAUDE.md`, a document or a skill.
4. Open a PR for the rule change.

Then the mistake does not occur again, for you or for other developers. This is how our setup gets better each week.

## A demonstration you can repeat

Use this order to show the flow in a meeting. Use a small, safe issue and a local test database.

1. **Start.** Open a terminal in the HMIS folder and type `claude`. Show that Claude reads `CLAUDE.md`.
2. **Explain code.** Ask: "Explain how the OPD bill is saved. Do not change anything." Show how Claude finds the files.
3. **Read an issue.** Ask: "Read issue #N and tell me what the user wants."
4. **Start the branch.** Type `/start-issue N`. Show the new branch.
5. **Plan.** Press `Shift+Tab` for Plan Mode. Ask for a plan. Read it and correct one point.
6. **Code.** Let Claude make the change. Show the diff.
7. **Test.** Ask Claude to test in the browser. Show the screenshots and the PASS table.
8. **Guard.** Show that a hook stops an unsafe action, for example a push to a production branch.
9. **PR.** Let Claude open the PR. Show the Production steps section.
10. **Review.** Show CodeRabbit comments and `/review-pr`.

Time: about 30 to 40 minutes, plus questions.

## Quick reference

- Branch from `origin/development`. PR to `development`.
- One task per request. One task per folder.
- Plan Mode for large or unclear work.
- Test in the application, through the menus, on a local database.
- No hospital data, passwords or host names on GitHub or in files.
- Claude never merges to `master` or a hospital branch.
- Money, clinical meaning, workflow and production: a person decides.
- A mistake that a rule can prevent: add the rule.

Previous page: [AI at CareCode: Security, Privacy and Confidentiality](AI-at-CareCode-Security-Privacy-and-Confidentiality)
