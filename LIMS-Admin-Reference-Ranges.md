# Reference Ranges

A **reference range** is the normal expected value for a test parameter. HMIS handles reference ranges in two parts:

- **The printed range.** The range text the clinician reads on the report is part of the investigation's report format.
- **The H / L indicator.** The message beside an abnormal result comes from a **flag** rule that holds the low and high limits for each sex and age group.

There is no separate reference range list to fill in.

---

## Printing the range on the report

1. Go to **Administration → Manage Lab Services → Manage Investigations** tab → **Manage Investigations**.
2. Select the investigation and click **Manage Format - Single Item**.
3. Add or edit the label that holds the range text (for example "11.5 - 16.5 g/dL") and place it in the reference column of the format.
4. Click **Save**.

See [Report Formats](LIMS-Admin-Report-Formats) for working with the format editor.

---

## Showing H / L for abnormal results

1. Make sure the format has a **Flag** item next to the value. This is where the message appears.
2. From the investigation, click **Flags** and add one rule for each sex and age group. Ages are in days.
3. Set **From Value** and **To Value** to the normal range, **Message if Low** to "L" and **Message if High** to "H" (or a fuller message).

See [Value Flags](LIMS-Admin-Value-Flags) for every field.

### Example: haemoglobin, g/dL

| Patient group | Sex | From Age (days) | To Age (days) | From Value | To Value |
|---|---|---|---|---|---|
| Adult female | Female | 4380 | 43800 | 11.5 | 16.5 |
| Adult male | Male | 4380 | 43800 | 13.0 | 18.0 |

Add more rows for children and neonates as your laboratory requires. A patient who matches no rule gets no indicator.

---

## Tips

- Keep the printed range and the flag limits the same. When you change one, change the other.
- A flag rule needs a sex. Add one rule for **Male** and one for **Female**, even if the limits are the same.
- For text results such as "Positive / Negative", set the rule's **Max Value** and **Min Value** in the **Flag List** to the text that counts as high or low.

---

[Back to LIMS Administration](https://github.com/hmislk/hmis/wiki/LIMS-Administration)
