## Quality Check using FastQC  

For any NGS data analysis, the raw data control is a crucial aspect as it provides an insight of the sequence quality and helps in identifying questionable samples very early on. The ideal base quality (Phred) scores have paved the way for the best quality scores for GC content (_ca._ 50% threshold) and the nucleotide distribution across all reads.

In this pipeline, FastQC (with default Phred = 20) would be used for the quality control analyses. It generates a HTML formatted report with metrics related to the mean quality scores for sequences, read length and depth along with intended coverage.

`./fastqc ~/samples/sample1.fastq`

## Alignment of mapped reads 

Bowtie 2 is an ultrafast and memory-efficient tool for aligning sequencing reads to long reference sequences. It is particularly good at aligning reads of about 50 up to 100s or 1,000s of characters, and particularly good at aligning to relatively long (e.g. mammalian) genomes. Bowtie 2 indexes the genome with an FM Index to keep its memory footprint small: for the human genome, its memory footprint is typically around 3.2 GB. Bowtie 2 supports gapped, local, and paired-end alignment modes.

The first step in the alignment of mapped reads to a reference genome is to create an index for the reference genome. This should produce 6 new files that end with .1.bt2, .2.bt2, .3.bt2, .4.bt2, .rev.1.bt2, and .rev.2.bt2.  
`./bowtie2-build −u 10 indexes/references/reference.fq reference`

The next step is to align the paired-end reads using bowtie2 (-2 option may be removed for single-end sequences). 
`/bowtie2 -x reference_filename -1 path/filename1 -2 path/filename2 > filename.sam`

The post-processing steps after alignment mapping includes the conversion of SAM files to BAM files to save memory, sort, merge, alignment , remove duplciates, call SNPs and short indel variants. BAM files and the following indices (.bai) are used to view the index of the binary aligned sequences.

```
# Convert SAM files to BAM files
~/samtools view -bS sample1.sam > sample1.bam

# Sort the BAM file 
~/samtools sort sample1.bam sample1.sorted

# Index sorted BAM files to the reference genome
~/samtools index sample1.sorted.bam

# Pileup all samples
~/samtools mpileup -E -uf reference.fa sample1.bam > sample1.mpileup
```

