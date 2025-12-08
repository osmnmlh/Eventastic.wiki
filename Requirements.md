# Eventastic – Requirements Elicitation and Clarification

This document analyses the initial client description of **Eventastic** and derives a first, clarified version of the requirements for the backend event management system.  
The source description is reproduced and interpreted from the Eventastic specification provided by the client. :contentReference[oaicite:0]{index=0}


---

## Section A: Analysis of Ambiguities & Assumptions

This section identifies points in the client description that are vague, underspecified, or technically risky, and documents **explicit decisions** we will follow in this project.

### A1. Participant Authentication and Identity

**Ambiguity**  
The description states that participants *“view events and register”* but does not specify whether they must:  
- create an account and log in, or  
- register as “guests” by simply filling in a form using name and email.

**Risks**  
- Without authentication, it is harder for participants to track their registrations or correct mistakes.  
- With mandatory accounts, the user flow becomes more complex and heavier for a simple university-level system.

**Decision A1**  
For this project:

> **Participants will not be required to have user accounts or log in.**  
> Each registration is created through a public form and is identified by the participant’s email address and the event.

If later we need a “view my registration status” feature, it will be implemented by sending a unique link to the participant’s email rather than by username/password login.

---

### A2. “Student vs Non-student” Verification

**Ambiguity**  
The system has different prices for **Student** vs **Non-student** registrations, but the description does not define how “Student” status is verified.

**Risks**  
- If no verification exists, users may falsely choose “Student” to pay less.  
- Strong verification (e.g., integration with university systems) is outside the scope of the assignment and not mentioned in the original text.

**Decision A2**  

> The system will treat **Student / Non-student as a self-declared field** in the registration form.  
> No external validation service will be integrated. Administrators may manually audit or correct registrations based on external evidence (e.g., student card) if needed.

This keeps the backend design simple and consistent with the original scenario.

---

### A3. Maximum Number of Participants and Overbooking

**Ambiguity**  
The description mentions a **“maximum number of participants”** per event but does not specify:

- whether this limit applies to **registered** or only **paid** participants, and  
- what happens when the limit is reached (block registrations, waitlist, or overbooking).

**Risks**  
- If we count only **paid** registrations, we may oversell seats when multiple bank transfers arrive in a short time.  
- If we count all **registrations** (pending + paid), we may end up with many *pending* participants who never pay, and empty seats.

**Decision A3**  

> The system will use the **total number of registrations (pending + paid)** to enforce the maximum capacity.  
> Once the maximum number of registrations is reached, **new registrations will be blocked** for that event. No automated waitlist will be implemented in this version.

The responsibility to manage overbooking or manual exceptions remains with administrators.

---

### A4. Registration Phases and Date/Time Boundaries

**Ambiguity**  
The text defines three phases: **Early, Late, During Event**, each with different prices, but does not specify:

- exact rules when **dates overlap** or are misconfigured, or  
- what happens when the current date is outside all phases but still inside the overall registration period.

**Risks**  
- Misconfigured phases can lead to inconsistent pricing.  
- Participants might be allowed to register with no valid price if phase logic is unclear.

**Decision A4**  

> For each event, registration is only allowed within the **overall registration period** defined by the admin.  
> Inside that period, exactly **one active registration phase** must apply for any given date/time:
> - Phases must **not overlap** in time.
> - If no phase is active for the current moment, **registration is blocked** and the system informs the participant that registrations are closed.

The backend will validate phase configurations to avoid overlaps.

---

### A5. On-site Payments and Proof Handling

**Ambiguity**  
The description mentions that *“if the organization exceptionally allows payment on-site, proof of bank transfer is required and registered before entry”* but does not specify:

- how the system knows whether on-site payment is allowed for a given event,  
- how proof is represented in the system (file, note, flag).

**Risks**  
- Check-in operators might bypass normal payment flow without leaving a clear audit trail.  
- Inconsistent behavior per event if not controlled.

**Decision A5**  

> On-site payment will be a **per-event configuration flag** (`allowOnSitePayment`).  
> If enabled, the check-in interface will allow the operator to:
> - confirm that proof of bank transfer was presented (stored as a text note, optionally with a reference ID),  
> - mark the registration as paid,  
> - and then complete check-in.

