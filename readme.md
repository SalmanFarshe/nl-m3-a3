# B8A3 · EventHive — Database Design & SQL Queries

**Batch 8 · Assignment 3 · PostgreSQL**

## Quick Links
- **GitHub Repository:** [SalmanFarshe/nl-m3-a3](https://github.com/SalmanFarshe/nl-m3-a3)
- **ERD (Viewable Diagram):** [View EventHive ERD on diagrams.net](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&viewer-ui=modern&highlight=0000ff&edit=_blank&layers=1&nav=1&title=eventhive&dark=auto#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1VemqcZ-ONo8o8VvsQYziOJ_Ox6gF_I1p%26export%3Ddownload)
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

*(Note: If you also export the diagram as `erd.png` and place it in the root folder, you can embed it directly here using `![EventHive ERD](./erd.png)`.)*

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