# Task: get_dnaa

This downloads a set of dnaA genes from uniprot. It filters by checking for dnaA in the name, for sequence length, and only takes one sequence per species. The remaining amino acid sequences are reverse translated into nucleotide sequences (so that they can be used with promer when running [[fixstart|Task:-fixstart]]). This generates the default set of dnaA genes used by Circlator.

## Usage and options

The general usage is

    circlator get_dnaa [options] <outprefix>

There are the following options:

* `--min_length INT`: minimum length in amino acids. Default: 333.
* `--max_length INT`: maximum length in amino acids. Default: 500.

## Output files

The FASTA file of genes is called `outprefix.nucleotides.fa`. The amino acid FASTA file downloaded from uniprot is called `outprefix.aa.fa`. A log file called `outprefix.log` is written that has information on why sequences were removed. It is tab-delimited with two columns. The first column gives the reason for removing the sequence and the second column has the sequence name.