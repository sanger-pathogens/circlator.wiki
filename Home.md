# Circlator: a tool to circularise bacteria genome assemblies

The input is a genome assembly in FASTA format and corrected PacBio or nanopore reads in FASTA or FASTQ format. Circlator will attempt to identify each circular sequence and output a linearised version of it. It does this by assembling all reads that map to contig ends and comparing the resulting contigs with the input assembly.

The input assembly must not be too fragmented. Although Circlator will join contigs together, whenever it can identify contigs that can be unambiguously joined, its main aim is to circularise the core genome and plasmids.

Any contigs that were identified as circular then have their start position changed. If a dnaA gene is found, then that is used as the starting position (or the user can provide a FASTA file of sequences to search for within the contigs). If no dnaA gene is found then prodigal is used to identify the gene nearest the centre of the contig, which is then used as the start position of the contig.


# Installation

Please see the [readme](https://github.com/sanger-pathogens/circlator) from the Circlator github repository for installation instructions.

# Usage

The installation installs a single script called `circlator`, which can be used to run several tasks. Run `circlator` with no options to list all the available tasks.

# Run the whole circularisation pipeline

This is likely to be the most common way to use Circlator. The pipeline consists of several stages, each of which can be run individually, but they can all be run with a single call.

Given an assembly `assembly.fasta` in FASTA format and corrected reads `reads.fastq` in FASTQ format (FASTA is also accepted),
run

    circlator all assembly.fasta reads.fastq output_directory

and the results will be written to the directory (which must not already exist) `output_directory`. The final circularised FASTA file is called

    06.fixstart.fasta

We recommend that the output assembly is corrected using [Quiver](https://github.com/PacificBiosciences/GenomicConsensus/blob/master/doc/HowToQuiver.rst).