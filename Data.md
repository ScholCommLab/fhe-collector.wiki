This page describes the initial data, our database model, and the data send to and get back from API's.

## Database Tables

Tables (see `models.py`):
* Import (`imports`)
* Dois (`dois`)
* Urls (`urls`)
* Requests (`requests`)
* FBRequests (`fbrequests`)

Our assumptions are:
* Import : Doi = 1 : n: Each import is related to multiple DOIs.
* Doi : Url = 1 : n: Each DOI is related to multiple URLs.
* Url : FB Request = 1 : n: From each URL, several Facebook Requests are made over time.
* FB Request : FB openGraph Response = 1 : 1: Each FB Request can have multiple FB respones, but for the ease of it, we assume there is only one.
* FB openGraph Response : CrossRef Event = 1 : 4: Each response corresponds to a single CrossRef event that we push (immutable as well)

More details can be found in the code documentation of [models.py](https://github.com/ScholCommLab/fhe-collector/blob/master/app/models.py).

## Input data 

Content is for both, csv or json file, the same:
* `doi`: DOI of the OJS article (mandatory).
* `url`: URL of the OJS article (optional)
* `url_type`: URL type, when url is passed (e. g. `ojs`, `doi_new`, `doi_old`, `doi_new_landingpage`,
                `unpaywall`, `pubmed`, `pubmedcentral`) (optional)
* `date`: Date when ?Published/Collected? (?optional?)

### CSV file

One row is one entry and represents one [OJS](https://pkp.sfu.ca/ojs/) article. Currently, this data is created manually and loaded from time to time. This means that it might take some time until new publications are ingested by the CED Facebook Agent.

CSV file format: 
* comma seperated
* quotes
* with header
* columns: see content above

### JSON for API add_data/

Valid JSON, content is as documented above. 

Structure:
```
[
  {
    "doi": DOI,
    "url": URL,
    "url_type": URLTYPE,
    "date": YYYY-MM-DD
  },
  {
    .
    .
    .
  }
]
```

Example:
```
[
  {
    "doi": "10.22230/src.2010v1n2a25",
    "url": "http://src-online.ca/index.php/src/article/view/25",
    "url_type": "OJS",
    "date": "2010-06-14"
  },
  {
    "doi": "10.22230/src.2012v3n2a79",
    "url": "http://src-online.ca/index.php/src/article/view/79",
    "url_type": "OJS",
    "date": "2012-09-04"
  },
  {
    "doi": "10.22230/src.2014v5n1a139",
    "url": "http://src-online.ca/index.php/src/article/view/139",
    "url_type": "OJS",
    "date": "2013-12-20"
  }
]
```

## Facebook openGraph API

## NCBI API

## Unpaywall API

## Database Model

Please have a look at the file `app/models.py` ([link](https://github.com/ScholCommLab/fhe-collector/blob/master/app/models.py)).
