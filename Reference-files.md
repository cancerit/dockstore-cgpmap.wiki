dockstore-cgpmap requires a reference (`.fa`) and it's corresponding indexes (`.fa.alt`, `.fa.amb`, `.fa.ann`, `.fa.bwt`, `.fa.bwt`.2bit.64, `.fa.pac`, `.fa.sa`).

If you are planning to run dockstore-cgpmap with [Bwa-mem2](https://github.com/bwa-mem2/bwa-mem2), you will also require the additional reference files `.fa.bwt.2bit.64` and `.fa.0123`.

The Sanger Institute supplies full pre-generated references sets for mapping to GRCh37 and GRCh38 both with and without Bwa-mem2.

### GRCh37

```
ftp://ftp.sanger.ac.uk/pub/cancer/dockstore/human/GRCh38_hla_decoy_ebv/core_ref_GRCh37d5.tar.gz
ftp://ftp.sanger.ac.uk/pub/cancer/dockstore/human/GRCh38_hla_decoy_ebv/bwa_idx_GRCh37d5.tar.gz
ftp://ftp.sanger.ac.uk/pub/cancer/dockstore/human/GRCh38_hla_decoy_ebv/bwa_idx_GRCh37d5_bwamem2.tar.gz
```

### GRCh38

```
ftp://ftp.sanger.ac.uk/pub/cancer/dockstore/human/GRCh38_hla_decoy_ebv/core_ref_GRCh38_hla_decoy_ebv.tar.gz
ftp://ftp.sanger.ac.uk/pub/cancer/dockstore/human/GRCh38_hla_decoy_ebv/bwa_idx_GRCh38_hla_decoy_ebv.tar.gz
ftp://ftp.sanger.ac.uk/pub/cancer/dockstore/human/GRCh38_hla_decoy_ebv/bwa_idx_GRCh38_hla_decoy_ebv_bwamem2.tar.gz
```
