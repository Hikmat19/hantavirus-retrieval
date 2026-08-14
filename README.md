# Hantavirus Sequence Retrieval

Python script to retrieve hantavirus protein sequences from UniProt and linked nucleotide records from NCBI GenBank.

## Requirements
- Python 3.8+
- requests library (`pip install requests`)

## Usage

python get_hantaviruses.py

Output is written to `./hantavirus_sequences/` as FASTA files (one protein file and one or more nucleotide files per UniProt accession).

## UniProt accessions included
P08668, P17880, P27312, P21400, Q806Y7, Q89905, Q9E006, Q5MYC0, Q2V8Y2, B1NSM7

## Citation
If you use this script, please cite:
Ullah H., Yalcin I. (2026). [Manuscript title]. [Journal]. DOI: [add after acceptance]

## License
MIT