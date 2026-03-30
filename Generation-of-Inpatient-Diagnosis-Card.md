## Overview

A Diagnosis Card is a clinical document that summarizes all patient-related medical information recorded from admission to discharge.
It includes all relevant medical information such as history, diagnoses, treatments, vital signs, clinical notes, and discharge medications

_Note: This document includes only clinical data and does not include financial data such as invoices or final bills._

## Background

This feature was originally requested by:

- Roseth Hospital
- Ruhuna Hospital

The goal is to provide a structured and complete clinical summary of a patient’s hospital stay.

## Prerequisites for Generating a Diagnosis Card

To generate a Diagnosis Card, the following data must be recorded:

- Admission-related Data
    - Data recorded when admitting a patient (BHT No: RHD/Normal/Ward 27)

- Clinical Data of the patient
   - Patient history (Medical Conditions, Medications, Surgical Conditions, Allergies)
   - Clinical notes
   - Ward Medications
   - Discharge Medications
   - Diagnoses
   - Procedures

***

## 🧭 Step 1: Access Patient Admission

`Navigate to: Inward → Search → Admission → Select an active (non-discharged) admission → Inpatient Dashboard (Bed Icon)`

<img width="1920" height="448" alt="image1" src="https://github.com/user-attachments/assets/9b57faa3-c23c-4be1-ae4b-000e0fdb8ac3" />

### Inpatient Dashboard

<img width="1920" height="1002" alt="image (1)" src="https://github.com/user-attachments/assets/f377e23b-dbe5-4845-8312-349f033439a0" />


## 🩺 Step 2: Add Clinical Data

- All clinical data must be recorded before generating the Diagnosis Card.

### 1. Patient History

`Path: Inpatient Dashboard → Clinical Data → Patient History`

<img width="1920" height="1007" alt="image (2)" src="https://github.com/user-attachments/assets/a4a47265-757e-4807-8871-2d035de55199" />

<br />

- This section records long-term and patient-specific medical information, not details specific to the current admission.

Example:

- Fever (current issue) → ❌ Not recorded here
- Hypertension → ✅ Recorded here

### 1(a). Demographic Data

<img width="1920" height="1004" alt="image (3)" src="https://github.com/user-attachments/assets/57ebbcf3-2bff-4ee0-896b-72f40d239894" />

- This tab includes the basic patient identification and personal details.

- Types of Data
   1. Permanent Data 
      - Rarely changes
      - Example: Date of Birth (DOB)
   2. Semi-Permanent Data
      - May change occasionally
      - Examples: 
         - Name
         - Gender
         - Address

_⚙️ Note: These fields can be configured via application settings based on hospital requirements._

### 1(b). Medical Conditions

<img width="1920" height="1004" alt="image (4)" src="https://github.com/user-attachments/assets/ae7fb9d7-253d-437c-8863-6da7c595ab0a" />


- This tab includes long-term or chronic conditions of the patient.
- Examples:
   - Hypertension (High Blood Pressure)
   - Diabetes Mellitus
   - Bronchial Asthma
   - Heart Disease

- These belong to the Electronic Medical Records (EMR)

👉 See: [How to Add Medical Conditions](https://github.com/hmislk/hmis/wiki/How-to-Add-Medical-Conditions)

### 1(c). Medications

<img width="1920" height="1003" alt="image (8)" src="https://github.com/user-attachments/assets/be91177c-bb25-4aec-9d98-43e57a2ae872" />


- To records the long-term medications taken by the patient.

_❗ Medications prescribed for the current admission are NOT included here._

**Fields:**
- Medicine Name
- Dose (e.g., 5 / 10 / 25 / 50)
- Strength Unit (mg, tablet, etc.)
- Frequency (once/twice/thrice)
- Duration (1 week/ 2 weeks)

### 1(d). Surgical Conditions

<img width="1920" height="1004" alt="image (9)" src="https://github.com/user-attachments/assets/c68750c6-3e19-44e9-b112-0a3799026c37" />

- To record previous surgeries or procedures undergone by the patient.

👉 See: [How to Add Surgical Conditions(Procedures)
](https://github.com/hmislk/hmis/wiki/How-to-Add-Surgical-Conditions(Procedures))

### 1(e). Allergies

<img width="1920" height="998" alt="image (10)" src="https://github.com/user-attachments/assets/f82211c1-a06b-4652-bdaf-a8486a74a50c" />


- To record any allergies that patient may have:

   - Drug allergies
   - Food allergies
   - Environmental allergies

