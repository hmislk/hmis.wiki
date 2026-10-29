# Managing Metadata (Categories, Specimens, Containers)

Lab metadata covers the master reference data that underpins the sample workflow — the types of specimens collected (blood, urine, swab), the containers used to collect them (EDTA tube, plain tube, universal container), and how these are categorised. This article explains how to add and manage each type of metadata.

---

## Investigation Categories

Investigation categories group related tests together. Categories appear in search filters, billing screens, and summary reports. A well-organised category tree makes it easy for staff to find tests and for managers to run category-level reports.

### Adding a Category

1. Go to **Administration → Manage Lab Services → Manage Metadata** tab → **Manage Categories**.
2. Click **Add New**.
3. Enter the **Name** (e.g. "Haematology", "Clinical Chemistry") and, optionally, a **Description**.
4. Click **Save**.

To change one, select it in the list, edit the details and click **Save**. **Delete** removes it.

See also: [Lab Service Categories](https://github.com/hmislk/hmis/wiki/Lab-Service-Categories).

---

## Sample / Specimen Types

A specimen type defines what kind of biological material is collected from the patient — for example, Venous Blood, Capillary Blood, Mid-Stream Urine, High Vaginal Swab, or Cerebrospinal Fluid.

### Adding a Specimen Type

1. Go to **Administration → Manage Lab Services → Manage Metadata** tab → **Manage Specimens**.
2. Click **Add New**.
3. Enter the **Name** (e.g. "Venous Blood") and, optionally, a **Description**.
4. Click **Save**.

To change one, select it in the list, edit the details and click **Save**. **Delete** removes it.

Each investigation is linked to a specimen type when the investigation is configured. The specimen name appears on the barcode sticker and worksheet.

See also: [Biological Specimens for Laboratory Testing](https://github.com/hmislk/hmis/wiki/Biological-Specimens-for-Laboratory-Testing).

---

## Containers (Tubes)

A container defines the physical vessel used to collect the sample — including tube type, stopper colour, and additive. The container appears on the barcode sticker to guide the phlebotomist.

### Adding a Container

1. Go to **Administration → Manage Lab Services → Manage Metadata** tab → **Manage Containers**.
2. Click **Add New**.
3. Enter the **Name** (e.g. "EDTA Tube (Purple)", "Universal Container") and, optionally, a **Description**.
4. Click **Save**.

To change one, select it in the list, edit the details and click **Save**. **Delete** removes it.

Link the container to an investigation in the investigation's configuration (the **Container** field).

See also: [Lab Containers](https://github.com/hmislk/hmis/wiki/Lab-Containers).

---

[Back to LIMS Administration](https://github.com/hmislk/hmis/wiki/LIMS-Administration)
