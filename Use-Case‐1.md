graph LR
    %% Actors represented as Circles
    Admin((Administrator))
    Part((Participant))
    CheckIn((Check-in Op))

    %% System Boundary
    subgraph Eventastic System
        direction TB

        %% =========================
        %% Main Use Cases (High-level)
        %% =========================
        UC1(UC1-Admin Login)
        UC2(UC2-Create / Edit Event)
        UC3(UC3-Config Reg Phases)
        UC4(UC4-Config Prices)
        UC5(UC5-Config Options)
        UC6(UC6-View Participants)
        UC7(UC7-Export List)
        UC8(UC8-Confirm Bank Transfer)
        UC9(UC9-Config On-site Pay)
        UC10(UC10-View Statistics)

        UC11(UC11-View Open Events)
        UC12(UC12-View Details)
        UC13(UC13-Register for Event)
        UC14(UC14-View Status)

        UC15(UC15-Perform Check-in)

        %% =========================
        %% Common / Reusable Use Cases
        %% (Included / Extended behaviors)
        %% =========================
        UC16(UC16-Validate Registration Period)
        UC17(UC17-Determine Active Phase)
        UC18(UC18-Check Event Capacity)
        UC19(UC19-Calculate Total Amount)
        UC20(UC20-Generate Bank Transfer Instructions)
        UC21(UC21-Select Add-on Options)
        UC22(UC22-Search Participant)
        UC23(UC23-View Registration Details)
        UC24(UC24-On-site Payment Exception)
    end

    %% =========================
    %% Actor -> Use Cases
    %% =========================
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

    %% =========================
    %% Includes / Extends
    %% =========================

    %% Existing include: Confirm Bank Transfer requires viewing participants
    UC8 -.->|<<include>>| UC6

    %% Register for Event includes mandatory checks and calculations
    UC13 -.->|<<include>>| UC16
    UC13 -.->|<<include>>| UC17
    UC13 -.->|<<include>>| UC18
    UC13 -.->|<<include>>| UC19
    UC13 -.->|<<include>>| UC20

    %% Register for Event optionally extends selection of add-ons
    UC13 -.->|<<extend>>| UC21

    %% Export list includes view participants
    UC7 -.->|<<include>>| UC6

    %% Perform check-in includes search + view registration details
    UC15 -.->|<<include>>| UC22
    UC15 -.->|<<include>>| UC23

    %% On-site payment exception extends check-in (only when allowed per event)
    UC15 -.->|<<extend>>| UC24
