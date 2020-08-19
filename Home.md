You need to construct archives emulating the following (the first element of the path within the archive is dropped in all cases):

For mapping:

```
ftp://ftp.sanger.ac.uk/pub/cancer/dockstore/human/core_ref_GRCh37d5.tar.gz
ftp://ftp.sanger.ac.uk/pub/cancer/dockstore/human/bwa_idx_GRCh37d5.tar.gz
```

## FASTQ file name conventions

Paired fastq inputs require a common prefix and expected suffix to be paired correctly:

```
*_[12].fq[.gz]
```