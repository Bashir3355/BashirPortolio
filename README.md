# Learning Practice: Black-Box Testing, Part 2

**Application under test:** North Vacation Booking
**Techniques:** Decision table testing and state transition testing

This document contains my completed work for Steps 1 through 6. All test cases are derived from the written requirements only, with no application code.

## Assumptions

The requirements leave a few details open. I made these assumptions so the expected results are unambiguous:

1. **Validation order:** Invalid reservation information (`ValueError`) is checked before availability (`UnavailableError`). A request that is both invalid and unavailable raises `ValueError`.
2. **Price formula:**
   `price = (nights × $200) + $50 cleaning fee + (max(0, guests − 5) × $25 × nights)`
3. **Zero or negative nights:** If the check-in date is the same as or after the checkout date, the dates are invalid. This is a date problem, not a "nights out of range" problem.
4. **Checkout night:** The checkout date is not a reserved night. Another booking that starts on my checkout date does not conflict with my reservation.
5. **Check-in timing:** A confirmed reservation can only check in on its check-in date. Trying earlier raises `InvalidStateError`.
6. **Invalid transitions:** Any event not listed as valid for a state raises `InvalidStateError`, and the reservation stays in its current state.
7. **Dates:** Test dates are written without a year (as in the example) and all fall in the same year.

---

## Step 1: Identify Conditions and Actions

### Conditions (what affects whether a reservation is accepted)

| ID | Condition |
| -- | --------- |
| C1 | The check-in date is before the checkout date (dates are valid). |
| C2 | The reservation is between 1 and 31 nights, inclusive. |
| C3 | The reservation includes between 1 and 12 guests, inclusive. |
| C4 | Every requested night is available. |
| C5 | The reservation includes more than five guests. |

### Actions (what the application may do)

| ID | Action |
| -- | ------ |
| A1 | Create the reservation (it begins in the `Pending` state). |
| A2 | Calculate the standard reservation price (nights × $200 + $50 cleaning fee). |
| A3 | Add the extra guest fee ($25 per night for each guest over five). |
| A4 | Raise a `ValueError`. |
| A5 | Raise an `UnavailableError`. |

---

## Step 2: Decision Table

`T` = true, `F` = false, `-` = condition does not affect the result, `X` = action occurs.

| Conditions and Actions         | Rule 1 | Rule 2 | Rule 3 | Rule 4 | Rule 5 | Rule 6 |
| ------------------------------ | :----: | :----: | :----: | :----: | :----: | :----: |
| Dates are valid                |   T    |   T    |   F    |   T    |   T    |   T    |
| Number of nights is valid      |   T    |   T    |   -    |   F    |   T    |   T    |
| Number of guests is valid      |   T    |   T    |   -    |   -    |   F    |   T    |
| Requested nights are available |   T    |   T    |   -    |   -    |   -    |   F    |
| More than five guests          |   F    |   T    |   -    |   -    |   -    |   -    |
| **Create reservation**         |   X    |   X    |        |        |        |        |
| **Calculate standard price**   |   X    |   X    |        |        |        |        |
| **Add extra guest fee**        |        |   X    |        |        |        |        |
| **Raise `ValueError`**         |        |        |   X    |   X    |   X    |        |
| **Raise `UnavailableError`**   |        |        |        |        |        |   X    |

### Rule descriptions

- **Rule 1:** A valid, available reservation for five or fewer guests is created at the standard price with no extra guest fee.
- **Rule 2:** A valid, available reservation for more than five guests is created and the extra guest fee is added.
- **Rule 3:** Invalid dates (check-in not before checkout) raise `ValueError`. Nights, guests, and availability are not evaluated.
- **Rule 4:** Valid dates but more than 31 nights raises `ValueError`.
- **Rule 5:** Valid dates and nights, but the guest count is below 1 or above 12, raises `ValueError`.
- **Rule 6:** Everything is valid but at least one requested night is unavailable, so `UnavailableError` is raised.

---

## Step 3: Decision Table Test Cases

Every rule has at least one test case. Extra cases cover boundary values (1 night, 31 nights, 5 vs. 6 guests, 1 vs. 12 guests).

