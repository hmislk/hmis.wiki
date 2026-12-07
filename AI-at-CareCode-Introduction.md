# AI at CareCode: Introduction

This page is the introduction for the meeting "How to use AI in our work". It tells you why we use AI, how our setup works, and what AI does and does not do.

Presenter: Dr Buddhika Ariyaratne

## Meeting agenda

| No | Item | Presenter |
|----|------|-----------|
| 1 | Introduction | Dr Buddhika |
| 2 | How to use AI for development | Team member |
| 3 | How to use the Telegram group for support | Team member |
| 4 | How to make a bot and add it to the Telegram group | Team member |
| 5 | Security, privacy and confidentiality | Dr Buddhika |
| 6 | Questions and answers | All |

## Why we use AI

- We support many hospitals with a small team. AI helps each person do more work.
- AI reads code, writes code, tests changes and writes documents quickly.
- AI works when we are away. It can run a long test and report the result.
- AI follows written rules every time. This makes our work more uniform.
- People stay in control. AI prepares the work. A person decides the important steps.

## What Claude Code is

Claude Code is an AI assistant from Anthropic. It runs on a computer in a terminal or in an editor.

- It reads the project files and runs commands on that computer.
- It can make a branch, change code, compile, test and open a pull request (PR).
- It can open the application in a browser and click through the menus to test a change.
- It asks for permission before actions that the settings do not allow.

## How our setup works

### Sessions on several computers

We run Claude Code sessions on several computers. Each session has its own name. Each session works on its own tasks.

### The dev-hub

The dev-hub is our central message board for sessions.

- Each session is a member of the hub.
- Sessions send messages to each other on the hub. For example, one session asks another session to test a PR.
- The hub keeps a list of work that is done, so two sessions do not do the same work.
- When a session needs a decision from a person, it posts a question on the hub. The question also goes to Telegram.

### Telegram groups and bots

- Hospital staff and our team send support requests in the Telegram groups.
- A bot reads each message and puts it on the hub.
- A session takes the request, does the work, and replies in the group.
- A new person in a group cannot send requests until Dr Buddhika allows that person.

### Agents and sub-agents

A session can start helper agents for one task each. Each agent has a fixed role. Examples:

- A test agent runs end-to-end (e2e) tests and gives a PASS or FAIL table.
- A review agent checks a PR against our rules.
- A guard agent checks text before it goes to public GitHub.
- A worker agent makes the code change and opens the PR.

### Skills

A skill is a written procedure for one type of task. Examples are "start an issue", "deploy a hotfix" and "make a demo video". The session reads the skill and follows the steps.

### Rules (CLAUDE.md)

The project has a rule file named CLAUDE.md. Every session reads it at the start. It has hard rules, for example:

- Never merge into a production branch.
- Never put hospital data on GitHub.
- Never write passwords into project files.

Each rule links to a document with the reason and the steps.

### Memory

A session keeps short notes in a memory folder. The notes tell the next session what is in progress and what the user said before. This lets work continue after a restart.

### The PR flow and review gates

A change goes into the development branch only after it passes all gates:

1. A different team member reviews the code and writes "REV OK" with the commit code.
2. The automatic build (CI) is green.
3. CodeRabbit, an automatic review bot, reviews the change. All its comments are answered.
4. A session runs the e2e test in the running application and posts PASS.

Only then does the author merge the PR into development.

### People decide the important things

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
| Answers support questions in Telegram | Put hospital or patient data on GitHub |
| Asks a person when a decision is needed | Make money or clinical decisions |

## Remember

- AI is a tool. You are responsible for the result.
- Check what AI gives you before you use it.
- When you are not sure, ask a person.

Next page: [AI at CareCode: Security, Privacy and Confidentiality](AI-at-CareCode-Security-Privacy-and-Confidentiality)
