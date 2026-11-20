# HMIS CI/CD, Environments, Releases and Hotfixes

For trainee engineers. No servers, passwords or addresses appear here on purpose; server management holds those.

## 1. What is CI/CD?

- **CI (continuous integration):** every time someone proposes a change, a robot builds the project and runs checks. If a check fails, the change is not ready.
- **CD (continuous deployment):** when a change is merged into a special branch, a robot builds the application file (a WAR) and installs it on the right server.

Everyday example: a bakery. CI is the quality check on each tray (does it look and taste right?). CD is the van that carries approved trays to the right shop. In HMIS the tool that does both is **GitHub Actions**.

## 2. Environments

An environment is a place where the application runs. Each has a different purpose and a different risk.

| Environment | Purpose | Risk if you break it |
|---|---|---|
| **Your computer (local)** | Develop and try things | None; only you |
| **QA** (four home-hosted instances) | Test a change with realistic data before a hospital gets it | Low; testers are affected |
| **Staging apps** | Run a hospital's app from a staging branch | **High.** Some staging apps read and write the same database as the hospital's production app. Treat a staging deploy as a production deploy. |
| **Production** | Real hospitals, real patients and money | Highest |

## 3. Branches decide what runs where

| Branch | Meaning |
|---|---|
| `development` | Where all new work is merged first. Not deployed to any hospital. |
| `home-qa1` … `home-qa4` | Merging deploys to that QA instance. |
| `<hospital>-production` | Merging deploys to that hospital's live app. |
| `<hospital>-staging` | Merging deploys that hospital's staging app. |
| feature branch (`<issue>-<description>`) | Your work, branched from `development`. |
| hotfix branch (`<issue>-<description>-hotfix`) | A small urgent fix aimed at a hospital branch. |

**Merging into a hospital branch deploys it.** That is why only the lead developer decides when such a merge happens. Interns never merge into these branches.

Full table of branches and pipelines: the developer document *HMIS Deployment Map* in the repository (`developer_docs/deployment/ci-cd-pipeline-overview.md`).

## 4. The normal path of a change (a release)

```
issue -> feature branch -> pull request to development -> checks + review -> merge to development
      -> test on QA -> (later) reaches each hospital branch -> deployed by the pipeline
```

1. **Issue.** A problem or request is written on GitHub.
2. **Branch.** From the latest `development`, create `<issue>-<short-description>`.
3. **Commit.** The message says what changed and ends with `Closes #<issue>`.
4. **Pull request** to `development`. CI builds and runs the guard checks.
5. **Review.** A second person reads the change; automated reviewers comment too. Fix or answer each point.
6. **Merge** to `development` once checks are green and a reviewer has approved.
7. **QA.** The change is put on a QA instance and tested by clicking through the menus.
8. **Hospital release.** The change is carried to each hospital branch through a pull request (see hotfixes below), and the pipeline deploys it.

## 5. What a pipeline does

Every hospital pipeline has two jobs.

1. **Build.** Put the right database connection names into the settings file, then build the WAR with Maven.
2. **Deploy.** Only from the pipeline's own branch:
   - copy the WAR to the server;
   - check that the database connections answer **before** touching the running app, so a bad connection leaves the hospital up;
   - keep the previous WAR as a backup;
   - replace the app, keeping its enabled or disabled state;
   - check that the login page answers, for up to ten minutes.

Deployments to the same server queue one after another, so two never run at once.

## 6. Hotfixes

A **hotfix** is a small, urgent fix sent straight to one hospital's branch without waiting for the normal path.

Rules:

1. Branch from that hospital's branch (for example `origin/<hospital>-production`). The branch name ends with `-hotfix`.
2. Make the **smallest** change that fixes the problem. No clean-ups.
3. Open the pull request into the hospital branch. **Only one open pull request per hospital branch**: if one exists, add your commit to it.
4. A lead developer merges it, usually at a time agreed with the hospital (often a quiet hour).
5. **Mirror it into `development`** afterwards, unless it was copied from `development` in the first place. Otherwise the next normal release will undo the fix.
6. Never deploy by hand on a server. If a manual fix is unavoidable, a server manager does it as the app user, never as root, because root-owned files break later automatic deployments.

## 7. Check yourself

1. Why is a "staging" deployment as serious as production for some hospitals?
2. What does merging a pull request into `<hospital>-production` cause?
3. You fixed a bug on a hotfix branch only. What must you do afterwards, and why?

## Next

[Rollback and Deployment Across Hospitals](HMIS-Rollback-and-Deployment-Across-Hospitals) · [Database and Configuration Management](HMIS-Database-and-Configuration-Management)
