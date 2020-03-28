1. create a library file  
`echo "fastqs,sample,library_type" > library.csv`  
`echo "${fastqDir},${sampleID},Antibody Capture" >> library.csv`  
where `$fastqDir` is the directory with the FASTQ files
and `$sampleID` is the sample ID  
Documentation: [HTML](https://support.10xgenomics.com/single-cell-gene-expression/software/pipelines/latest/using/feature-bc-analysis)  
  
2. create feature reference file  
a. identify sequence barcode for the antibodies  
Biolegend TotalSeq: [HTML](https://www.biolegend.com/totalseq)  
b. generate feature file  
`echo "id,name,read,pattern,sequence,feature_type" > feature_ref.csv`  
`echo "${markerName},${markerName},R2,5PNNNNNNNNNN(BC)NNNNNNNNN,${sequenceTag},Antibody Capture" >> feature_ref.csv`  

3. launch cellranger  
`echo $binDir/cellranger-3.1.0/cellranger count \`  
`--id=$sampleID \`  
`--transcriptome=$genomeDir/GRCh38/cellranger/GRCh38`  
`--feature-ref=feature_ref.csv \`  
`--libraries=library.csv`
				    