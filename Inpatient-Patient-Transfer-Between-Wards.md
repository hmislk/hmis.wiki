# Inpatient — Patient Transfer Between Wards

**Initiate page**: `/inward/inward_transfer_initiate.xhtml`
**Reached from**: [Inpatient Dashboard](Inpatient-Admission-Profile-Dashboard) → Room Management → **Initiate Transfer**
**Privileges**: `InwardRoomTransferInitiate` (initiate side), `InwardRoomPatientAccept` (accept side).
**Controller**: `PatientTransferController`.

A two-step workflow that moves an admitted patient from one department / ward to another, with a hand-off confirmation by the receiving department. The transfer is recorded as an audit-able event — not just a silent room change.

> Use **Room Change** when the patient stays under the same department / ward but just changes bed or room. Use **Transfer** when responsibility moves to a different department, ward, or unit.

## Workflow

```
Ward A (sending)                       Ward B (receiving)
─────────────────                      ─────────────────────
1. Initiate Transfer  ──────────────►  2. Pending request appears
   (patient still in Ward A's bed)        in Ward B's "Accept Patients" list

                                       3. Receiving nurse opens
                                          Accept Patients → pick the request

                                       4. Pick a room in Ward B and confirm

5. Old PatientRoom closes  ◄────────── 6. New PatientRoom opens in Ward B
   automatically                          with start time = accept time
```

The hand-off is **not automatic**. Until Ward B accepts, the patient is still in Ward A's bed and continues to accrue Ward A's charges. This matches real-life: the patient is physically still there until the new ward is ready.

## Initiate side

### 1. Find the admission

Same patient-search as the Room Change page: Institution dropdown, then BHT/name/PHN autocomplete.

### 2. Choose the target department / ward

Pick the destination from a dropdown. Your initiate privilege controls what destinations you can pick.

### 3. Reason / comments

Free text. Typical entries: "Step down from ICU", "Surgical case — transfer to surgical ward", "Patient requested change of ward".

### 4. Initiate

Pressing **Initiate** creates a transfer request. It appears in the receiving department's pending list. The Inpatient Dashboard shows the transfer state on the source admission until it is accepted or rejected.

## Accept side

The receiving department uses the **Accept Patients** button on the Inpatient Dashboard (visible only when there are pending requests for the user's department, gated by privilege `InwardRoomPatientAccept`).

The accept flow:

1. Open the list of pending requests.
2. Pick the patient to accept.
3. Choose a target room in the receiving ward.
4. Confirm.

On acceptance:

- The old `PatientRoom` closes at the timestamp of accept.
- A new `PatientRoom` opens in the new department/room with the same accept timestamp.
- The admission's owning department (and any per-department reporting) follows.

## Rejection / cancellation

If the receiving ward cannot accept (no bed, change of plan), the request can be rejected; the patient remains in the source room with no change. The initiator can also cancel a pending request before it is actioned.

## Billing implications

- Charges already on the old room remain on the admission — they are not transferred away.
- Future timed services pick up the new room's rates after the accept timestamp.
- Professional fees are not automatically reassigned to the new consultant — re-issue them under the new consultant if needed (see [Inward Professional and Surgery Payments](Inward-Professional-and-Surgery-Payments)).

## See also

- [Inpatient — Room Change and Guardian Room Change](Inpatient-Room-Change-and-Guardian-Room-Change)
- [Inpatient — Room Occupancy and Vacancy](Inpatient-Room-Occupancy-and-Vacancy)
- [Inpatient Admission Profile (Dashboard)](Inpatient-Admission-Profile-Dashboard)
