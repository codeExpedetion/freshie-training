# Medium Project: Event booking manager

Build an app for creating events and managing reservations for fictional workshops or community sessions.

**Suggested time:** 2–3 weeks  
**Suggested roles:** Organizer, attendee

## Core user flows

- An organizer creates an event with date, location, description, and capacity.
- An attendee reserves a spot, views their reservation, and cancels it.
- When capacity is full, the app offers a waitlist and promotes the next eligible attendee after a cancellation.
- Organizers can view attendee counts and change event status.
- The app clearly distinguishes draft, open, full, cancelled, and completed events.

## Minimum requirements

- Model events, reservations, and waitlist entries with unique constraints where appropriate.
- Prevent capacity from being exceeded, including when two reservations arrive close together.
- Prevent duplicate active reservations and define what happens after cancellation.
- Validate dates, capacity, and status transitions on the server.
- Enforce organizer permissions and test capacity, duplicate reservation, and waitlist behavior.
- Use fake data and a mock confirmation; do not process real payments or send real email.

## Suggested milestones

1. Event creation and public event list.
2. Reservation and cancellation flow.
3. Capacity and waitlist rules.
4. Organizer view, tests, and demo documentation.

## Stretch ideas

Multiple sessions, CSV attendee export, a mock check-in list, or event tags and filters.
