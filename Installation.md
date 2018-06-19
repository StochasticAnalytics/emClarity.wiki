# Table Of Contents
* [emClarity binary](#emclarity-binary)
  * [Description](#description)
  * [Download links](#download-links)
* [Compiling from source](##compiling-from-source)
* [Matlab MCR ](#matlab-mcr)
  * [Description](##description)
  * [Checking the install](##checking-the-install)
* [Third party](#third-party)
  * [IMOD](##imod)
  * [Chimera](##chimera)




## emClarity binary 

### Description 

To make distribution of precompiled versions of emClarity easier, I've started to share them via google drive. The format of the binary and the run script are the same as before, with the exception that what was previously called "emClarity_2017b" is now "emClarity_1_0_0" or whichever version number we are on. This are in a zipped folder, in the bin directory, alongside all the same same tutorial, suggested parameters, and useful scripts in the docs folder. The source code is also included, but if you want to work on it, use the git repo.

### Download links
Current stable version: [[ emClarity_1_0_0| https://drive.google.com/open?id=1x9ZS8k6iLgi_5ACBs8hUrfSNDOu61WKc]]

Working alpha version: [[emClarity_1_0_2 | https://drive.google.com/file/d/1wmsZbHZqmQyqhWbe6bVFWv2_yeMn0dyi/view?usp=sharing]]

## Compiling from source 

If you would like to compile emClarity from a particular commit, update your local repository to point to proper hash (I'm assuming if you are compiling, you know how to do this.)

Go into the folder emClarity/testScripts

Edit the compilation script, a sort of "make" if you will. The following can be whatever you'd like, but please set them to something other than what I use to prevent some confusion.

1) set the suffix for the binary     | binaryOutName="1_0_0" --> binaryOutName="myCustomEMC"

2) set the suffix for the run script | scriptOutName=17b --> scriptOutName="myEMC"

You'll see the command called requires that matlab be on your path (and licensed obviously.)

`>$ ./mCompile.sh emClarity.m`

## Matlab MCR 

### Description 

The Mathworks(r) software is closed source, however, the do provide the Matlab Compiler Runtime.

Only MCR_2017b with CUDA8 or newer is supported.

For CUDA > 8.0
[http://ssd.mathworks.com/supportfiles/downloads/R2017b/deployment_files/R2017b/installers/glnxa64/MCR_R2017b_glnxa64_installer.zip MCR_2017b] is required.

### Checking the install 

After following the instructions provided by the Mathworks, you may test your install using the following <code>code</code>

## Third party 

### IMOD 

The tomography community owes a large debt to the guys & gals over at UC boulder. We use a number of their programs, in particular for reconstruction of tomograms using local alignments and also for 3d visualization and editing of template matching results.

Imod just had a major new release, and I have not tested against this. Please install a local version of v 4.8.43 with CUDA for your appropriate system from [http://bio3d.colorado.edu/ftp/latestIMOD/ here]

### Chimera

Not strictly essential, but recommended. This is used to perform a local alignment of the eve/odd half-sets prior to FSC calculation when the Fsc_withChimera flag is enabled in the parameter file. Other than this, I just use it for visualization. Tested agains version 11.1.2 from [https://www.cgl.ucsf.edu/chimera/download.html here]