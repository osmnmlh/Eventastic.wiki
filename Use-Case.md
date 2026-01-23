flowchart LR
  %% Actors
  Admin([Administrator])
  Part([Participant])
  CheckIn([Check-in Operator])

  %% System Boundary
  subgraph SYS[Eventastic System]
    direction TB

    %% Main Use Cases
    UC01([UC-01 Register for Event])
    UC02([UC-02 Create/Edit Event])
    UC03([UC-03 Configure Registration Phases & Prices])
    UC04([UC-04 Confirm Bank Transfer])
    UC05([UC-05 Perform Check-in])

    UC06([UC-06 View Open Events])
    UC07([UC-07 View Event Details])
    UC08([UC-08 View Participants])
    UC09([UC-09 Export Participant List])
    UC10([UC-10 Configure Add-on Options])
    UC11([UC-11 Configure On-site Payment])
    UC12([UC-12 View Statistics])

    %% Common / Included / Extended Use Cases
    UC13([UC-13 Validate Registration Period])
    UC14([UC-14 Determine Active Phase])
    UC15([UC-15 Check Event Capacity])
    UC16([UC-16 Calculate Total Amount])
    UC17([UC-17 Generate Bank Transfer Instructions])
    UC18([UC-18 Select Add-on Options])
    UC19([UC-19 View Registration Status])

    UC20([UC-20 Search Participant])
    UC21([UC-21 View Registration Details])
    UC22([UC-22 On-site Payment Exception])
  end

  %% Actor -> Use Cases
  Part --> UC06
  Part --> UC07
  Part --> UC01
  Part --> UC19

  Admin --> UC02
  Admin --> UC03
  Admin --> UC10
  Admin --> UC08
  Admin --> UC09
  Admin --> UC04
  Admin --> UC11
  Admin --> UC12

  CheckIn --> UC05

  %% <<include>> (dashed)
  UC01 -.->|<<include>>| UC13
  UC01 -.->|<<include>>| UC14
  UC01 -.->|<<include>>| UC15
  UC01 -.->|<<include>>| UC16
  UC01 -.->|<<include>>| UC17

  UC09 -.->|<<include>>| UC08
  UC04 -.->|<<include>>| UC08

  UC05 -.->|<<include>>| UC20
  UC05 -.->|<<include>>| UC21

  %% <<extend>> (dotted different style)
  UC01 -.->|<<extend>>| UC18
  UC01 -.->|<<extend>>| UC19
  UC05 -.->|<<extend>>| UC22
