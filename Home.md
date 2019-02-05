# Facebook - CED - Agent

Facebook FHE Collector is a Flask Microservice, which should be easy to deploy and run.

**What does it do?**

This tool collects Facebook engagement information for articles published with [PKP's](https://pkp.sfu.ca) Open Journal Systems (see https://pkp.sfu.ca/ojs/) on the level of individual URLs and pushed these observations to [Crossref Event Data](https://www.crossref.org/services/event-data/). 

The app takes a list of DOI's from a CSV-file and creates different kind of URI's from it  both stored in the database. With these URI's a Facebook openGraph API request is been made, where it gets a Facebook openGraph object as a response. Then the relevant metrics get extracted and stored in the database.

**What does it _not_ do?**

- Aggregation of metrics
- Provide an endpoint to access metrics

Both aggregation of metrics and the access to the data are available through Paperbuzz (which in turn aggregates events data from Crossref).

**What is Crossref Event Data?**

Crossref also collects _events_ related to DOIs which can be likes, shares, comments, annotations. These observations are then open for interpretation by endusers. See https://www.crossref.org/services/event-data/ for more information.

## Resources

- To read more about the difference between engagement data collected through the Facebook Graph API and approaches counting engagement on public posts see Enkhbayar & Alperin (2018). PDF available on [arXiv](https://arxiv.org/pdf/1809.01194.pdf).
- Working document for the integration of Facebook-OJS into CED: ([GDoc](https://docs.google.com/document/d/10gjV8A8UgDOOM52ByTsaAvgzqLZtC2b6c_pnDEzBraI/edit?usp=sharing))
- Code base for collecting URLs and engagement: https://github.com/ScholCommLab/fhe-plos
- [Facebook API restrictions](https://newsroom.fb.com/news/2018/04/restricting-data-access/)
