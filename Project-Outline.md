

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
  - 


