# HMIS Architecture and Separation of Responsibilities

For trainee engineers. Read this first; the later articles build on it.

## 1. What is "architecture"?

Architecture is the set of big decisions about **how a system is divided into parts, what each part is responsible for, and how the parts talk to each other**. It is not about one method or one screen. It is about where code lives and why.

Think of a hospital. The reception desk registers patients, the doctor decides treatment, the pharmacy issues medicines, and the cashier takes money. Nobody expects the cashier to prescribe. Each role has one job, and they pass information to each other in agreed ways. A software system is organised the same way.

## 2. What is "separation of responsibilities"?

It means **each part of the code does one kind of job, and does not do another part's job**.

Why it matters:

| If responsibilities are mixed | If they are separated |
|---|---|
| A change to a page layout can break a bill calculation | You change the page without touching the calculation |
| The same rule is copied in five pages and drifts apart | The rule lives in one place and every page uses it |
| You cannot test a rule without opening a browser | You can test the rule on its own |
| A new developer must read everything to change anything | A new developer reads only the part that owns the job |

An everyday example: a restaurant. The waiter (screen) takes your order, the chef (business logic) cooks it, and the pantry (database) stores ingredients. If the waiter started cooking and the chef started taking orders, a busy night would be chaos.

## 3. The layers in HMIS

HMIS is a Java EE web application (JSF + PrimeFaces on Payara, JPA/EclipseLink, MySQL). It is a **layered** (multi-tier) design. See also [Architecture](Architecture) for single-, two- and three-tier basics and [SE-07 Software Architecture](SE-07-Software-Architecture).

```
Browser
   |
   v
 Page (XHTML)            what the user sees and clicks
   |
   v
 Controller (bean)       handles the click, holds the page's state
   |
   v
 Service / Facade (EJB)  business rules and database access
   |
   v
 Entity (JPA)            a Java class that maps to a table
   |
   v
 MySQL database
```

| Layer | Where in the code | Its one job |
|---|---|---|
| Page | `src/main/webapp/**/*.xhtml` | Show data, collect input. No business rules. |
| Controller | `com.divudi.bean.*` (for example `OpdBillController`) | Receive the user's action, call the right service, prepare data for the page. |
| Service | `com.divudi.service.*` (for example `BillService`) | Business rules that more than one page needs. |
| Facade | `com.divudi.core.facade.*` (for example `BillFacade`) | Read and write entities. All database access goes through here. |
| Entity | `com.divudi.core.entity.*` (for example `Bill`) | Describe the data. Each class is a table. |

## 4. A worked example: saving an OPD bill

A cashier clicks **Settle** on the OPD billing page.

1. **Page** sends the click to the controller. It does not calculate anything.
2. **Controller** (`OpdBillController`) checks the form is complete, then asks the service layer to create the bills.
3. **Service / facade** build the `Bill` and its items, apply the rules (fees, discounts, payment method), and save through `BillFacade`.
4. **Entity** (`Bill`) is the row that ends up in the database.
5. The controller then tells the page which bill to print.

Each step has one owner. If the discount rule changes, you edit the rule in one place, not on every page.

## 5. What goes wrong when layers are mixed

Typical bugs this causes:

- **A rule in the page.** A page hides a button with a `rendered=` condition that is really a business rule ("only if the bill is unpaid"). Another page offers the same action without that check, so the rule is skipped.
- **Database code in a controller.** The same query is written in three controllers; one is fixed, two are forgotten.
- **Rules in the entity getter.** A getter that quietly recalculates a value makes two screens show two different totals.

When you fix a bug, ask: *which layer owns this job?* Fix it there.

## 6. HMIS-specific things to know

- Most controllers are **session scoped** on purpose; their fields survive page navigation. Never change a bean's scope without the lead developer. See [Java CDI Beans Scopes](Java-Java-CDI-Beans-Scopes).
- Database access always goes through a **facade**. Prefer JPQL over native SQL.
- Do not copy a business rule into a second place. Call the existing service, or move the rule into one.
- Rules that vary by hospital are not hard-coded; they are **configuration options** (see [Database and Configuration Management](HMIS-Database-and-Configuration-Management)).

## 7. Check yourself

1. Name the five layers and give one job for each.
2. A discount rule must change. Which layer do you edit, and which layers should not need editing?
3. Find the controller, service and facade used by one page you know. Draw the path as in section 3.

## Next

[Design Principles, Testing and Maintainability](HMIS-Design-Principles-Testing-and-Maintainability) · [Security, Access Control and Design Tradeoffs](HMIS-Security-Access-Control-and-Design-Tradeoffs) · [Trainee Task: Document a Module Workflow](Trainee-Task-Document-a-Module-Workflow)
