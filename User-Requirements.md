# Eventastic – Event Management System

## Purpose
The purpose of the system is to consists of an event management application designed to 
support the entire process of organizing, registering for, and participating in activities such as 
conferences, workshops, or thematic meetings. The Eventastic system provides us centralized system that allows for the management of 
multiple events simultaneously, enables participants to register online, handles payments 
associated with each registration, and facilitates check-in on the day of the event.

## Who are the users?
* **Admin** - responsible for creating and managing events, and participants, who register for available events.
* **Participants** - view the list of events with open registration, access the details page for 
each event, and see information such as the description, available registration types, prices 
per time period, additional options, and payment instructions. 
* **Organizer** - organize the events.
* **Event Staff** - Quickly verify who has paid and allow entry on event day.

## User Requirements List

## 1. Admin Requirements

| ID    | User Role | Requirement Description |
|-------|-----------|------------------------|
| UR-01 | Admin     | The system must allow the admin to create a new event with name, description, location, dates, time, maximum number of participants, and overall registration period.  |
| UR-02 | Admin     | The system must allow the admin to define multiple registration phases (early, late, on-event) with distinct prices for each phase.  |
| UR-03 | Admin     | The system must allow the admin to define different prices per registration phase for student and non-student participants.  |
| UR-04 | Admin     | The system must automatically calculate the applicable registration price based on the date in which the participant registers.  |
| UR-05 | Admin     | The system must allow the admin to define additional options (e.g., lunch, dinner, coffee breaks, activities), each with an individual price and an indication if it is optional or mandatory.  |
| UR-06 | Admin     | The system must allow the admin to view a list of participants for each event, including their registration type, registration phase, selected options, total amount and payment status.  |
| UR-07 | Admin     | The system must allow the admin to record payment information related to bank transfers (amount, date, notes, confirmation).  |
| UR-08 | Admin     | The system must allow the admin to change the payment status of a registration from pending to paid (and handle exceptional corrections).  |
| UR-09 | Admin     | The system must allow the admin or check-in operator to search for participants by name or email on the day of the event.  |
| UR-10 | Admin     | The system must allow the admin or check-in operator to register a check-in for participants whose payment has been confirmed.  |
| UR-11 | Admin     | The system should allow the admin to export or print participant lists for logistical preparation of the event.  |
| UR-12 | Admin     | The system should allow filtering of participants by payment status, registration phase or selected options. *(Derived requirement)* |
| UR-13 | Admin     | The system should provide a quick overview of the total number of participants and total expected revenue per event. *(Derived requirement)* |


## 2. Participant Requirements

| ID    | User Role   | Requirement Description |
|-------|-------------|------------------------|
| UR-14 | Participant | The system must allow participants to view a list of events with open registration.  |
| UR-15 | Participant | The system must allow participants to view the details of a specific event, including description, registration types, prices per time period, additional options and payment instructions.  |
| UR-16 | Participant | The system must allow participants to fill in a registration form with personal data, select their registration type (student or non-student), and choose any desired additional options.  |
| UR-17 | Participant | The system must automatically identify the current registration period and display the total amount to be paid.  |
| UR-18 | Participant | After submitting their registration, participants must receive clear payment instructions for completing the bank transfer (including IBAN and mandatory transfer description).  |
| UR-19 | Participant | Participants must be informed that their registration will remain in a pending payment status until the transfer is verified by the administrators.  |
| UR-20 | Participant | Optionally, participants should be able to view the status of their registrations (e.g., pending payment, paid). *(Derived requirement)* |

## 3. Organizer

| ID | User Role | Requirement Description |
|-------|------------------|------------------------|
| UR-21    | Organizer | The system must allow the organizer to create and configure events. |
| UR-22    | Organizer | The system must allow the organizer to approve or reject team registrations. |
| UR-23    | Organizer | The system must allow the organizer to manage match schedules and assign referees. |
| UR-24    | Organizer | The system must allow the organizer to generate certificates or badges for participants automatically after event completion.|
| UR-25    | Organizer | The system must allow the organizer to create and manage event surveys or feedback forms for post-event evaluation. |

## 4. Event Staff

| ID    | User Role        | Requirement Description |
|-------|------------------|------------------------|
| UR-26 | Event Staff | The system must allow the check-in operator to search for participants by name or email on the day of the event.  |
| UR-27 | Event Staff | The system must display the participant’s registration type, registration phase, additional options and payment status.  |
| UR-28 | Event Staff | The system must only allow check-in to be completed for participants whose payment status is confirmed as paid.  |
| UR-29 | Event Staff | In exceptional cases where on-site payment is allowed, the system must allow the operator to record the presented proof of bank transfer before completing entry.  |
| UR-30 | Event Staff | The system must allow to scan QR codes or barcodes on tickets or badges for faster check-in. |
| UR-31 | Event Staff | The system must allow event staff to update the participant’s attendance status in real time. |