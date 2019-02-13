This page explains how we obtain initial data, how we process data internally, and how queries and outputs from Facebook are managed.

## Data provided by OJS 

The input data are articles that were published with [OJS](https://pkp.sfu.ca/ojs/). Currently, this data is created manually and loaded from time to time. This means that it might take some time until new publications are ingested by the CED Facebook Agent.

The input data always includes a DOI. Optionally, a URL created by OJS and maintained by the publisher.

The DOI is then used to derive further URLs that the articles lives at.

## Possible URLs for articles

Each article is identified by a DOI and an optional publication URL provided by OJS.

- Publication URL provided by OJS 

Researchers might also directly share the unresolved DOI links. Thus, we obtain two more URLs based on the DOI:

- The current, recommended form for DOI links: `https://doi.org/{DOI}`
- And the previous form: `http://dx.doi.org/{DOI}`

The current URL that our article lives at is obtained by resolving the DOI link.

- Resolved DOI link which might coincide with the earlier obtained OJS link (or not)

Another URL that is easily queried is a link to an Open Access version of the article that might be shared due to paywalls. We access that information via the Unpaywall API (more information about their API can be found [here](https://unpaywall.org/products/api))

* Open Access version obtained via [Unpaywall](https://unpaywall.org)

Finally, we can use the ID converter service provided by the NCBI to find potential Pubmed IDs and Pubmed Central IDs for articles in our database. More information about that API can be found [here](https://www.ncbi.nlm.nih.gov/pmc/tools/id-converter-api/). This step provides another two potential links that were shared on Facebook.

- The article in Pubmed: `https://www.ncbi.nlm.nih.gov/pubmed/{pubmed_id}/`
- The article in Pubmed Central: https://ncbi.nlm.nih.gov/pmc/articles/PMC{pmc_id}/

Thus, we arrive at 7 possible URLs that the Agent will relate to each article through the Facebook Graph API.

1. OJS URL
2. DOI new
3. DOI old
4. Current URL through Crossref
5. URL to Open Access version
6. Pubmed URL
7. Pubmed Central URL

## Scheduling

Due to Facebook's API limits it is not feasible to keep all URL variations up-to-date for all articles within the database. A scheduler will prioritise certain articles over others and attempt to provide the most useful snapshot for relevant articles.

Details _tbd_

The scheduler needs to take into account:

- new articles should always be prioritised as engagement on social media is known to happen within a limited timeframe after the publication
   - eventually the update frequency should reduce with the age of the publication
- articles with no engagement data at all should be processed as long as we have the capacities
- old articles might not need to be updated frequently

## Database Model

TBA

