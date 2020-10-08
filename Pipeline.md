## Overview

There are three modes in which the App operates: 
1. Setup: Sets up the app with it's raw data. Data can also be added later on via an API endpoint.
2. Pre-Processing: Prepare from the raw data all necessary data for the running data collection.
3. Running: Collet Facebook OpenGraph data constantly.

**Init**

* Import DOIs
  * Remove duplicates
  * Validate DOIs
  * store DOIs
  * store OAJ URLs (if not already in the database)

**Preprocessing**

* create DOI URLs
  * new (https)
  * old (dx.doi.org)
  * https landing page (redirect)
  * store URLs
* create unpaywall URLs
  * store URLs
* get NCBI IDs (PMID and PMCID)
  * store PMID and PMCID
  * store URLs

**Operation**

* Facebook openGraph Request
  * request
  * store response
* add new dois
  * create DOI URLs
  * create unpaywall URLs
  * get NCBI IDs (PMID and PMCID)
* Priorisierung
* Scheduling

**Backup & Restore**

* Backup table
* Restore table
* Delete table

## Import DOI's

Import DOI's via a CSV file or an API endpoint. The DOI then is later used as a basis to derive different URL's which represent an article in the web.

* Open [CSV file](https://github.com/ScholCommLab/fhe-collector/wiki/data#input-data-csv-file) or get JSON data via API endpoint `add_data/`.
* Validate DOI's via a regular expression
* Store DOI's and URL's in database

## Create URL's

Create URls from the DOI entry in the database. All DOI's are treated the same.

* create and store both unresolved doi.org URL's from each DOI
  * `https://doi.org/{DOI}` (DOI new)
  * `http://dx.doi.org/{DOI}` (DOI old)
  * Landing Page redirect of DOI new
* Request [Unpaywall](https://unpaywall.org): Because the [Unpaywall API](https://unpaywall.org/products/api) is easy to use, we also want to check if an Open Access link is available. No authentification needed.
* Request to [NCBI API](https://www.ncbi.nlm.nih.gov/pmc/tools/id-converter-api/): Send every DOI to the API and maybe getback a PMID (PubMed ID) and/or PMCID (PubMedCentral ID). The NCBI API takes a DOI and creates a lookup in the internal database. No authentification needed. The request gets potentially two URL's back.
  * Create and store `https://www.ncbi.nlm.nih.gov/pubmed/{pubmed_id}/` for each PMID in the database
  * Create and store `https://ncbi.nlm.nih.gov/pmc/articles/PMC{pmc_id}/` for each PMCID in the database

Thus, we arrive at 7 possible URLs that the app will relate to each article.

1. OJS
2. DOI new
3. DOI old
4. DOI new - Landing Page
5. Unpaywalled
6. Pubmed URL
7. Pubmed Central URL

## FB openGraph API Request

Every URL then will be send to the Facebook openGraph API, to get back the metrics for engagement related to the different DOI URL's. This will later on help us to analyze the spread of each article. Each URL can have multiple FB respones. Not only in practice (due to errors in the FB URL processing heuristics) but also due to the fact that in our case these FB responses should be treated as immutable objects for each point in time. I.e., a second query after a week simply represents a new response.

Authentification needed: First send request with App-ID and Secret Key to get access token. Then use the access token to make request on the API.

## Scheduling

**Requests**

Due to Facebook's API limits it is not feasible to keep all URL variations up-to-date for all articles within the database. A scheduler will prioritize certain articles over others and attempt to provide the most useful snapshot for relevant articles.

The scheduler needs to take into account:

- new articles should always be prioritized as engagement on social media is known to happen within a limited time-frame after the publication
   - eventually the update frequency should reduce with the age of the publication
- articles with no engagement data at all should be processed as long as we have the capacities
- old articles might not need to be updated frequently
- The total number of calls your app can make per hour is 200 times the number of users.

**Priorization**

## Backup & Restore

## Resources

* [Facebook Graph API](https://facebook-sdk.readthedocs.io/en/latest/api.html)
  * Request [URL /?id={url}](https://developers.facebook.com/docs/graph-api/reference/v3.2/url)
  * [Graph API restrictions](https://newsroom.fb.com/news/2018/04/restricting-data-access/)
  * [Rate limiting](https://developers.facebook.com/docs/graph-api/advanced/rate-limiting/)
  * [Debug](https://developers.facebook.com/tools/debug/)
  * [Explorer](https://developers.facebook.com/tools/explorer/)
* Python module: [facebook-sdk](https://facebook-sdk.readthedocs.io/) ([API Reference](https://facebook-sdk.readthedocs.io/en/latest/api.html))

## CrossRef Event Data API

Each response corresponds to a single CrossRef event that we push (immutable as well).


