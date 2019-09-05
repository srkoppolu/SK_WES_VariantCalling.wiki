
The variant discovery steps after alignment mapping includes the conversion of SAM files to BAM files to save memory, sorting, indexing and pile up of samples. BAM files and the following indices (.bai) are used to view the index of the binary aligned sequences. **Samtools**_ is a collection of tools to manipulate SAM/BAM files, which is very useful in the variant discovery steps.


### Convert SAM files to BAM files
SAM files contain the sequence alignments with the reference genome, which could be manipulated in a number of ways such as: sort, merge, align, remove duplicates, call SNPs and short indel variants. However, these are memory intense files and almost always required to be converted to BAM format, which are the binary (compressed) versions of SAM, to save memory. THe BAM associated indices (.bai) are useful to view the index of the binary aligned sequences.  
`~/samtools view -bS sample1.sam > sample1.bam`

### Sort BAM files for faster processing
After converting the SAM file to a BAM file, it needs to be sorted for streamlined data processing to avoid extra alignment when loaded into memory.   
`~/samtools sort sample1.bam sample1.sorted`

### Index BAM files to remove unwanted alignment
The sorted BAM files can then be indexed for faster retrieval of alignment (overlapping is needed to retrieve alignment from a mapping).  
`~/samtools index sample1.sorted.bam`

### Pileup BAM files for multiple samples
To obtain a comprehensive coverage of all mappable reads, all samples need to be piled up for analyzing multiple samples.  
`~/samtools mpileup -E -uf reference.fa sample1.bam > sample1.mpileup`

