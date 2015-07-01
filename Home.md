# Circlator: a tool to circularize bacteria genome assemblies

The input is a genome assembly in FASTA format and corrected PacBio or nanopore reads in FASTA or FASTQ format. Circlator will attempt to identify each circular sequence and output a linearised version of it. It does this by assembling all reads that map to contig ends and comparing the resulting contigs with the input assembly.

The input assembly must not be too fragmented. Although Circlator will join contigs together, whenever it can identify contigs that can be unambiguously joined, its main aim is to circularize the core genome and plasmids.

Any contigs that were identified as circular then have their start position changed. If a dnaA gene is found, then that is used as the starting position (or the user can provide a FASTA file of sequences to search for within the contigs). If no dnaA gene is found then prodigal is used to identify the gene nearest the centre of the contig, which is then used as the start position of the contig.


# Installation

Please see the [readme](https://github.com/sanger-pathogens/circlator) from the Circlator github repository for installation instructions.

# Usage

The installation installs a single script called `circlator`, which can be used to run several tasks. Run `circlator` with no options to list all the available tasks.

# Run the whole circularization pipeline

This is likely to be the most common way to use Circlator. The pipeline consists of several stages, each of which can be run individually, but they can all be run with a single call.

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

We recommend that the output assembly is polished using [Quiver](https://github.com/PacificBiosciences/GenomicConsensus/blob/master/doc/HowToQuiver.rst) (or similar for nanpore data).