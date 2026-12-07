# AI at CareCode: Introduction

This page tells you why we use AI, how our AI setup works, and what AI does and does not do. Read it before you use AI on the HMIS project.

## Why we use AI

- We support many hospitals with a small team. AI helps each person do more work.
- AI reads code, writes code, tests changes and writes documents quickly.
- AI can run a long task, for example a full test, and report the result.
- AI follows written rules every time. This makes our work more uniform.
- People stay in control. AI prepares the work. A person decides the important steps.

## What Claude Code is

Claude Code is an AI assistant from Anthropic. It runs on your computer in a terminal or in an editor.

- It reads the project files and runs commands on that computer.
- It can make a branch, change code, compile, test and open a pull request (PR).
- It can open the application in a browser and click through the menus to test a change.
- It asks for permission before actions that the settings do not allow.

Claude Code does not know our project by itself. We teach it with four types of files: Markdown rule files, skills, agents and hooks. All of them are in the project repository, so every developer gets the same setup.

## Markdown (.md) rule files

### CLAUDE.md

`CLAUDE.md` is in the root folder of the project. Claude Code reads it at the start of every session.

- It holds the hard rules of the project. For example: "Never merge into a production branch", "Never put hospital data on GitHub", "Never write passwords into project files".
- Each rule is short. Most rules have a link to a longer document with the reason and the steps.
- When AI makes a mistake that a rule can prevent, we add or change a rule. Then the mistake does not occur again.

### developer_docs

The `developer_docs` folder holds the longer documents that the rules link to. Examples:

- Coding rules: how to write JPQL queries, DTOs and database migrations.
- Git rules: branch names, commit messages and how to open a PR.
- Testing rules: how to test a change in the running application.
- Security rules: what must never go to GitHub.

AI reads the related documents before it starts a task. People can read the same documents. One set of documents serves both people and AI.

### Memory

Claude Code can keep short notes for itself in a memory folder on your computer. A note can say what work is in progress, or what you told it before. The next session reads the notes, so work can continue after a restart. Memory is personal to your computer. It is not in the repository.

## Skills

A skill is a written procedure for one type of task.

- Each skill is a folder in `.claude/skills/`. The main file is `SKILL.md`.
- The top of the file has a name and a description. The description tells AI when to use the skill.
- The body has the steps, the commands and the checks for that task.
- AI starts a skill by itself when the task matches the description. You can also start a skill by name, for example `/start-issue 12345`.

Examples of our skills:

| Skill | What it does |
|-------|--------------|
| start-issue | Makes a branch from development and prepares the computer for a new issue |
| dev-issue | Takes an issue from start to PR: investigate, code, test, commit and open a PR |
| hotfix-deploy | Makes a hotfix branch and a PR to a production branch. It never merges |
| playwright-e2e | Tests a change in the running application through the menus |
| ui-guidelines | Gives the rules for page layout, buttons and tables |
| review-pr | Handles the comments of review bots on a PR |
| demo-video | Makes a training video with voice for users |

A skill makes AI do a task the same way each time. When we find a better way, we change the skill.

## Agents

An agent is a helper that a session starts for one task. The session gives the task to the agent and gets back a short report.

- Each agent is a file in `.claude/agents/`.
- The file gives the agent a role, the rules for that role and a list of the tools it can use.
- Many agents are read-only. For example, a review agent can read code but cannot change it.
- Agents can run at the same time. For example, one agent tests a PR while another reviews a second PR.

Examples of our agents:

| Agent | Role |
|-------|------|
| hmis-worker | Makes the code change, commits and opens the PR |
| hmis-qa-verifier | Tests in the running application and gives a PASS or FAIL table |
| hmis-rules-reviewer | Checks a PR against the rules in CLAUDE.md |
| hmis-security-reviewer | Checks a PR that touches logins, privileges or APIs |
| hmis-public-guard | Checks text before it goes to public GitHub |
| hmis-db-specialist | Reads the database to find a slow query or a data problem. It never writes |

## Hooks

A hook is a small program that runs automatically when AI does an action. AI cannot skip it.

- The hooks are in `.claude/hooks/`. The file `.claude/settings.json` tells Claude Code when to run each hook.
- Most hooks run before a command. They check the command and can stop it.
- Some hooks run after an action. They check the result and give a warning.

What our hooks do, in general:

- They stop AI from reading stored passwords and keys.
- They check text before it goes to public GitHub.
- They stop a merge or a push to a production branch. That is a decision for a person.
- They stop unsafe git commands.

A rule in CLAUDE.md tells AI what to do. A hook makes sure that AI does it. We use rules for most things, and hooks for the most important things.

## The PR flow and review gates

A change goes into the development branch only after it passes all gates:

1. A different team member reviews the code and approves it.
2. The automatic build (CI) is green.
3. CodeRabbit, an automatic review bot, reviews the change. All its comments are answered.
4. The change is tested in the running application, and the test passes.

Only then does the author merge the PR into development.

## People decide the important things

AI never decides these alone. A person decides:

- Anything about production: merges to production branches, deploys and live data.
- Anything about money.
- Anything about clinical meaning.
- Any change to a workflow, a design or a business process.

## What AI does and does not do

| AI does | AI does not do |
|---------|----------------|
| Reads and writes code | Merge to production or deploy by itself |
| Runs tests and reports PASS or FAIL | Change live hospital data without a person |
| Writes PRs, issues and documents | Read or print passwords |
| Follows the rules, skills and hooks | Put hospital or patient data on GitHub |
| Asks a person when a decision is needed | Make money or clinical decisions |

## Remember

- AI is a tool. You are responsible for the result.
- Check what AI gives you before you use it.
- When you are not sure, ask a person.

Next page: [AI at CareCode: Security, Privacy and Confidentiality](AI-at-CareCode-Security-Privacy-and-Confidentiality)
