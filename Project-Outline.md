
## Prerequisites

* Facebook openGraph API runs stable 
* CrossRef API runs stable
* Data response of Facebook API does not need to be filtered, classified, analyzed or processed in any other higher-level way.

## Limitations

* Facebook API requests limitation

## Requirements

### Not Required

* Using Altmetrics API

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
4 Identify the landing page of a given DOI.
  * Altmetrics Paper: "From any given landing page there can be a wide range of URLs (e. g. Abstract Page, full-text page, PDF/download link) that readers arrive at or click before sharing the article on Facebook, which brings us the second set of challenges." (LINK WILL BE PROVIDED LATER)


