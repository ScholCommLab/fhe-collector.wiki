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

## Input data 

Content is for both the same:
* `doi`: DOI of the OJS article (mandatory).
* `url`: URL of the OJS article (optional)
* `url_type`: URL type, when url is passed (e. g. 'ojs', 'doi_new', 'doi_old', 'doi_new_landingpage',
                'unpaywall', 'pubmed', 'pubmedcentral') (optional)
* `date`: Date when ?Published/Collected? (?optional?)

### CSV file

One row is one entry and represents one [OJS](https://pkp.sfu.ca/ojs/) article. Currently, this data is created manually and loaded from time to time. This means that it might take some time until new publications are ingested by the CED Facebook Agent.

CSV file format: 
* comma seperated
* quotes
* with header
* columns: see content above

### JSON for API /add_data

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
