WARNING: this page is under construction...

# Troubleshooting

Sometimes, Circlator may not work as expected with the default settings, and miss some
contig merges, or miss circularizing a circular sequence. This page describes the most
common reasons for this, and how to interpret the log files to find out what
happened.

# Important parameters

Circlator is most sensitive to the length of contig ends that are reassembled. This is
determined by `circlator all --b2r_length_cutoff X` when running the whole
pipeline, or by `circlator bam2reads --length_cutoff X`, when just extracting reads mapped to
contig ends. The value `X` determines the cutoff between 'short' and 'long' contigs.
All reads mapped to contigs no longer than `X` are used for reassembly. For contigs
longer than `X`, the reads mapped within `X/2` of the contig's ends are used for
reassembly. A larger value of `X` means that more sequence is reassembled, which increases
the chances of unique sequence in the reassembly (particularly if the input contigs
end in repeats). However, a making `X` very large means that a large proportion of the 
genome is being reassembled, which could result in a longer run time and more assembly
errors. Typically, `X` should be set to at least twice the read length. Relatively small
values of `X` can result in SPAdes failing to produce an assembly.

The other parameters that are most likely to affect the results are:

*  `--merge_min_length_merge`: the minimum length of nucmer match;
* `--merge_reassemble_end`: the maximum allowed distance between a nucmer match and
  the end of a reassembly SPAdes contig;
* `--merge_ref_end`: the maximum allowed distance between a nucmer match and
  the end of an input assembly contig.


# Contig merging

During iterative contig merging, Circlator writes verbose output to a log file
called `04.merge.merge.iterations.log` (if you ran `circlator all`, otherwise the
filename has a different prefix if you ran `circlator merge`). There are two things
you can do to check what happened, and why merges were made or missed:

