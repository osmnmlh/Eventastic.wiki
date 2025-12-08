# Eventastic – Use Case View

This page describes the **Use Case View** of the Eventastic backend system, based strictly on the previously defined User Requirements (UR) and System Requirements (SR).

---

## Part 1: Use Case Diagram (Mermaid.js)

```mermaid
usecaseDiagram
actor Administrator
actor Participant
actor "Check-in Operator" as CheckIn

rectangle "Eventastic System" {
  (Admin Login)
  (Create / Edit Event)
  (Configure Registration Phases)
  (Configure Registration Prices)
  (Configure Additional Options)
  (View Participant List)
  (Export Participant List)
  (Confirm Bank Transfer)
  (Configure On-site Payment)
  (View Event Statistics)

  (View Open Events)
  (View Event Details)
  (Register for Event)
  (View Registration Status)

  (Perform Check-in)
}

Administrator --> (Admin Login)
Administrator --> (Create / Edit Event)
Administrator --> (Configure Registration Phases)
Administrator --> (Configure Registration Prices)
Administrator --> (Configure Additional Options)
Administrator --> (View Participant List)
Administrator --> (Export Participant List)
Administrator --> (Confirm Bank Transfer)
Administrator --> (Configure On-site Payment)
Administrator --> (View Event Statistics)

Participant --> (View Open Events)
Participant --> (View Event Details)
Participant --> (Register for Event)
Participant --> (View Registration Status)

CheckIn --> (Perform Check-in)

(Confirm Bank Transfer) ..> (View Participant List) : <<include>>
