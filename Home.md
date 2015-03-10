# Description of genomeGraphs

To be completed. See also the old [repo](http://code.google.com/p/bioinformatics-misc/wiki/coverage_screenshots_docs)

# Examples

![](https://github.com/dariober/genomeGraphs/blob/master/figures/chr18_702863_703208.png)

This figure created with:

    echo -e "chr18\t702863\t703208" \
    | genomeGraphs -b - -i rhh*.bam \
        --col_track red blue \
        --col_track_rev NA \
        --col_line NA

The genomic interval in bed format is read from `stdin` instead of from file. The input bam files are captured by wild card expansion. Since only two colours are given for the tracks (red and blue), these are recycled for the 4 files. The output file (`chr18_702863_703208.pdf`) is in pdf format.