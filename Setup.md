# Lab Setup Tools

The **Setup** tab of lab administration holds one-off tools used when setting up the laboratory or a new institution.

**Path:** Administration → **Manage Lab Services** → **Setup** tab (needs the `LabAdiministrator` privilege)

## Make All to Match Investigation

Fills in missing details on every investigation, so that results can be entered and analysers can work.

- An investigation with no **machine** (analyser), **tube** or **sample** type gets one of each assigned.
- Each investigation's report items then get the same tube, sample and machine as the investigation.

Use it once after loading investigations in bulk, then correct individual investigations as needed in [Investigation Items](LIMS-Admin-Investigation-Items). The tool changes every investigation at once.

## Create New Items for New Institution

Copies master items (services and investigations) to a new institution or department, so a new site starts with the same item list.

1. Click **List All Master Items** to see the master list. To make existing items into master items, select them and click **Make Selected Items as Master Items**.
2. Select the **Institution** and **Department** that need the items.
3. Select the master items and click **Create New Items for Selected Master Items**.
4. **List All Items** shows the result. Click **Update Items** to save changes to the listed items.

**Create New Items by Excel Upload** opens the same screen.

## Related

- [LIMS Administration](LIMS-Administration)
- [Investigation Items](LIMS-Admin-Investigation-Items)
