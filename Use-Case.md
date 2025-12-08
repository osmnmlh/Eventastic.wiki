# Eventastic – Use Case View

This page describes the **Use Case View** of the Eventastic backend system, based strictly on the previously defined User Requirements (UR) and System Requirements (SR).

---

## Part 1: Use Case Diagram (Mermaid.js)

```mermaid
usecaseDiagram
  actor "Administrator" as Admin
  actor "Participant" as Part
  actor "Check-in Operator" as CheckIn

  package "Eventastic System" {
    usecase "Admin Login" as UC1
    usecase "Create / Edit Event" as UC2
    usecase "Configure Registration Phases" as UC3
    usecase "Configure Registration Prices" as UC4
    usecase "Configure Additional Options" as UC5
    usecase "View Participant List" as UC6
    usecase "Export Participant List" as UC7
    usecase "Confirm Bank Transfer" as UC8
    usecase "Configure On-site Payment" as UC9
    usecase "View Event Statistics" as UC10

    usecase "View Open Events" as UC11
    usecase "View Event Details" as UC12
    usecase "Register for Event" as UC13
    usecase "View Registration Status" as UC14

    usecase "Perform Check-in" as UC15
  }

  Admin --> UC1
  Admin --> UC2
  Admin --> UC3
  Admin --> UC4
  Admin --> UC5
  Admin --> UC6
  Admin --> UC7
  Admin --> UC8
  Admin --> UC9
  Admin --> UC10

  Part --> UC11
  Part --> UC12
  Part --> UC13
  Part --> UC14

  CheckIn --> UC15

  UC8 ..> UC6 : <<include>>
```
