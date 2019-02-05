

## Input Data

* DOI from PKP
* Internal OJS publication URL


## Database Data Model

### DOI

### URL

Created URLs based on input

* https://doi.org/{DOI}
* http://dx.doi.org/{DOI}
* Internal publication URL
* Open Access version obtained via unpaywall API (https://unpaywall.org/products/api)
* PMCURL and PMURL can be created from PMCID and PMID. PMID/PMCID lookup possible via spreadsheet provided by the NCBI.These would then lead to two more URLs. I still haven’t found out if their API simply reflects the latest available dataset or if the files are actual dumps of the latest state of their database. Calls to their API would probably be cleaner, but I remember being annoyed with their [API](https://www.ncbi.nlm.nih.gov/pmc/tools/id-converter-api/) a tiny bit.