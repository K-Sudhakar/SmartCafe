# Smart Campus Cafeteria PRD | QA review

**Coverage:** FR-01 through FR-06 are all covered.

**Agreed freshness:** Order wait 15 minutes; pickup wait 15 minutes; seating 15 minutes; each menu item 30 minutes. Each signal expires independently from its last successful observation or staff confirmation.

## Acceptance checks

| ID | QA pass checks |
|---|---|
| FR-01 | A student opens the page from the pilot QR code or direct link on a phone without sign-in. Order wait, pickup wait, seating, and today's menu are visible without horizontal scrolling at a 375 CSS-pixel viewport. The student cannot edit status. |
| FR-02 | Order wait is a range from queue entry to order acceptance, with its last update time. If the estimate is missing, more than 15 minutes old, or has too few qualifying samples, show "Order wait unavailable" rather than a number. |
| FR-03 | Pickup wait is a separate range from order acceptance to order-number callout, with its last update time. If missing, more than 15 minutes old, or based on too few qualifying samples, show "Pickup wait unavailable" while a valid order estimate stays visible. Short order and long pickup ranges can appear together. |
| FR-04 | Only authorized staff can set seating busy or not busy after a dining-area check. A successful update appears with its time. After 15 minutes, show "Seating not recently checked". The status does not guarantee a seat. A failed save shows an error and leaves the prior state unchanged. |
| FR-05 | Today's menu shows each item's confirmed status: Available, Running low, or Sold out, with its update time. After 30 minutes, that item shows "Not recently confirmed". A sold-out update appears on student refresh; other confirmed available items stay visible. A failed save does not appear as successful. |
| FR-06 | Outside confirmed service hours or after a staff closure, students see "Closed" and no zero-minute wait. Missing or expired data for one signal leaves other current signals visible. A page-load failure shows an error and retry action. A failed staff save shows an error and does not claim success. |

## Selected pilot defaults

The product owner has chosen the default case for the TRD. Use these rules for design and QA; revise them only if pilot evidence warrants a change.

| Topic | Selected rule |
|---|---|
| Wait sample rule | For each wait type independently, require at least 5 completed observations from the preceding 30 minutes. Otherwise show that wait as unavailable. |
| Wait range | Show the shortest to longest qualifying observed duration, rounded to whole minutes. Validate the method against baseline observations. |
| Seating busy | Staff mark busy when they cannot readily identify an open seat during a dining-area check. Otherwise mark not busy. |
| Menu status | Mark Sold out when a new order cannot be fulfilled. Mark Running low when staff expect the item may sell out before the next check; otherwise mark Available. Record Sold out as soon as staff learn of it. |
| Manual closure | Staff closure takes effect immediately. Reopening during service hours requires an authorized staff action. Outside service hours the page is closed. |

## Still to confirm for sign-off

Confirm the pilot counter and lunch hours, primary update owner and backup, and pilot accuracy and staff-effort targets before running the pilot. The staff login mechanism, API routes, menu file format, audit schema, and QR print specifications belong in the TRD; they are not necessary to claim FR-01 through FR-06 QA coverage.

**Readiness:** All six FRs have QA coverage, and the selected defaults make their behavior testable. Ready to start the TRD. The operational details above must be confirmed before the pilot runs.
