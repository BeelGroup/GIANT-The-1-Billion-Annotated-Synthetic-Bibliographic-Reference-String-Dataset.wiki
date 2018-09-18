# CrossRef
The used source for this rep is CrossRef, it can downloaded from [doi.org/b48h](https://doi.org/b48h) [AltLink](https://api.figshare.com/v2/articles/4816720) linked from the Github rep [greenelab/crossref](https://github.com/greenelab/crossref). The file is gzip (7GB zipped, 161GB unpacked).

This file is a line-delimited JSON (LDJSON). See the [next step Create-Citation-Dataset](Create-Citation-Dataset-(csv)) on how to process the dataset to create Citation Dataset CSV file


# WikiData
Another possiblity is to get the data from Wikidata, they are working on a [project](https://www.wikidata.org/wiki/Wikidata:WikiProject_Source_MetaData) to insert all scholarly articles into Wikidata. It has currently 13.7 million items with DOIs ([source](https://www.wikidata.org/wiki/Property_talk:P356))

You may write a query with SPARQL, however there currently is a query limit so big queries won't work.
Example ([link](https://query.wikidata.org/#%23all%20articles%20by%20Albert%20Einstein%0ASELECT%20%3Fitem%20%3FitemLabel%20%3FDOI%0AWHERE%20%0A%7B%0A%20%20%3Fitem%20wdt%3AP31%20wd%3AQ13442814.%0A%20%20%3Fitem%20wdt%3AP356%20%3FDOI.%0A%20%20%3Fitem%20wdt%3AP50%20wd%3AQ937%20.%20%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%20bd%3AserviceParam%20wikibase%3Alanguage%20%22%5BAUTO_LANGUAGE%5D%2Cen%22.%20%7D%0A%7D%0ALIMIT%20100))
#all articles by Albert Einstein
SELECT ?item ?itemLabel ?DOI
WHERE 
{
  ?item wdt:P31 wd:Q13442814.
  ?item wdt:P356 ?DOI.
  ?item wdt:P50 wd:Q937 . 
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
LIMIT 100