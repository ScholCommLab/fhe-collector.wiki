This page describes the initial data, our database model, and the data send to and get back from API's.

## SQLAlchemy ORM

Our assumptions are:
* DOI - URL: `1 : n`
* URL - FB Reqeust: `1 : 1`
* FB Request - FB openGraph Response: `1 : 1`
* FB openGraph Response - CrossRef Event: `1 : 4`


1. Each DOI is related to multiple URLs.
2. Each URL can have multiple FB respones. Not only in practice (due to errors in the FB URL processing heuristics) but also due to the fact that I would say that these FB responses should be treated as immutable objects for each point in time. I.e., a second query after a week simply represents a new response.
3. Each response corresponds to a single CrossRef event that we push (immutable as well)

## Input data (CSV file)

One row is one entry and represents one [OJS](https://pkp.sfu.ca/ojs/) article. Currently, this data is created manually and loaded from time to time. This means that it might take some time until new publications are ingested by the CED Facebook Agent.

CSV file format: 
* comma seperated
* quotes
* with header
* colums
  * `doi`: DOI of the OJS article (mandatory).
  * `url`: URL of the OJS article (optional)

## Facebook openGraph API

## NCBI API

## Unpaywall API

## Database Model

Please have a look at the file `app/models.py` ([link](https://github.com/ScholCommLab/fhe-collector/blob/master/app/models.py)).
