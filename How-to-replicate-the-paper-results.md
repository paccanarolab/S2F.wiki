### Download the right version of the involved databases and dependencies

S2F's installer will attempt to download the latest versions of every involved database, but to reproduce our results extactly, you will need:

* STRING [v11](https://version-11-0.string-db.org/)
* InterProScan [5.42-78](ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5.42-78.0/interproscan-5.42-78.0-64-bit.tar.gz)

You can install S2F using a custom installation configuration file (see [installation instructions](https://github.com/paccanarolab/S2F/wiki/Installation-Instructions)) and set the `interpro`, `string_links`, `string_sequences`, and `string_species` to the respective downloaded files. 

### Download the input data

You need to download the input data from [S2F's website](https://paccanarolab.org/s2f/)

### Run the predictions

Each of the files will have both a file with `.fasta` extension, as well as a matching file with `.blacklist` extension.

The simplest way to replicate our results is to run the following command for every pair of files

```bash
python S2F.py predict --obo go.obo --fasta <tax_id>.fasta --alias S2F-<tax_id> --transfer-blacklist <tax_id>.blacklist --hmmer-blacklist <tax_id>.blacklist
```

where `<tax_id>` is the NCBI taxonomy that is shared between the files.

