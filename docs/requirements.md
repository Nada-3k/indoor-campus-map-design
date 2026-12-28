# Requirements

The team chose an incremental process, so that students and staff could give feedback after each release.

## Functional requirements

1. **Search:** find a classroom or lab by room number, or an office by number or instructor name. Results show the building and floor.
2. **Appointments:** students book a free slot in an instructor's office hours. Double bookings are rejected.
3. **Room booking:** instructors view timetables and book a free classroom or lab. Overlapping bookings are rejected.
4. **Directions:** users get a normal route, or an accessible route that avoids stairs.
5. **Filter and details:** users filter locations by category and see seating capacity, total PCs and working PCs.
6. **Favorites:** logged-in users save locations and open them on the map.
7. **Equipment:** instructors and IT staff update projector status and working PC counts.
8. **Problem reports:** instructors report faulty equipment. IT staff move each report from Pending to In progress to Resolved.
9. **Login:** the university login system verifies users and their type.

## Non-functional requirements

| Goal | Measure |
|---|---|
| Fast | Results in less than 5 seconds |
| Available | At least 99% of the time each month |
| Cross-platform | Main functions pass acceptance tests on Android and iOS |
| Scalable | 1,000 users at once with responses under 5 seconds |
