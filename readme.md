# B8A3 · EventHive — Database Design & SQL Queries

**Batch 8 · Assignment 3 · PostgreSQL**

## Overview
This repository contains the database design (ERD), SQL reporting queries, and viva video submission for **EventHive**, an event booking platform built on PostgreSQL.

## Deliverables
1. **ERD Diagram:** Visual schema showing `users`, `events`, and `bookings` tables with PostgreSQL data types, PK/FK keys, constraints (`UNIQUE`, `NOT NULL`, `DEFAULT`, `CHECK`), and `1:N` / `M:N` relationships.
   - **ERD Link / File:** `<Insert your Lucidchart / diagrams.net link or image path here>`
2. **SQL Queries (`queries.sql`):** Four PostgreSQL reporting queries:
   - **Query 1:** Booking history (includes cancelled bookings, ordered by `booking_id`).
   - **Query 2:** Events with no booking history (uses `NOT EXISTS`).
   - **Query 3:** Available `tech` events on or after `2027-02-01 09:00:00+06`.
   - **Query 4:** Ticket sales and revenue for events with more than 2 confirmed bookings.
3. **Viva Video:** Answers to all 4 questions (2–4 minutes each).
   - **Video Link:** `<Insert your Google Drive / YouTube unlisted link here>`

## Database Schema Summary
- **`users`**: `id` (PK), `name`, `email` (UNIQUE), `password`, `role` (`attendee` default / `organizer`), `created_at`, `updated_at`.
- **`events`**: `id` (PK), `title`, `description`, `category`, `date` (`TIMESTAMPTZ`), `location`, `total_seats` (`> 0`), `available_seats` (`0` to `total_seats`), `price` (`>= 0`, `NUMERIC(10,2)`), `organizer_id` (FK -> `users.id`), `created_at`, `updated_at`.
- **`bookings`**: `id` (PK), `event_id` (FK -> `events.id`), `attendee_id` (FK -> `users.id`), `tickets_booked` (`> 0`), `total_price` (`>= 0`, `NUMERIC(10,2)`), `status` (`confirmed` default / `cancelled`), `created_at`, `updated_at`.

> **Note on Business Logic:** Dynamic rules such as preventing overbooking, deducting/restoring `available_seats`, rejecting self-booking by an organizer, and refreshing `updated_at` on row updates are handled at the application/trigger layer.

## Author
- **Name:** Salman Farshe