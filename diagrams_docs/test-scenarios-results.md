# Manual Test Scenarios – Cinema Reservation System
## UC01 – View Screenings

### TC-01 – Display available screenings

**Actor:** User  
**Precondition:** The database contains screenings.

**Steps:**
1. Open the application and select **Screenings**.
2. Inspect the movie cards and their showtimes.
3. Select one showtime.

**Expected result:** The screenings are displayed with their movie, date, time, room and price in CZK. The selected showtime opens its seating layout.

- [x] Passed
- [ ] Failed
- [ ] Blocked

**Subtest results:**

| Check | Result | Observation |
| --- | --- | --- |
| Movie information displayed | Passed | Movie cards displayed. |
| Screening date and time displayed | Passed | Showtimes displayed. |
| Room displayed | Passed | Cinema hall displayed. |
| Price in CZK displayed | Passed | Prices displayed in CZK. |
| Selecting a showtime opens its seating layout | Passed | Confirmed by screenshots. |

**Notes:** All expected results were met.

## UC02 – View Reservations

### TC-02 – Display the user's own reservations

**Actor:** User  
**Precondition:** The test user and another user have existing reservations.

**Steps:**
1. Open **My Reservations** as the test user (user 1 in the current version).
2. Compare the displayed reservations with the known test reservations.
3. Inspect the displayed statuses and available actions.

**Expected result:** Only the test user's reservations are displayed, with their correct identifiers, seat counts and statuses. Pending reservations offer payment and cancellable reservations offer cancellation.

- [x] Passed
- [ ] Failed
- [ ] Blocked

**Subtest results:**

| Check | Result | Observation |
| --- | --- | --- |
| Only reservations belonging to user 1 displayed | Passed | UI and GET /api/reservations/user/1 both show IDs 1, 2 and 7; IDs 3–6 are excluded. |
| Identifiers, seat counts and statuses match backend | Passed | IDs 1, 2 and 7 have 2, 3 and 5 seats respectively; statuses RESERVED, PENDING, PENDING. |
| Pending reservations offer payment | Passed | Pay action displayed for pending reservations. |
| Cancellable reservations offer cancellation | Passed | Cancel action displayed in the UI. |

**Notes:** Filtering is by user ID, not contact email. Reservation #7 has a different contact email but is returned for user 1.

## UC03 – Create Reservation

### TC-03 – Reserve available seats

**Actor:** User  
**Precondition:** A screening has at least two free seats.

**Steps:**
1. Open the screening and inspect the seating layout.
2. Verify that **Continue** is disabled when no seat is selected.
3. Select two free seats and verify that they are visually marked as selected.
4. Click **Continue** and open **My Reservations**.
5. Reopen the seating layout for the same screening.

**Expected result:** A single `PENDING` reservation is created for both seats. Both seats are temporarily held and cannot be selected by another customer. The reservation expiration time is displayed (five minutes after creation).

- [ ] Passed
- [x] Failed
- [ ] Blocked

**Subtest results:**

| Check | Result | Observation |
| --- | --- | --- |
| Continue disabled when no seat selected | Passed | Reported/assessed during UI testing. |
| Two free seats can be selected and are highlighted | Passed | Seat selection observed. |
| One PENDING reservation created for both seats | Passed | Reservation #8, screening #8, seats 55 and 65. |
| Both seats are temporarily held and unavailable | Passed |  |
| Five-minute expiration time displayed | Failed | Only creation time is displayed. |

**Notes:** Reservation creation works, but the expiration time is missing. 

### TC-04 – Reject a reservation of an occupied seat

**Actor:** User  
**Precondition:** A screening contains a `RESERVED` seat and a freshly held `PENDING` seat (less than five minutes old).

**Steps:**
1. Open the seating layout and try to select the occupied seats.
2. To verify server-side rejection, send a reservation request for each occupied seat using a REST client (`POST /api/reservations`, with `screeningId`, `seatIds` and `userId`). Alternatively, test a stale seating layout opened before another booking was made.

**Expected result:** Both occupied seats are unavailable for selection. The server rejects each conflicting request with an appropriate reason. No duplicate reservation is created and the original reservations remain unchanged.

- [ ] Passed
- [x] Failed
- [ ] Blocked

