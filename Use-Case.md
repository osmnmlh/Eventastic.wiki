# Eventastic – Use Case View

This page describes the **Use Case View** of the Eventastic backend system, based strictly on the previously defined User Requirements (UR) and System Requirements (SR).

---

## Part 1: Use Case Diagram (Mermaid.js)

```mermaid
graph LR
    %% Actors represented as Circles
    Admin((Administrator))
    Part((Participant))
    CheckIn((Check-in Op))

    %% System Boundary
    subgraph Eventastic System
        direction TB
        UC1(Admin Login)
        UC2(Create / Edit Event)
        UC3(Config Reg Phases)
        UC4(Config Prices)
        UC5(Config Options)
        UC6(View Participants)
        UC7(Export List)
        UC8(Confirm Bank Transfer)
        UC9(Config On-site Pay)
        UC10(View Statistics)

        UC11(View Open Events)
        UC12(View Details)
        UC13(Register for Event)
        UC14(View Status)

        UC15(Perform Check-in)
    end

    %% Relationships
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

    %% Includes (Dotted Line)
    UC8 -.->|&lt;&lt;include&gt;&gt;| UC6
    CheckIn --> UC15
```