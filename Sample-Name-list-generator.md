To get the sample name of each of your samples you can run [samplesID_gen.sh] (https://github.com/AndreaRP/METAGENOMICS/blob/wrapper/samplesID_gen.sh)

## Usage

`bash samplesID_gen.sh`

Note that you should have placed all the read files in ANALYSIS/00-reads for this script to work.

## In a nutshell...
- 1. Gets the sample name from the file names in 00-reads folder. 
Given raw read files with the following name structure: 
 - sampleName\_\*R1\*.fastq.gz 
 - sampleName\_\*R2\*.fastq.gz 

The sample name will be the word before the first underscore ('\_') in the read file name.

## I/O

- **Input Files** (In ANALYSIS/00-reads/)
   - sampleName1\_\*R1\*.fastq.gz
   - sampleName1\_\*R2\*.fastq.gz
   - sampleName2\_\*R1\*.fastq.gz
   - sampleName2\_\*R2\*.fastq.gz
   - sampleName3\_\*R1\*.fastq.gz
   - sampleName3\_\*R2\*.fastq.gz
   - ...
   - sampleNameN\_\*R1\*.fastq.gz
   - sampleNameN\_\*R2\*.fastq.gz

- **Output Files** (in ANALYSIS/)
  - samples_id.txt: File containing a list with the name of each sample. 