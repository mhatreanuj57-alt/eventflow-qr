# Check attendance and pass recovery before doors open

## Reconcile camera and manual entry

Scan one test ticket by camera, then look up the same guest manually.

Both paths should report the same attendance state and one check-in.

## Check duplicate scans

Scan a confirmed sandbox ticket twice in succession.

The second scan should indicate a duplicate without increasing attendance.

## Check scanner scope

Assign a test volunteer to event A and present a synthetic ticket for event B.

Verify neither attendance list changes and the volunteer receives a clear rejection.

## Check recovered passes

Use organizer recovery for a test attendee with a lost pass.

Match the recovered guest identity to the original registration and ensure no extra capacity was consumed.

## Reconcile exported attendance

Use three synthetic guests with only two checked in. Export the event CSV and compare it with attendance filters.

Count unique registration identifiers and confirm only two records have a check-in timestamp.
