# Source register

All three sources were accessed on December 3, 2026. Each exact destination returned HTTP 200.

| Source | Provenance and use | Material limitation |
| --- | --- | --- |
| [IETF RFC 5545, section 3.8.2.7](https://www.rfc-editor.org/rfc/rfc5545.html#section-3.8.2.7) | IETF Standards Track specification, September 2009, official RFC Editor copy. Supports the distinction between calendar events that participate in busy-time searches and events that remain transparent to them. | The data format does not define the booking service, synchronize channels or establish site coverage. |
| [Microsoft Learn, Add team members to Bookings](https://learn.microsoft.com/en-us/microsoft-365/bookings/add-staff?view=o365-worldwide) | First-party Shared Bookings documentation, last updated April 10, 2025. Supports the calendar-availability setting and the noted restriction on sharing free/busy data for staff outside the Microsoft 365 tenant. | Applies to the configuration described. It provides no evidence of an operator's configuration or inter-channel booking behavior. |
| [PostgreSQL 18 documentation, Constraints on Ranges](https://www.postgresql.org/docs/18/rangetypes.html#RANGETYPES-CONSTRAINT) | First-party versioned reference, §8.17.10. Shows exclusion of overlapping ranges for the same resource using an equality and overlap constraint. | A database example. Travel, retries, holds, availability policy, customer communications and deployment are outside its scope. |
