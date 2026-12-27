# EventHive Event Booking System

## Project Overview

EventHive is a PostgreSQL database project for an event ticket booking system.
It stores users, events, and bookings, and helps answer practical questions like which events have never been booked, which tech events still have available seats, and how much revenue popular events have made.
This project covers basic relational database design (primary keys, foreign keys, constraints) along with four SQL queries using joins, existence checks, filtering, and grouping.

## Design Considerations

- The database has three tables: `users`, `events`, and `bookings`.
- Both attendees and organizers can book tickets, but an organizer cannot book tickets for their own event.
- A user can book the same event more than once, and one booking can include multiple tickets.
- Roles (`attendee`, `organizer`) and booking statuses (`confirmed`, `cancelled`) use `CHECK` constraints so the allowed values are clear and easy to manage.
- When a booking is made, `total_price` is saved based on the ticket price at that time. If the event price changes later, older bookings stay unchanged.
- `available_seats` always stays between `0` and `total_seats`. Confirming a booking reduces available seats, and cancelling a booking adds the seats back while keeping the record in history.
- Passwords are stored as hashes, not plain text.
- All three tables have `created_at` and `updated_at` timestamps that update automatically.

## Database Tables

### Users Table

Stores all user accounts in the system.

Attributes:
- `id` (Primary Key, auto-generated)
- `name` (required)
- `email` (Unique, required)
- `password` (required, hashed)
- `role` (`attendee` or `organizer`, default `attendee`)
- `created_at`, `updated_at`

### Events Table

Stores details about the events created by organizers.

Attributes:
- `id` (Primary Key, auto-generated)
- `title` (required, not unique because different events can have the same title)
- `description` (required)
- `category` (required)
- `date` (required, date and time with timezone)
- `location` (required)
- `total_seats` (required, must be greater than 0)
- `available_seats` (required, between 0 and `total_seats`)
- `price` (required, 0 or more, stored with two decimal places)
- `organizer_id` (Foreign Key referencing `users.id`, required)
- `created_at`, `updated_at`

### Bookings Table

Stores every ticket booking made by a user for an event.

Attributes:
- `id` (Primary Key, auto-generated)
- `event_id` (Foreign Key referencing `events.id`, required)
- `attendee_id` (Foreign Key referencing `users.id`, required)
- `tickets_booked` (required, at least 1)
- `total_price` (required, 0 or more, fixed at booking time)
- `status` (`confirmed` or `cancelled`, default `confirmed`)
- `created_at`, `updated_at`

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
|---|---|---|---|
| User → Events | 1:N | N:1 | One organizer can create zero or more events. Each event belongs to one organizer. |
| User → Bookings | 1:N | N:1 | One user can make zero or more bookings. Each booking belongs to one user. |
| Event → Bookings | 1:N | N:1 | One event can have zero or more bookings. Each booking is for one event. |
| Users ↔ Events | M:N | M:N | A user can attend many events and an event can have many attendees. The `bookings` table handles this relationship and stores ticket count, total price, and status. |

## ERD

**EventHive ERD Link** : https://drawsql.app/teams/shsajjad/diagrams/eventhive-erd

## queries.sql Explanation

All four queries are placed in the `queries.sql` file in order, with comments (`-- Query 1`, `-- Query 2`, etc.) above each one.

### Query 1: INNER JOIN

**Requirement:**
Show every booking with the attendee's name, event ID, event title, tickets booked, total price, and status (including cancelled bookings), sorted by booking ID ascending.

**Explanation:**
The `bookings` table is joined with `users` using `attendee_id` and with `events` using `event_id` via `INNER JOIN`. Since every booking has a valid user and event, all bookings are returned, including cancelled ones. `ORDER BY b.id ASC` sorts the output from lowest to highest booking ID.

### Query 2: NOT EXISTS

**Requirement:**
Find events that have never received any booking.

**Explanation:**
For each event, the subquery checks if there is any row in `bookings` matching that `event_id`. `NOT EXISTS` only returns events where no matching booking row is found. If an event has a cancelled booking, it still has booking history, so it is not included.

### Query 3: WHERE

**Requirement:**
List `tech` events that have at least 1 available seat and start on or after `2027-02-01 09:00:00+06`.

**Explanation:**
Three conditions are combined using `WHERE` and `AND`: `category = 'tech'`, `available_seats >= 1`, and `date >= '2027-02-01 09:00:00+06'`. The results are sorted by event start time first, and then by event ID in ascending order.

### Query 4: GROUP BY and HAVING

**Requirement:**
Show events with more than 2 confirmed bookings, along with the total confirmed bookings, total tickets sold, and total revenue.

**Explanation:**
`WHERE b.status = 'confirmed'` filters out cancelled bookings before grouping. `GROUP BY e.id, e.title` groups the rows by event ID so events with the same title stay separate. `HAVING COUNT(b.id) > 2` keeps only events with more than two confirmed bookings. Finally, the result is sorted by revenue from highest to lowest, and then by `event_id` ascending if there is a tie.

## Key Features

- Three-table relational design with primary keys, foreign keys, and check constraints
- Ticket price snapshot saved in `total_price` at the time of booking
- Uses `INNER JOIN`, `NOT EXISTS`, `WHERE`, `GROUP BY`, `HAVING`, `COUNT`, and `SUM`
- Tested in PostgreSQL against the sample dataset to verify column names and sorting

## Viva Video

**EventHive Viva Video Link**
- QA-01 : https://drive.google.com/file/d/1SkiaTeWz1L7cbJ-cP7Bi2InVR_4Wpz01/view?usp=sharing
- QA-02 : https://drive.google.com/file/d/1eGV0Xj-6NtSn6ra3De5RvP7MWXS7R29k/view?usp=sharing
- QA-03 : https://drive.google.com/file/d/1wP-r66T4lmKP9RHNtbI8PhM-TvuzsVGo/view?usp=sharing
- QA-04 : https://drive.google.com/file/d/11F7nMHE1BDXQ_AWvtQR7SY0wG3ETWaHZ/view?usp=sharing

## Conclusion

EventHive shows how an event booking platform can be designed with three connected tables in PostgreSQL and queried to generate useful booking and revenue reports.
