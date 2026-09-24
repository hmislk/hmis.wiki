Path: Administration > Manage Lab services > Manage Investigations > List Investigations

Here, all the investigations available will be listed. You can filter investigations using,
* Code
* Name
* Category
* Legacy Investigation Category
* Institution
* Department

### Category and Legacy Investigation Category

Investigations have two category fields. **Category** is the current one: the edit page, the discount matrix and the lab screens use it. **Legacy Investigation Category** is an older field that some records still carry. Both are shown in the list for now.

When Category is blank, the system uses the Legacy Investigation Category in its place, so the investigation is still grouped and discounted correctly. To store it properly, either open and save the investigation (the legacy value is saved as its Category), or use **Discount setup checks → Store as Category** on *Inward Discount Matrix – Services and Investigations* to fix them all at once. See [Admin — Inpatient Discount Matrix](Admin-Inpatient-Discount-Matrix).

![Investigation whose Category comes from the legacy field](images/24038-investigation-legacy-category.png)

*Category blank, so the legacy value (Haematology) is used, and saving will store it as the Category.*

There are 2 actions available for each investigation: edit investigation details and delete investigation.

![screencapture-qa-carecode-org-qa1-faces-admin-lims-investigation-list-xhtml-2025-04-23-08_16_21](https://github.com/user-attachments/assets/54c8bd4e-3742-4cc8-963c-0a15faed49aa)



[Back](https://github.com/hmislk/hmis/wiki/Manage-Investigations)