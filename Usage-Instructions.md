Follow these instructions to run the ATAC-seq QC analysis pipeline on your own data on your own computer.

1. __Install docker__  
  1. Carefully follow all the instructions here for your operating system: https://docs.docker.com/installation/  
  1. Do not move on from this step until you can run the following in your command terminal with no errors:
  ```
docker run hello-world
```
1. __Get the support files__  
This includes some large-ish genome index files for mm10, mm9, hg19 and hg38.  
  1. Download them from [here](https://googledrive.com/host/0B6SEJBJh9kL3fjczdGxwSzRYY1pKVXoydUdmSlBITTh6emxRY3FtRnpDaVBIcGFsUm51X1E/ATAC_support_files.zip) or [here](http://orcan.stanford.edu/pub/ATAC_support_files.zip) Warning: this is a ~13GB download
    - Alternatively, you can skip this large support file archive download by cloning this repo and then running miscScripts/makeBT2Index.sh
      - You must have bowtie2-build in your `PATH` and working
      - By the way, there's no free lunch here, running this command will download a large amount of data from the UCSC Encode project and spend a bunch of CPU time crunching it into bt2 index files  
  1. Then extract this zip archive somewhere on your computer. Inside you should see a few folders and a file called `README.md`
1. __Get the latest Docker image__  
In your command terminal, run:

  ```
docker pull greyson/pipelines
```
If you get errors here, note the following: Access to this container is restricted on the request of Anshul Kundaje (it contains some of his group's code). To get access, you must do the following in order:
  - [Create a docker user](https://hub.docker.com/account/signup/)
  - Email grey@christoforo.net a message containing your docker user name and that you'd like access to `greyson/pipelines`
  - Sign in as your user on the command line by running `docker login`
    - This login is remembered for the future so it must be done only once per computer you with to authorize
1. __(Optional) Test the pipeline__  
In your terminal, make sure you're in the directory where you extracted ATAC_support_files.zip above and
  - for Linux or OSX run:

  ```
bash runATACPipeline.sh
```
 - for Windows run:

  ```
[not supported yet, work in progress]
```
This will run the pipeline on some (very small) mouse and human example data I've included in the support file package. After waiting a bit, the result files should appear in a newly created folder called `ATACPipeOutput`. __All__ of the pipeline analysis files will end up here. Look for the summary report in a file that ends with `report.pdf`
1. __Analyze your data__  
If the above test worked out alright, you're ready to do the analysis on your own fastq data files. This is the same process as running the test above except that you must first name your data files in a special way and put them in the proper folder structure for the pipeline to find them:  
When you extracted ATAC_support_files.zip above, a folder called `inputData` was created. This folder contains `mouse` and `human` subfolders which hold the data to be processed for that species. Inside the these species folders are data folders (named anything) that contain two fastq input data files. You can put as many data folders you like into the species folders, they will all be processed. Each of the two fastq files you put into the data folders _must uniquely_ match the naming patterns `*R1*fastq*` and `*R2*fastq*`. So an example would be putting your two fastq input data files in a folder structure like this:  

  > inputData/mouse/trialA/billyTheMouse_R1_brain.fastq.gz  
  > inputData/mouse/trialA/billyTheMouse_R2_brain.fastq.gz  

Then you simply run the wrapper script
  - for Linux or OSX:

  ```
bash runATACPipeline.sh
```

  - for Windows:

  ```
[not supported yet, work in progress]
```
and *all* of the data (for both mouse and human) you put into `inputData` will be processed sequentially with outputs appearing in `ATACPipeOutput` for each data folder you added. Look for the QC report files ending in `report.pdf` in a newly created folder called `ATACPipeOutput/reports`.