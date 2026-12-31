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
