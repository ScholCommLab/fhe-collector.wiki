
## Import DOI's

Import DOI's via a CSV file.

CSV file format: 
* comma seperated
* quotes
* with header
* colums
  * `doi`: mandatory
  * `url`: mandatory

Import them into the database.

## Create URL's

Create URls from the DOI entry in the database.

* create and store `https://doi.org/{DOI}` for each DOI
* create and store `http://dx.doi.org/{DOI}` for each DOI
* HEAD/GET request of `https://doi.org/{DOI}` to CrossRef API. Store result as URL in database.
* Request to NCBI API: Send every DOI, get maybe PMID (PubMed ID) or PMCID (PubMedCentral ID). NCBI API takes every DOI and creates lookup in internal database.
  * Create and store `https://www.ncbi.nlm.nih.gov/pubmed/{pubmed_id}/` for each PMID
  * Create and store `https://ncbi.nlm.nih.gov/pmc/articles/PMC{pmc_id}/` for each PMCID
* Request Unpaywall: 