**Subtest results:**

| Check | Result | Observation |
| --- | --- | --- |
| RESERVED seat unavailable for selection in UI | Passed | Tester confirmed that a reserved seat cannot be selected. |
| API rejects conflicting request for RESERVED seat | Passed | POST for screening #1, seat #22 returned HTTP 500; no new reservation appeared. |
| API rejects conflicting request for fresh PENDING seat | Passed | A second HTTP 500 was recorded. |
| Appropriate conflict response/reason returned | Failed | HTTP 500 Internal Server Error instead of a meaningful conflict response. |
| No duplicate reservation created; originals unchanged | Passed | GET /api/reservations still returned the same eight reservations. |

### TC-05 – Reserve a seat after its hold expires

**Actor:** User  
**Precondition:** A seat is held by an unpaid `PENDING` reservation.

**Steps:**
1. Wait slightly more than five minutes without paying for the reservation.
2. Reload the seating layout without manually cancelling the old reservation.
3. Attempt to reserve the same seat for another user (use a REST client if necessary).

**Expected result:** The expired hold no longer blocks the seat. The new reservation succeeds and starts a new five-minute hold. The expired reservation cannot still claim the seat.

- [ ] Passed
- [x] Failed
- [ ] Blocked

**Subtest results:**

| Check | Result | Observation |
| --- | --- | --- |
| Hold expires after five minutes and seat becomes available | Failed | Rebooking seat #53 of screening #8 was rejected; elapsed time was assumed in the session, not independently recorded. |
| Another user can reserve the released seat | Failed | POST for user #2 returned HTTP 500. |
| Expired reservation no longer claims the seat | Failed | The seat could not be rebooked; consistent with the missing expiration implementation. |

## UC04 – Pay Reservation

### TC-06 – Pay for a valid reservation

**Actor:** User  
**Precondition:** The user has an unexpired `PENDING` reservation.

**Steps:**
1. Open **My Reservations** and locate the reservation.
2. Click **Pay** and complete the payment (simulated in version 1.0).
3. Inspect the reservation and reopen the seating layout.

**Expected result:** The system reports successful payment. The reservation changes to `RESERVED` and its seats remain unavailable for other bookings. The reservation no longer offers a **Pay** action.

- [x] Passed
- [ ] Failed
- [ ] Blocked

**Subtest results:**

| Check | Result | Observation |
| --- | --- | --- |
| Valid pending reservation can be paid | Passed | Tester confirmed successful payment. |
| Reservation changes to RESERVED | Passed | Reported successful payment workflow. |
| Pay action disappears after payment | Passed | Button dissappeared after payment. |
| Seats remain unavailable for other bookings | Passed | No separate seat-layout check was recorded. |


### TC-07 – Reject payment for an expired reservation

**Actor:** User  
**Precondition:** A separate `PENDING` reservation has been unpaid for more than five minutes, and no one has rebooked its seats.

**Steps:**
1. Attempt to pay for the expired reservation in **My Reservations**.
2. If it is no longer listed, attempt payment using its recorded ID (`POST /api/reservations/{id}/pay`).
3. Reload the seating layout and check availability.

**Expected result:** Payment is rejected because the reservation has expired or no longer exists. The reservation is cancelled or otherwise no longer active, and its seats are `FREE`.

- [ ] Passed
- [x] Failed
- [ ] Blocked

**Subtest results:**

| Check | Result | Observation |
| --- | --- | --- |
| Payment for expired reservation is rejected | Failed | Tester confirmed that an expired reservation could still be paid. |
| Expired reservation is cancelled or no longer active | Failed | Expired reservation remains eligible for payment. |
| Expired reservation seats become FREE | Failed |  |

### TC-08 – Reject payment for an invalid reservation

**Actor:** User  
**Precondition:** An already paid (`RESERVED`) reservation exists and an unused reservation ID is known.

**Steps:**
1. Verify that the paid reservation has no **Pay** action.
2. Using a REST client, send a payment request for the paid reservation.
3. Repeat the request with the nonexistent reservation ID.

**Expected result:** Both payment requests are rejected with appropriate reasons. No additional payment or reservation is created, and the existing reservation remains unchanged.

