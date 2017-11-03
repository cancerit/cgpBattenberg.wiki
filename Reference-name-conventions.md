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
<details>
<summary>Example ignore_contigs.txt file.</summary>
Human GRCh37d5
<pre><code>Y
MT
GL000207.1
GL000226.1
GL000229.1
GL000231.1
GL000210.1
GL000239.1
GL000235.1
GL000201.1
GL000247.1
GL000245.1
GL000197.1
GL000203.1
GL000246.1
GL000249.1
GL000196.1
GL000248.1
GL000244.1
GL000238.1
GL000202.1
GL000234.1
GL000232.1
GL000206.1
GL000240.1
GL000236.1
GL000241.1
GL000243.1
GL000242.1
GL000230.1
GL000237.1
GL000233.1
GL000204.1
GL000198.1
GL000208.1
GL000191.1
GL000227.1
GL000228.1
GL000214.1
GL000221.1
GL000209.1
GL000218.1
GL000220.1
GL000213.1
GL000211.1
GL000199.1
GL000217.1
GL000216.1
GL000215.1
GL000205.1
GL000219.1
GL000224.1
GL000223.1
GL000195.1
GL000212.1
GL000222.1
GL000200.1
GL000193.1
GL000194.1
GL000225.1
GL000192.1
NC_007605
hs37d5</code></pre>
</details>
