By default cgpBattenberg expects the reference contigs for GRCh37 without the 'chr' prefix.

To allow your data to process if it has the 'chr' prefix you can update the reference files as follows.


## 1000genomesloci

This will do an inplace update of the loci files to include the 'chr' prefix:

```
perl -i -ane 'printf "chr%s\t%s\n", @F;' 1000genomesloci2012_chr*.txt
```

## probloci.txt

This will do an inplace update of the file used to filter known bad loci.

```
perl -i -ane 'if($. == 1){print $_; next;}; printf "chr%s\t%s\n", @F;' probloci.txt
```

## ignore_contigs.txt

Please ensure that all of the non-core reference sequences are named here including the Mitochondria and Y chromosome.