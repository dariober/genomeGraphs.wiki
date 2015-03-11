# Description of genomeGraphs

To be completed. See also the old [repo](http://code.google.com/p/bioinformatics-misc/wiki/coverage_screenshots_docs)

# Examples

![](https://github.com/dariober/genomeGraphs/blob/master/figures/chr18_702863_703208.png)

This figure created with:

    echo -e "chr18\t702863\t703208" \
    | genomeGraphs -b - -i rhh*.bam peaks.bed \
        --col_track red blue \
        --col_track_rev NA \
        --col_line NA

The genomic interval in bed format is read from `stdin` instead of from file. The input bam files are captured by wild card expansion. Since only two colours (red and blue) are given, these are recycled for the 5 tracks. The output file is going to be `chr18_702863_703208.pdf` and it is in pdf format.