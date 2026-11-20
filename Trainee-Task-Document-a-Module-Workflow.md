# Trainee Task: Document One Module's Workflow and Apply the Concepts

**Outcome:** a wiki page describing one module's workflow, plus one assigned change made using the concepts from the three concept articles.

Read first: [Architecture and Separation of Responsibilities](HMIS-Architecture-and-Separation-of-Responsibilities), [Design Principles, Testing and Maintainability](HMIS-Design-Principles-Testing-and-Maintainability), [Security, Access Control and Design Tradeoffs](HMIS-Security-Access-Control-and-Design-Tradeoffs).

## Part 1: Document the workflow

Pick one module with your trainer (for example OPD billing, pharmacy retail sale, or inpatient admission).

Write a page with these headings:

1. **Purpose.** One paragraph: who uses it and why.
2. **Menu path.** How a user reaches it, copied from the screen (module name, then menu, then tab).
3. **Steps.** Numbered user steps with the screen labels you saw.
4. **Code path.** For each step: page, controller, service or facade, entity (as in the worked example in the architecture article).
5. **Data.** Tables and key fields that change. Do not include real patient data.
6. **Rules and configuration.** Business rules, and the configuration options that change behaviour.
7. **Access.** Privileges that control each step.
8. **Problems.** Anything that breaks the layers (a rule in a page, copied code) and one tradeoff you noticed.

Use the running app: open it from the start page and click through the menus. Use only synthetic test data.

## Part 2: Apply the concepts to an assigned change

Your trainer gives you one small issue in that module. Show in the pull request:

- which layer owns the fix and why;
- that you changed only what the task needs;
- how you tested it (a unit test, or the menu path you clicked and what you checked);
- the privilege check, if the change adds or exposes an action.

## Done when

- The trainer has read your page and the code path is correct.
- Your pull request has passed review and the build checks.
