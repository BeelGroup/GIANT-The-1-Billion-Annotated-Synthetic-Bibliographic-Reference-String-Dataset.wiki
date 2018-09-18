# Requirements
 * nodejs
 * 💻Terminal (preferably 🐧Linux)
 * A little bit of space and ram🚀

# Used libraries
* **fs** for reading files
* <a href="https://www.npmjs.com/package/citeproc-js-node" target="_blank" rel="noopener">**citeproc-js-node**</a> - a wrapper for <a href="https://github.com/Juris-M/citeproc-js" target="_blank" rel="noopener">citeproc-js</a>
* **xmldom**

# Run
Open the Terminal and run:

    node generateCSVcitationdataset.js [notags|tags] [input file] [optional:treshold]

Example:

    node generateCSVcitationdataset.js notags cr20.json
    node generateCSVcitationdataset.js tags cr20.json

 
This script will generate `cslciteproc.json` and `output/output_strings_(citations)_(rand).csv` file

# CSV format
* Delimiter: commma ","
* Columns:
  * doi
  * type
  * citationtype
  * citationstring
  * json 
  * bibtex
  * annotated