**Path:**

Inward > Services and Items > Add Outside Charges

It's also reachable directly from an admission's [Inpatient Dashboard](Inpatient-Admission-Profile-Dashboard) via the **Add Outside Charges** button, and from the [Surgery Workbench](Theatre-Surgery-Workbench#to-add-outside-charges) for a surgery's admission — both pre-load the correct patient/admission so you can skip the search step below.

**1. Search and Select BHT**

You can search using the patient's name or the BHT number.

**2. Select Inward Charge Type**

**3. Select the institution from which the charge is from**

**4. Enter the amount and description**

**4. Select "Add"**

Then the Charge will be added to the selected BHT.

![screencapture-qa-carecode-org-coop-test-faces-inward-inward-bill-outside-charge-xhtml-2025-03-19-22_15_11](https://github.com/user-attachments/assets/2e8abd27-b8be-4a83-9853-9ec69575f6e3)

The item you select here is what will identify the charge everywhere it's shown afterwards — on this page's own print/settle preview, on the Service Bill, and on the [Interim Bill](https://github.com/hmislk/hmis/wiki/Intrim-Bill#outside-charges-on-the-printed-interim-bill), which lists it by this item's name instead of just the charge category.

## Item field is filtered to outside-fee-eligible items

The Item field only lists items that are actually configured for outside
charges at the logged department's **site** — it no longer shows every
Service/Investigation in the system.

- **Default filtering:** an item appears only if, among its non-retired
  site-level fees (configured on [Item Fees for Sites](https://github.com/hmislk/hmis/wiki/Item-Fees-for-Sites)),
  the *only* fee type configured is the **Outside Fee**. An item with a
  Hospital Fee (or any other fee type) at that site — with or without an
  Outside Fee alongside it — is excluded.
- **Optional stricter mode:** an admin can additionally require the item to
  be explicitly mapped to the site on **Admin > Manage Items/Services >
  Item Mapping > Manage Outside Charge Item Mappings**. This is opt-in via a
  config key and is off by default.
- Departments with no site configured keep the previous, unrestricted item
  list.

![Item field showing only the outside-fee-eligible match out of three same-named items](images/issue-23250-charge-added.png)
*Typing "VACCINATION" matches one eligible item out of three same-named items in the system — the other two have no Outside Fee configured at this site.*

## Fee Breakdown resolves to the logged site's fee only

Expanding an added charge row shows its **Fee Breakdown** — the individual
fee component(s) that make up the billed amount. This resolves to the
**Outside Fee configured for the logged department's site** only (the same
[Item Fees for Sites](https://github.com/hmislk/hmis/wiki/Item-Fees-for-Sites)
configuration the eligibility check above uses). If the same item also has
an Outside Fee configured at the **department** level (the "Departments
Fees" tab on the same admin page), that department-level fee does **not**
also apply here — only the site-level fee is used, so the two are never
summed together.

![Fee Breakdown showing a single site-scoped fee row](images/issue-23311-fee-breakdown-site-scoped.png)
*A single "Ambulance Company Charge" row for the site's Outside Fee — a
Department Fee configured for the same item does not additionally apply.*

[Back](https://github.com/hmislk/hmis/wiki/Inward)


 