No file upload of proof will be implemented at this stage; only structured notes linked to the registration.

---

## Section B: User Requirements (UR)

This section lists **functional requirements** from the perspective of each user type.  
Format: `UR-[Actor]-[Number]: Description`  
Actors:

- `ADMIN` – Administrator  
- `PART` – Participant  
- `CHECKIN` – Check-in Operator  

### B1. Administrator Requirements

| Requirement ID   | Actor              | Description                                                                                                                                                                                                 |
|------------------|-------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| UR-ADMIN-01      | Administrator     | The system must allow an administrator to authenticate and access a protected administration area.                                                                                                         |
| UR-ADMIN-02      | Administrator     | The system must allow an administrator to create a new event by specifying at least: name, description, location, dates, time, maximum number of participants, and overall registration period.           |
| UR-ADMIN-03      | Administrator     | The system must allow an administrator to view, edit, and deactivate existing events.                                                                                                                      |
| UR-ADMIN-04      | Administrator     | The system must allow an administrator to define multiple registration phases (Early, Late, During Event) for each event, including start and end dates for each phase.                                    |
| UR-ADMIN-05      | Administrator     | The system must allow an administrator to define different prices per registration phase for “Student” and “Non-student” registration types.                                                              |
| UR-ADMIN-06      | Administrator     | The system must allow an administrator to define additional paid options (e.g., lunch, dinner, kits) per event, including name, description, price, and whether the option is optional or mandatory.     |
| UR-ADMIN-07      | Administrator     | The system must allow an administrator to consult a participant list per event, including: participant data, registration type (student/non-student), selected options, applied registration phase, total amount, and payment status. |
| UR-ADMIN-08      | Administrator     | The system must allow an administrator to export or print participant lists to support event logistics.                                                                                                    |
| UR-ADMIN-09      | Administrator     | The system must allow an administrator to record payment information for each registration corresponding to bank transfers received (amount, date, notes) and to update the payment status accordingly (e.g., from “Pending” to “Paid”). |
| UR-ADMIN-10      | Administrator     | The system must allow an administrator to correct or update payment records in exceptional cases (e.g., wrong amount, duplicated entry), keeping a clear payment status for each registration.            |
| UR-ADMIN-11      | Administrator     | The system must allow an administrator to configure whether on-site payment is exceptionally allowed for a given event.                                                                                   |
| UR-ADMIN-12      | Administrator     | The system must allow an administrator to see high-level statistics per event (e.g., total registrations, total paid registrations, total expected amount), for monitoring purposes.                      |
                                                                   |
| UR-CHECKIN-02    | Check-in Operator | The system must allow the check-in operator to search for participants by name or email.                                                                                                                   |
| UR-CHECKIN-03    | Check-in Operator | The system must show the check-in operator detailed information for a selected participant, including registration type, registration phase, selected options, and payment status.                       |
| UR-CHECKIN-04    | Check-in Operator | The system must allow the check-in operator to register a check-in only if the participant’s registration status is “Paid”.                                                                               |
| UR-CHECKIN-05    | Check-in Operator | If on-site payment is exceptionally allowed for the event, the system must allow the check-in operator to record that proof of bank transfer was presented and then mark the registration as paid before completing check-in. |
| UR-CHECKIN-06    | Check-in Operator | The system must record the date and time of each check-in, and which operator performed it, for audit purposes.                                                                                           |

---

