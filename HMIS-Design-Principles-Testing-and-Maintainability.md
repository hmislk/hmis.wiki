# HMIS Design Principles, Testing and Maintainability

For trainee engineers. Assumes you have read [Architecture and Separation of Responsibilities](HMIS-Architecture-and-Separation-of-Responsibilities).

## 1. What is a design principle?

A design principle is a rule of thumb that keeps code easy to change. **Maintainability** is how cheaply the next person (often you, in six months) can understand and change the code safely. A hospital system lives for years, so the cost of changing it matters more than the cost of writing it.

More background: [SE-05 Design Patterns](SE-05-Design-Patterns), [Bills and Orders OOP Design](Bills-Orders-System-OOP-Design).

## 2. Principles, with HMIS examples

| Principle | Plain meaning | HMIS example |
|---|---|---|
| **One job per class** (single responsibility) | If you describe a class with "and", split it | A controller handles the page; the bill rules live in `BillService`, not in the controller |
| **Don't repeat yourself** | One rule, one place | Call the existing service for a calculation instead of copying it into another controller |
| **Make small changes** | The smaller the diff, the easier to review and undo | A fix touches only the files that own the problem |
| **Open for extension, closed for change** | Add new behaviour without rewriting old behaviour | A new constructor is added and delegates with `this(...)`; existing constructors are never removed because other code calls them |
| **Configuration over hard-coding** | Differences between hospitals are data, not code | A behaviour that differs per hospital is a configuration option, never a check on the hospital's name |
| **Don't break stored data** | Names in the database outlive code | Misspelt names such as `purcahseRate` are real column names; "fixing" them breaks every hospital |

## 3. Design tradeoffs you will meet

A tradeoff is a choice where each option costs something.

- **Session scope vs view scope.** Session scope keeps state across pages (convenient, uses memory, can show stale data). View scope isolates each page (safer, but loses the state other pages rely on). HMIS keeps session scope until one planned migration.
- **JPQL vs native SQL.** JPQL is portable and maps to entities; native SQL can be faster. Use JPQL first; native SQL only when you can show JPQL is too slow.
- **Entities vs DTOs in reports.** Loading full entities is simple but slow for big reports; a DTO loads only the needed columns.
- **Fix forward vs revert.** A revert is fast; a fix keeps history clean. Decide by how bad the live problem is.

## 4. Testing

**Why test?** To find out a change broke something *before* a hospital does.

| Kind | What it checks | In HMIS |
|---|---|---|
| **Unit test** | One class or rule, alone, fast | JUnit tests under `src/test/java` (run with Maven) |
| **Build / compile check** | The whole project still builds | CI runs the Maven build on every pull request |
| **Guard checks** | A rule is not broken | CI guards for bean scope changes and configuration-meaning changes |
| **End-to-end test** | A real user flow in the running app | Click through the menus in a browser (Playwright), then check the database |

Read [SE-09 Testing Principles](SE-09-Testing-Principles) for the theory.

Practical rules:

1. Test the **rule**, not the framework. A rule that can be tested as plain Java (a calculation, a validation) should not need a browser.
2. For every bug you fix, add or run a check that would have failed before the fix.
3. For screen changes, open the app from its start page and use the menus; do not paste inner page addresses. A page you can only reach by address is itself a bug.
4. Look at the rendered result. A passing test does not prove a printed bill looks right.

## 5. Making code maintainable: a checklist

- Can someone tell what a method does from its name?
- Is the rule in exactly one place?
- Did you change only what the task needs?
- Did you check every other place that uses what you changed?
- Is there a test, or a recorded manual check, for the behaviour?
- Is the reason for a surprising choice written down (in the commit or pull request)?

## 6. Check yourself

1. Why must existing constructors never be removed?
2. Give one tradeoff from section 3 and say who pays the cost of each option.
3. Pick a recent bug fix. What check would have caught it earlier?

## Next

[Security, Access Control and Design Tradeoffs](HMIS-Security-Access-Control-and-Design-Tradeoffs)
