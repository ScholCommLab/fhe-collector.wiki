
## Import DOI's

Import DOI's via a CSV file. One row is one entry and represents one [OJS](https://pkp.sfu.ca/ojs/) article. Currently, this data is created manually and loaded from time to time. This means that it might take some time until new publications are ingested by the CED Facebook Agent. The DOI then later on are used as a basis to derive different URL's which represent an article in the web.

* Open CSV file
* Store DOI's and URL's in database

More about the [CSV file format](https://github.com/ScholCommLab/fhe-collector/wiki/data) and the database model for a [DOI](https://github.com/ScholCommLab/fhe-collector/wiki/data).

## Create URL's

Create URls from the DOI entry in the database. All DOI's are treated the same.
* create and store both unresolved doi.org URL's from each DOI
  * `https://doi.org/{DOI}` (DOI new)
  * `http://dx.doi.org/{DOI}` (DOI old)
* Resolved doi.org link
* HEAD/GET request of `https://doi.org/{DOI}` to CrossRef API. Store result as URL in database. No authentification needed.
* Request [Unpaywall](https://unpaywall.org): Cause the [Unpaywall API](https://unpaywall.org/products/api) is easy to use, we also want to check if an Open Access link is available. No authentification needed.
* Request to [NCBI API](https://www.ncbi.nlm.nih.gov/pmc/tools/id-converter-api/): Send every DOI, get maybe PMID (PubMed ID) and/or PMCID (PubMedCentral ID). NCBI API takes every DOI and creates lookup in internal database. No authentification needed. The request gets potentially two URL's back.
  * Create and store `https://www.ncbi.nlm.nih.gov/pubmed/{pubmed_id}/` for each PMID
  * Create and store `https://ncbi.nlm.nih.gov/pmc/articles/PMC{pmc_id}/` for each PMCID
* Validate DOI's
  * Regex

Thus, we arrive at 7 possible URLs that the Agent will relate to each article through the Facebook Graph API.

1. OJS URL
2. DOI new
3. DOI old
4. Current URL through Crossref
5. URL to Open Access version
6. Pubmed URL
7. Pubmed Central URL

Database model for [URL](https://github.com/ScholCommLab/fhe-collector/wiki/data).

## FB openGraph API Request

Authentification needed. First send request with App-ID and Secret Key to get access token. Then use the access token to make request on the API.

**Scheduling**

Due to Facebook's API limits it is not feasible to keep all URL variations up-to-date for all articles within the database. A scheduler will prioritise certain articles over others and attempt to provide the most useful snapshot for relevant articles.

The scheduler needs to take into account:

- new articles should always be prioritised as engagement on social media is known to happen within a limited timeframe after the publication
   - eventually the update frequency should reduce with the age of the publication
- articles with no engagement data at all should be processed as long as we have the capacities
- old articles might not need to be updated frequently

More about the [openGraph API data and database model](https://github.com/ScholCommLab/fhe-collector/wiki/).
