**Path:**

Inward > Services & Items > Add Timed Services

**1. Search and Select BHT**

You can search using the patient's name or the BHT number. Any timed services
already added for this admission load immediately in the **Consumed Timed
Service** list below — you don't need to add a new service first to see them.

*Previously added timed services listed immediately on opening the page for a
patient (patient details redacted).*
![Previously added timed services listed on load](images/23836-fixed-existing-services-on-load.png)

**2. Select a timed service**

**3. Enter Start Time**

**4. Select "Add Service"**


**5. Stop the service when it ends**

Press **Stop** on the service's row. The current time becomes its **Stopped
Time**, the charge is worked out up to that moment, and the service stays on
the bill. The **Stop** button only shows on a service that is still running.

To record an earlier end time, enter the **Stopped Time** yourself and press
**Update** instead.

A timed service with no Stopped Time is still running and keeps adding to the
charge. When the patient is discharged, any service still running is stopped
at the discharge time and charged up to then.

![Running service with Stop and Delete buttons; stopped service with Delete only](images/23940-add-timed-services-stop-delete.png)

*The running Nebulization service (no Stopped Time) has a **Stop** button. The Oxygen service has already been stopped, so it shows only **Update** and **Delete**. Staff names are masked.*

**6. Delete only a service entered by mistake**

Press **Delete** only when the service should never have been added, for
example the wrong service or the wrong patient. A confirmation asks first.
After you confirm, the service and its charge leave the bill and drop off the
list. The system records who deleted it and when.

![Delete confirmation for a timed service](images/23940-delete-timed-service-confirm.png)

*Delete always asks for confirmation and reminds you to press Stop if the service has simply ended.*

> **Stop or Delete? Do not say "Remove".**
>
> | You want to… | Press | What happens |
> |---|---|---|
> | End a service that was really given | **Stop** | It stays on the bill, charged up to the Stopped Time |
> | Undo a service entered by mistake | **Delete** | It and its charge leave the bill and the list |
>
> "Remove" could mean either one, so the system no longer uses that word for
> timed services. When you report a problem or train staff, say **Stop** or
> **Delete**.

**Note: a checked service is locked.** Once a cashier has checked the timed
service's bill (see
[Inpatient Interim Bills — Timed Service Charges: Checking](Finance-Inpatient-Interim-Bills#timed-service-charges--checking)),
its times can no longer be edited and it cannot be deleted. Uncheck it first if
a correction is needed.


[Back](https://github.com/hmislk/hmis/wiki/Inward)