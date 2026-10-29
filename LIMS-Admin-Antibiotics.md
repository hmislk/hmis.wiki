# Antibiotic Master Data

The antibiotic master list defines which antibiotics are available for sensitivity testing in microbiology reports. Each antibiotic in the master list can be added to the antibiotic panel of a microbiology investigation. This article explains how to manage the antibiotic master list and link antibiotics to investigations.

---

## Accessing Antibiotic Management

Go to **Administration → Manage Lab Services → Manage Metadata** tab → **Manage Antibiotics**.

The screen lists all antibiotics currently in the system.

---

## Adding a New Antibiotic

1. Click **Add New**.
2. Enter the **Name** (e.g. "Amoxicillin", "Ciprofloxacin") and the **Code** (e.g. "AMX", "CIP").
3. Click **Save**.

To change one, select it, edit the details and click **Save**. **Delete** removes it.

---

## Adding Antibiotics to an Investigation Panel

After creating the antibiotic master records, link them to the relevant microbiology investigation:

1. Go to **Administration → Manage Lab Services → Manage Investigations** tab → **Manage Investigations**.
2. Select the microbiology investigation (e.g. "Urine Culture & Sensitivity") and click **Manage Format - Single Item**.
3. Add an item and set its **Type** to **AntibioticList**. This holds the sensitivity results.
4. Add an item for each antibiotic to test and set its **Type** to **Antibiotic**.
5. Click **Save**.

See [Investigation Items](LIMS-Admin-Investigation-Items) for the format editor.

---

## Antibiotic Panel Design

Different specimen types and clinical contexts warrant different antibiotic panels. Common panel designs:

| Specimen / Infection type | Typical antibiotics included |
|---|---|
| **Urine C&S** | Amoxicillin, Co-amoxiclav, Trimethoprim, Nitrofurantoin, Ciprofloxacin, Cephalexin, Gentamicin |
| **Blood Culture** | Amoxicillin, Flucloxacillin, Gentamicin, Vancomycin, Piperacillin-Tazobactam, Meropenem, Linezolid |
| **Wound Swab C&S** | Amoxicillin, Flucloxacillin, Clindamycin, Tetracycline, Ciprofloxacin, Trimethoprim |
| **Sputum C&S** | Amoxicillin, Co-amoxiclav, Azithromycin, Doxycycline, Ciprofloxacin, Levofloxacin, Piperacillin-Tazobactam |

Design the panel in consultation with the clinical microbiology team and the hospital's infection control committee. The panel should reflect the antibiotics actually available at the institution and clinically relevant for each specimen type.

---

## Editing or Deleting an Antibiotic

- To **edit**: select the antibiotic, change the details and click **Save**.
- To **delete**: select it and click **Delete**. Results already saved on reports stay as they are.

---

## Reference

For a clinical overview of commonly used antibiotics and their spectrum of activity, see [Overview of Commonly Used Antibiotics and Their Applications](https://github.com/hmislk/hmis/wiki/Overview-of-Commonly-Used-Antibiotics-and-Their-Applications).

---

[Back to LIMS Administration](https://github.com/hmislk/hmis/wiki/LIMS-Administration)
