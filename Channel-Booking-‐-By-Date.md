**Path:**

Channelling > Channel Booking - By Date

![screencapture-qa-carecode-org-coop-test-faces-channel-channel-booking-by-date-xhtml-2025-03-11-23_38_16](https://github.com/user-attachments/assets/92e2501e-c084-4e0b-8d27-b8cefdf5d3d1)

**1. Select Date Range**

When a date range is selected, all available sessions will be displayed

**2. Search and select required consultant and session**

**3. Enter Patient Information.**

If the patient is already registered, patient information will be filled in automatically. If not, enter the patient information manually.

If you type only the age (Years / Months / Days) and leave the date of birth empty, the system works out the date of birth from the age, and the receipt shows the age you entered.

![Gender / Age line on the receipt before the fix: Not Recorded](images/24951-before-age-not-recorded.png)

*Before: the age typed in Years was lost and the receipt said "Not Recorded".*

![Gender / Age line on the receipt after the fix: 30 Years](images/24951-after-age-shown.png)

*Now: the receipt shows the age that was typed.*

The session list refreshes by itself when an online (agent or API) booking arrives for one of the sessions on the screen. Bookings for other sessions do not refresh it, and when many online bookings arrive together the list refreshes at most once every two seconds, so menus and fields stay usable during busy periods. The session you selected stays selected, so the booking is added to that session, not to the first session in the list.

**4. Enter Payment Details**

Select an appropriate payment method and add a discount scheme(If Applicable).

If the patient is a foreigner, select "Mark Foreigner" 

**5. Enter Referral Details.**

You can enter the referring institution, doctor or center. (Optional)

Booking details will be listed at the very bottom.

![screencapture-qa-carecode-org-coop-test-faces-channel-channel-booking-by-date-xhtml-2025-03-11-23_46_15](https://github.com/user-attachments/assets/36d477bb-1a2a-416d-9857-3a1ff3f4de4c)

You have the option to add a normal booking or a reserved booking.

**6. Print Channel Bill**

If the payment was made, then this option will be available. If not, it will be available later after the payment is finalized.

![screencapture-qa-carecode-org-coop-test-faces-channel-channel-booking-by-date-xhtml-2025-03-11-23_48_23](https://github.com/user-attachments/assets/cea70209-2d70-4cd5-b05a-e3719ed1f387)

[Back](https://github.com/hmislk/hmis/wiki/Medical-Appointment-Channelling-Moudule)
