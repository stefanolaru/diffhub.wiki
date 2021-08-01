There's no wiki for now, just some notes.

Assertion context:

-   response (HTTP response)
-   document (DOM selector) - phase 2
- visual (Screenshot pixel match) - phase 3

Assertions use Jest expect https://jestjs.io/docs/expect


Project
- environments (default)

Use EventBridge for scheduled runs

- every project has its own event bus (AWS limit - Maximum 100 event buses per account)
- every scheduled task has its own event rule (AWS limit - max 300 per event bus)
- to overcome limits might introduce schedule suites at some point