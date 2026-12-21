# B8A3 · EventHive — Database Design & SQL Queries

**Batch 8 · Assignment 3 · PostgreSQL**

## Quick Links
- **GitHub Repository:** [SalmanFarshe/nl-m3-a3](https://github.com/SalmanFarshe/nl-m3-a3)
- **ERD (Viewable Diagram):** [View EventHive ERD on diagrams.net]([https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&viewer-ui=modern&highlight=0000ff&edit=_blank&layers=1&nav=1&title=eventhive&dark=auto#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1VemqcZ-ONo8o8VvsQYziOJ_Ox6gF_I1p%26export%3Ddownload](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&viewer-ui=modern&highlight=0000ff&edit=_blank&layers=1&nav=1&title=eventhive&dark=auto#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))
- **Viva Video (4 Answers):** [Watch Viva Video on Google Drive](https://drive.google.com/file/d/1Jfptj5jUjbddAWTWB2cStymUzHtFlyKU/view?usp=sharing)

---

## Project Overview
**EventHive** is a relational database design and SQL reporting project built for **PostgreSQL**. It models an event booking platform where organizers can create and manage events, and users (both attendees and organizers) can book tickets for events. The goal of this project is to design a normalized schema with strict constraints, visualize it using an Entity Relationship Diagram (ERD), and write accurate SQL queries for booking history, availability filtering, and revenue reporting.

---

## Design Considerations
- **Primary Keys & Timestamps:** Every table uses an auto-incrementing `id` (`SERIAL PRIMARY KEY`) along with automatically populated `created_at` and `updated_at` timestamps (`DEFAULT CURRENT_TIMESTAMP`).
- **Monetary Precision:** Prices and booking totals use `NUMERIC(10, 2)` to store exact decimal values without floating-point rounding errors.
- **Price Locking:** `bookings.total_price` stores the total cost at the time of booking (`tickets_booked * price`), ensuring historical revenue remains accurate even if an event's price changes later.
- **Seat & Booking Integrity:**
  - `total_seats > 0`, `available_seats >= 0`, and `available_seats <= total_seats`.
  - `tickets_booked > 0`, `price >= 0`, and `total_price >= 0`.
  - `role` is restricted to `'attendee'` (default) or `'organizer'`, and `status` is restricted to `'confirmed'` (default) or `'cancelled'`.
- **Application / Trigger-Level Rules:** Refreshing `updated_at` on row updates, blocking organizers from booking their own events, deducting seats on confirmed bookings, and restoring seats upon cancellation (while keeping the record in booking history) are enforced via triggers or application logic.

---

## Table Attributes

### 1. `users`
| Column | Data Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `SERIAL` | `PRIMARY KEY`, `NOT NULL` | Unique identifier for each user |
| `name` | `VARCHAR(100)` | `NOT NULL` | Full name of the user |
| `email` | `VARCHAR(255)` | `NOT NULL`, `UNIQUE` | Unique email address |
| `password` | `TEXT` | `NOT NULL` | Hashed password |
| `role` | `VARCHAR(20)` | `NOT NULL`, `DEFAULT 'attendee'`, `CHECK (role IN ('attendee', 'organizer'))` | User role |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT CURRENT_TIMESTAMP` | Account creation timestamp |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT CURRENT_TIMESTAMP` | Last updated timestamp |

### 2. `events`
| Column | Data Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `SERIAL` | `PRIMARY KEY`, `NOT NULL` | Unique identifier for each event |
| `title` | `VARCHAR(200)` | `NOT NULL` | Event title (duplicates allowed) |
| `description` | `TEXT` | `NOT NULL` | Detailed description |
| `category` | `VARCHAR(50)` | `NOT NULL` | Event category (e.g., `tech`, `music`, `workshop`) |
| `date` | `TIMESTAMPTZ` | `NOT NULL` | Scheduled date and time |
| `location` | `VARCHAR(200)` | `NOT NULL` | Venue or online location |
| `total_seats` | `INT` | `NOT NULL`, `CHECK (total_seats > 0)` | Maximum seating capacity |
| `available_seats` | `INT` | `NOT NULL`, `CHECK (available_seats >= 0 AND available_seats <= total_seats)` | Remaining available seats |
| `price` | `NUMERIC(10, 2)` | `NOT NULL`, `DEFAULT 0.00`, `CHECK (price >= 0)` | Ticket price per seat |
| `organizer_id` | `INT` | `NOT NULL`, `FOREIGN KEY -> users(id)` | Organizer who created the event |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT CURRENT_TIMESTAMP` | Record creation timestamp |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT CURRENT_TIMESTAMP` | Last updated timestamp |

### 3. `bookings`
| Column | Data Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `SERIAL` | `PRIMARY KEY`, `NOT NULL` | Unique identifier for each booking |
| `event_id` | `INT` | `NOT NULL`, `FOREIGN KEY -> events(id)` | Booked event |
| `attendee_id` | `INT` | `NOT NULL`, `FOREIGN KEY -> users(id)` | User who made the booking |
| `tickets_booked` | `INT` | `NOT NULL`, `CHECK (tickets_booked > 0)` | Number of tickets reserved |
| `total_price` | `NUMERIC(10, 2)` | `NOT NULL`, `CHECK (total_price >= 0)` | Locked total price at booking time |
| `status` | `VARCHAR(20)` | `NOT NULL`, `DEFAULT 'confirmed'`, `CHECK (status IN ('confirmed', 'cancelled'))` | Current booking status |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT CURRENT_TIMESTAMP` | Booking creation timestamp |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT CURRENT_TIMESTAMP` | Last updated timestamp |

---

## Table Relationships (`1:N` / `N:1` & `M:N`)
| Relationship | Forward | Reverse | Explanation |
| :--- | :---: | :---: | :--- |
| **User organizes Events** | `1:N` | `N:1` | One organizer (`users.id`) can organize zero or more events, while each event belongs to exactly one organizer (`events.organizer_id`). |
| **User makes Bookings** | `1:N` | `N:1` | One user (`users.id`) can make zero or more bookings, while each booking belongs to exactly one user (`bookings.attendee_id`). |
| **Event receives Bookings** | `1:N` | `N:1` | One event (`events.id`) can have zero or more bookings, while each booking is linked to exactly one event (`bookings.event_id`). |

- **Many-to-Many (`M:N`) Attendance:** A user can attend multiple events, and an event can have multiple attendees. This `M:N` relationship is resolved through the **`bookings`** junction table via `attendee_id` and `event_id`. The organizer relationship remains separate.

---

## Entity Relationship Diagram (ERD)
You can view the interactive ERD diagram using the link below:
- **Viewable ERD Link:** [EventHive ERD (diagrams.net)](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&viewer-ui=modern&highlight=0000ff&edit=_blank&layers=1&nav=1&title=eventhive&dark=auto#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1VemqcZ-ONo8o8VvsQYziOJ_Ox6gF_I1p%26export%3Ddownload)

---

## SQL Queries Explanation (`queries.sql`)
All four required PostgreSQL queries are placed in `queries.sql` in order, each labeled with a comment header (`-- Query 1`, `-- Query 2`, etc.):

- **`-- Query 1: Booking history`**
  Uses `INNER JOIN` across `bookings`, `users`, and `events` to retrieve every booking (including `cancelled` ones), showing `booking_id`, `attendee_name`, `event_id`, `event_title`, `tickets_booked`, `total_price`, and `status`, sorted by `booking_id` ascending.
- **`-- Query 2: Events with no booking history`**
  Uses `NOT EXISTS` with a correlated subquery on `bookings` to find events that have never received any booking. Events whose bookings were all cancelled are still treated as having booking history and are therefore excluded. Results are ordered by `event_id` ascending.
- **`-- Query 3: Available tech events`**
  Uses `WHERE`, `AND`, and `ORDER BY` to filter events where `category = 'tech'`, `available_seats >= 1`, and `date >= TIMESTAMPTZ '2027-02-01 09:00:00+06'`. Results are ordered by `date` ascending, then `event_id` ascending.
- **`-- Query 4: Ticket sales and revenue`**
  Filters confirmed bookings using `WHERE b.status = 'confirmed'`, groups by `e.id` and `e.title` (keeping events with identical titles separate), and filters groups using `HAVING COUNT(b.id) > 2`. Uses `COUNT` and `SUM` to calculate `confirmed_bookings`, `tickets_sold`, and `revenue`, ordered by `revenue` descending and `event_id` ascending for ties.

---

## Viva Video
The viva video covering all four required questions (Primary Keys, Foreign Keys, `WHERE` vs `HAVING`, and `INNER JOIN` vs `LEFT JOIN`) is available here:
- **Public Video Link:** [EventHive Viva Video](https://drive.google.com/file/d/1Jfptj5jUjbddAWTWB2cStymUzHtFlyKU/view?usp=sharing)

---

## Conclusion
This project provided hands-on experience in designing a normalized PostgreSQL database, enforcing data integrity with keys and constraints, modeling `1:N` / `M:N` relationships in an ERD, and writing accurate analytical SQL queries. With proper handling of cancellations, seat counts, and locked historical pricing, the EventHive schema ensures reliable and maintainable event reporting.

---

## Author
- **Name:** Salman Farshe
