In this section, you will learn how to run CirComPara2 with a minimal real RNA-seq dataset.  
To run this example you will need a Linux platform with the Docker engine installed.

## 1. Get test input data

Use Git to download a mock read set, genome and annotation files
```bash
git clone https://github.com/egaffo/circompara2.git
cd circompara2/test_circompara/analysis
```

The above command will download the CirComPara2 test data, which consist of 
- a small genome file test_circompara/annotation/CFLAR_HIPK3.fa, 
- a minimal annotation file test_circompara/annotation/CFLAR_HIPK3.gtf, 
- a few paired-end FASTQ reads for two samples 
  - test_circompara/reads/readsA_1.fastq.gz,sample_A
  - test_circompara/reads/readsA_2.fastq.gz,sample_A
  - test_circompara/reads/readsB_1.fastq.gz,sample_B
  - test_circompara/reads/readsB_2.fastq.gz,sample_B.  

## 2. Prepare project files
We are going to clean up the project's directory and write the project's files to run CirComPara2 through the Docker container
```bash
rm vars.py meta.csv
```

## 3. Write the vars.py file 
Use your favourite editor as long as it can write plain text files, like Vim, Gedit or Nano.
```
The vars.py file to look like below
```python
META            = 'meta.csv'
GENOME_FASTA    = '/annotation/CFLAR_HIPK3.fa'
ANNOTATION      = '/annotation/CFLAR_HIPK3.gtf' 
CPUS            = '4'
```

N.B: change the number of CPUS according to your workstation/server specs. 
We assume 16 cores are available. See also step 5. below.

## 4. Write the meta.csv file
As for the vars.py file, use a plain text editor.  
The meta.csv file will look like 
```
file,sample
/reads/readsA_1.fastq.gz,sample_A
/reads/readsA_2.fastq.gz,sample_A
/reads/readsB_1.fastq.gz,sample_B
/reads/readsB_2.fastq.gz,sample_B
```
Again, the meta.csv file must be plain text.

## 5. Run CirComPara2 through Docker
Your directory now contains the following files:  
- meta.csv  
- vars.py  

The read, genome, and annotation files are in a directory that you have read permissions.  
Now, we will run CirComPara2 through the Docker container using 4 parallel tasks by specifying '-j4' in the command.  
Mind that 16 cores will be used, in total (max 4 cores per parallel task).   
If your system has different N cores, be sure that CPUS*m <= N, where 'm' is the number of parallel tasks specified with the '-j' option.  
```bash
docker run -u `id -u` --rm -it -v $(pwd)/../reads:/reads -v $(pwd)/../annotation:/annotation -v $(pwd):/data egaffo/circompara2:v0.1.2.1 '-j4'
```
Mind the path of the volumes mounted on the Docker instance must comply with the paths in the project files.  
The parameters to mount volumes in the Docker container are '-v' followed by local_path:docker_container_path. Only absolute paths are allowed.  
The running time should be ~44 seconds and will have a peak memory usage of ~5 GB.

### 5.1 Make index files with the CirComPara2 util script 

To use the make_indexes util script through the Docker container you'll have to change the entrypoint like in the following command example:

```bash
docker run -u `id -u`:`id -g` -w /yourGenomeFastaDir -v /yourGenomeFastaDir:/yourGenomeFastaDir --entrypoint=/circompara2/src/utils/bash/make_indexes egaffo/circompara2:v0.1.2.1 GENOME=/yourGenomeFastaDir/genome.fa.gz ANNOTATION=/yourGenomeFastaDir/yourAnno.gtf
```

For more options append `-h` to the command with no further arguments.  
Mind that gene annotations must be in uncompressed GTF.  