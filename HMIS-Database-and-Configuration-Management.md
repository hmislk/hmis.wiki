# HMIS Database and Configuration Management

For trainee engineers. Read [CI/CD, Environments, Releases and Hotfixes](HMIS-CI-CD-Environments-Releases-and-Hotfixes) first.

## 1. Two kinds of "settings"

| Kind | What it is | Where it lives | Who changes it |
|---|---|---|---|
| **Database structure and data** | Tables, columns and the records in them | The hospital's MySQL database | Code (schema), migration scripts (data fixes), users (records) |
| **Configuration** | Choices that make the same code behave differently per hospital | Rows in the database (configuration options) and a few deployment settings | Administrators through screens |

Everyday example: a car factory builds one model (the code). Each buyer picks colour and options (configuration). The data is what is in the glove box.

## 2. Each hospital has its own database

The code is shared, but **every hospital has its own database**, so the same release meets different data in each place. What is true on QA or your computer may not be true for a hospital that has used the system for years. Test with that in mind.

## 3. Database changes

There are two kinds, and they are handled differently.

| Change | Example | How it is applied |
|---|---|---|
| **Schema change** | Add a new column to a table | The application's persistence layer adds missing columns on development setups. On production an administrator runs the **Add Missing Database Fields** page before the new code is deployed. No script is written. |
| **Data migration** | Fill a new column for old rows, or correct historical records | A script under `src/main/resources/db/migrations/<version>/` with a `migration.sql`, an info file and, ideally, a `rollback.sql`. An administrator runs it from the **Database Migration** admin page, and its status is recorded. |

Rule of thumb: if the change is adding a column, there is no script; if it changes existing rows, there is a script.

Special case: a column that the **login** reads. If it is missing, nobody can log in, not even the administrator who would add it. That needs a script and a step done before deploying.

Table names differ in letter case between servers, so migration scripts must cope with both.

Details: [Database Migration System](Database-Migration-System), [Database Migration Development](Database-Migration-Development), [Database Schema DDL Generation Guide](Database-Schema-DDL-Generation-Guide).

### Safe habits with data

- Read first, change second. Run a read-only query to see what you would change.
- Know the environment before you run anything. A staging app may point at a production database.
- Keep data fixes as scripts, so they can be reviewed and repeated.
- Backups and dumps never go inside the code repository, and never into public places.
- Never copy real patient data into issues, pull requests or screenshots.

## 4. Configuration management

HMIS keeps hospital differences as **configuration options**, not as code.

- An option has a **name** and a **value** stored in the database. The first time the code reads a missing option, it is created with the code's default.
- Administrators change options through the settings screens (see [Admin: Application Level Configuration](Admin-Application-Level-Configuration), [Institution Level](Admin-Institution-Level-Configuration), [Department Level](Admin-Department-Level-Configuration), and the [Application Options Reference](Configuration/Application-Options-Reference)).
- Options can apply to the whole application, an institution or a department.

Rules for developers:

1. **Never hard-code a hospital's name.** A check such as "if the hospital is X" fails silently when the name changes and puts a customer's identity into shared code. Add a configuration option instead.
2. **Never change what an existing option means.** Every hospital already stores a value for it. Reversing its meaning would make the same stored value do the opposite. Create a **new** option whose name says what "true" does.
3. **Use one default everywhere** the option is read.
4. A settings dialog must use the same controller as the page that reads the option, or the saved value is never seen.
5. CI has a guard that fails a pull request which flips an existing option's meaning.

## 5. Deployment settings

The build replaces placeholders for the database connection names with each app's real names. Locally you use fixed names; before you push, the settings file goes back to the placeholders, and after you push you put your local names back so you can continue. Never commit your local names.

Server details, passwords and addresses are never written into the repository or the wiki.

## 6. Check yourself

1. You add a column to an entity. Do you write a migration script? What must happen on production before the deploy?
2. A hospital wants a button hidden. Where does the difference go: code or configuration?
3. Why can you not "invert" an existing option to give it a better name?

## Next

[Trainee Task: Deployment Walkthrough and Release Workflow](Trainee-Task-Deployment-Walkthrough)