1. Check in the details of `04.merge.merge.iterations.log`.
2. Use [ACT (Artemis Comparison Tool)](https://www.sanger.ac.uk/resources/software/act/) to compare
   the current state of the assembly against the SPAdes reassembled contigs. At each iteration,
   Circlator writes a script that will open ACT showing the comparison of the assemblies relevant
   to that iteration. When ACT starts, if the "Indexed FASTA Found" message appears, choose
   "Concatenate Sequences", not "Use index".

The first two lines of each iteration detail the file of nucmer matches being used, and how to view
it in ACT. For example, iteration 1 will look like this in the log file:

    [merge iterative_merge 1]       Using nucmer matches from 04.merge.merge.iter.1.coords
    [merge iterative_merge 1]       You can view the nucmer matches with ACT using: ./04.merge.merge.iter.1.start_act.sh

Using ACT is often the most informative method, since assemblies can vary dramatically, and so the
log file cannot describe every possible situation. Some possible scenarios are shown below

## Potential pairs of nucmer matches

First, Circlator checks each SPAdes reassembly contig in turn, to see if it can be used to join two of the
input assembly contigs. It reports any potential pair of hits in the log file, for example:

    [merge iterative_merge 1]       NODE_4_length_78927_cov_20.3595_ID_2334: checking nucmer matches
    [merge iterative_merge 1]       NODE_4_length_78927_cov_20.3595_ID_2334: potential pair of hits to merge contigs...
    [merge iterative_merge 1]       NODE_4_length_78927_cov_20.3595_ID_2334:    1   58376   58374   1       58376   58374   99.99   62258   78927   1       unitig_5 NODE_4_length_78927_cov_20.3595_ID_2334
    [merge iterative_merge 1]       NODE_4_length_78927_cov_20.3595_ID_2334:    1436        24901   78927   55467   23466   23461   99.94   24901   78927   1       unitig_12        NODE_4_length_78927_cov_20.3595_ID_2334

This means that one of the matches is at the start of the SPAdes contig NODE_4, and the other is at the end. Also,
the orientation and distances from the contig ends are OK. Next, Circlator checks if each of these matches have
the correct orientation in the input contigs (in this case unitig_5 and unitig_12), and if there are
longer hits to elsewhere in the genome. Based on these checks, the pair of matches can be accepted or rejected.


## A successful merge

Lines in the log file showing a successful merge will look like this:

    [merge iterative_merge 1]       NODE_4_length_78927_cov_20.3595_ID_2334: checking nucmer matches
    [merge iterative_merge 1]       NODE_4_length_78927_cov_20.3595_ID_2334: potential pair of hits to merge contigs...
    [merge iterative_merge 1]       NODE_4_length_78927_cov_20.3595_ID_2334:    1   58376   58374   1       58376   58374   99.99   62258   78927   1       unitig_5 NODE_4_length_78927_cov_20.3595_ID_2334
    [merge iterative_merge 1]       NODE_4_length_78927_cov_20.3595_ID_2334:    1436        24901   78927   55467   23466   23461   99.94   24901   78927   1       unitig_12        NODE_4_length_78927_cov_20.3595_ID_2334
    [merge iterative_merge 1]       NODE_4_length_78927_cov_20.3595_ID_2334:    might be used - no longer hits elsewhere and orientation/distance to ends OK

and later in the log:

    [merge iterative_merge 1]       Merging contigs unitig_5 and unitig_12 using these two hits:
    [merge iterative_merge 1]               1       58376   58374   1       58376   58374   99.99   62258   78927   1       unitig_5 NODE_4_length_78927_cov_20.3595_ID_2334
    [merge iterative_merge 1]               1436    24901   78927   55467   23466   23461   99.94   24901   78927   1       unitig_12        NODE_4_length_78927_cov_20.3595_ID_2334

The SPAdes contig NODE_4 was used to merge the input assembly contigs unitig_5 and unitig_7.


## No merge made

There must be no longer match from the SPAdes contig to somewhere other than
the two input assembly contigs that are being considered for merging. If there is a longer match, the
log file contains output like this:

    [merge iterative_merge 1]       NODE_2_length_92383_cov_16.1266_ID_1432:    1   50006   49851   1       50006   49851   99.67   837058  92383   1       unitig_7 NODE_2_length_92383_cov_16.1266_ID_1432
    [merge iterative_merge 1]       NODE_2_length_92383_cov_16.1266_ID_1432:    33430       50001   75814   92383   16572   16570   99.82   195489  92383   1       unitig_2 NODE_2_length_92383_cov_16.1266_ID_1432
    [merge iterative_merge 1]       NODE_2_length_92383_cov_16.1266_ID_1432:    rejected - there is a longer hit to elsewhere

The matches must also have the correct orientation and not be too far from the input assembly contig ends. If
this is not the case, then the log file will look like this:

    [merge iterative_merge 1]       NODE_2_length_92383_cov_16.1266_ID_1432:    1   50006   49851   1       50006   49851   99.67   837058  92383   1       unitig_7 NODE_2_length_92383_cov_16.1266_ID_1432
    [merge iterative_merge 1]       NODE_2_length_92383_cov_16.1266_ID_1432:    33430       50001   75814   92383   16572   16570   99.82   195489  92383   1       unitig_2 NODE_2_length_92383_cov_16.1266_ID_1432
    [merge iterative_merge 1]       NODE_2_length_92383_cov_16.1266_ID_1432:    rejected - orientation/distance from ends not correct to make a merge

Note that there could be a longer hit to elswehere, and the orientation is bad, in which case both 'rejected' lines appear in the output:

    [merge iterative_merge 1]       NODE_2_length_92383_cov_16.1266_ID_1432:    1   50006   49851   1       50006   49851   99.67   837058  92383   1       unitig_7 NODE_2_length_92383_cov_16.1266_ID_1432
    [merge iterative_merge 1]       NODE_2_length_92383_cov_16.1266_ID_1432:    33430       50001   75814   92383   16572   16570   99.82   195489  92383   1       unitig_2 NODE_2_length_92383_cov_16.1266_ID_1432
    [merge iterative_merge 1]       NODE_2_length_92383_cov_16.1266_ID_1432:    rejected - there is a longer hit to elsewhere
    [merge iterative_merge 1]       NODE_2_length_92383_cov_16.1266_ID_1432:    rejected - orientation/distance from ends not correct to make a merge


## Using ACT and changing parameters

It is usually easiest to visualise the results in ACT, in addition to using the information in
the log file. If what looks like a plausible merge was missed by Circlator, then the reason
should be clear when using ACT. For example, the two ACT screenshots below show 
a failed contig merge. SPAdes did not produce a contig that spanned the
ends of unitig_1 and unitig_7 (in light brown at the top),
with them assembled into separate contigs.

[[images/troubleshooting_merge_bad_left.png]] [[images/troubleshooting_merge_bad_right.png]]

However, decreasing the value of `--b2r_length_cutoff` resulted in a more contiguous assembly
(see ACT screenshots below),
so that the SPAdes contig NODE_2 (in dark brown at the bottom) can be used to
merge the input assembly contigs unitig_1 and unitig_7 (in light brown at the top).

[[images/troubleshooting_merge_ok_left.png]] [[images/troubleshooting_merge_ok_right.png]]

If the merge failed because the nucmer matches were too far from the contig ends, then
this would also be clear in ACT. In which case, increasing one (or both) of the options
`--merge_reassemble_end` and `--merge_ref_end` would fix the problem.

***

# Contig Circularization

To be completed ...