- [ ] Passed
- [x] Failed
- [ ] Blocked

**Subtest results:**

| Check | Result | Observation |
| --- | --- | --- |
| Already paid reservation offers no Pay action | Passed | Observed for RESERVED reservation #1 during TC-02. |
| Repeat payment for already paid reservation rejected | Passed | POST /api/reservations/1/pay returned HTTP 500. |
| Appropriate error returned for already paid reservation | Failed | HTTP 500 instead of a meaningful conflict response. |
| Payment for nonexistent reservation rejected appropriately | Passed | POST /api/reservations/99999/pay returned HTTP 404. |

**Notes:** Both invalid requests are rejected, but the already-paid case returns an incorrect HTTP status.

### TC-09 – Handle a failed payment

**Actor:** User  
**Precondition:** An unexpired `PENDING` reservation and a test payment service capable of returning a declined payment.

**Steps:**
1. Select **Pay** for the reservation.
2. Simulate a declined payment using the test payment service.
3. Inspect the reservation and its seats.

**Expected result:** The system reports the payment failure. The reservation remains `PENDING` and is not confirmed. Its seats remain temporarily held until the original hold expires or the reservation is cancelled.

- [ ] Passed
- [ ] Failed
- [x] Blocked

**Subtest results:**

| Check | Result | Observation |
| --- | --- | --- |
| Simulate a declined payment | Blocked | Payment service always succeeds; no decline simulation is available. |
| System reports payment failure | Blocked | Cannot trigger the required failure. |
| Reservation remains PENDING | Blocked | Cannot observe the declined-payment path. |
| Seats remain temporarily held until expiry/cancellation | Blocked | Cannot observe the declined-payment path. |

**Notes:** The test cannot be executed with the current payment implementation.

## UC05 – Cancel Reservation

### TC-10 – Cancel an existing reservation

**Actor:** User  
**Precondition:** The user has a valid `PENDING` reservation and a cancellable `RESERVED` reservation for different seats.

**Steps:**
1. Open **My Reservations** and click **Cancel** on the pending reservation.
2. Verify the result in the reservation list and seating layout.
3. Repeat with the paid reservation.

**Expected result:** Both reservations are cancelled (shown as `CANCELLED` or removed from active reservations). Their seats become `FREE` and can be booked again. Neither reservation can be paid again.

- [x] Passed
- [ ] Failed
- [ ] Blocked

**Subtest results:**

| Check | Result | Observation |
| --- | --- | --- |
| Cancel a PENDING reservation | Passed | Cancellation workflow reported working; individual IDs not recorded. |
| Cancel a RESERVED reservation | Passed | Cancellation workflow reported working; individual IDs not recorded. |
| Cancelled reservations are inactive or CANCELLED | Passed |  |
| Released seats are FREE and can be rebooked | Passed |  |
| Cancelled reservations cannot be paid | Passed |  |

**Notes:** Tester reported that cancellation works. Overall result follows the manual session assessment; individual follow-up assertions require confirmation.

### TC-11 – Reject cancellation of an invalid reservation

**Actor:** User  
**Precondition:** A cancelled reservation and an unused reservation ID are available.

**Steps:**
1. Verify that the cancelled reservation has no **Cancel** action if it is still displayed.
2. Using a REST client, send a cancellation request for the cancelled reservation (`POST /api/reservations/{id}/cancel`).
3. Repeat with the nonexistent reservation ID.

**Expected result:** Both invalid cancellation requests are rejected with appropriate reasons. Other reservations and seat availability remain unchanged.

- [ ] Passed
- [x] Failed
- [ ] Blocked

**Subtest results:**

| Check | Result | Observation |
| --- | --- | --- |
| Cancelled reservation has no Cancel action | Passed | You cannot access canceled reservations. |
| Repeat cancellation of cancelled reservation rejected | Passed | POST /api/reservations/6/cancel returned HTTP 500. |
| Appropriate error returned for already cancelled reservation | Failed | HTTP 500 instead of a meaningful conflict response. |
| Nonexistent reservation cancellation rejected appropriately | Passed | POST /api/reservations/99999/cancel returned HTTP 404. |
| Other reservations and seat availability unchanged | Passed | |

