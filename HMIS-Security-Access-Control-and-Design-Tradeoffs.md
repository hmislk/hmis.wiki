# HMIS Security, Access Control and Design Tradeoffs

For trainee engineers. Assumes you have read [Architecture and Separation of Responsibilities](HMIS-Architecture-and-Separation-of-Responsibilities).

## 1. Why security matters here

HMIS holds patient records and money. A security mistake can expose patient data or let someone change a bill they should not. Security is also a set of **tradeoffs**: every protection costs convenience, speed or effort, so you must decide how much is enough for each case.

## 2. Three ideas to know

| Idea | Question it answers | Hospital example |
|---|---|---|
| **Authentication** | Who are you? | A user logs in with a username and password |
| **Authorisation (access control)** | What may you do? | A pharmacist may issue medicine; a cashier may not |
| **Audit** | Who did what, and when? | The system records who cancelled a bill |

Authentication is checked once at login; authorisation is checked **on every action**.

## 3. How access control works in HMIS

HMIS uses **privileges** assigned to **roles**, and users are given roles.

1. A privilege is one named permission, declared in the `Privileges` enum (for example, one that allows viewing rates in stock transactions).
2. An administrator groups privileges into a **role** and assigns users to roles through the admin screens (see [Creating and Managing Roles](Admin-Creating-and-Managing-Roles), [Assigning Privileges to a Role](Admin-Assigning-Privileges-to-a-Role), [Assigning Users to a Role](Admin-Assigning-Users-to-a-Role)).
3. The code asks `webUserController.hasPrivilege(...)` before it shows or runs something.

Rules for developers:

- Add a new privilege by **appending** to the enum. Never rename or reorder existing ones; stored role data depends on them.
- Never seed privileges directly in the database; assign through the admin screen.
- Test twice: log in **without** the privilege (the control must be hidden or blocked) and **with** it (the workflow must work).

## 4. Hiding a button is not security

This is the most important lesson.

A page can hide a button with a privilege check, but a user can still try to trigger the action another way. The **real check must be in the controller or service** that performs the action. The page check only improves the screen.

| Where the check is | What it protects |
|---|---|
| Page only (`rendered=`) | Nothing. It only tidies the screen. |
| Controller / service | The action itself, whichever page calls it |

This is separation of responsibilities again: the page *shows*, the server layer *decides*.

## 5. Other protections in HMIS

- **Login hardening.** Password and login rules are configurable: [Password and Login Security Configuration](Admin-Password-and-Login-Security-Configuration).
- **Audit trail.** Important changes are recorded: [Audit Events Overview](Admin-Audit-Events-Overview).
- **Whole-bill cancellation.** Cancelling a bill reverses it completely; reversing only some items is a return or refund. This keeps money and stock reports consistent.
- **REST access.** External callers use keys, see [REST Security](REST-Security).
- **No secrets in code.** Passwords, keys and server details never go into the repository or into public issues and pull requests.
- **No patient or hospital data in public places.** Issues, pull requests and screenshots describe the defect, not real records.

## 6. Design tradeoffs in security

| Tradeoff | One side | Other side |
|---|---|---|
| Strictness vs speed of work | More privileges means safer but slower for staff | Fewer checks means faster but riskier |
| Detail of audit vs storage and noise | Log everything: easy to investigate, large | Log little: small, but gaps when something goes wrong |
| Central privilege list vs per-hospital rules | One list is simple to reason about | Per-hospital rules fit local policy but are harder to test |
| Fix fast vs disclose carefully | A quick public explanation helps users | Details of an unfixed weakness help attackers; write "hardening" until deployed everywhere |

For each change that touches security, write down: **what can be forged, what can be replayed, and what can be used for another purpose.** A fix that closes only one of these is not finished.

## 7. Check yourself

1. Why is a `rendered=` privilege check on a page not enough?
2. A new report shows purchase rates. Which privilege approach do you use, and how do you test it?
3. Give one tradeoff in section 6 and say which side you would choose for patient records, and why.

## Next

[Trainee Task: Document a Module Workflow](Trainee-Task-Document-a-Module-Workflow)
