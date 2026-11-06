# Functional Requirements

[Home](../00-main/EN-Home) · [Português](../../../tarefas/01-requisitos/01-Requisitos-Funcionais)

## Context

The owner of Aegir Hotel noticed that the front-desk team was overloaded by a large volume of booking requests. He asked for a web booking platform that lets guests browse accommodations, book and pay on their own, and gives the receptionist tools to manage bookings and the flow of guests.

## Summary

| ID | Name | Priority | Use case |
|---|---|---|---|
| RF-001 | Catalog of Accommodations | Important | C-004 |
| RF-002 | Accommodation Booking | Important | C-005 |
| RF-003 | Payment via PIX | Important | C-006 |
| RF-004 | Booking Lookup | Important | C-008 |
| RF-005 | Customer Sign-up | Important | C-001 |
| RF-006 | Authentication | Important | C-002 |
| RF-007 | Password Recovery | Desirable | C-003 |
| RF-008 | Booking Confirmation | Desirable | C-007 |
| RF-009 | Booking Cancellation | Desirable | C-009 |
| RF-010 | Booking Lookup by the Receptionist | Desirable | C-010 |
| RF-011 | Booking Confirmation by the Receptionist | Desirable | C-011 |
| RF-012 | Booking Cancellation by the Receptionist | Desirable | C-012 |
| RF-013 | Check-in | Desirable | C-013 |
| RF-014 | Check-out | Desirable | C-014 |
| RF-015 | Accommodation Questions via AI Agent | Essential | C-015 |
| RF-016 | Policy Questions via AI Agent | Essential | C-016 |
| RF-017 | Tourist Guide via AI Agent | Essential | C-017 |
| RF-018 | Source Citation | Essential | — |
| RF-019 | Human Escalation | Essential | C-018 |

## Priority legend

From highest to lowest:

| Level | Meaning |
|---|---|
| Important | Fundamental. The system cannot go to production without it, and no workaround is accepted |
| Desirable | Part of the scope, but does not block production. It can be done later or worked around for a while |
| Essential | The lowest priority. The system meets its goal without it, and it is left for the future, if possible |

## Details

### RF-001: Catalog of Accommodations

The system must display a catalog of accommodations with description, photos, capacity and nightly rate.

**Priority:** Important · **Use case:** C-004

### RF-002: Accommodation Booking

The customer must be able to book accommodations by selecting check-in and check-out dates, with automatic calculation of the stay price, subject to availability.

**Priority:** Important · **Use case:** C-005

### RF-003: Payment via PIX

The customer must be able to pay for the booking via PIX.

**Priority:** Important · **Use case:** C-006

### RF-004: Booking Lookup

The customer must be able to view their bookings.

**Priority:** Important · **Use case:** C-008

### RF-005: Customer Sign-up

The customer must be able to register in the system.

**Priority:** Important · **Use case:** C-001

### RF-006: Authentication

The customer must be able to authenticate in the system.

**Priority:** Important · **Use case:** C-002

### RF-007: Password Recovery

Any user, whatever their profile, must be able to recover their password via e-mail.

**Priority:** Desirable · **Use case:** C-003

### RF-008: Booking Confirmation

The system must send a booking confirmation to the customer by e-mail.

**Priority:** Desirable · **Use case:** C-007

### RF-009: Booking Cancellation

The customer must be able to cancel their bookings.

**Priority:** Desirable · **Use case:** C-009

### RF-010: Booking Lookup by the Receptionist

The receptionist must be able to view the guests' bookings.

**Priority:** Desirable · **Use case:** C-010

### RF-011: Booking Confirmation by the Receptionist

The receptionist must be able to confirm the guests' bookings.

**Priority:** Desirable · **Use case:** C-011

### RF-012: Booking Cancellation by the Receptionist

The receptionist must be able to cancel the guests' bookings.

**Priority:** Desirable · **Use case:** C-012

### RF-013: Check-in

The receptionist must be able to check guests in.

**Priority:** Desirable · **Use case:** C-013

### RF-014: Check-out

The receptionist must be able to check guests out.

**Priority:** Desirable · **Use case:** C-014

### RF-015: Accommodation Questions via AI Agent

The AI agent must be able to inform the customer about the hotel's accommodations and amenities.

**Priority:** Essential · **Use case:** C-015

### RF-016: Policy Questions via AI Agent

The AI agent must be able to inform the customer about the hotel's policies.

**Priority:** Essential · **Use case:** C-016

### RF-017: Tourist Guide via AI Agent

The AI agent must be able to share with the customer information about tourist attractions and essential services near the hotel.

**Priority:** Essential · **Use case:** C-017

### RF-018: Source Citation

The AI agent must provide references to the sources used in its answers.

**Priority:** Essential · **Use case:** —

### RF-019: Human Escalation

The AI agent must be able to escalate the conversation to a human attendant.

**Priority:** Essential · **Use case:** C-018