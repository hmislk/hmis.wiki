# Inpatient — Create a Diagnosis Card (no AI needed)

**Video:** [Create a diagnosis card without AI](https://youtu.be/V7nHxe-wUQw) (about 2 min)

A diagnosis card is a printable summary of an inpatient stay. You create it from a template (or a blank card), edit it, save it, then print it or download it as a PDF, Word or RTF file.

You do **not** need AI or an AI key. The **Create Diagnosis Card** button always works. **Generate with AI** is a separate, optional button (see [AI-Assisted Diagnosis Card](Inpatient-AI-Assisted-Diagnosis-Card)).

**Who:** doctors and nurses. The **Diagnosis Card** button on the Inpatient Dashboard needs the privilege `InwardDiagnosisCardView`.

---

## Open the Diagnosis Card page

1. Open **Inpatient → Search → Admissions**.
2. Type the patient's name in **Patient Name** (or the **BHT No**) and click **Search**.
3. On the admission, click **Inpatient Dashboard**.
4. In the **Clinical Data** section, under **Reports & Records**, click **Diagnosis Card**.

The page shows the patient, BHT, age/sex, admission date and ward at the top. Use **Back to Inpatient Dashboard** to return.

---

## Create a card

1. Under **Generate New Diagnosis Card**, pick a template in **Select Template (optional)**, for example **Inpatient Diagnosis Card**. Leave it on **-- Default --** for a blank card.
   - New templates not in the list? Click the refresh button next to it.
2. Click **Create Diagnosis Card**.
3. The message *"Diagnosis card created. Edit it, then Save, then View, then Print."* appears. The card opens in edit mode, with the patient's details filled in from the template.

No AI is used, and no clinical data leaves the system.

---

## Edit, save and print

1. Type in the card. The toolbar has **B** (bold), **I**, **U**, **• List**, **1. List**, **Undo** and **Redo**.
2. Click **Save**. The card appears in **Saved Diagnosis Cards** on the left.
3. Click **View** to see the finished card.
4. Click **Print**, **Download PDF**, **Word** or **RTF**. The envelope button sends it by email.
   - **Word** downloads a `.docx` file and **RTF** an `.rtf` file. Open either one in a word processor to edit or reformat the card.
   - Pictures in the card come along. A picture too large to include is left out, and the rest of the card downloads as normal.

To change a saved card later, click it in **Saved Diagnosis Cards**, click **Edit**, change it, and click **Save**. **Delete** removes the card after you confirm.

---

## AI is optional

- **Generate with AI** shows only when an AI key is set by the administrator. It builds the card with AI instead of the template.
- With no AI key, that button is hidden and the page says: *"AI generation is off (no AI key set). You can still create, edit, save and print cards."*
- Before this change, the only button needed an AI key, and without one users saw *"AI API key is not configured"*. That error no longer stops you creating a card.

---

## Related

- [AI-Assisted Diagnosis Card](Inpatient-AI-Assisted-Diagnosis-Card)
- [Generation of Inpatient Diagnosis Card](Generation-of-Inpatient-Diagnosis-Card) (recording the clinical data the card uses)
- [Discharge Summary and Diagnosis Card](Inpatient-Discharge-Summary-and-Diagnosis-Card) (templates and placeholders)
- [Video Library](Video-Library)
