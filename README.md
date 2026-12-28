# Interactive Indoor Campus Map: Software Design

Requirements and UML design for a mobile app that helps students and staff find rooms, book them, and report broken equipment. This is a design project, so there is no application code.

![Use case diagram](diagrams/use-case.png)

## What the app would do

- Search for classrooms, labs and offices
- Give step-by-step directions, including routes without stairs
- Book rooms, and appointments with instructors
- Save favorite locations
- Track equipment and report problems to IT staff

See the [requirements](docs/requirements.md).

## Structure

![Class diagram](diagrams/class.png)

More: [context](diagrams/context.png) and [layered architecture](diagrams/architecture.png)

## Behaviour

| Function | Sequence | Activity |
|---|---|---|
| Search locations | [view](diagrams/sequence-1-search-locations.png) | [view](diagrams/activity-1-search-locations.png) |
| Schedule an appointment | [view](diagrams/sequence-2-schedule-appointment.png) | [view](diagrams/activity-2-schedule-appointment.png) |
| Book a room | [view](diagrams/sequence-3-room-booking.png) | [view](diagrams/activity-3-room-booking.png) |
| Get directions | [view](diagrams/sequence-4-get-directions.png) | [view](diagrams/activity-4-get-directions.png) |
| Filter locations | [view](diagrams/sequence-5-filter-locations.png) | [view](diagrams/activity-5-filter-locations.png) |
| Manage favorites | [view](diagrams/sequence-6-manage-favorites.png) | [view](diagrams/activity-6-manage-favorites.png) |
| Manage equipment | [view](diagrams/sequence-7-manage-equipment.png) | [view](diagrams/activity-7-manage-equipment.png) |
| Report a problem | [view](diagrams/sequence-8-report-problem.png) | [view](diagrams/activity-8-report-problem.png) |
| Log in | [view](diagrams/sequence-9-login.png) | [view](diagrams/activity-9-login.png) |

## About

Group project (four students) for CS 385, Software Engineering, Princess Nourah bint Abdulrahman University, 2026.
