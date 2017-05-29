# Results     
The results are presented in html to make them easy to navigate and understand. To generate the html files you must run the [generate_results.sh](https://github.com/AndreaRP/METAGENOMICS/blob/TFM/generate_results.sh) script. This will generate all the utils (css, js, img...) and necessary html files.

The report should be opened with an updated web browser.    
## Graph          
<img src="https://github.com/AndreaRP/Project_img/blob/master/results.png" width="800">        

## Usage

###### [generate_results.sh](https://github.com/AndreaRP/METAGENOMICS/blob/TFM/generate_results.sh)

`bash generate_results.sh`

## In a nutshell...
   1. Copies web utilities into RESULTS/ (css, img, js...). 
   2. Generates [info.html](https://github.com/AndreaRP/METAGENOMICS/wiki/info.html).
   3. Generates quality reports of each sample. (with [listFastQCReports.pl](https://github.com/AndreaRP/METAGENOMICS/blob/TFM/html/quality/listFastQCReports.pl) and [createHTML.pl](https://github.com/AndreaRP/METAGENOMICS/blob/TFM/html/quality/createHTML.pl)).
   4. Generates [quality.html](https://github.com/AndreaRP/METAGENOMICS/wiki/quality.html).
   5. Generates merged results table (with [mergeResults.R](https://github.com/AndreaRP/METAGENOMICS/blob/TFM/mergeResults.R)).
   6. Generates results web table for each sample and organism (with script [createResultHtml.sh](https://github.com/AndreaRP/METAGENOMICS/blob/TFM/createResultHtml.sh)).
   7. Generates [samples.html](https://github.com/AndreaRP/METAGENOMICS/wiki/samples.html).
   8. Generates statistics of each sample and organism (with script [statistics.sh](https://github.com/AndreaRP/METAGENOMICS/blob/TFM/statistics.sh)).
   9. Generates result [summary.html](https://github.com/AndreaRP/METAGENOMICS/wiki/summary.html).

Note: To run this script you must have generated the sample name list with [[Sample Name list generator]] and all the analysis steps.

##I/O

- **Output files**: (In RESULTS/)
    * [summary.html](https://github.com/AndreaRP/METAGENOMICS/wiki/summary.html): File with the samples overview. 

    * [samples.html](https://github.com/AndreaRP/METAGENOMICS/wiki/samples.html): File with a detailed by sample and by organism results.

    * [quality.html](https://github.com/AndreaRP/METAGENOMICS/wiki/quality.html): File with the analysis quality report.

    * [info.html](): File with information about the results, and access to this wiki.

