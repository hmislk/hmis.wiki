# Investigation Items & Parameters

An **investigation item** (also called a parameter or component) is a single measurable field within an investigation. For example, a Full Blood Count investigation has items such as WBC, RBC, HGB, HCT, MCV, MCH, MCHC, and PLT. This article explains how to add and configure items for an investigation.

---

## Opening the format editor

Items are added in the investigation's report format.

1. Go to **Administration → Manage Lab Services → Manage Investigations** tab → **Manage Investigations**.
2. Select the investigation and click **Manage Format - Single Item**.

---

## Adding an item

1. In the **Add New ...** panel, click the kind of item:

| Button | What it adds |
|---|---|
| **Label** | Fixed text, such as a heading, a parameter name or a printed reference range |
| **Value** | A field the MLT fills in, such as the WBC result |
| **Calculation** | A value worked out from other values |
| **Flag** | Where the H / L or other message appears (see [Value Flags](LIMS-Admin-Value-Flags)) |
| **Image**, **Html**, **Analyzer Image** | A picture, formatted text, or an image sent by the analyzer |

2. Select the new item and fill in its details on the tabs (**Basic Details**, **Item Details**, **Value**, **Automation**, **Positioning**, **Font**, **Color and Layout**). The most used fields are below.
3. Click **Save**.

### Item details

| Field | Description |
|---|---|
| **Type** | The item type. You can change it here, for example to **AntibioticList** or **Antibiotic** for microbiology |
| **Value Type** | For a value: **Double** or **Integer** for numbers, **Varchar** for short text, **Memo** for long text, **List** for a choice from a list |
| **Sample**, **Container / Tube** | The sample and tube this item is measured on |

### Automation

Tick **Automated** and choose the **Analyzer** and **Machine** when the result comes from an analyzer. See [Analyzer Automation Mapping](LIMS-Admin-Analyzer-Automation).

### Approval checks

| Field | Effect |
|---|---|
| **Can NOT approve if Value is Empty** | The report cannot be approved until this value is filled in |
| **Can NOT approve if Value is below the absolute low value** | Blocks approval below **Absolute Low Value** |
| **Can NOT approve if Value is above the absolute high value** | Blocks approval above **Absolute High Value** |
| **Message to Display if ...** | The message shown when each check stops approval |

---

## Suggested values for a field

For a field with set answers (for example Positive / Negative):

1. From the investigation, click **Manage Valuesets**.
2. Choose the **Field**, type the **Value** and click **Add**. Repeat for each answer.
3. **Remove** deletes a value.

---

## Removing an item

Select the item in the format editor and click **Remove**.

---

[Back to LIMS Administration](https://github.com/hmislk/hmis/wiki/LIMS-Administration)
