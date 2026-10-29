Path: Administration → Manage Institutions → Preferences → Department Options


![screencapture-192-248-19-2-8080-ucfm-faces-admin-institutions-admin-mange-department-options-xhtml-2025-04-09-08_08_52](https://github.com/user-attachments/assets/e65d413f-fdf4-4e42-bc66-f85ad3b54f99)

First, select the **department**, and then select "List Department Options". Only options belonging to that department are shown — this list is scoped to the department picked above, not the whole application. Select **Edit** on any row to change its value.

![Department Options page filtered to a single department, listing only that department's option keys](images/23678-department-options-correctly-filtered-list.png)

*Department Options listed for one department — only rows scoped to that department appear.*

The list includes two kinds of department option:

- **Prefixed options** whose key starts with the department name, e.g. `OPD - Display Bill Details in Tooltip`.
- **Department settings without a prefix**, such as the raw-text printing settings (`OPD Raw Text Bill Top Margin Lines`, `Inward Raw Text Receipt Line Width`). A setting of this kind appears here once it has been used in that department, for example after the first **Print (Raw Text)** from it.

![Department Options for OPD filtered to "Raw Text", showing the OPD raw-text bill settings](images/department-options-department-linked-raw-text-rows.png)

*Raw-text printing settings for the OPD department, editable with the Edit button like any other option.*

### Adding a brand-new option

Select **Add New Option** to create a key that doesn't exist yet for the currently-selected department (the button is disabled until a department is picked). Enter the **Option Key** — just the part after the department name, e.g. `OPD Bill Receipt Title` for a key that will be saved as `OPD - OPD Bill Receipt Title` — pick a **Value Type**, enter an **Initial Value**, then select **Create**. If that key already exists for this department, the create is rejected.

![Add New Option dialog scoped to a department, showing the department name and the key-prefix note](images/23678-department-options-add-new-dialog.png)

*Adding a new department-scoped option — the dialog shows which department it will be saved under.*

[Back](https://github.com/hmislk/hmis/wiki/Manage-Institutions)