| Test ID | Rule | Conditions | Input values | Expected action | Expected price or exception |
| ------- | :--: | ---------- | ------------ | --------------- | --------------------------- |
| TC01 | 1 | Dates valid, nights valid, guests valid, available, ≤ 5 guests | Check-in Oct 1, checkout Oct 4 (3 nights), 3 guests, all nights available | Create reservation; calculate standard price | **$650** = 3 × $200 ($600) + $50 cleaning |
| TC02 | 1 | Same as TC01, boundary of exactly 5 guests | Check-in Oct 1, checkout Oct 4 (3 nights), 5 guests, all nights available | Create reservation; no extra guest fee | **$650** = $600 + $50 (5 guests is not over five) |
| TC03 | 1 | Minimum nights and minimum guests | Check-in Oct 1, checkout Oct 2 (1 night), 1 guest, all nights available | Create reservation; calculate standard price | **$250** = $200 + $50 |
| TC04 | 2 | Valid, available, more than 5 guests | Check-in Oct 1, checkout Oct 4 (3 nights), 8 guests, all nights available | Create reservation; calculate standard price; add extra guest fee | **$875** = $600 + $50 + (3 extra guests × $25 × 3 nights = $225) |
| TC05 | 2 | Boundary of exactly 6 guests | Check-in Oct 1, checkout Oct 4 (3 nights), 6 guests, all nights available | Create reservation; add extra guest fee | **$725** = $600 + $50 + (1 × $25 × 3 = $75) |
| TC06 | 2 | Maximum nights and maximum guests | Check-in Oct 1, checkout Nov 1 (31 nights), 12 guests, all nights available | Create reservation; add extra guest fee | **$11,675** = $6,200 + $50 + (7 × $25 × 31 = $5,425) |
| TC07 | 1 | Checkout night belongs to another booking (checkout night is not reserved) | Check-in Oct 1, checkout Oct 4 (3 nights), 3 guests, another booking starts Oct 4 | Create reservation | **$650** = $600 + $50 |
| TC08 | 3 | Dates invalid (check-in after checkout) | Check-in Oct 4, checkout Oct 1, 3 guests | Raise `ValueError` | `ValueError` |
| TC09 | 3 | Dates invalid (check-in equals checkout, zero nights) | Check-in Oct 1, checkout Oct 1, 3 guests | Raise `ValueError` | `ValueError` |
| TC10 | 4 | Dates valid, too many nights | Check-in Oct 1, checkout Nov 2 (32 nights), 2 guests | Raise `ValueError` | `ValueError` |
| TC11 | 5 | Dates and nights valid, too few guests | Check-in Oct 1, checkout Oct 4 (3 nights), 0 guests | Raise `ValueError` | `ValueError` |
| TC12 | 5 | Dates and nights valid, too many guests | Check-in Oct 1, checkout Oct 4 (3 nights), 13 guests | Raise `ValueError` | `ValueError` |
| TC13 | 6 | Valid reservation, a middle night is unavailable | Check-in Oct 1, checkout Oct 4 (3 nights), 3 guests, Oct 2 already booked | Raise `UnavailableError` | `UnavailableError` |
| TC14 | 6 | Valid reservation, only the last night is unavailable; guest count does not matter | Check-in Oct 1, checkout Oct 4 (3 nights), 8 guests, Oct 3 already booked | Raise `UnavailableError`; no reservation created | `UnavailableError` |

**Rule coverage:** Rule 1 (TC01, TC02, TC03, TC07), Rule 2 (TC04, TC05, TC06), Rule 3 (TC08, TC09), Rule 4 (TC10), Rule 5 (TC11, TC12), Rule 6 (TC13, TC14).

---

## Step 4: Reservation States and Events

### States

| State | Description |
| ----- | ----------- |
| `Pending` | A new valid reservation waiting for payment. |
| `Confirmed` | Payment succeeded. The guest is waiting for check-in. |
| `Checked In` | The guest has arrived on the check-in date. |
| `Completed` | The guest has checked out. This is a final state. |
| `Cancelled` | The reservation was cancelled or payment failed. This is a final state. |

### Events

