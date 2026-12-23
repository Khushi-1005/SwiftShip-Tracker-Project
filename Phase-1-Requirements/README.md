# SwiftShip Tracker — Phase 1: Requirement Analysis & Planning

**Project:** SwiftShip Tracker  
**Platform:** Salesforce CRM  
**Phase:** 1 — Requirement Analysis & Planning  
**Status:** Working draft. Mark activities complete only after performing them and saving evidence.

## 1. Project overview

SwiftShip Tracker is a Salesforce CRM-based parcel management solution intended to help parcel delivery businesses manage customer bookings, shipments, and delivery operations. The proposed solution supports the parcel lifecycle from booking through dispatch, tracking, and delivery confirmation.

## 2. Problem statement

Customers may experience delays and confusion when booking, tracking, and managing parcel deliveries because they need to contact support or use multiple applications. Delivery agents also need an efficient way to manage shipment information and update delivery progress.

SwiftShip Tracker aims to centralize parcel information and streamline these activities using Salesforce CRM, automation, reporting, and AI-assisted service.

## 3. Project scope

The proposed project scope includes:

1. Customer and contact information management.
2. Parcel booking and shipment record management.
3. Shipment lifecycle support: booking, dispatch, tracking, and delivery confirmation.
4. Automation using Salesforce Flow, and Apex or Email Alerts where required and supported by the implementation.
5. AI-assisted customer support using Prompt Builder and Agentforce, subject to org feature availability.
6. Role-based access for administrators, delivery agents, and customers.
7. Reports and dashboards for parcel trends, delivery performance, and agent activity.

### Assumptions and dependencies to validate

- Genuine real-time location tracking requires a carrier, GPS, or tracking-service integration. If no integration is configured, the demonstration will use shipment status updates stored in Salesforce and must be described as record-based or simulated tracking.
- Customer self-service access may require Experience Cloud or another supported portal approach. Availability and licensing must be checked.
- Agentforce and Prompt Builder availability depends on the Salesforce org, edition, permissions, and enabled features.

## 4. Project objectives

- Streamline parcel booking, tracking, and delivery operations.
- Reduce manual updates through appropriate automation.
- Improve customer visibility into shipment status.
- Help delivery agents update shipment progress efficiently.
- Provide AI-assisted answers to supported customer queries.
- Protect customer and shipment information through access controls.
- Provide operational insights through reports and dashboards.

## 5. User personas

| Persona | Main needs | Expected capabilities |
|---|---|---|
| Administrator | Configure and oversee the solution | Manage setup, data, users, permissions, and reports |
| Delivery agent | Process assigned shipments | View relevant shipment details and update permitted delivery statuses |
| Customer | Book and follow parcels | Submit booking information and view their own shipment progress through the supported customer interface |

## 6. Initial functional requirements

| ID | Requirement | Acceptance idea |
|---|---|---|
| FR-01 | Maintain customer information | Authorized users can create and view customer records |
| FR-02 | Create parcel bookings | A booking can capture sender, receiver, parcel, and address details |
| FR-03 | Maintain shipment records | A shipment stores an identifier, origin, destination, and status |
| FR-04 | Track shipment progress | An authorized user can view the current recorded shipment status |
| FR-05 | Update delivery progress | An authorized delivery agent can update permitted shipment or delivery information |
| FR-06 | Automate selected processes | A configured Flow performs its documented action when its entry conditions are met |
| FR-07 | Assist customers with AI | The configured agent responds to supported parcel questions using approved data/actions |
| FR-08 | Restrict access | Users can access only the records and functions permitted by the security design |
| FR-09 | Monitor operations | Reports or dashboards summarize shipment and delivery information |

## 7. Initial use cases

### Use case A — Book a parcel
**Actor:** Customer or authorized booking agent  
**Goal:** Create a parcel booking.  
**Basic flow:** Enter sender and receiver details, parcel details, and addresses; validate required information; save the booking; provide a booking reference.

### Use case B — Dispatch a parcel
**Actor:** Delivery or operations agent  
**Goal:** Record that a booked parcel has entered dispatch.  
**Basic flow:** Find the relevant shipment, verify its details, update the status according to the business process, and save the update.

### Use case C — Track a parcel
**Actor:** Customer or authorized agent  
**Goal:** Check the latest recorded shipment progress.  
**Basic flow:** Search using an authorized shipment reference, retrieve the shipment record, and display its current status and available updates.

### Use case D — Confirm delivery
**Actor:** Delivery agent  
**Goal:** Record successful delivery.  
**Basic flow:** Open the shipment, record the delivery outcome and relevant confirmation details, and save the update.

### Use case E — Ask the service agent
**Actor:** Customer  
**Goal:** Get help with a booking or shipment query.  
**Basic flow:** Ask a supported question; the AI agent identifies the request and uses only configured, authorized information or actions to respond. Escalate or explain limitations when it cannot safely complete the request.

## 8. Initial data model proposal

This is a planning model. Confirm field names, relationships, and ownership before treating it as the final Salesforce schema.

| Data entity | Purpose | Example information |
|---|---|---|
| Customer / Contact | Stores customer identity and contact details | Name, email, phone |
| Parcel Booking | Captures a booking request | Booking reference, sender, receiver, booking date |
| Shipment | Tracks a parcel after booking | Shipment number, origin, destination, status, weight |
| Delivery | Stores delivery activity and outcome | Shipment reference, delivery date, outcome, agent |

### Proposed relationship direction

- A customer may create multiple parcel bookings.
- A parcel booking may be associated with one shipment.
- A shipment may have delivery activity or a delivery confirmation record.
- Sender and receiver may both be represented by customer/contact information, depending on the final data design.

## 9. Initial security model proposal

| Role | Intended access |
|---|---|
| Administrator | Configure the application and manage authorized data and users |
| Delivery agent | Access assigned or operationally relevant shipments and update permitted delivery fields |
| Customer | Access only their own booking and shipment information through the supported customer-facing channel |

Security will be implemented using the appropriate combination of object permissions, field-level security, record-level sharing, profiles, permission sets, and—if used—Experience Cloud access. The final configuration must be tested with representative users.

## 10. Salesforce tools identified

| Tool / feature | Planned use |
|---|---|
| Custom Objects and Fields | Represent bookings, shipments, and delivery information |
| Relationships | Connect customers, bookings, shipments, and deliveries |
| Lightning App Builder / Page Layouts | Present relevant information to users |
| Salesforce Flow | Automate supported business processes |
| Apex | Add programmatic logic only where declarative tools are insufficient |
| Email Alerts | Send configured email notifications |
| Prompt Builder | Create grounded AI prompt templates |
| Agentforce Agent Builder | Configure a service agent and its permitted topics/actions |
| Reports and Dashboards | Monitor shipment and delivery operations |
| Salesforce security features | Enforce role- and record-appropriate access |

## 11. Phase 1 completion checklist


- [ ] Defining Project Scope & Objectives
- [ ] Gathering & Analysing User Needs
- [ ] Identifying Key Salesforce Features & Tools Required
- [ ] Designing Data Model and Security Model
- [ ] Review the requirements with the project brief
- [ ] Save the supporting evidence in the repository

## Author

- Khushi Nichang
- Ajeenkya DY Patil School Of Engineering
---

