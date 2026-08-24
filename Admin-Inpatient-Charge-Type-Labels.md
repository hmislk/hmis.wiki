# Admin — Inpatient Charge Type Labels

Charge Type Labels allow administrators to customise the display names of inpatient charge categories on bills and reports. Instead of showing the internal enum name (e.g., `RoomFacilityCharge`), the bill can show a human-readable label (e.g., "Room Charges").

**Page:** `Admin → Manage Inpatient Services → Charge Type Labels → Manage Charge Type Labels`  
**XHTML:** `/inward/inward_charge_type_labels.xhtml`  
**Controller:** `InwardChargeTypeLabelController`  
**Privilege:** `InwardAdministration`

---

## Background

The `InwardChargeType` enum has over 100 values representing different categories of inpatient charges (room rent, timed services, surgery, professional fees, pharmacy, lab, etc.). By default these appear on bills using their internal names. The Charge Type Labels feature maps each enum value to a custom display string.

This is particularly useful when:
- The hospital uses different terminology than the system default
- Labels need to be in a local language
- Multiple enum values should be grouped under one label on a printed bill

---

## Configuration

Each label record maps:

| Field | Notes |
|---|---|
| Charge Type | The `InwardChargeType` enum value |
| Label | Custom display text to show instead |
| Institution | Optional — apply the label only at a specific institution |

---

## Editing is only possible from this page

These labels are stored as `ConfigOption` entries (key prefix `Inward Charge Type Label - `), which used to also be reachable and editable from the generic **Admin → Application Options** screen. Editing from there created two out-of-sync places to change the same value, so that screen now locks these keys — the Edit/Delete buttons are replaced with a "Managed on Inward Charge Type Labels page" note and any attempt to edit, delete, or CSV-import over one of these keys from Application Options is rejected server-side too:

![Application Options screen showing an Inward Charge Type Label key locked with an "Edit this label from Inward > Inward Charge Type Labels instead" note, in place of the usual Edit/Delete buttons](images/23257-application-options-locked.png)

To change a label, always use this page (`inward/inward_charge_type_labels.xhtml`) — never Application Options. (Issue [#23257](https://github.com/hmislk/hmis/issues/23257).)

---

## Context

Issues [#19928](https://github.com/hmislk/hmis/issues/19928) and [#19930](https://github.com/hmislk/hmis/issues/19930) introduced the charge type label system to support customised bill layouts across multiple deployment sites.

---

## Related Articles

- [Admin — Inpatient Module Configuration Overview](Admin-Inpatient-Module-Configuration-Overview) — navigation overview
- [Inpatient — Final Bill Generation](Inpatient-Final-Bill-Generation) — labels appear on the final bill
