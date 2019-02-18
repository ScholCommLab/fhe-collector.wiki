This page describes the initial data, our database model, and the data send to and get back from API's.

## Input data (CSV file)

One row is one entry and represents one [OJS](https://pkp.sfu.ca/ojs/) article. Currently, this data is created manually and loaded from time to time. This means that it might take some time until new publications are ingested by the CED Facebook Agent.

CSV file format: 
* comma seperated
* quotes
* with header
* colums
  * `doi`: DOI of the OJS article (mandatory).
  * `url`: URL of the OJS article (mandatory)

## Facebook openGraph API

## NCBI API

## Unpaywall API

## Database Model

Please have a look at the file `app/models.py` ([link](https://github.com/ScholCommLab/fhe-collector/blob/master/app/models.py)).
