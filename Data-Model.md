# Eventastic – Class Diagram (Data Model)

This page presents the **static structure** of the Eventastic backend, aligned with the previously defined **UR**, **SR** and **UC**.

---

## Part 1: Mermaid.js Class Diagram

```mermaid
classDiagram
    %% =========================
    %% Core Domain Classes
    %% =========================
    class Event {
        +UUID eventId
        +String name
        +String description
        +String location
        +DateTime startDateTime
        +DateTime endDateTime
        +int maxParticipants
        +DateTime registrationStart
        +DateTime registrationEnd
        +boolean allowOnSitePayment
        +boolean active
        +String bankIban
        +String paymentInstructions
    }

    class RegistrationPhase {
        +UUID phaseId
        +String name            %% e.g., "Early", "Late", "During Event"
        +DateTime startDateTime
        +DateTime endDateTime
    }

    class RegistrationTypePrice {
        +UUID priceId
        +RegistrationType registrationType  %% STUDENT / NON_STUDENT
        +decimal amount
    }

    class AddOnOption {
        +UUID optionId
        +String name
        +String description
        +decimal price
        +boolean mandatory
        +boolean active
    }

    class Participant {
        +UUID participantId
        +String fullName
        +String email
        %% (No event-specific info here)
    }

    class Registration {
        +UUID registrationId
        +DateTime registrationDateTime
        +RegistrationType registrationType  %% STUDENT / NON_STUDENT
        +RegistrationStatus paymentStatus   %% PENDING_PAYMENT / PAID / OTHER
        +decimal totalAmount
    }

    class RegistrationAddOn {
        +UUID registrationAddOnId
        +int quantity
    }

    class Payment {
        +UUID paymentId
        +decimal amount
        +Date transferDate
        +DateTime createdAt
        +String note
        +boolean confirmed
    }

    class CheckIn {
        +UUID checkInId
        +DateTime checkInTime
    }

    class AdminUser {
        +UUID userId
        +String username
        +String passwordHash
        +UserRole role          %% ADMIN / CHECKIN_OPERATOR
        +boolean active
    }

    %% =========================
    %% Enumerations (conceptual)
    %% =========================
    class RegistrationType {
        <<enumeration>>
        STUDENT
        NON_STUDENT
    }

    class RegistrationStatus {
        <<enumeration>>
        PENDING_PAYMENT
        PAID
        CANCELLED
    }

    class UserRole {
        <<enumeration>>
        ADMIN
        CHECKIN_OPERATOR
    }

    %% =========================
    %% Relationships & Multiplicity
    %% =========================

    %% Event / Phases / Prices / Add-ons / Registrations
    Event "1" --> "0..*" RegistrationPhase : has >
    RegistrationPhase "1" --> "0..*" RegistrationTypePrice : has >
    Event "1" --> "0..*" AddOnOption : offers >
    Event "1" --> "0..*" Registration : receives >

    %% Participant / Registrations
    Participant "1" --> "0..*" Registration : makes >

    %% Registration / Add-ons
    Registration "1" --> "0..*" RegistrationAddOn : includes >
    AddOnOption "1" --> "0..*" RegistrationAddOn : selectedBy >

    %% Registration / Payment / Check-in
    Registration "1" --> "0..*" Payment : has >
    Registration "1" --> "0..1" CheckIn : resultsIn >

    %% AdminUser responsibilities (Payment + Check-in)
    AdminUser "1" --> "0..*" Payment : confirms >
    AdminUser "1" --> "0..*" CheckIn : performs >
