# hive-relay

Checks the public websites and public repositories listed in [targets.json](targets.json) every six hours, and whenever the workflow is run manually.

- Every URL must return HTTP 200. URLs marked as JSON must also return valid JSON.
- Every repository must be public and not archived. The latest commit on its default branch must have no failing commit statuses or check runs. Pending checks are not treated as failures.

When a check fails, the workflow opens one issue labelled `relay-drift`, titled **hive-relay: drift detected**. If that issue is already open, the workflow updates its body with the latest failures. When all checks are healthy again, it closes the issue with a recovery comment. Each run writes a short summary of all results.
