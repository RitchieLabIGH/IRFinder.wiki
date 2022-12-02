Either FASTQ files or BAM files can be used by IRFinder to quantify IR.

## Short Reads: FastQ Mode
This mode provides an end-to-end IR measurement for short reads. It aligns FastQ reads against STAR reference while quantifies IR on the fly. This mode generates both an alignment file (sorted BAM, unless specified the -u flag) and IR analysis results. 
```
$ bin/IRFinder FastQ -r REF/Human-hg19-release75 -d SRR900288_irfinder \    
  SRR900288_1.fastq SRR900288_2.fastq
```  

In case you want to use IRFinder to carry out the adaptor trimming and alignment, we recommend unzipping `.fastq.gz` files first.    
An example for aligning paired-end RNA-seq with adaptor trimming (two adaptors separated by space):    
```
$ bin/IRFinder FastQ -r REF/Human-hg19-release75 -d SRR900288_irfinder \    
  -a AGATCGGAAG AGATCGGAAG \    
  SRR900288_1.fastq SRR900288_2.fastq
```

An example for aligning Single-end RNA-seq with adaptor trimming:
```
$ bin/IRFinder FastQ -r REF/Human-hg19-release75 -d SRR900288_irfinder \    
  -a AGATCGGAAG \    
  SRR900288.fastq
```
Please note, under `FastQ` mode, IRFinder uses the following STAR arguments to align the RNASeq reads while calculating IR:
```
--genomeLoad
--runThreadN
--genomeDir
--outFilterMultimapNmax 1
--outSAMstrandField intronMotif
--outFileNamePrefix
--outSAMunmapped None
--outSAMtype BAM Unsorted
--outStd BAM_Unsorted
--readFilesIn
--readFilesCommand
```
It is possible to parse user-defined additional STAR arguments by `-y` option under `FastQ` mode. For example, the following command tells STAR alignment to only consider reads whose mismatch ratio is below 0.2, so that IRFinder will only quantify IR on those reads:
```
$ bin/IRFinder FastQ -r REF/Human-hg19-release75 -d SRR900288_irfinder \    
  -a AGATCGGAAG AGATCGGAAG \    
  -y "--outFilterMismatchNoverLmax 0.2" \
  SRR900288_1.fastq SRR900288_2.fastq
```

If you encountered [this issue](https://github.com/RitchieLabIGH/IRFinder/wiki/Troubleshoot#issue-2-broken-pipe---gzip--cd-1-xxxxx-segmentation-fault-or-error-irfinder-appears-not-to-have-completed-it-appears-an-unknown-component-crashed) described in the [Troubleshoot](https://github.com/RitchieLabIGH/IRFinder/wiki/Troubleshoot) session, please first try the solution provided there. 

## Long Read: Long mode
This mode provides an end-to-end IR measurement for long reads. It aligns FastQ or FASTA reads using minimap2 while quantifies IR on the fly. This mode generates both an alignment file (sorted BAM, unless specified the -u flag) and IR analysis results. 
```
$ bin/IRFinder Long -r REF/Human-hg19-release75 -d SRR900288_irfinder \    
  SRR900288_1.fastq SRR900288_2.fastq
```  

## BAM Mode (`BAM`)
**We highly recommend using `BAM` mode if users have already aligned RNASeq reads by STAR before running IRFinder.** In this mode, IRFinder directly quantifies IR without re-aligning the reads again. This benefits the analysis consistency that all the results, including those from IRFinder and other RNASeq-related analysis, derived from the same alignment. This is because the default STAR call by IRFinder might be different from the STAR call of the original alignment, as aforementioned.   
    
The following command will implement IR quantification on a BAM file and save the results in the new `SRR900288_irfinder` folder, defined by `-d` option.     

```
$ bin/IRFinder BAM -r REF/Human-hg19-release75 -d SRR900288_irfinder \    
  Unsorted.bam
```

If you want to use the **long read** adjusted algorithm, add the `-l` flag. 
In this mode, the main changes are:
 - allows up to three nucleotide jitter in exonic boundaries when calculating correctly spliced introns ( -j option to modify the number of jitter) 
 - consider the minimum read depth rather than the median when considering retained intron abundance. 
     
If you found [no read mapped](https://github.com/RitchieLabIGH/IRFinder/wiki/Troubleshoot#issue-3-no-read-mapped-in-the-bam-mode) after the BAM-mode analysis as described in the [Troubleshoot](https://github.com/RitchieLabIGH/IRFinder/wiki/Troubleshoot) session, please first try the solution provided there.   
