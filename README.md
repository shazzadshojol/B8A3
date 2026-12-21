# EventHive

## Project Overview

EventHive is a PostgreSQL database design for events and ticket reservations. Users organize events and make bookings. Cancelled bookings remain in history, and each booking retains its original total when ticket prices change.

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
| --- | --- | --- | --- |
| Users organize events | 1:N | N:1 | An organizer can run zero or more events. Each event has exactly one organizer. |
| Users make bookings | 1:N | N:1 | A user can make zero or more bookings. Each booking belongs to exactly one user. |
| Events receive bookings | 1:N | N:1 | An event can have zero or more bookings. Each booking is for exactly one event. |

Attendance is M:N through bookings. Repeat bookings are allowed. Both roles may book tickets, but organizers cannot book their own events.

## ERD

[View the EventHive ERD](ERD.svg)

## SQL Queries

The four statements in [queries.sql](queries.sql) are ordered and labeled:

1. Booking history using INNER JOIN, including cancellations, ordered by booking ID.
2. Events with no booking history using NOT EXISTS, ordered by event ID.
3. Available tech events on or after 2027-02-01 09:00:00+06 using WHERE, ordered by start time and event ID.
4. Events with more than two confirmed bookings using GROUP BY and HAVING, showing booking count, tickets sold and original booking revenue. Results sort by revenue descending, then event ID ascending.

## Viva Video

Video link will be added after recording.