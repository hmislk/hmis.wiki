# Courier Workflow Overview

The courier workflow enables sample collection away from the main laboratory — at a patient's home, a remote clinic, or a collecting centre that does not have a fixed phlebotomy setup. A courier (or mobile phlebotomist) visits the patient, collects the sample, prints barcode labels on-site, and then hands the sample to the main laboratory. The LIMS has a dedicated interface for couriers accessible from a mobile device or laptop.

---

## Who Uses the Courier Workflow

| Role | Tasks |
|---|---|
| **Courier / mobile phlebotomist** | Collects the sample at the patient's location, labels the container, marks collection in the system |
| **Lab reception staff** | Receives the batch of samples handed over by the courier |
| **Collecting centre staff** | Can also fulfil the courier role for their centre's patients |
| **Lab manager** | Monitors courier performance via statistics |

---

## Overview of the Courier Workflow

```
Patient books a home visit or sample collection appointment
        ↓
Bill is raised (at the collecting centre or remotely) including home visit fee
        ↓
Courier travels to patient's location
        ↓
Courier opens the LIMS on a mobile device (courier interface)
        ↓
Courier scans or looks up the bill barcode
        ↓
Barcode stickers are printed on a portable label printer
        ↓
Sample is collected and labelled
        ↓
Collection is marked in the system
        ↓
Courier returns to the lab / drops samples at the collecting centre
        ↓
Courier records the handover to the lab in the system
        ↓
Lab receives and accepts the sample (standard reception workflow)
        ↓
Results processed and report approved
        ↓
Report printed at the collecting centre and given to the patient (or sent via SMS/email)
```

---

## The Courier Interface

The LIMS courier interface is designed for use on a **mobile device or tablet** and is accessible from a browser. It provides a streamlined set of screens specifically for the courier's tasks:

- **Collect Samples** — find the bill, generate labels, mark collection.
- **Hand Over Samples to Lab** — record the transfer of samples to the laboratory.
- **Print Reports** — print approved reports for the patient at the collecting centre.
- **View Reports** — view approved reports for patients whose samples were handled by the courier.
- **View Statistics** — see a summary of the courier's activity.

Access the courier interface via: **Courier (the delivery icon in the menu bar)** (or as directed by your administrator).

---

## Equipment Used by Couriers

| Equipment | Purpose |
|---|---|
| **Smartphone or tablet** | Access the LIMS courier interface via browser |
| **Portable barcode scanner** | Scan the bill barcode to look up the patient's order |
| **Portable label printer** | Print barcode stickers on-site at the patient's location |
| **Sample collection kit** | Tubes, needles, gloves, antiseptic, biohazard bags |

---

## Billing for Home Visit Services

When a home visit is ordered, a **home visit charge** is added to the lab bill at the time of booking. This fee compensates the courier for the travel and collection service and is separate from the investigation fees.

See [Laboratory Billing](https://github.com/hmislk/hmis/wiki/Laboratory-Billing) for how to add additional service charges, and [Collecting Centre Billing](https://github.com/hmislk/hmis/wiki/LIMS-Collecting-Centre-Billing) for pricing and credit details.

---

## Related Articles

- [Collecting Samples (Courier)](https://github.com/hmislk/hmis/wiki/LIMS-Courier-Collecting-Samples) — step-by-step sample collection
- [Handing Over Samples to the Lab](https://github.com/hmislk/hmis/wiki/LIMS-Courier-Handover-to-Lab) — recording the handover
- [Courier Report Printing & Viewing](https://github.com/hmislk/hmis/wiki/LIMS-Courier-Report-Printing) — printing approved reports

---

[Back to LIMS](https://github.com/hmislk/hmis/wiki/LIMS)
