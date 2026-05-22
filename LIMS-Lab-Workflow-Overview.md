# Lab Workflow Overview

This article describes the end-to-end journey of a laboratory test — from the moment a doctor orders it through to the patient receiving the final report. Understanding this lifecycle helps every role in the lab know what happens before and after their own step.

---

## The Complete Test Lifecycle

```
Doctor orders test
        ↓
  Bill is generated (with barcode)
        ↓
  Sticker barcodes printed at phlebotomy
        ↓
  Sample collected from patient
        ↓
  Sample transported to the lab
        ↓
  Sample received & accepted at the lab
        ↓
  Analysis performed (automated via analyzer, or manual)
        ↓
  Results entered / received from analyzer
        ↓
  Report reviewed and approved by authorised MLT
        ↓
  Hard copy printed / SMS / Email sent to patient
        ↓
  Report distributed or handed over
```

---

## Stages in Detail

### 1. Test Ordering
A doctor or ward nurse orders one or more investigations for a patient. The system creates a bill that records which tests have been requested, the ordering doctor, and the patient's details. A barcode number is assigned to the bill at this point.

### 2. Barcode & Sticker Generation
At the phlebotomy area, the collector scans or looks up the bill and generates adhesive sticker barcodes — one per sample container required. Each sticker carries the patient name, test name, and a unique barcode. See [Barcode Generation & Sticker Printing](https://github.com/hmislk/hmis/wiki/LIMS-Barcode-Generation).

### 3. Sample Collection
The collector takes the labelled containers and collects the sample from the patient (blood draw, urine, swab, etc.). The system records the collection timestamp and the collector's identity. See [Sample Collection](https://github.com/hmislk/hmis/wiki/LIMS-Sampling).

### 4. Transport to the Lab
The collected samples are transported to the relevant laboratory department. For tests sent to an external reference lab, the system tracks the outsourcing details separately.

### 5. Sample Reception at the Lab
The lab technician scans the barcode and accepts the sample. If a sample is unfit (haemolysed, insufficient volume, wrong container), it is rejected and a recollection can be requested. See [Receiving Samples at the Lab](https://github.com/hmislk/hmis/wiki/LIMS-Receiving-Samples-at-the-Lab).

### 6. Analysis
- **Automated tests**: The analyzer receives the test order from the middleware, runs the analysis, and sends results back automatically. The system records the result against the patient's report without manual data entry.
- **Manual tests**: The MLT searches for the patient's report, enters the results for each parameter, and saves.

See [Generation of Reports](https://github.com/hmislk/hmis/wiki/LIMS-Generation-of-Reports).

### 7. Result Review & Approval
Before a report can be printed or sent to the patient, an authorised user (typically a senior MLT or pathologist) reviews the results and approves the report. If the results contain critical values, the system can flag them for urgent clinical review. Once approved, no further edits are possible without cancelling the authorisation. See [Result Flags & Critical Values](https://github.com/hmislk/hmis/wiki/LIMS-Result-Flags-and-Critical-Values).

### 8. Report Delivery
After approval, the system can:
- Print a hard-copy report
- Send an SMS to the patient's mobile number with a link to view results online
- Send an email with a PDF attachment
- Make the report available on the patient web portal and mobile app

See [Issuing Reports](https://github.com/hmislk/hmis/wiki/LIMS-Issuing-Reports), [Sending SMS](https://github.com/hmislk/hmis/wiki/LIMS-Sending-SMS), [Sending Emails](https://github.com/hmislk/hmis/wiki/LIMS-Sending-Emails).

### 9. Handover Tracking
When a hard copy is handed to a patient or sent to a collecting centre, this can be recorded in the system so that the lab has a complete audit trail of who received the report and when.

---

## Special Workflow Variants

| Scenario | Difference from standard workflow |
|---|---|
| **Microbiology** (culture, sensitivity) | Uses a special report layout with organism groups and antibiotic sensitivity dropdowns. See [Microbiology Overview](https://github.com/hmislk/hmis/wiki/LIMS-Microbiology-Overview). |
| **Collecting centre** | Bill is raised at a remote collection point; sample and billing details reach the main lab via the system. |
| **Courier / home collection** | A courier visits the patient's home, collects the sample using a mobile device, prints barcodes on-site, and hands the sample to the lab. See [Courier Workflow](https://github.com/hmislk/hmis/wiki/LIMS-Courier-Overview). |
| **Outsourced / reference lab** | Sample is sent to an external lab; outsourcing cost and result are tracked in the system. |
| **Sample separation** | A single collected sample is divided into multiple sub-samples (aliquots) for different departments. See [Sample Separation](https://github.com/hmislk/hmis/wiki/LIMS-Sample-Separation). |
| **Bypass sample workflow** | Some tests can be configured to skip the sample collection and reception steps; results can be entered directly after billing. |

---

## Key Roles

| Role | Primary responsibilities in LIMS |
|---|---|
| **Receptionist / Billing staff** | Create the lab bill and order tests |
| **Phlebotomist / Collector** | Generate barcodes, collect samples, mark collection |
| **Lab Technician (MLT)** | Receive samples, run analysis, enter results, approve reports |
| **Pathologist / Senior MLT** | Final report authorisation |
| **Courier** | Home/remote sample collection, hand over to lab |
| **Lab Administrator** | Configure investigations, report formats, analyzers, collecting centres |

---

[Back to LIMS](https://github.com/hmislk/hmis/wiki/LIMS)
