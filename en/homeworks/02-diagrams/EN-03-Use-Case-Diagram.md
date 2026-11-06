# Use Case Diagram

[Home](../00-main/EN-Home) · [Português](../../../tarefas/02-diagramas/03-Diagrama-de-Casos-de-Uso)

> **Status:** the diagram is under review. The actors and use cases below are already defined.

## Purpose

The use case diagram shows **who uses the system** (the actors) and **what each of them can do** (the use cases). It does not show how things work inside, only who does what.

## How to read it

| Element | Meaning |
|---|---|
| Stick figure | Actor: a person or external system that uses the platform |
| Ellipse | Use case: a complete action the actor can perform |
| Rectangle | The system boundary: what is inside is the platform |
| `include` | One use case always runs the other one too |
| `extend` | One use case may add something to the other, only in certain situations |

## Diagram

_The diagram will be added here._

## Actors

| Actor | Description |
|---|---|
| Customer | Guest who uses the platform to browse accommodations, make bookings and pay. |
| Receptionist | Hotel employee responsible for managing bookings and the flow of guests (check-in and check-out). |
| Payment System | External system that processes PIX payments. |
| E-mail Service | External system that sends booking confirmation and password recovery e-mails. |
| AI Agent (Concierge) | AI system that serves the customer via chat. |

## Use cases

| ID | Name | Actors | Requirement |
|---|---|---|---|
| C-001 | Sign Up | Customer | RF-005 |
| C-002 | Authenticate | Customer | RF-006 |
| C-003 | Recover Password | Customer, Receptionist, E-mail Service | RF-007 |
| C-004 | Browse Accommodation Catalog | Customer | RF-001 |
| C-005 | Book Accommodation | Customer | RF-002 |
| C-006 | Make Payment | Customer, Payment System | RF-003 |
| C-007 | Receive Booking Confirmation | Customer, E-mail Service | RF-008 |
| C-008 | View Bookings | Customer | RF-004 |
| C-009 | Cancel Booking | Customer | RF-009 |
| C-010 | View Guests' Bookings | Receptionist | RF-010 |
| C-011 | Confirm Booking | Receptionist | RF-011 |
| C-012 | Cancel a Guest's Booking | Receptionist | RF-012 |
| C-013 | Check In | Receptionist | RF-013 |
| C-014 | Check Out | Receptionist | RF-014 |
| C-015 | Ask About Accommodations via AI Agent | Customer, AI Agent | RF-015 |
| C-016 | Ask About Hotel Policies via AI Agent | Customer, AI Agent | RF-016 |
| C-017 | Ask About Tourist Attractions via AI Agent | Customer, AI Agent | RF-017 |
| C-018 | Escalate to a Human | AI Agent, Receptionist | RF-019 |

## Details

### C-001: Sign Up

The customer registers on the platform.

**Actors:** Customer · **Requirement:** RF-005

### C-002: Authenticate

The customer logs in to the platform.

**Actors:** Customer · **Requirement:** RF-006

### C-003: Recover Password

The user, whatever their profile, requests password recovery, and the system sends an e-mail with reset instructions.

**Actors:** Customer, Receptionist, E-mail Service · **Requirement:** RF-007

### C-004: Browse Accommodation Catalog

The customer browses the accommodation catalog, viewing descriptions, photos, capacity and prices.

**Actors:** Customer · **Requirement:** RF-001

### C-005: Book Accommodation

The customer selects an accommodation, sets the check-in and check-out dates, and confirms the booking, subject to availability, with automatic price calculation.

**Actors:** Customer · **Requirement:** RF-002

### C-006: Make Payment

The customer pays for the booking via PIX.

**Actors:** Customer, Payment System · **Requirement:** RF-003

### C-007: Receive Booking Confirmation

After the booking is completed, the system sends a confirmation e-mail to the customer.

**Actors:** Customer, E-mail Service · **Requirement:** RF-008

### C-008: View Bookings

The customer views their bookings and their status.

**Actors:** Customer · **Requirement:** RF-004

### C-009: Cancel Booking

The customer cancels an existing booking.

**Actors:** Customer · **Requirement:** RF-009

### C-010: View Guests' Bookings

The receptionist views the bookings registered on the platform.

**Actors:** Receptionist · **Requirement:** RF-010

### C-011: Confirm Booking

The receptionist confirms a pending booking.

**Actors:** Receptionist · **Requirement:** RF-011

### C-012: Cancel a Guest's Booking

The receptionist cancels a guest's booking.

**Actors:** Receptionist · **Requirement:** RF-012

### C-013: Check In

The receptionist records the guest's arrival at the hotel.

**Actors:** Receptionist · **Requirement:** RF-013

### C-014: Check Out

The receptionist records the guest's departure from the hotel.

**Actors:** Receptionist · **Requirement:** RF-014

### C-015: Ask About Accommodations via AI Agent

The customer asks the AI agent about the hotel's accommodations and amenities.

**Actors:** Customer, AI Agent · **Requirement:** RF-015

### C-016: Ask About Hotel Policies via AI Agent

The customer asks the AI agent about the hotel's policies.

**Actors:** Customer, AI Agent · **Requirement:** RF-016

### C-017: Ask About Tourist Attractions via AI Agent

The customer asks the AI agent about tourist attractions and services near the hotel.

**Actors:** Customer, AI Agent · **Requirement:** RF-017

### C-018: Escalate to a Human

The AI agent transfers the conversation to the receptionist.

**Actors:** AI Agent, Receptionist · **Requirement:** RF-019