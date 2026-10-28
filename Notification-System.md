# Notification System

CareCode HMIS sends in-system notifications to staff when certain events happen, for example when a ward raises a medicine request, a transfer is issued or a patient is discharged. Users choose which events they want to hear about by **subscribing** to them.

## Reading your notifications

The bell icon in the top bar shows how many notifications you have not seen yet. Click it to open your notifications.

On the notifications page you can:

- Filter the list with **Today Only**, **Cancelled Bills Only**, **Seen** (All / Unseen / Seen) and **Show Cleared** (include notifications you cleared earlier), then click **Filter**
- Click **Go** on a notification to open the request or bill it is about
- **Remove** a single notification, or **Clear Listed** to clear everything currently listed. Cleared notifications can be brought back with **Restore**.

## Choosing which notifications a user receives

**Path:** Administration → **Manage Users** → select the user → **Manage User Subscriptions**

1. Choose the **Department** the subscription applies to. Tick **Subscribe across all departments** for staff who follow every department (for example a guest relations officer).
2. Choose the **Subscription to Add** and click **Add Subscription**.
3. Use **List Subscriptions** to see the user's subscriptions, **Move Up** / **Move Down** to order them, and **Remove** to drop one.

### Events you can subscribe to

- Purchase order request and purchase order approval
- Inpatient order (medicine) request
- Transfer request, transfer issue and direct issue
- Bill cancellation
- Float transfer request
- Inpatient room added, room changed and room discharge
- Inpatient clinical, nursing, physical and administrative (final) discharge
- Inpatient final bill created and final bill approved

Some events also have SMS and email versions, which go through the SMS gateway or email settings. See [SMS Templates and Gateway](Admin-SMS-Templates-and-Gateway).

## Related

- [SMS Notifications for Channelling](SMS-Notifications-Channelling)
- [Real-Time Push Notifications (developer)](Real‐Time-Push-Notifications-Using-WebSocket)
