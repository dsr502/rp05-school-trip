# School Trip Seat Booking

## About
Booking rules and consent-hold logic for school trip bus seats (`rules.py`) with automated test cases (`test_rules.py`).

## How to use it
- Use `can_book(booked_seats, days_before_trip)` to check whether a booking is `"booked"`, `"waiting_list"`, or `"closed"` (45 seats, booking closes less than 3 days before the trip).
- Use `booking_status(has_consent, hours_since_booking)` to check whether a booking is `"confirmed"`, `"held"`, or `"cancelled"` with a 48-hour consent hold (`CONSENT_HOLD_HOURS = 48`).
- Run tests with `pytest`.

## How to add a change
1. Create a branch from `main`.
2. Edit the relevant files and add tests in `test_rules.py`.
3. Open a Pull Request into `main`, fill out the PR template, and merge after review.

## Team
- `dsr502`
