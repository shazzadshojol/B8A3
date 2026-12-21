# EventHive

## Project Overview

EventHive is a PostgreSQL database design for events and ticket reservations. Users organize events and make bookings. Cancelled bookings remain in history, and each booking retains its original total when ticket prices change.

## Design Considerations

- The design uses three tables: users, events and bookings.
- Every table has an automatically generated `id` primary key.
- All fields are required. User emails must be unique, but event titles can repeat.
- Passwords store hashes, not plain text.
- A user has the role `attendee` or `organizer`. The default is `attendee`.
- Both roles can book tickets. An organizer cannot book their own event.
- A user can book the same event more than once. Each booking needs at least one ticket.
- An event has a positive capacity and starts with all seats available. Available seats must stay between zero and capacity. A booking is rejected when there are not enough seats.
- New bookings start as `confirmed`. Cancellation changes the status to `cancelled`, returns the seats once and keeps the booking in history.
- Cancelled bookings are excluded from ticket sales and revenue.
- Money uses `numeric` with two decimal places and cannot be negative. Free tickets are allowed.
- A booking stores its total using the ticket price at booking time. Later price changes do not change old booking totals.
- Event dates use `timestamptz` to keep the time zone clear.
- Each table has `created_at` and `updated_at`. Both fill automatically, and `updated_at` refreshes when a row changes.

## Table Attributes

All attributes below are `NOT NULL`. PK means primary key. FK means foreign key.

### Users

| Attribute | PostgreSQL type | Key or rule |
| --- | --- | --- |
| id | integer | PK, generated identity |
| name | text | User's name |
| email | text | UNIQUE |
| password | text | Password hash |
| role | text | `attendee` or `organizer`; default `attendee` |
| created_at | timestamptz | Default CURRENT_TIMESTAMP |
| updated_at | timestamptz | Default CURRENT_TIMESTAMP; refreshed on update |

### Events

| Attribute | PostgreSQL type | Key or rule |
| --- | --- | --- |
| id | integer | PK, generated identity |
| title | text | Can repeat |
| description | text | Event description |
| category | text | Event category |
| date | timestamptz | Event start date and time |
| location | text | Event location |
| total_seats | integer | Greater than zero |
| available_seats | integer | Between 0 and total_seats; starts at total_seats |
| price | numeric(12,2) | Non-negative ticket price |
| organizer_id | integer | FK to users.id; user must be an organizer |
| created_at | timestamptz | Default CURRENT_TIMESTAMP |
| updated_at | timestamptz | Default CURRENT_TIMESTAMP; refreshed on update |

### Bookings

| Attribute | PostgreSQL type | Key or rule |
| --- | --- | --- |
| id | integer | PK, generated identity |
| event_id | integer | FK to events.id |
| attendee_id | integer | FK to users.id; either role can book another user's event |
| tickets_booked | integer | At least 1 |
| total_price | numeric(22,2) | Non-negative; ticket quantity times price at booking time |
| status | text | `confirmed` or `cancelled`; default `confirmed` |
| created_at | timestamptz | Default CURRENT_TIMESTAMP |
| updated_at | timestamptz | Default CURRENT_TIMESTAMP; refreshed on update |

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
| --- | --- | --- | --- |
| Users organize events | 1:N | N:1 | An organizer can run zero or more events. Each event has exactly one organizer. |
| Users make bookings | 1:N | N:1 | A user can make zero or more bookings. Each booking belongs to exactly one user. |
| Events receive bookings | 1:N | N:1 | An event can have zero or more bookings. Each booking is for exactly one event. |

Attendance is M:N through bookings. Repeat bookings are allowed. Both roles may book tickets, but organizers cannot book their own events.

## ERD

![EventHive ERD](ERD.svg)

[Open the diagram image](ERD.svg)

[View the public drawSQL ERD](https://drawsql.app/draw?t=ea328c34-86d1-452a-b413-70d6c61563e8&view=1)

The link opens a saved diagram with all three tables, their fields and types, keys, rules and relationship labels. No login is needed. The notes explain the defaults, valid ranges and booking rules. Each connector has a `1:N` label at the parent end and an `N:1` label at the child end. `int` means `integer`, and `decimal` means `numeric` in PostgreSQL.

## SQL Queries

The four statements in [queries.sql](queries.sql) are ordered and labeled:

### Query 1: Booking History

This query uses INNER JOIN to connect bookings with users and events. It gets the user's name through `attendee_id`, because the attendee is the person who made the booking. It includes confirmed and cancelled bookings. It returns the saved booking total and sorts by booking ID from lowest to highest.

### Query 2: Events with No Booking History

This query uses NOT EXISTS to find events with no matching booking at all. It checks every booking, including cancelled ones. An event with only cancelled bookings still has history, so it is not included. Results sort by event ID from lowest to highest.

### Query 3: Available Tech Events

This query uses WHERE and AND to check three conditions: the category is `tech`, at least one seat is available, and the start time is on or after `2027-02-01 09:00:00+06`. The cutoff is fixed, and an event starting exactly at that time is included. Results sort by start time, then event ID, both ascending.

### Query 4: Ticket Sales and Revenue

WHERE first keeps only confirmed bookings. GROUP BY then makes one group for each event ID and title, so events with the same title stay separate. COUNT counts bookings, while SUM adds ticket quantities and saved booking totals. HAVING keeps only events with more than two confirmed bookings. Revenue sorts from highest to lowest. When revenues are equal, the smaller event ID comes first.

The revenue uses `bookings.total_price`, not the current event price. This keeps old prices correct. The booking count is different from the number of tickets, because one booking can include several tickets.

## Viva Video

[Watch all four viva answers](https://www.youtube.com/playlist?list=PLVTBPnrOtSgk)

Each question is answered in a separate video.

| Question | Topic | Video | Length |
| --- | --- | --- | --- |
| 1 | Primary keys | [Watch answer 1](https://youtu.be/_JC7XHwyluA) | 2:57 |
| 2 | Foreign keys | [Watch answer 2](https://youtu.be/yWkPiJaqJAA) | 2:48 |
| 3 | WHERE and HAVING | [Watch answer 3](https://youtu.be/_2XiA11I8Mk) | 2:37 |
| 4 | INNER JOIN and LEFT JOIN | [Watch answer 4](https://youtu.be/iz7tBgclgFg) | 2:51 |

## Conclusion

EventHive uses three related tables to keep users, events and booking history clear. The four reports show booking details, events without history, available tech events and confirmed ticket sales. The design supports repeat bookings, cancellations and original booking prices.
