# Eventastic System Specification

**Course:** INF13204L - Practical Work Part 1
**Date:** December 14th

## Group Members
* **Osman Melih Gümüş:** [Osman Melih Gümüş] (Number: ex68082)
* **Student Name:** [Name 2] (Number: XXXXX)
* **Student Name:** [Name 3] (Number: XXXXX)

## Navigation
Please use the sidebar to view the specification components:
1.  **[Requirements](https://github.com/osmnmlh/Eventastic/wiki/Requirements)**: User & System requirements and ambiguity analysis.
2.  **[Use Cases](https://github.com/osmnmlh/Eventastic/wiki/Use-Case)**: Diagrams and textual descriptions.
3.  **[Data Model](https://github.com/osmnmlh/Eventastic/wiki/Data-Model)**: Class diagram and pricing logic.
4.  **[Work Report](https://github.com/osmnmlh/Eventastic/wiki/Implementation-Report)**: Final summary and design decisions.

## 1. Introduction

Eventastic is an event management system designed to support the full lifecycle of academic and institutional events such as conferences, workshops, and thematic meetings. Its primary goal is to **centralize** the management of:

- multiple events running in parallel,
- online registrations for each event,
- bank-transfer–based payments, and
- participant check-in on the day of the event.

A core requirement of the project is the distinction between **Student** and **Non-student** participants, with **different prices depending on both the registration phase** (Early, Late, During Event) and the participant type. The system therefore implements:

- **time-based phases** per event,
- **type-based price tiers** per phase,
- and a **manual bank transfer confirmation workflow** handled by administrators.

This report summarizes how we interpreted the requirements, the key design decisions we made for ambiguous points, and how these decisions drove the architecture and data model used in the specification.

---

## 2. Interpretation of Requirements & Key Decisions

The original client description was intentionally high-level and contained several **ambiguous or open-ended aspects**. As part of our role as systems analysts, we explicitly resolved these ambiguities and documented our decisions. The goal was to produce a consistent and implementable specification with a clear scope.

### 2.1 Identified Ambiguities

The main areas of ambiguity were:

1. **Participant Identity & Authentication**  
   It was not clear whether participants needed accounts or would register as anonymous guests.

2. **Student vs Non-student Verification**  
   The description required different prices but did not specify how “Student” status should be validated.

3. **Capacity & Overbooking**  
   The notion of “maximum number of participants” did not state whether the limit applies to registrations, payments, or check-ins.

4. **Registration Phases & Date Boundaries**  
   The use of Early, Late, and During Event phases did not specify how to handle overlaps, misconfigurations, or gaps.

5. **On-site Payment & Proof Handling**  
   The exceptional case where payment is handled at the event venue lacked detail on when and how this is allowed.

Below we summarize the key decisions that address these points.

### 2.2 Bank Transfer Only & Manual Payment Confirmation

The client explicitly constrained the payment method to **bank transfer only**, excluding other methods. We chose to **strictly respect this constraint**:

- **No online gateways** (credit card, PayPal, PSPs) are integrated.
- All monetary transfers happen **outside the system** via the participant’s bank.
- The system supports a **manual “Confirm Payment” workflow**:  
  - The registration is created with status **Pending Payment**.  
  - An admin matches bank statements with registrations.  
  - The admin records a **Payment** entry and sets the status to **Paid**.

This led directly to the inclusion of a dedicated `Payment` class in the data model and the **UC-02: Confirm Bank Transfer** use case. It also ensures an auditable trail where multiple payments or corrections can be recorded for a single registration.

### 2.3 Student Verification – Self-declaration

The text requires different prices for **Student** vs **Non-student**, but does not mention any integration with a university system or ID validation services.

To keep the scope achievable for a university project and consistent with the given description, we decided:

- **Student vs Non-student is treated as a self-declared attribute** on the registration form.
- The system does **not** call external APIs nor attempt to validate student IDs automatically.
- If the organization wants to verify student status, it is done **outside the system** (e.g., by requesting student cards) and, if necessary, manually correcting registrations.

This is reflected in:

- the `RegistrationType` enumeration (`STUDENT`, `NON_STUDENT`),
- the `registrationType` field on `Registration`,
- the `RegistrationTypePrice` table/class used to store different prices by phase and type.

### 2.4 Capacity & Registration Counting

The maximum number of participants per event could reasonably be interpreted in different ways. We decided that:

- The **capacity applies to the number of registrations**, not just paid participants.
- The system **counts all registrations (Pending + Paid)** when enforcing capacity.
- Once the maximum is reached, **no further registrations are accepted** automatically.
- No automated waitlist mechanism is implemented in this version.

This creates a clear and simple rule for the data model and the `Register for Event` use case: capacity checks are performed at registration time, and overbooking is avoided at system level.

### 2.5 Phases & Date Consistency

To avoid ambiguous pricing situations:

- Each event has an **overall registration period**.
- Within that period, the event can have multiple **non-overlapping phases** (Early, Late, During Event).
- For any given registration date:
  - If the date is **outside** the overall period → registration is blocked.
  - If the date is **inside** the overall period, but **matches no phase** → registration is also blocked.

The backend is responsible for:

- validating that phase dates do **not overlap**,
- determining the **active phase** at registration time,
- preventing registration if the configuration is inconsistent.

### 2.6 On-site Payment – Check-in Exception Flow

The client text describes an exceptional case where participants can complete their payment on-site and show proof of transfer during check-in.

We implemented this via:

- An event-level flag: `allowOnSitePayment` on `Event`.
- In **UC-03: Perform Check-in**:
  - If payment status is **not Paid** and `allowOnSitePayment` is **false**, check-in is refused.
  - If payment status is **not Paid** and `allowOnSitePayment` is **true**, the operator can:
    - request proof of bank transfer,
    - record a **Payment** entry with a mandatory note describing the proof,
    - mark the registration as **Paid**, then proceed with check-in.

This combines the manual nature of bank transfers with a controlled, auditable process for exceptions at the venue.

---

## 3. System Architecture Overview

### 3.1 Separation of Concerns – Backoffice vs Public Front

The Eventastic system is logically divided into two main areas:

1. **Public Front (Participant-facing):**
   - Event listing and event detail pages.
   - Registration forms (Participant → Event).
   - Display of bank transfer instructions and (optionally) registration status.
   - No formal login is required for participants; they interact through simple forms.

2. **Backoffice (Administrator & Check-in Operator):**
   - Event creation and editing.
   - Configuration of registration phases, prices, and add-on options.
   - Participant list views, export functionality, and statistics.
   - Payment management (manual confirmation of bank transfers).
   - Check-in interface for event staff.

This separation ensures that:

- **Participants** see a simplified, task-focused interface centered on registration and payment instructions.
- **Admins and check-in operators** access a richer backoffice environment with full control over configuration, monitoring, and manual interventions.

### 3.2 Backend-Driven Pricing Logic

A key architectural decision is that **all pricing logic is performed by the backend**, not the frontend:

- The backend determines the active **RegistrationPhase** based on the current date/time.
- The backend reads the correct **RegistrationTypePrice** for the selected type (Student/Non-student).
- The backend computes the final `totalAmount` by adding prices of selected `AddOnOption`s.
- The final amount is stored permanently on the `Registration` record.

This approach:

- **Prevents front-end manipulation** (e.g., users changing prices in the browser).
- Guarantees consistency between what is displayed and what is stored.
- Makes pricing rules easier to evolve in one place (the server), without changing client code.

### 3.3 Data Model Highlights

The class diagram (data model) reflects the domain as follows:

- `Event`  
  Holds core event data (dates, capacity, allowOnSitePayment, etc.).

- `RegistrationPhase` and `RegistrationTypePrice`  
  Model phase-based and type-based pricing rules.

- `Participant` and `Registration`  
  Separate personal data (Participant) from event-specific registration data (Registration), respecting separation of concerns.

- `AddOnOption` and `RegistrationAddOn`  
  Model extra services (meals, kits, etc.) independently of registration base price.

- `Payment`  
  Allows **multiple payment records** per registration (audit trail and corrections).

- `CheckIn`  
  Captures the timestamp and operator for each check-in, supporting UC-03.

---

## 4. Project Management & Methodology

From a methodological perspective, this work followed a **structured, iterative analysis process**:

1. **Requirements Elicitation & Clarification**
   - We started by analyzing the client’s textual description.
   - Ambiguities and open points were identified and documented.
   - Explicit decisions (e.g., bank transfer only, self-declared student, capacity rules, on-site payment) were made to define a consistent scope.

2. **Use Case Modeling**
   - We defined **User Requirements (UR)** and **System Requirements (SR)**.
   - Based on these, we created:
     - a **Use Case View** with key actors (Administrator, Participant, Check-in Operator),
     - detailed descriptions for the main use cases (Register for Event, Confirm Bank Transfer, Perform Check-in).

3. **Data Modeling (Class Diagram)**
   - We derived the domain classes and relationships directly from UR/SR and the use cases.
   - Special attention was given to:
     - pricing logic (phases + registration type),
     - payment audit trail,
     - check-in and operator tracking.

Throughout the process, the specification has been organized and documented in this **GitHub Wiki**, which offers:

- **Version control** over all documentation (commits, diffs, history),
- A shared, web-based space suitable for **collaboration** among team members,
- A clear structure for future implementation tasks (controllers, services, repositories, etc.).

---

## 5. Conclusion

The Eventastic specification is now **complete at the analysis and design level**:

- Ambiguities in the original description have been explicitly resolved and documented.
- Requirements have been formalized as **User Requirements (UR)** and **System Requirements (SR)**.
- The core behavior has been captured in **Use Case diagrams and textual use case descriptions**.
- The **Class Diagram (Data Model)** provides a coherent and extensible static structure that supports the required functionality, including bank-transfer–only payments, student/non-student pricing, and on-site payment exceptions.
- The overall architecture separates public participant interactions from administrative backoffice operations and relies on a backend-centric pricing and status logic.

With this foundation, the project is **ready to move into the implementation phase**, where the documented models can be translated into concrete backend services, database schemas, and interfaces following the decisions recorded in this report.
