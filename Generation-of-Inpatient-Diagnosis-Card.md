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

👉 See: [How to Add Medical Conditions](https://github.com/hmislk/hmis/wiki/How-to-Add-Medical-Conditions(Diagnosis))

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


***

### 2. Clinical Notes
`Path: Inpatient Dashboard → Clinical Data → Clinical Notes`

<img width="1920" height="255" alt="image (11)" src="https://github.com/user-attachments/assets/e9ee27a7-6bd2-4edb-b51b-5aa64f2ed61f" />

#### 🔐 Access Control

- If it says, you don't have privileges:
   1. Assign required privileges to the user for the relevant department
   2. Logout and login again

<img width="1920" height="996" alt="image (12)" src="https://github.com/user-attachments/assets/15b3b202-c6ce-4b6e-8a44-08e8d77044d4" />

<img width="1919" height="1006" alt="image (13)" src="https://github.com/user-attachments/assets/4117a1f2-1c69-4503-ac33-8498b29b1698" />

- Clinical Notes capture doctor/consultant observations during patient visits.
- Typically recorded:
   - Morning rounds
   - Evening visits (if applicable)

✅ These notes are essential for generating the Diagnosis Card.

#### Adding Clinical Notes

<img width="1920" height="450" alt="Screenshot 2026-03-30 172347" src="https://github.com/user-attachments/assets/a0a824fb-97dd-42bb-9077-bf38e7a8da65" />

- Click “+ New Clinical Assignment” and fill in:

   1. Complaints & History
   2. Vital Signs
      - Weight
      - Height
      - BMI
      -Temperature
      - Blood Pressure (BP) - Normal range: 80–120 mmHg
      - Pulse Rate (PR) - Normal range: 72–86 /min
      - SpO₂ (Oxygen Saturation)
         - Measures oxygen level in blood
         - Normal: 95–100%
         - Below 90%: Requires medical attention
      - Respiratory Rate (RR) - Normal range: 16–20 /min

   3. Diagnoses
   4. Procedures
   5. Plan of Action

***

### 3. Ward Medications

`Path: Inpatient Dashboard → Clinical Data → Ward Medications`

- Records all medications administered during the hospital stay

***

### 4. Medicine Timeline

`Path: Inpatient Dashboard → Clinical Data → Medicine Timeline`

- Displays chronological medication history

<img width="1917" height="569" alt="Screenshot 2026-03-30 172627" src="https://github.com/user-attachments/assets/61a0b174-a278-4db5-829f-0a372bb0f8e2" />

***

### 5. Discharge Medications

`Path: Inpatient Dashboard → Clinical Data → Discharge Medications`

- To records medications prescribed at the time of discharge

<img width="1920" height="991" alt="image (14)" src="https://github.com/user-attachments/assets/25bb8387-183d-4032-8229-ca783f18204a" />

***

### 6. Diagnosis Card

`Path: Inpatient Dashboard → Clinical Data → Diagnosis Card`

- Now let’s see how to generate the Diagnosis Card for the above patient with the added records.

***

## 🧾 Step 3: Create a Diagnosis Card Template

`Navigate to: EMR (🩺Icon) → Settings → Documents tab → Add new Document Template`

<img width="1920" height="998" alt="image (15)" src="https://github.com/user-attachments/assets/4a7b3e24-5948-46e8-b922-5713eab89a26" />


### Steps:  

- Enter template name 
- Select template type - InpatientDiagnosisCard/Prescription/Medical Certificate/etc. 
- Use placeholders listed under "Available Placeholders" 
   - These will be dynamically replaced with actual data 
- Optionally: 
   - Use AI tools to generate template content using placeholders 
- Paste into :Template Content" box 
- Click Save Template 

***

## 🧾 Step 4: Generate Diagnosis Card

`Navigate to: Inpatient Dashboard → Clinical Data → Diagnosis Card`

<img width="1943" height="995" alt="image (16)" src="https://github.com/user-attachments/assets/d66bf752-20ab-4130-82da-0c2cbf8bbe8a" />

### Steps:

- Select template from drop-down
- Click on "Generate"
- Click "Edit" if changes are needed
- Click "Save"

***

## 🤖 Step 5: Generate with AI

<img width="1917" height="977" alt="image (17)" src="https://github.com/user-attachments/assets/4f19b2e9-af05-40ef-b188-a40a5b436792" />

### Steps:

- Click on “Generate with AI”
- System auto-generates the Diagnosis Card using available data
- Click on “Edit” if required to make changes on the generated content
- Save the final version after modifications

***

## 📋 Built-in AI Instruction Templates

The template content box does not hold a visual layout — it holds **AI instructions** that tell the AI how to format the card. The system sends these instructions together with the patient's clinical data to the AI, which produces the final HTML card.

When no template is selected, the system uses a default general-purpose format. For specialised cards (e.g. surgery), create a template with the instructions below.

***

### Surgery Diagnosis Card Template

**Template Name:** Surgery Diagnosis Card  
**Template Type:** InpatientDiagnosisCard

Copy the following text exactly into the **Template Content** box when creating the template:

```
SURGERY DIAGNOSIS CARD — AI GENERATION INSTRUCTIONS

Use these instructions to generate a professional surgical diagnosis card in HTML format.

OUTPUT RULES:
- Output ONLY the HTML table markup. No markdown fencing, no explanations, no preamble.
- Use inline CSS styles on every element. Self-contained, suitable for printing on A4.
- Use a single <table> layout.
- OMIT any section entirely if it has no meaningful data — do NOT leave empty rows.
- NEVER fabricate, infer, or add any clinical data not explicitly provided.

HEADING:
- The main card title must be the surgery/procedure name (from SURGERIES / OPERATIONS), rendered in large bold text.
- Below the procedure name, show the institution name in bold.
- Do NOT use a generic title like “Diagnosis & Treatment Card”.

CARD STRUCTURE (in this exact order, omit any section with no data):
1. Header — Institution name (bold, centered), Procedure name as main title (large bold)
2. Patient row — Name, Age, Sex, BHT, DOA, DOD, Ward
3. Surgeon and Anaesthetist names (clearly labelled)
4. Pre-operative Diagnosis
5. Operation Performed — procedure name in <b>bold</b>
6. Operative Findings / Notes
7. Past Medical History — OMIT if “No significant past history”
8. Past Surgical History — extract from past medical history data if any surgical history mentioned; OMIT if none
9. Regular / Routine Medications — OMIT if none
10. Allergies — OMIT COMPLETELY if “No known allergies”
11. Post-operative Investigations — OMIT if none
12. Post-operative Ward Medications (Rx) — OMIT if none
13. Discharge Medications (DRx) — OMIT if none
14. Discharge Condition, Follow-Up Plan, Activity Instructions, Diet Instructions — each as a separate labelled row; OMIT any that are empty
15. Danger Signs — always include: “Return immediately if: Fever >38°C | Wound redness/swelling/discharge | Severe pain | Difficulty breathing | Bleeding”
16. Footer row — Discharge Date, Surgeon Signature

FORMATTING:
- Section header cells: background #1a3a5c, white text, bold, font-size 11px
- Allergies and Danger Signs header cells: background #c0392b, white text, bold
- Procedure/surgery names: always wrapped in <b>...</b>
- DOD showing “(still admitted)”: render in orange color
- Alternating light background (#eef3f9) on patient demographic rows
- Font: Arial, sans-serif, 12px base
- Table border: 2px solid #1a3a5c, border-collapse: collapse, width 100%
```

#### How to add this template

1. Navigate to: **EMR (🩺 icon) → Settings → Documents tab → Add new Document Template**
2. Enter **Template Name:** `Surgery Diagnosis Card`
3. Select **Template Type:** `InpatientDiagnosisCard`
4. Paste the text above into the **Template Content** box
5. Click **Save Template**

Once saved, the template will appear in the **Select Template** dropdown on the Diagnosis Card page. When selected and **Generate** is clicked, the AI uses these instructions to produce a surgery-specific card with the procedure name as the heading, surgical team details, and all relevant sections.