| Event | Description |
| ----- | ----------- |
| Payment succeeds | The payment is accepted. |
| Payment fails | The payment is declined or errors out. |
| Guest cancels | The guest cancels the reservation. |
| Guest checks in | The guest checks in on the check-in date. |
| Guest checks out | The guest checks out after the stay. |

### State diagram

```mermaid
stateDiagram-v2
    state "Checked In" as CheckedIn
    [*] --> Pending: Valid reservation created
    Pending --> Confirmed: Payment succeeds
    Pending --> Cancelled: Payment fails
    Pending --> Cancelled: Guest cancels
    Confirmed --> Cancelled: Guest cancels
    Confirmed --> CheckedIn: Guest checks in (on check-in date)
    CheckedIn --> Completed: Guest checks out
    Completed --> [*]
    Cancelled --> [*]
```

---

## Step 5: State Transition Table

**Valid transitions: 6. Invalid transitions: 13. Total: 19.**

| # | Current State | Event | Expected State | Expected Result | Type |
| - | ------------- | ----- | -------------- | --------------- | ---- |
| 1 | Pending | Payment succeeds | Confirmed | The reservation is confirmed. | Valid |
| 2 | Pending | Payment fails | Cancelled | The reservation is cancelled and the dates are released. | Valid |
| 3 | Pending | Guest cancels | Cancelled | The reservation is cancelled and the dates are released. | Valid |
| 4 | Confirmed | Guest cancels | Cancelled | The reservation is cancelled and the dates are released. | Valid |
| 5 | Confirmed | Guest checks in (on check-in date) | Checked In | The guest is checked in. | Valid |
| 6 | Checked In | Guest checks out | Completed | The reservation is completed. | Valid |
| 7 | Pending | Guest attempts to check in | Pending | An `InvalidStateError` is raised. | Invalid |
| 8 | Pending | Guest attempts to check out | Pending | An `InvalidStateError` is raised. | Invalid |
| 9 | Confirmed | Payment succeeds again | Confirmed | An `InvalidStateError` is raised. | Invalid |
| 10 | Confirmed | Payment fails | Confirmed | An `InvalidStateError` is raised. | Invalid |
| 11 | Confirmed | Guest attempts to check out | Confirmed | An `InvalidStateError` is raised. | Invalid |
| 12 | Confirmed | Guest attempts to check in before the check-in date | Confirmed | An `InvalidStateError` is raised. | Invalid |
| 13 | Checked In | Guest attempts to cancel | Checked In | An `InvalidStateError` is raised. | Invalid |
| 14 | Checked In | Payment succeeds | Checked In | An `InvalidStateError` is raised. | Invalid |
| 15 | Cancelled | Guest attempts to check in | Cancelled | An `InvalidStateError` is raised. | Invalid |
| 16 | Cancelled | Payment succeeds | Cancelled | An `InvalidStateError` is raised. | Invalid |
| 17 | Cancelled | Guest attempts to cancel again | Cancelled | An `InvalidStateError` is raised. | Invalid |
| 18 | Completed | Guest attempts to cancel | Completed | An `InvalidStateError` is raised. | Invalid |
| 19 | Completed | Guest attempts to check in | Completed | An `InvalidStateError` is raised. | Invalid |

### Full state/event matrix (all 25 combinations)

"Invalid" means the application raises `InvalidStateError` and the state does not change.

| Current State | Payment succeeds | Payment fails | Guest cancels | Guest checks in | Guest checks out |
| ------------- | :--------------: | :-----------: | :-----------: | :-------------: | :--------------: |
| Pending       | Confirmed | Cancelled | Cancelled | Invalid | Invalid |
| Confirmed     | Invalid | Invalid | Cancelled | Checked In | Invalid |
| Checked In    | Invalid | Invalid | Invalid | Invalid | Completed |
| Completed     | Invalid | Invalid | Invalid | Invalid | Invalid |
| Cancelled     | Invalid | Invalid | Invalid | Invalid | Invalid |

---

## Step 6: State Transition Test Cases

### Single-transition test cases

