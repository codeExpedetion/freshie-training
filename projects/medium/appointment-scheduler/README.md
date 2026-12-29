# Medium Project: Appointment scheduler

Build a booking tool for a fictional service business such as a tutoring studio or repair shop. Use fictional people and non-sensitive appointment notes.

**Suggested time:** 2–3 weeks  
**Suggested roles:** Scheduler, service provider, customer

## Core user flows

- A provider defines working hours and unavailable time blocks.
- A customer sees available slots and requests an appointment.
- A scheduler confirms, reschedules, or cancels a booking.
- The app prevents overlapping confirmed appointments for the same provider.
- Users see the correct local time and a clear booking status.

## Minimum requirements

- Model providers, availability, services, and appointments.
- Validate that a requested slot is in the future, within availability, and does not conflict.
- Handle concurrent booking attempts safely at the service or database layer.
- Make time zone assumptions explicit and store timestamps consistently.
- Enforce role permissions and test conflicts, cancellation, and invalid times.
- Use a mock reminder or no reminder; do not send real messages by default.

## Suggested milestones

1. Provider availability and a read-only slot list.
2. Booking request and status changes.
3. Conflict prevention and role permissions.
4. Tests, time zone notes, and a demo of edge cases.

## Stretch ideas

Recurring availability, waitlist, a mock calendar export, or reminder preferences. Do not collect medical details or other sensitive personal information.
