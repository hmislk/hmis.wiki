# HMIS Rollback and Deployment Across Hospitals

For trainee engineers. Read [CI/CD, Environments, Releases and Hotfixes](HMIS-CI-CD-Environments-Releases-and-Hotfixes) first.

## 1. What is a rollback?

A rollback means **returning to the last version that worked** after a new version caused a problem. It is the safety net for every release.

Everyday example: you update an app on your phone and it crashes. You reinstall the previous version. A rollback does the same for a hospital's system, but the stakes are higher: patients are being served and bills are being created while it happens.

## 2. Two things can be rolled back, and they behave differently

| What | How hard | Why |
|---|---|---|
| **Code** (the WAR file) | Easy | Each deployment keeps the previous WAR as `<app>.war.previous`. Server management can redeploy it. |
| **Data** (database changes) | Hard | Rows created or changed by users in the meantime cannot simply be undone. A schema or data change needs its own rollback plan. |

So before releasing, ask: **does this change touch the database?** If yes, the code rollback alone may not be safe.

## 3. Rollback in practice

1. **Decide.** The lead developer decides whether to roll back or fix forward. Rule of thumb: roll back if users cannot work; fix forward if the problem is small and the fix is quick and safe.
2. **Roll back the code.** Ask server management to redeploy the previous WAR. Do not run server commands yourself.
3. **Check.** Open the login page, then click through the menus to do one real task (for example create a test OPD bill).
4. **Fix forward.** Prepare a hotfix pull request for the real fix. Roll back is a pause, not a solution.
5. **Write down** what happened and what check would have caught it.

If an automatic deployment fails and leaves the app uninstalled, the usual cause is files owned by the wrong user on the server. See the developer document *Deployment Recovery Guide*.

## 4. Deployment across many hospitals

HMIS serves many hospitals, each with **its own branch, its own pipeline and its own database**, but all from the same code base.

Consequences you must understand:

- **One fix, many deployments.** A fix reaches each hospital through its own pull request and its own deployment. Hospitals can therefore be on **different versions** at the same time.
- **Hospitals share servers.** Several hospital apps run on one server. Deployments to the same server queue, and a restart of the server affects every app on it. Plan the order so one server is not busy twice.
- **Each hospital has its own settings.** The same code behaves differently by hospital because of configuration options and privileges stored in that hospital's database. Test in the setup closest to the target hospital.
- **Agree the time.** Production merges are scheduled with the hospital, often at a quiet hour.
- **Check each one.** After each deployment, confirm the app answers and one core task works. Do not assume one success means all are fine.

## 5. A simple release checklist

Before:
- Change merged and tested on QA by clicking through the menus.
- Database changes identified (new columns, data fixes) and the order of steps agreed.
- Rollback plan known: who redeploys the previous WAR, and what happens to new data.
- Time agreed with the hospital.

During:
- One hospital branch at a time, one open pull request per branch.
- Watch the pipeline run to the end, including the health check.

After:
- Login page answers; one real task works.
- The fix is mirrored into `development`.
- Notes recorded for the next person.

## 6. Check yourself

1. Why is rolling back code easier than rolling back data?
2. Two hospitals share a server. How does that change how you schedule their deployments?
3. Hospital A is on the new version and hospital B is not. Name one thing this can cause.

## Next

[Database and Configuration Management](HMIS-Database-and-Configuration-Management)
