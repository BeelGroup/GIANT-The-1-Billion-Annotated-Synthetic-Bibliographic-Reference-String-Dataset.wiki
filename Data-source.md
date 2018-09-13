# CrossRef
The used source for this rep is CrossRef, it can downloaded from [doi.org/b48h](https://doi.org/b48h) linked from the Github rep [greenelab/crossref](https://github.com/greenelab/crossref). The file is gzip (7GB zipped, 161GB unpacked)
# WikiData
Another possiblity is to get the data from Wikidata, they are working on a [project](https://www.wikidata.org/wiki/Wikidata:WikiProject_Source_MetaData) to insert all scholarly articles into Wikidata. It has currently 13.7 million items with DOIs ([source](https://www.wikidata.org/wiki/Property_talk:P356))

You may write a query with SPARQL, however there currently is a query limit so big queries won't work
`#all articles by Albert Einstein
SELECT ?item ?itemLabel ?DOI
WHERE 
{
  ?item wdt:P31 wd:Q13442814.
  ?item wdt:P356 ?DOI.
  ?item wdt:P50 wd:Q937 . 
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
LIMIT 100`