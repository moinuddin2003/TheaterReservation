# How CineBook Prevents Double Booking

CineBook prevents two customers from reserving the same seat for the same showtime by combining transactional checks, database row locks, expiring seat holds, and unique database indexes. A seat is considered unavailable when it has an unexpired active hold or an active booking item for that showtime.

## Creating a seat hold

`HoldSeatsAction` performs the reservation work inside a database transaction:

1. It locks the showtime row with `lockForUpdate()`. Requests to hold seats for the same showtime therefore proceed through the availability check in a serialized transaction on database engines that support row-level locking.
2. It verifies that the showtime is still bookable, that the submitted seat IDs are distinct, and that the number of seats is within the configured limit.
3. It marks expired active holds for the showtime as expired. This clears their active-hold database uniqueness entries before new holds are written.
4. It loads and locks the selected seat rows in ID order, verifies that every seat belongs to the showtime's screen, and rejects disabled seats.
5. It checks for selected seats that have either an unexpired active hold or an active booking item.
6. If all seats remain available, it creates a pending booking and active seat-hold records with a shared expiration time.

If a validation check fails, the action raises a validation error and the transaction does not create a partial booking or partial set of holds.

## Database constraints

Application checks are backed by unique indexes in the schema:

- `seat_holds` has a generated `active_key` that is `1` while a hold's status is `active` and `NULL` otherwise. The unique index on `(showtime_id, seat_id, active_key)` permits at most one active hold for a seat at a showtime, while allowing historical expired, released, or converted holds to remain.
- `booking_items` uses the same generated-key pattern and a unique index on `(showtime_id, seat_id, active_key)`. This prevents two active booking items from claiming the same seat at a showtime.

The generated key depends on status, not on the expiration timestamp. For that reason, expired holds must be transitioned out of the `active` status before another hold for that seat can be inserted. `HoldSeatsAction` performs this cleanup for the requested showtime before creating new holds.

## From hold to confirmed booking

Payment confirmation is handled by `ConfirmBookingAction` in a transaction. It locks the payment, booking, and active hold rows, then checks that the booking is still pending, has not passed its hold deadline, and still has the full set of active holds.

When the checks pass, the action creates a booking item and ticket for each held seat, changes each hold to `converted`, and marks the booking confirmed. The active booking items then reserve those seats after the temporary holds are converted. The unique index on `booking_items` is an additional database-level guard against duplicate active claims.

## Releasing seats

- Expired holds are marked `expired` when a later hold request is processed for that showtime.
- Failed or expired checkout webhooks release the booking's active holds through `ReleaseHoldAction`.
- Cancelling a booking changes its active booking items to `cancelled` and releases any remaining active holds.
- Cancelling a showtime also cancels its active booking items and releases active holds.
- If payment arrives after the booking can no longer be confirmed, the late-payment handler does not assign the seat; it records a refund for processing.

Once a hold or booking item is no longer active, its generated key becomes `NULL`, so the unique index no longer treats it as a current seat claim.

## Regression coverage

The feature test `a customer cannot hold a seat already held by another customer` in `tests/Feature/CustomerBookingPagesTest.php` verifies that a second customer is rejected when another customer already holds the seat, and that no second booking or active hold is created.

This test covers the normal conflicting-hold flow; it is not a multi-process concurrency test. The row-locking and unique-index behavior provide the corresponding safeguards at transaction and database level.

## Relevant implementation

- `app/Actions/HoldSeatsAction.php` — validates availability and creates holds.
- `app/Actions/ConfirmBookingAction.php` — converts valid holds into booked seats and tickets.
- `app/Actions/ReleaseHoldAction.php` — releases holds after checkout failure or expiry.
- `app/Actions/CancelBookingAction.php` — frees active booking items when a booking is cancelled.
- `database/migrations/2026_10_13_000010_create_seat_holds_table.php` — active-hold generated key and unique index.
- `database/migrations/2026_10_13_000011_create_booking_items_table.php` — active-booking generated key and unique index.
