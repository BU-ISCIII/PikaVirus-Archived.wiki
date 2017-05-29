## Graph    
<img src="https://github.com/AndreaRP/Project_img/blob/master/assembly_generic.png" width="800">      

## Usage

##### Single sample: [assembly.sh] (https://github.com/AndreaRP/METAGENOMICS/blob/wrapper/assembly.sh)

   `bash assembly.sh [MAPPED_READ_DIR]`

##### Multiple samples: 
###### Bacteria: [wrapper_bacteria_assembly.sh] (https://github.com/AndreaRP/METAGENOMICS/blob/wrapper/wrapper_bacteria_assembly.sh)

`bash wrapper_bacteria_assembly.sh`

###### Virus: [wrapper_virus_assembly.sh] (https://github.com/AndreaRP/METAGENOMICS/blob/wrapper/wrapper_virus_assembly.sh)

`bash wrapper_virus_assembly.sh`

###### Fungi: [wrapper_fungi_assembly.sh] (https://github.com/AndreaRP/METAGENOMICS/blob/wrapper/wrapper_fungi_assembly.sh)

`bash wrapper_fungi_assembly.sh`

###### Parasite: [wrapper_parasite_assembly.sh] (https://github.com/AndreaRP/METAGENOMICS/blob/wrapper/wrapper_parasite_assembly.sh)

`bash wrapper_parasite_assembly.sh`


Note: To run any of wrapper scripts above you must have generated the sample name list with [[Sample Name list generator]]

## In a nutshell...
  - 1. Creates necessary directories. 
  - 2. Assembles fastq files with spades.
  - 3. Runs quast to check alignment quality

Note: This script should be run after [[mapping|Mapping]] with a [[reference|References]].

##I/O
- **Arguments**:
  - $1 (mappedDir) = Group Directory. Directory where the fastq to be assembled are located. (ANALYSIS/xx-organism/sampleName/reads)

- **Input Files**: (In ANALYSIS/xx-organism/sampleName/reads)
  - mappedR1Fastq = R1 alignment file.
  - mappedR2Fastq = R2 alignment file. 

- **Output files**: (In ANALYSIS/xx-organism/sampleName/contigs)
  - [SPAdes] (http://bioinf.spbau.ru/spades) output files (contigs.fasta, scaffolds.fasta...)
  - sampleName_assembly.log: .log file with a log of the mapping.
  - quast/: [QUAST] (http://bioinf.spbau.ru/quast) output files