Welcome to the CitationDataset wiki!
## Introduction
This script aims to read the citeproc dump convert it to citeproc JSON and then create ciations strings in all 1700 CSL styles to a nice CSV file
## Special Thanks to 
* Joeran Beel
* Andrew Collins
* Dominika Tkaczyk

## Requirements
 
 nodejs
 Linux Terminal

 Install node

`curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -`

`sudo apt-get install -y nodejs`
## First steps

Install depedancies with `npm init`

## Used libraries
* **fs** for reading files
* [**citeproc-js-node**](https://www.npmjs.com/package/citeproc-js-node) - a wrapper for [citeproc-js](https://github.com/Juris-M/citeproc-js)
* **xmldom** for parsing and modifying the CSL files to support tags

## Author
M. Schibel
mshd94 (*@*) gmail.com