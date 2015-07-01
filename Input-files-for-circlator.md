Circlator requires corrected reads and assembled contigs as input. It has been run successfully on the output of HGAP, PBcR and SPRAI. The location of the input files required by Circlator made by each assembler are listed below.

| Assembler            | Corrected reads        | Contigs |
|----------------------|------------------------|---------|
| HGAP                 | `data/corrected.fasta` | `data/polished_assembly.fasta.gz` |
| PBcR [1]             | `lib.fasta`            | `lib/9-terminator/asm.scf.fasta` |
| SPRAI                | `c01.fin.idfq.gz`      | `CA/9-terminator/asm_CA_01_YYYYMMDD_HHMMSS.scf.fasta` [2] |

[1] this assumes that the option `-l lib` was used.

[2] The filename is different for each run of SPRAI. YYYYMMDD and HHMMSS must be replaced with the date and time.