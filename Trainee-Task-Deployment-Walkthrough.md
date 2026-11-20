# Trainee Task: Deployment Walkthrough and Release Workflow

**Outcome:** attend a real deployment walkthrough and document the real release workflow.

Read first: [CI/CD, Environments, Releases and Hotfixes](HMIS-CI-CD-Environments-Releases-and-Hotfixes), [Rollback and Deployment Across Hospitals](HMIS-Rollback-and-Deployment-Across-Hospitals), [Database and Configuration Management](HMIS-Database-and-Configuration-Management).

## Part 1: Attend the walkthrough

Your trainer walks you through one real release. Take notes on:

1. The change being released and its issue.
2. Which branches it moved through, in order.
3. Which pipeline ran, and its build and deploy steps.
4. The checks done before and after the deployment.
5. Whether the change touched the database, and how that was handled.
6. What the rollback plan was.

Do not write server names, addresses, passwords or real hospital data in your notes.

## Part 2: Document the real workflow

Write a wiki page, **Release Workflow: what we actually do**, with:

1. **A timeline** of the release you saw (step, who, how long).
2. **A diagram** (boxes and arrows) of the path from issue to a hospital.
3. **Differences from the articles.** Where the real process differs from what you read, and why.
4. **Roles.** Who decides, who merges, who deploys, who checks.
5. **Risks and checks.** Three things that could have gone wrong and the check that guards each.
6. **Improvements.** Two suggestions, each with the tradeoff it brings.

## Done when

- The trainer confirms the timeline and roles are correct.
- The page contains no secrets or real data, and is linked from [Intern Training](Intern-Training-Software-Engineering-and-DevOps).
