VarScan is a particularly useful tools to call variants from NGS data. It provides a heuristic statistical approach, which allows for desired threshold for reading depth, base quality, variant allele frequency and statistical confidence over other bayesian methods. For each position, that variants that do not meet the input criteria of coverage, number of reads, variant alleles frequency and p-value (Fisher's exact test) are filtered out. This is a very important step in identifying those candidate mutations underlying a particular phenotype/disease.

### Variant calling for germline variants and indels
VarScan offers tools for calling SNPs and indels from BAM pileup files.  For germline variants, mutations that an individual inherits from their parents, or SNV calling, is carried out using mpileup2snp protocol. For detection of insertion and deletions (indels), the second most abundant source of genetic mutations, mpileup2indel protocol is used.
```
# SNV calling using VarScan mpileup2snp protocol (for germline variants)
java –jar VarScan.jar mpileup2snp sample.mpileup > sample.varScan.snp

# Indel calling using VarScan mpileup2indels protocol (for detecting insertions/deletions)
java –jar VarScan.jar mpileup2indel sample.mpileup > sample.varScan.indel
```


### Filter variants to remove false positive indels and SNPs
To get rid of false variants call and remove overlapping between SNP and indels, a filtering option is applied on the resultant variant calling files which provide SNV and indels with higher confidence. An option to generate readcount report can also be used with VarScan.
```
# Variant Filtering to identify SNV and indels with higher confidence. 
java –jar VarScan.jar filter sample.varScan.snp –-indel-file sample.varScan.indel –-output-file sample.varScan.snp.filter
java –jar VarScan.jar filter sample.varScan.indel –-output-file sample.varScan.indel.filter
java –jar VarScan.jar readcounts sample.mpileup.sam > sample.mpileup.readcounts
```


### Quality check for variants
Once the BAM files and IDs are generated, we could end up checking whether or not the BAMids are error prone or contaminated across the samples using VerifyBAMID. 
`
samtools mpileup -uf sample.sorted.bam | bcftools view - > sample.var.raw.bcf
bcftools view sametools.var.raw.bcf | vcfutils.pl varFilter -D100 > sample.var.flt.vcf
samtools calmd -Abr sample.sorted.bam ~/hg38/hg38.fa > sample.baq.bam
samtools mpileup -uf ~/hg38/hg38.fa sample.baq.bam | bcftools view - > sample.baq.var.raw.bcf
verifyBamID --vcf sample.var.flt.vcf --bam sample.baq.bam --out output --verbose --ignoreRG`


### Annotation
Following the quality check, it is important to annotate and curate the data, which involves a great deal of user's discretion. Many tools and annotation methods are publicly available. Population stratification can be one such step in this process. 1000 Genomes dataset and Genome Aggregation database (gnomAD) containing datasets that are used to summarize worldwide population are some excellent resources. Additionally, estimation of individual ancestries using ADMIXTURE would in project the samples. Moreover, bioinformatic annotations can be supplemented to integrate with existing pathway tools such as PANTHER that assesses the ontologies and pathways affecting the mutated genes. ClinVar and dbSNP are additional databases that are useful. Global enrichment analysis and association networks using GeneMania would allow creating and visualizing gene networks by evidence in pathwyas and gene-gene/protein-protein interactions.



