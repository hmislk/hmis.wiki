# Channel Reports Overview

The Channelling module includes a comprehensive set of reports covering session activity, booking volumes, revenue, consultant performance, and patient attendance. All reports are accessed from the Reports menu item.

## Navigation

**Channelling → Reports**

Path: `/channel/channel_reports`

> Requires the **ChannelReports** privilege.

---

## Report Categories

### Session and Volume Reports

| Report | Description |
|---|---|
| Daily Session Counts | Number of sessions held per day across all consultants |
| Daily Doctor Counts | Per-consultant session and patient counts for a day |
| Category Session Counts | Session counts grouped by session category |
| Consultant Monthly Counts | Monthly summary of sessions and patients per consultant |
| Channel Schedule Report | Overview of all scheduled sessions for a period |

### Booking and Attendance Reports

| Report | Description |
|---|---|
| Booking Summary | Total bookings by date, consultant, or speciality |
| Absent Patients Report | Patients who were booked but did not attend |
| Staff Booking Summary | Which staff members made which bookings (for performance tracking) |
| Report by Consultant | All bookings for a specific consultant over a period |
| Past Bookings Summary | Historical booking data |

### Financial Reports

| Report | Description |
|---|---|
| Channel Payment Session | Payments collected per session |
| Channel Payment Session by Dates | Payment summary for a date range |
| Income Reports | Channelling income by period, consultant, or speciality |
| [Channel Income Daily Summary](Channel-Income-Daily-Summary) | Income by appointment date, with one column per payment method (Income Reports → Channel Income Daily Summery) |
| [Income From Card Payments](Channel-Income-From-Card-Payments) | Card-paid bills with card amount, last four digits and bank (Income Reports → Income From Card Payments) |
| [Summary Collection Report](Channel-Summary-Collection-Report) | A cashier's shift-end collection, grouped by payment method (Income Reports → Service Category User Shift Wise) |
| Doctor Fee Summary | Consultant fee dues and payment status |
| Agent Booking Report | Bookings made through each agency |

### Operational Reports

| Report | Description |
|---|---|
| Doctor Session View | Session-by-session activity for a consultant |
| Channel Doctor Session Report | Detailed report of a consultant's sessions |
| Session Instance Report | Per-instance details including booking count and status |
| All Doctor Channel Bookings | Aggregated view across all consultants |

---

## Running a Report

1. Navigate to **Channelling → Reports**.
2. Select the report from the left-side list or navigation panel.
3. Set the filter parameters:
   - Date range (From / To). If you clear a date, the report uses today: an empty From means the start of today and an empty To means the end of today.
   - Speciality (optional)
   - Consultant (optional)
   - Institution / Site (if multi-site)
4. Click **Generate** or **Search**.
5. The report renders on screen. Use **Print** or **Export** for a printable or downloadable version.

---

## Channel Analytics Dashboard

For high-level KPIs and trend graphs, see the [Channel Analytics Dashboard](Channel-Analytics-Dashboard).

**Channelling → Channel Analytics**

---

## Related Articles

- [Channel Analytics Dashboard](Channel-Analytics-Dashboard)
- [Channel Pay Doctor](Channel-Pay-Doctor)
- [Channel Agent Payments](Channel-Agent-Payments)
- [Channelling Overview](Channelling-Overview)
