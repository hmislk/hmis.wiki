# Antibiotic Master Data

The antibiotic master list defines which antibiotics are available for sensitivity testing in microbiology reports. Each antibiotic in the master list can be added to the antibiotic panel of a microbiology investigation. This article explains how to manage the antibiotic master list and link antibiotics to investigations.

---

## Accessing Antibiotic Management

Go to **Menu > Admin > LIMS > Metadata > Antibiotics** (or **Manage Metadata > Manage Antibiotics**).

The screen lists all antibiotics currently in the system.

---

## Adding a New Antibiotic

1. Click **Add Antibiotic**.
2. Fill in the following fields:

| Field | Description |
|---|---|
| **Name** | The full antibiotic name (e.g., "Amoxicillin", "Ciprofloxacin", "Trimethoprim/Sulfamethoxazole") |
| **Short Name / Code** | Abbreviated label used on reports and panels (e.g., "AMX", "CIP", "SXT") |
| **Antibiotic Class** | The class the antibiotic belongs to (e.g., Beta-lactam, Fluoroquinolone, Folate antagonist) — for reference and grouping purposes |
| **Description** | Optional clinical notes (e.g., route of administration, spectrum, common uses) |

3. Click **Save**.

---

## Adding Antibiotics to an Investigation Panel

After creating the antibiotic master records, link them to the relevant microbiology investigation:

1. Go to **Menu > Admin > LIMS > Investigations**.
2. Open the microbiology investigation (e.g., "Urine Culture & Sensitivity").
3. Go to the **Items** tab.
4. Add an item with type **Antibiotic List** — this is the container group for all antibiotics on this panel.
5. Within the Antibiotic List item, add individual items with type **Antibiotic** — one for each antibiotic to be tested.
6. Select the corresponding antibiotic from the master list for each item.
7. Set the **Order Number** to control the display sequence on the report.
8. Save.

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

## Editing or Retiring an Antibiotic

- To **edit**: open the antibiotic record and update the fields. Changes reflect in new reports; approved historical reports are not affected.
- To **retire**: mark the antibiotic as inactive. It no longer appears in new investigation panels or result entry screens, but historical sensitivity results remain intact.

> **Caution:** Retiring an antibiotic that is currently included in an active investigation panel will remove it from new reports for that investigation. Verify before retiring.

---

## Reference

For a clinical overview of commonly used antibiotics and their spectrum of activity, see [Overview of Commonly Used Antibiotics and Their Applications](https://github.com/hmislk/hmis/wiki/Overview-of-Commonly-Used-Antibiotics-and-Their-Applications).

---

[Back to LIMS Administration](https://github.com/hmislk/hmis/wiki/LIMS-Administration)
