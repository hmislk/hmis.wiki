# How to Navigate

Everything in CareCode HMIS is reached from the menu bar at the top of the screen. Each module has its own icon. Click an icon to open that module's menu.

![The menu bar](images/menu-bar-icons.png)

## 1. Log in and pick a department

1. Open HMIS from the shortcut or bookmark your IT administrator set up, or go to the address they gave you.
2. Enter your username and password.
3. Select the department you are working in and click **Select**. The menus you see depend on your privileges. Some screens also work only for the department you selected. See [Login](Login).

## 2. The menu bar icons

You see only the icons for the modules you have privileges for, so your menu bar may be shorter than this list.

| Icon | Module in this guide | Opens |
|---|---|---|
| House | **Home** | The home page |
| Doctor | **OPD** | OPD billing, cashier, bill search, doctor mark-in/out |
| ID card | **Membership** | Members and families |
| Bed | **Inpatient** (also called **Inward**) | Admissions, appointments, rooms, services, interim bills, inpatient search |
| Person in front of a hospital | **Collecting Centre Self Billing** | The home page for collecting centre staff who bill their own patients |
| City buildings | **Collecting Centre** | Collecting centre billing, payments, credit and debit notes, reports |
| Flask | **Lab** | Lab billing, samples, results and reports |
| Delivery person | **Courier** | Picking up samples from collecting centres and delivering reports (see [Courier Overview](LIMS-Courier-Overview)) |
| Microscope | **Lab Doctor Dashboard** | The pathologist's dashboard |
| Medicine bottle | **Pharmacy** | Sales, issues, purchasing, transfers, adjustments |
| Scissors | **Theatre** | Theatre services, issues and reports |
| Shop front | **Store** (also called **Stores**) | General stores: issues, purchasing, transfers, adjustments |
| Calendar with tick | **Channelling** | Doctor appointments, sessions, scheduling and fees |
| Clinic | **Clinics** | Clinic sessions, calendar, queue and scheduling |
| Eye | **Optician** | Optician patients, sales, repairs and stock (only when the Optician module is turned on) |
| Banknote | **Payments** | Financial transactions, cashier, doctor and staff payments, deposits, supplier and credit company payments |
| Envelope | **Request Manager** | Approval requests, such as bill cancellations, drawer adjustments and stock adjustments |
| ID card with clip | **Patient Portal** | The patient portal login (only when the patient portal is turned on) |
| People | **HR** | Working time, rosters, attendance, leave and salary |
| Stethoscope | **EMR** | Patient records, clinical queue, settings and templates |
| Bar chart | **Reports** | **Analytics** and **Reports** |
| Gear | **Settings** | Your password, theme and preferences, and **About Software** |
| Spanner, with the word **Administration** | **Administration** | Users, institutions, staff, items, fees and system options |

The bell beside the menu bar shows your notifications (see [Notification System](Notification-System)), and the button below it logs you out.

## 3. Reading a menu path

Menu paths in this guide are written as `Module → Menu → Item`, for example **Inpatient → Search → Admissions**. The first word is the module from the table above: click its icon, then click each item in turn.

Some steps are tabs on a page rather than menu items. In **Administration → Manage Institutions → Preferences → Application Options**, for example, **Preferences** is a tab on the Manage Institutions page.

## 4. Worked example: reaching a screen for one admission

1. Click the bed icon (**Inpatient**), then **Search → Admissions**. This opens [Admissions Search](Inpatient-Admissions-Search). Click **Search** to list recent admissions, or search by BHT number or patient name.
2. Click **Inpatient Dashboard** on the admission you want. This opens the [Admission Profile Dashboard](Inpatient-Admission-Profile-Dashboard), the hub for everything about that admission: billing, services, room, clinical data and more.
3. In the dashboard's **Services** panel, click **Add Outside Charges**. The [outside charges](Finance-Inpatient-Outside-Charges) page opens with that patient already selected.

Every other dashboard action works the same way: find the admission first, then pick the action from its dashboard.

## 5. Tips

- If a menu item you expect is missing, your role probably lacks the privilege for it. Ask your system administrator. For the inpatient privileges, see [Inpatient Privileges and Access](Admin-Inpatient-Privileges-and-Access).
- Always open screens through the menus. A bookmarked page address often opens without the patient, department or other details that the menu steps set up.
- The search box on this documentation site finds a page by its name or by words on it.
