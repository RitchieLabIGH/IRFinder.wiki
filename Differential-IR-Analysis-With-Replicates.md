To investigate differential IR between two conditions with replicates can be achieved through fitting a generalize linear model (GLM, DESeq2 wrapper) or through an empirical cumulative density function (ECDF, SUPPA2 wrapper). Biological replicates of each condition are REQUIRED.
You just require to give as input the IRFinder-IR-nondir.txt (or IRFinder-IR-dir.txt in case of directional input) divided by groups, as described in the help. 

```
IRFinder diff --help 
IRFinder version: 2.0.0
Run Mode Diff: find differential intron retention events using DESeq2 or SUPPA2 algorithm.

Usage: IRFinder Diff -g:Group1 ./Group1/Sample*/IRFinder-IR-nondir.txt -g:Group2 ./Group2/Sample*/IRFinder-IR-nondir.txt [-g:Group3 ...]

  required:
    -g:GroupName : IRfinder's results ( IRFinder-IR-[non]dir.txt ) for each GroupName.

  optional:
    -ir Minimum IR ratio met in at least one sample to consider the intron. Default 0.05
    -wl Warning Level: if at least one sample has a warning with level equal or higher than the
                       one required, the intron is not considered: 
         0: Keep all the introns 
         1: Discard the LowCover 
         2: Discard the LowCover and LowSplicing  ( Default ) 
         3: Discard the LowCover, LowSplicing and MinorIsoform
         4: Discard the LowCover, LowSplicing, MinorIsoform and NonUniformIntronCover
    -m 'deseq' if you want to use DESeq2, otherwise SUPPA2 method ( [empirical|suppa] or classical ). Defualt: deseq 
    -o The output folder. Defualt: ./diff/ 
    -v Verbose.

  DESeq2 options
    -c Use cooksCutoff
    -i Use independentFiltering
  SUPPA2 options
Additional arguments will be passed to SUPPA2 diffSplice. You can see their details using
  suppa.py diffSplice --help 

The arguments -p, -e and -i will automatically generated, don't give them as input.


```


