# First steps
With a given dataset ex. `output_10m.csv` let's select 10000 citations. But before we do that let's shuffle the dataset

`sort -R output_10m.csv > 10m_shuffeld.csv`

following with selecting 10000 citations

`head -n10000 10m_shuffeld.csv > citations10k.csv`

