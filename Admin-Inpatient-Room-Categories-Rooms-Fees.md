# Admin — Room Categories, Rooms, and Room Fees

Room configuration is a three-level hierarchy: **Room Category** (facility type) → **Room** (physical room) → **Room Fee** (charge for occupying that room). All three must be configured for a room to be available during admission.

**Pages:** All under `Admin → Manage Inpatient Services → Rooms`  
**XHTML:** `/inward/inward_room_category.xhtml`, `/inward/inward_room.xhtml`, `/inward/inward_room_facility.xhtml`  
**Controllers:** `RoomCategoryController`, `RoomController`, `RoomFacilityChargeController`  
**Privilege:** `InwardAdministration`

---

## Level 1 — Room Categories (Facility Categories)

Room categories define the ward or facility type — for example, Single AC Room, Double Room, General Ward, ICU, HDU, Labour Room.

| Field | Notes |
|---|---|
| Name | Category name shown on admission and occupancy screens |
| Code | Short identifier |
| Description | Optional description |

Room categories group rooms for reporting (e.g., room income by category) and for filtering the room auto-complete on the admission form.

---

## Level 2 — Rooms

Each room is a physical room or bed belonging to a room category.

| Field | Notes |
|---|---|
| Name | Room number or name (e.g., "Room 101", "Ward Bed 5") |
| Code | Short code |
| Room Category | The category this room belongs to |
| Floor / Ward | Location reference |
| Active | Toggle to deactivate a room temporarily (e.g., during renovation) |

---

## Level 3 — Room Fees (Room Facility Charges)

Room fees define how much it costs to occupy a specific room per day. A room can have multiple fee records (e.g., different rates for different patient types or seasons).

| Field | Notes |
|---|---|
| Name | Fee description (e.g., "Single AC Room — Per Day") |
| Room | The room this fee applies to |
| Fee | Daily charge amount |
| Category | Links to room category for classification |

The **Room Fee** is what appears in the room auto-complete on the admission form. Staff select the room fee (not the room directly), so the fee is already known at admission.

---

## How Room Fees Are Charged

Room fees are implemented as **Timed Services** — they accrue per unit of time (usually per day) that the patient occupies the room. The charge is calculated from admission time to discharge time, split correctly on room changes. See [Admin — Inpatient Timed Services](Admin-Inpatient-Timed-Services).

---

## Related Articles

- [Admin — Inpatient Timed Services](Admin-Inpatient-Timed-Services) — how room fees accrue over time
- [Inpatient — Room Occupancy and Vacancy](Inpatient-Room-Occupancy-and-Vacancy) — using rooms in operation
- [Inpatient — Room Change and Guardian Room Change](Inpatient-Room-Change-and-Guardian-Room-Change) — fee split on room change
- [Admin — Inpatient Module Configuration Overview](Admin-Inpatient-Module-Configuration-Overview) — navigation overview