### B2. Participant Requirements
| Requirement ID   | Actor              | Description                                                                                                                                                                                                 |
|------------------|-------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| UR-PART-01       | Participant       | The system must allow a participant to view a list of events that are currently open for registration.                                                                                                     |
| UR-PART-02       | Participant       | The system must allow a participant to view detailed information about a selected event, including description, registration types (student/non-student), prices per phase, additional options, and payment instructions. |
| UR-PART-03       | Participant       | The system must allow a participant to initiate a registration for an event via a public registration form.                                                                                                |
| UR-PART-04       | Participant       | The system must allow a participant to enter personal data required by the organizers (e.g., name, email) in the registration form.                                                                       |
| UR-PART-05       | Participant       | The system must allow a participant to select a registration type (Student or Non-student) for the event.                                                                                                  |
| UR-PART-06       | Participant       | The system must allow a participant to select any available additional options (e.g., lunch, dinner, kits) offered for that event.                                                                        |
| UR-PART-07       | Participant       | The system must present the calculated total amount to be paid (including base registration price and selected options) before the participant submits the registration.                                  |
| UR-PART-08       | Participant       | The system must allow the participant to confirm and submit the registration, after which a new registration is created in “Pending Payment” status.                                                      |
| UR-PART-09       | Participant       | After submitting a registration, the system must display clear payment instructions for bank transfer, including IBAN, mandatory payment description/reference, and total amount.                         |
| UR-PART-10       | Participant       | The system must inform the participant that their registration will remain in “Pending Payment” status until the bank transfer is verified by an administrator.                                          |
| UR-PART-11       | Participant       | (Optional extension) The system should allow a participant to check the current status of their registration(s) (e.g., Pending Payment, Paid) using their email and a secure reference link.              |
| UR-CHECKIN-01    | Check-in Operator | The system must allow a check-in operator (or admin acting as operator) to access a dedicated check-in interface for a specific event. 

**UR-PART-01:** The system must allow a participant to view a list of events that are currently open for registration. :contentReference[oaicite:9]{index=9}  

**UR-PART-02:** The system must allow a participant to view detailed information about a selected event, including description, registration types (student/non-student), prices per phase, additional options, and payment instructions. :contentReference[oaicite:10]{index=10}  

**UR-PART-03:** The system must allow a participant to initiate a registration for an event via a public registration form. :contentReference[oaicite:11]{index=11}  

**UR-PART-04:** The system must allow a participant to enter personal data required by the organizers (e.g., name, email) in the registration form. :contentReference[oaicite:12]{index=12}  

**UR-PART-05:** The system must allow a participant to select a registration type (Student or Non-student) for the event. :contentReference[oaicite:13]{index=13}  

**UR-PART-06:** The system must allow a participant to select any available additional options (e.g., lunch, dinner, kits) offered for that event. :contentReference[oaicite:14]{index=14}  

**UR-PART-07:** The system must present the calculated total amount to be paid (including base registration price and selected options) before the participant submits the registration. :contentReference[oaicite:15]{index=15}  

**UR-PART-08:** The system must allow the participant to confirm and submit the registration, after which a new registration is created in “Pending Payment” status. :contentReference[oaicite:16]{index=16}  

**UR-PART-09:** After submitting a registration, the system must display clear payment instructions for bank transfer, including IBAN, mandatory payment description/reference, and total amount. :contentReference[oaicite:17]{index=17}  

**UR-PART-10:** The system must inform the participant that their registration will remain in “Pending Payment” status until the bank transfer is verified by an administrator. :contentReference[oaicite:18]{index=18}  

**UR-PART-11 (optional extension):** The system should allow a participant to check the current status of their registration(s) (e.g., Pending Payment, Paid) using their email and a secure reference link.

---

### B3. Check-in Operator Requirements


**UR-CHECKIN-01:** The system must allow a check-in operator (or admin acting as operator) to access a dedicated check-in interface for a specific event. :contentReference[oaicite:19]{index=19}  

**UR-CHECKIN-02:** The system must allow the check-in operator to search for participants by name or email. :contentReference[oaicite:20]{index=20}  

**UR-CHECKIN-03:** The system must show the check-in operator detailed information for a selected participant, including registration type, registration phase, selected options, and payment status. :contentReference[oaicite:21]{index=21}  

**UR-CHECKIN-04:** The system must allow the check-in operator to register a check-in only if the participant’s registration status is “Paid”. :contentReference[oaicite:22]{index=22}  

**UR-CHECKIN-05:** If on-site payment is exceptionally allowed for the event, the system must allow the check-in operator to record that proof of bank transfer was presented and then mark the registration as paid before completing check-in. :contentReference[oaicite:23]{index=23}  

**UR-CHECKIN-06:** The system must record the date and time of each check-in, and which operator performed it, for audit purposes.

---

## Section C: System Requirements (SR)

These are backend-oriented requirements describing **system behavior, data handling, and logic**.  
Format: `SR-[Number]: Description`.

### C1. Core Data and Multi-event Support

