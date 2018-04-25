The fields used in read names are explained in [[Data formatting]], and using [[Functions in the pipeline]] you should be able to figure out how each field came to be. Additionally, this page provides an overview on how fragment names develop through the pipeline for reference.

### primer.fa
First we create a fasta file that contains the identifiers and basepair sequence for the primers used in the experiment.
```
>Pr.Id:1;Pr.Wi:1;Pr.Wn:1
CAAAGGGAGAGCGCCATCTAGTGTCTACGCGGGGTTTGGGAGAGGCGGGATC
>Pr.Id:2;Pr.Wi:1;Pr.Wn:1
CTCCTGCTCTTCACATCTCAAGGCAGAGCCTCTCAAAGAGTGGCCTGCAAGGATC
```

### block.fa
Splitting the fastq files we create a fasta and fastq file, this is the fasta part. We replace the read name to reflect the information so far. This adds `Fl.Xx` and `Rd.Xx` fields to the read names.
```
...
>Fl.Id:1;Rd.Id:2;Rd.Ln:1710
...
```

### block.sam
When we map the primer sequences to the fasta file defined above, we get lines like these, identifying which primer mapped where on which read, according to bowtie2.
```
Pr.Id:2;Pr.Wi:1;Pr.Wn:1 256     Fl.Id:1;Rd.Id:20607;Rd.Ln:1818  ...
```

### block.fq
At the same time we created `block.fa`, we create `block.fq`, which is the same except we didn't strip out basepair quality information.
```
...
>Fl.Id:1;Rd.Id:2;Rd.Ln:1710
...
```

### .splitpr.fq
Using the mapping information between reads and primers as shown in `block.sam` above, we now cleave reads in `block.fq` to determine proper circles in the reads. This adds the `Cr.Xx` fields to the read name.
```
...
>Fl.Id:1;Rd.Id:2;Rd.Ln:1710;Cr.Id:1;Cr.SBp:0;Cr.EBp:1710;Cr.SPr:0;Cr.EPr:0
...
```

### .splitre.fq (.gz)
Next we split the circles into smaller fragments as determined by restriction site sequences. This extends the read name with `Fr.Xx` fields.
```
...
>Fl.Id:1;Rd.Id:2;Rd.Ln:1710;Cr.Id:1;Cr.SBp:0;Cr.EBp:1710;Cr.SPr:0;Cr.EPr:0;Fr.Id:3;Fr.SBp:134;Fr.EBp:551;Fr.SRs:1;Fr.ERs:1
...
>Fl.Id:1;Rd.Id:2;Rd.Ln:1710;Cr.Id:1;Cr.SBp:0;Cr.EBp:1710;Cr.SPr:0;Cr.EPr:0;Fr.Id:4;Fr.SBp:551;Fr.EBp:744;Fr.SRs:1;Fr.ERs:1
...
```

### bwa.sam
The `.splitre.fq` file above is mapped to the reference genome, and read names should be kept intact.
```
Fl.Id:1;Rd.Id:7;Rd.Ln:1741;Cr.Id:1;Cr.SBp:30;Cr.EBp:1757;Cr.SPr:2;Cr.EPr:1;Fr.Id:4;Fr.SBp:675;Fr.EBp:1711;Fr.SRs:1;Fr.ERs:0
```
