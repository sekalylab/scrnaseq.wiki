1. use ec2 instance with at least 1Gb of RAM and 16Gb of hard drive space  
```
sudo yum update
```
2. mount efs  
```
sudo mount \
  -t nfs4 \
  -o nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2,noresvport \
  fs-57e8702f.efs.us-east-2.amazonaws.com:/ \
  /mnt/efs
```
3. install and start docker  
```
sudo yum install -y docker  
sudo service docker start
```  
4. pull docker container with cellranger and bcl2fastq  
```
sudo docker pull gcfntnu/cellranger:4.0.0
```
5. launch demultiplexing  
copy bcl file on /mnt/efs, RTAComplete.txt, RunInfo.xml, RunParameters.xml  
fill samplesheet.csv  
```
sudo docker run -t -i -v /mnt/efs:/mnt gcfntnu/cellranger:4.0.0 bash  
cellranger mkfastq --id=out --run=/mnt/CIENI --samplesheet=samplesheet.csv
```
output FASTQs will be in /mnt/CIENI/fastqs/outs/fastq_path/_flowCell_/_sampleID_

6. (optional) generate index for reference genome  
```
cellranger mkref \
  --genome=GRCh38 \
  --fasta=/mnt/genome/GRCh38/Sequence/genome.fa \
  --genes=/mnt/genome/GRCh38/Annotation/genes.gtf \
  --nthreads=8
```

7. run counts  
```
cellranger count \
  --id 002_JDPM_LN \
  --transcriptome=/mnt/genome/GRCh38/cellranger/GRCh38 \
  --feature-ref=Feature_Barcoding_Library_sep20.csv \
  --libraries=library.csv
```