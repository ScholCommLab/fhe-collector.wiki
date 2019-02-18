
## Import DOI's

Import DOI's via a CSV file. One row is one entry and represents one [OJS](https://pkp.sfu.ca/ojs/) article. Currently, this data is created manually and loaded from time to time. This means that it might take some time until new publications are ingested by the CED Facebook Agent. The DOI then later on are used as a basis to derive different URL's which represent an article in the web.

CSV file format: 
* comma seperated
* quotes
* with header
* colums
  * `doi`: DOI of the OJS article (mandatory).
  * `url`: URL of the OJS article (mandatory)

Import them into the database.

## Create URL's

Create URls from the DOI entry in the database. All DOI's are treated the same.
* create and store both unresolved doi.org URL's from each DOI
  * `https://doi.org/{DOI}` (DOI new)
  * `http://dx.doi.org/{DOI}` (DOI old)
* Resolved doi.org link
* HEAD/GET request of `https://doi.org/{DOI}` to CrossRef API. Store result as URL in database. No authentification needed.
* Request Unpaywall: No authentification needed.
* Request to NCBI API: Send every DOI, get maybe PMID (PubMed ID) or PMCID (PubMedCentral ID). NCBI API takes every DOI and creates lookup in internal database. No authentification needed.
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
## FB openGraph API Request

Authentification needed. First send request with App-ID and Secret Key to get access token. Then use the access token to make request on the API.