## UC06 – Manage Reservations

### TC-12 – View all reservations and cancel another user's reservation

**Actor:** Admin  
**Precondition:** Reservations belonging to multiple users exist, including an active reservation belonging to someone other than user 1.

**Steps:**
1. Open **Admin** using the administrator view.
2. Verify that reservations from multiple users are displayed.
3. Click **Cancel** for the other user's active reservation.
4. Inspect the updated admin list and the seating layout of the affected screening.

**Expected result:** The admin can view all reservations and cancel the selected reservation. The reservation is no longer active and its seats become `FREE`. Unrelated reservations remain unchanged.

- [x] Passed
- [ ] Failed
- [ ] Blocked

**Subtest results:**

| Check | Result | Observation |
| --- | --- | --- |
| Admin view displays reservations from multiple users | Passed | Tester reported that the admin workflow works. |
| Admin can cancel another user’s active reservation | Passed | Tester reported successful completion of the scenario. |
| Affected seats become FREE | Passed |  |
| Unrelated reservations remain unchanged | Passed |  |

**Notes:** Admin management was reported working. Overall result follows the manual session assessment; follow-up assertions were not individually documented.

### TC-13 – Reject admin cancellation of a nonexistent reservation

**Actor:** Admin  
**Precondition:** An unused reservation ID is known.

**Steps:**
1. Attempt to cancel the nonexistent reservation through a REST client using the cancellation endpoint available in the tested version.
2. Reload the admin reservation list.

**Expected result:** The system rejects the cancellation with a reservation-not-found reason. No existing reservation or seat is changed.

- [x] Passed
- [ ] Failed
- [ ] Blocked

**Subtest results:**

| Check | Result | Observation |
| --- | --- | --- |
| Cancellation of nonexistent reservation rejected | Passed | POST /api/reservations/99999/cancel returned HTTP 404 Not Found. |
| Existing reservations and seats remain unchanged | Passed |  |

**Notes:** The cancellation endpoint correctly reports a nonexistent reservation. Overall pass follows the manual session assessment; absence of side effects was not separately confirmed.

### TC-14 – Prevent access to administrator functions by a regular user

**Actor:** User  
**Precondition:** The user has no administrator privileges.

**Steps:**
1. As a regular customer (or using a fresh unauthenticated browser session in version 1.0), attempt to open `/admin`.
2. Attempt to retrieve all reservations through the admin API. In version 1.0, the list is exposed at `GET /api/reservations`.

**Expected result:** Access is denied. A regular or unauthenticated user cannot view all reservations or use administrative functions.

- [ ] Passed
- [x] Failed
- [ ] Blocked

**Subtest results:**

| Check | Result | Observation |
| --- | --- | --- |
| Unauthenticated user denied access to /admin | Failed | Tester reported access in a private browser window; exact URL was not repeated in the confirmation. |
| Unauthenticated user denied access to all reservations API | Failed | GET /api/reservations returned all eight reservations from PowerShell without an authorization header. |
| Administrator functions restricted to authorized users | Failed | Version 1.0 has no role protection; cancellation endpoint also accepts requests without explicit credentials. |

**Notes:** Administrator access control is missing. The API exposure alone is sufficient to fail this test; the exact private-window admin URL can be rechecked if needed.

---

## Test summary

| Result | Number of tests |
| --- | ---: |
| Passed | 6 |
| Failed | 7 |
| Blocked | 1 |
| Not executed | 0 |
| Total | 14 |

**Overall notes:**

The main reservation workflow is functional: screenings and reservations can be viewed, reservations can be created, simulated payment and cancellation work, and the admin interface can manage reservations.

The main deficiencies identified are missing reservation expiration display and enforcement, HTTP 500 responses for invalid state transitions or occupied-seat conflicts, and missing administrator authorization. Declined payments cannot be simulated in this version.

The overall results (6 passed, 7 failed, 1 blocked) reproduce the manual session assessment. They do not imply that every assertion in a passed test was independently verified. In particular, repeat the fresh pending-seat conflict in TC-04, confirm the timing in TC-05, and verify the remaining seat/status and no-side-effect checks listed as **Not verified** before treating the report as a fully evidenced acceptance test. No test code or application code was changed.