| Test ID | Starting State | Event | Expected State | Expected Result | Transition Type |
| ------- | -------------- | ----- | -------------- | --------------- | --------------- |
| ST01 | Pending | Payment succeeds | Confirmed | The reservation is confirmed. | Valid |
| ST02 | Pending | Payment fails | Cancelled | The reservation is cancelled and the dates are released. | Valid |
| ST03 | Pending | Guest cancels | Cancelled | The reservation is cancelled and the dates are released. | Valid |
| ST04 | Confirmed | Guest cancels | Cancelled | The reservation is cancelled and the dates are released. | Valid |
| ST05 | Confirmed | Guest checks in on the check-in date | Checked In | The guest is checked in. | Valid |
| ST06 | Checked In | Guest checks out after checkout | Completed | The reservation is completed. | Valid |
| ST07 | Pending | Guest attempts to check in | Pending | An `InvalidStateError` is raised. | Invalid |
| ST08 | Pending | Guest attempts to check out | Pending | An `InvalidStateError` is raised. | Invalid |
| ST09 | Confirmed | Payment succeeds again | Confirmed | An `InvalidStateError` is raised. | Invalid |
| ST10 | Confirmed | Payment fails | Confirmed | An `InvalidStateError` is raised. | Invalid |
| ST11 | Confirmed | Guest attempts to check out | Confirmed | An `InvalidStateError` is raised. | Invalid |
| ST12 | Confirmed | Guest attempts to check in before the check-in date | Confirmed | An `InvalidStateError` is raised. | Invalid |
| ST13 | Checked In | Guest attempts to cancel | Checked In | An `InvalidStateError` is raised. | Invalid |
| ST14 | Checked In | Payment succeeds | Checked In | An `InvalidStateError` is raised. | Invalid |
| ST15 | Cancelled | Guest attempts to check in | Cancelled | An `InvalidStateError` is raised. | Invalid |
| ST16 | Cancelled | Payment succeeds | Cancelled | An `InvalidStateError` is raised. | Invalid |
| ST17 | Cancelled | Guest attempts to cancel again | Cancelled | An `InvalidStateError` is raised. | Invalid |
| ST18 | Completed | Guest attempts to cancel | Completed | An `InvalidStateError` is raised. | Invalid |
| ST19 | Completed | Guest attempts to check in | Completed | An `InvalidStateError` is raised. | Invalid |

### Sequence test cases

| Test ID | Sequence type | Setup | Steps (event → expected state) | Expected Result |
| ------- | ------------- | ----- | ------------------------------ | --------------- |
| ST20 | Complete reservation sequence | Create a valid reservation (Oct 1 to Oct 4, 3 guests) | 1. New reservation → `Pending`<br>2. Payment succeeds → `Confirmed`<br>3. Guest checks in on Oct 1 → `Checked In`<br>4. Guest checks out after Oct 4 → `Completed`<br>5. Guest attempts to cancel → remains `Completed` | Reservation moves through every happy-path state. The extra step confirms `Completed` is final and raises `InvalidStateError`. |
| ST21 | Cancellation sequence (pending) | Create a valid reservation | 1. New reservation → `Pending`<br>2. Guest cancels → `Cancelled`<br>3. Payment succeeds → remains `Cancelled` | Dates are released on cancel. The late payment event raises `InvalidStateError`. |
| ST22 | Cancellation sequence (after confirmation) | Create a valid reservation | 1. New reservation → `Pending`<br>2. Payment succeeds → `Confirmed`<br>3. Guest cancels → `Cancelled`<br>4. Guest attempts to check in → remains `Cancelled` | Dates are released on cancel. The check-in attempt raises `InvalidStateError`. |
| ST23 | Payment-failure sequence | Create a valid reservation | 1. New reservation → `Pending`<br>2. Payment fails → `Cancelled`<br>3. Guest cancels → remains `Cancelled` | The reservation is cancelled automatically. A second cancel raises `InvalidStateError`. |

### Coverage summary

- **Valid transitions:** All 6 are covered by ST01 to ST06, and again inside ST20 to ST23.
- **Invalid transitions:** 13 are covered by ST07 to ST19, plus the final steps of ST20 to ST23.
- **Complete reservation sequence:** ST20.
- **Cancellation sequences:** ST21, ST22, and ST23.
- **Total state transition test cases:** 23 (minimum required: 11).

---

## AI Transparency

AI was used in the creation of this file. I reviewed the requirements and checked the expected prices and state transitions myself.
