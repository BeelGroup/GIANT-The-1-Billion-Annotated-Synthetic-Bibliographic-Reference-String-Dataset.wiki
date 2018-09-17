# Preperation
With a given dataset ex. `output_10m.csv` let's select 10000 citations. But before we do that let's shuffle the dataset

`sort -R output_10m.csv > 10m_shuffeld.csv`

use this to keep header on the top

`head -n 1  output_10m.csv > 10m_shuffeld.csv && tail -n +2 output_10m.csv  | sort -t "|" -k 1 >> 10m_shuffeld.csv`

following with selecting 10000 citations

`head -n10000 10m_shuffeld.csv > citations10k.csv`

# Create XML file

This command will select the annoations from the CSV style and change the annotation tags to be compatible with GROBID

`node changeannotation.js grobid citations10k.csv grobid_citations10k.xml`

# Train model
Move grobid_citations10k.xml to grobid-0.5.1/grobid-trainer/resources/dataset/citation/corpus/ and then run
`java -Xmx20000m -jar grobid-trainer/build/libs/grobid-trainer-0.5.1-onejar.jar 1 citation -gH grobid-home`

Specify `-Xmx[megabyte RAM]m` so it doesn't run out of RAM

# Evaluate
