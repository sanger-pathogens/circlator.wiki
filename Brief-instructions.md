# Brief instructions

Although Circlator is modular, the most common way to use Circlator is to run the complete pipeline with a single command. Brief instructions for how to do this are given below.

### Input files

Circlator requires corrected reads in FASTA or FASTQ format (which can be gzipped) and an assembly in FASTA format. Common long read assemblers output the required files, as listed [[here|Input-files-for-circlator]].

### PacBio data

Given an assembly `assembly.fasta` in FASTA format and corrected PAcBio reads `reads.fastq` in FASTQ format, run

    circlator all assembly.fasta reads.fastq output_directory

and the results will be written to the directory (which must not already exist) `output_directory`. The final circularized FASTA file is called

    06.fixstart.fasta

### Nanopore data

Currently, nanopore data is of worse quality than PacBio. The parameters must be relaxed a little to use
nanopore reads because the defaults assume PacBio data. Run it like this:

    circlator all --merge_min_id 85 --merge_breaklen 1000 assembly.fasta reads.fastq output_directory

if you have corrected nanopore reads instead of corrected PacBio reads.

### Polishing

We recommend that the output assembly is polished using [Quiver](https://github.com/PacificBiosciences/GenomicConsensus/blob/master/doc/HowToQuiver.rst), or [Nanopolish](https://github.com/jts/nanopolish).