| Requirement ID | Category                               | Description                                                                                                                                                                                                                 |
|----------------|----------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| SR-01          | Core Data and Multi-event Support      | The system shall support the management of multiple events simultaneously, storing event data independently for each event.                                                                                                |
| SR-02          | Core Data and Multi-event Support      | The system shall store, for each event, at least: name, description, location, dates, time, maximum number of participants, and overall registration period (start and end).                                              |
| SR-03          | Core Data and Multi-event Support      | The system shall store, for each event, a set of registration phases (e.g., Early, Late, During Event) with non-overlapping start and end dates.                                                                          |
| SR-04          | Core Data and Multi-event Support      | The system shall store, for each registration phase and each registration type (Student / Non-student), a specific price value.                                                                                           |
| SR-05          | Core Data and Multi-event Support      | The system shall store additional options per event, including name, description, price, and a flag indicating whether the option is optional or mandatory.                                                               |
| SR-06          | Registration Logic and Capacity        | When a participant starts a registration, the system shall determine whether the current date/time falls within the overall registration period of that event; if not, registration shall be rejected with an appropriate message. |
| SR-07          | Registration Logic and Capacity        | When a participant starts a registration within the overall registration period, the system shall identify the active registration phase based on the current date/time. If no phase is active, registration shall be rejected. |
| SR-08          | Registration Logic and Capacity        | The system shall enforce the maximum number of participants per event by counting the total number of registrations (Pending + Paid). If the maximum is reached, further registration attempts shall be blocked for that event. |
| SR-09          | Registration Logic and Capacity        | The system shall calculate the total registration amount as: basePrice(phase, type) + sum(selectedOptions.price) and display it to the participant before submitting the registration.                                     |
| SR-10          | Registration Logic and Capacity        | The system shall create a registration record upon submission, storing: participant data, event ID, registration type, selected options, applied phase, total amount, and initial payment status “Pending”.                |
| SR-11          | Payment Handling – Bank Transfer Only  | The system shall support only bank transfer as a payment method. No other payment methods (card, cash, online gateways) shall be implemented.                                                                             |
| SR-12          | Payment Handling – Bank Transfer Only  | Upon registration creation, the system shall generate and display bank transfer instructions, including at least: IBAN, mandatory payment description/reference, and amount to be transferred.                             |
| SR-13          | Payment Handling – Bank Transfer Only  | The system shall store payment records for each registration, including amount transferred, transfer date, optional admin notes, and a confirmation flag.                                                                  |
| SR-14          | Payment Handling – Bank Transfer Only  | The system shall maintain a payment status field for each registration, at minimum with the values: “Pending Payment” and “Paid”.                                                                                          |
| SR-15          | Payment Handling – Bank Transfer Only  | The system shall initially set the payment status of each new registration to “Pending Payment” and allow it to transition to “Paid” only after a corresponding payment record is created and confirmed by an administrator. |
| SR-16          | Payment Handling – Bank Transfer Only  | The system shall allow administrators to edit or correct payment records, while ensuring that the current payment status remains consistent with the latest confirmed data.                                                |
| SR-17          | Check-in Logic                         | The system shall provide a dedicated check-in interface that filters participants by event and allows search by name or email.                                                                                            |
| SR-18          | Check-in Logic                         | For each found participant, the system shall display: registration type, registration phase, selected options, and current payment status.                                                                                |
| SR-19          | Check-in Logic                         | The system shall only allow the check-in action to be completed for registrations whose payment status is “Paid”, except as defined by the on-site payment rule.                                                          |
| SR-20          | Check-in Logic                         | If on-site payment is allowed for the event, the system shall allow the check-in operator to record that proof of bank transfer was presented (as a text note linked to the registration) and to set payment status to “Paid” before completing check-in. |
| SR-21          | Check-in Logic                         | The system shall store a check-in record containing at least: registration ID, check-in date/time, and operator ID (user performing the check-in).                                                                        |
| SR-22          | Administration, Export and Monitoring  | The system shall provide an interface for administrators to view and filter participant lists by event, registration type, phase, options, and payment status.                                                             |
| SR-23          | Administration, Export and Monitoring  | The system shall provide export functionality (e.g., CSV or printable HTML) for participant lists per event.                                                                                                              |
| SR-24          | Administration, Export and Monitoring  | The system shall compute summary metrics per event (e.g., total registrations, total paid registrations, total expected amount) and present them to administrators in a monitoring view.                                  |
 ___
