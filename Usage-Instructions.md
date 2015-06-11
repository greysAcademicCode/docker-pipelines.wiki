Follow these instructions to run the ATAC-seq QC analysis pipeline on your own data on your own computer. These instructions should work for OSX and Linux computers without modification.  

Since the wrapper script is in bash, Windows will likely have some trouble. A workaround for that may be to install [cygwin](https://www.cygwin.com/)

1. __Install docker__  
  - Carefully follow all the instructions here for your operating system: https://docs.docker.com/installation/  
  - Do not move on from this step until you can run the following in your command terminal with no errors
  ```
docker run hello-world
```
1. __Get the support files__  
This includes some large-ish genome index files for mm9 and hg19.  
  - Download them from here: http://marba.stanford.edu/ATAC_support_files.zip (this download is ~10GB)  
  - Then extract this zip archive somewhere on your computer. Inside you should see a few folders and a script called `runATACPipeline.sh`
1. __Get the latest Docker image__  
In your terminal, run:

  ```
docker pull greyson/pipelines
```
_If you get errors here, note the following: Access to this container is restricted on the request of Anshul Kundaje (it contains some of his group's code). To get access, you must [create a docker user](https://hub.docker.com/account/signup/). Then you must email grey@christoforo.net requesting access (including your docker user name). Then, you must sign in as your user on the command line by running `docker login`. If you're logged in properly and I've given you access rights, the above command will download the latest container._
1. __(Optional) Test the pipeline__
In your terminal, make sure you're in the directory where you extracted ATAC_support_files.zip above and run:

  ```
bash runATACPipeline.sh
```
This will run the pipeline on some (very small) mouse and human example data I've included in the support file package. After waiting a bit, the mouse and human results should appear in a newly created folder called `ATACPipeOutput`. __All__ of the pipeline analysis files will be created here. Look for the summary report in a file that ends with `report.pdf`
1. __Analyze your data__  
Assuming that the above test worked out alright, you're ready to do the analysis on your own fastq data files.  You must name your data files in a special way and put them in the proper folder structure for this to work. When you extracted ATAC_support_files.zip above, a folder called `inputData` was created. This folder should contain subfolder(s) with names according to the species to be processed, i.e. "human and/or mouse". You put folders (named anything) containing your two fastq input data files into these species folders. Each of the two fastq file names you use _must uniquely_ match the patterns `*R1*fastq*` and `*R2*fastq*`. So an example would be putting your two fastq input data files in a folder structure like this:  

  > inputData/mouse/trialA/billyTheMouse_R1_brain.fastq.gz  
  > inputData/mouse/trialA/billyTheMouse_R2_brain.fastq.gz  

Then you simply run the wrapper script:
  ```
bash runATACPipeline.sh
```
then wait and look for the QC report files ending in `report.pdf` in a newly created folder called `ATACPipeOutput`.