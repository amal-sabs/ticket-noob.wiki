# Project Overview

The Ticket Reservation Application is a Java-based Android app for booking tickets to events such as movies, concerts, travel, or sports. Users can browse events, reserve tickets, and receive confirmations digitally. Admins can manage events efficiently.

# Intended Users
* Customers - end-users who reserve tickets
* Administrators / Event Organizers - manage events

# Functional Requirements
## Users
* Register using email or phone
* View a list of available events
* Search and filter events by date, location, or category
* Cancel reservations
* Receive confirmations via email or SMS

## Administrators
* Add new events
* Edit existing events
* Cancel events

# Non-Functional Requirements
* Concurrent users: Firebase backend (handles concurrency automatically)
* Cloud-based: Firebase firestore

# UI Design
**Navigation flow:**

Splash Screen → Login/Register → Home (Event List) → Event Details → Reservation Confirmation

**Screens:** 
1. Splash Screen – logo & loading
2. Login/Register – email/phone + password
3. Home – search/filter, RecyclerView for events
4. Event Details – event info, reserve ticket button
5. Reservation Confirmation – reservation ID & status
6. Admin Dashboard – add/edit/cancel events

# Architecture
UI (Activities) → ViewModel → Service Layer → Repository → Database / Cloud

# Domain Model Diagram
<img width="656" height="189" alt="domainModel345 drawio" src="https://github.com/user-attachments/assets/3494c947-c499-4a53-93fe-44c8331cf2ba" />

# Database Schema Design

| USERS | EVENTS | Reservation |
|---|---|---|
| user_id (PK)<br>name<br>email (unique)<br>phone (unique)<br>password_hash<br>role (CUSTOMER / ADMIN)<br>created_at | event_id (PK)<br>title<br>description<br>date<br>location<br>category<br>price<br>capacity<br>available_seats<br>status (ACTIVE / CANCELLED)<br>created_by (FK → USERS.user_id)<br>created_at | reservation_id (PK)<br>user_id (FK → USERS.user_id)<br>event_id (FK → EVENTS.event_id)<br>ticket_count<br>reservation_date<br>status (CONFIRMED / CANCELLED) |
