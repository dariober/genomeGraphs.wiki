# Description of genomeGraphs

To be completed. See also the old [repo](http://code.google.com/p/bioinformatics-misc/wiki/coverage_screenshots_docs)

Useful tips here.

# Examples

![](https://github.com/dariober/genomeGraphs/blob/master/figures/CP001509.3_1069200_1069500.jpg)

**Code**:

    genomeGraphs -i ecoli.gc.bedGraph aln1.bam aln2.bam \
        -b gaps.bed \
        -vh 1 2 2 \
        --ymin indiv 0 0 \
        --col_track NA dodgerblue4 skyblue \
        --col_track_rev NA \
        --col_line grey60 NA NA \
        --lwd 2 \
        -s 5000 \
        --ylab '% GC' 'Read count' 'Read count' \
        --names ''  'PCR-BS' 'REBUiLT' \
        --col_mark NA

**Options explained:**

**`-i`** Includes one bedgraph file, recognized by the extension, and two bam files. The bedgraph file is plotted as profile.

**`-b`** Bed intervals to plot, only one shown in the figure above.

**`-vh 1 2 2`** Make the second and third track twice as high as the first (10 20 20 would have been the same).

**`--ymin indiv 0 0`** Lower limit for the y-axes. Set the first track to its minimum, the other two tracks set to 0.

**`--col_track NA dodgerblue4 skyblue`** Colour to fill in the tracks: First track is not filled (NA)

**`--col_track_rev`** Colour for reverse read: NA

**`--col_line grey60 NA NA`** Colour for the line bordering the profiles: grey for the first track, no line for the others.

**`--lwd 2`** Line width of the bordering line. 2 makes it more visible than the default 1.

**`-s 5000`** Extend each feature in the input bed intervals by 5000 bp left and right.

**`--ylab '% GC' 'Read count' 'Read count'`** Labels for y-axes
 
**`--names '' 'PCR-BS' 'REBUiLT'`** Names for each track. First track has no name.
  
**`--col_mark NA`** Do not mark where the input bed features are.

![](https://github.com/dariober/genomeGraphs/blob/master/figures/chr18_702863_703208.png)

This figure created with:

    echo -e "chr18\t702863\t703208" \
    | genomeGraphs -b - -i rhh*.bam peaks.bed \
        --col_track red blue \
        --col_track_rev NA \
        --col_line NA

The genomic interval in bed format is read from `stdin` instead of from file. The input bam files are captured by wild card expansion. Since only two colours (red and blue) are given, these are recycled for the 5 tracks. The output file is going to be `chr18_702863_703208.pdf` and it is in pdf format.

# Useful tips

## Parallel processing 

If you have several intervals you can execute them in parallel and then optionally merge the pdf files. 

    i=1
    cat regions.bed | while read line 
    do
    echo "echo $line | genomeGraphs -b - -i *.bam" > gg.$i.tmp.sh
    i=$((i+1))
    done
    ls gg*.tmp.sh | xargs -P 10 -n 1 bash && rm gg*.tmp.sh
    gs -dBATCH -dNOPAUSE -q -sDEVICE=pdfwrite -sOutputFile=../output.pdf *.pdf

* Create a script for each interval
* Run each script via `xargs` or `bsub` or something. `-P` in `xargs` allows a maximum number of processes to be run at the same time.
* _Optional_ Concatenate pdf output


done