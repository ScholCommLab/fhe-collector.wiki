
## Prerequisites

* Facebook openGraph API runs stable 
* CrossRef API runs stable
* Data response of Facebook API does not need to be filtered, classified, analyzed or processed in any other higher-level way.

## Limitations

* Facebook API requests limitation

## Requirements

## Risk Assessment

1. Data is lost
  - Server or database crashes
    - Action: daily backup on external service
  - data gets overwritten
    - app update
    - database migration
    - during runtime
  - backups get lost
    - Action: daily backup
2. data collection gets interrupted
  - server stops
  - django-app stops
  - facebook api breaks/changes
3. different URI's get mapped onto the same Facebook openGraph object


