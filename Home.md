# Welcome to the ACE_girls wiki!

## General tips:

* Guide was written with Unix/Linux users in mind.
* Useful software: [LONI Pipeline](http://pipeline.loni.ucla.edu/), [Filezilla](https://filezilla-project.org/), [R](http://www.r-project.org/) (with the [R Studio](http://www.rstudio.com/) IDE), and a good text editor. I recommend [TextWrangler](http://www.barebones.com/products/textwrangler/) and/or [vim](http://www.openvim.com/tutorial.html). 
* You will need to put scripts (*.sh files) somewhere that you have access to them and make sure you can execute them. If you use the terminal to navigate into the directory where these scripts exist and run `chmod 755 *.sh` it will make them executable. 
* If you don't know anything about basic UNIX commands, you can get a quick overview [here](http://freeengineer.org/learnUNIXin10minutes.html) or [here](http://www.math.utah.edu/lab/unix/unix-commands.html).
* I have documented short snippets of useful code as [gists](https://gist.github.com/allisonjack). You can either: 1) Type the included text straight into your terminal (using semicolons to indicate line breaks), or 2) Save the file to your local machine, adding a [shebang](http://en.wikipedia.org/wiki/Shebang_%28Unix%29) to the beginning of the file (e.g. `#!/bin/sh`). Then navigate into the directory where you've saved the file (as, say, "script.sh") and run it by typing `bash script.sh` into the terminal.

## Overall workflow:

1. Go to the LONI IDA website and create a data collection.

2. Run IDAGet.pipe to download your data collection.

3. Run NIfTI_convert_organize.pipe to sort this nonsense into subject-specific directories, check for and record duplicate runs of specific imaging protocols, and convert to NIfTI. Each NIfTI file will have an associated "info" text file listing imaging parameters scooped from the DICOM header. This pipe file calls "organize_dicoms_pipeline.sh" and "check_duplicates.sh". 

4. NIfTI_convert_organize.pipe will also generate three additional text files: 1) "IDs_[timestamp].txt", which lists the subject IDs without a header; 2) "ID_paradigm_series_[timestamp].txt", which has a header and three columns: ID, paradgim, and series number; 3) "duplicates_[timestamp].txt", which lists duplicated runs. You will find it helpful to use the ID files to generate your data source lists for subsequent pipeline steps. (See [this gist](https://gist.github.com/allisonjack/2e2f8f60ad1bb1644c4e) for two examples). If you want more information about your duplicates (series number, x,y,z, and t dimensions), run duplicate_information.pipe, which calls volumes_duplicates.sh. You will enter the path to your NIfTI directory, the duplicates_[timestamp].txt file of interest, and a name for your output text file.

5. Next comes quality assurance. We are going to calculate some motion metrics to see who has usable data. To prepare to run FSL's [rmsdiff](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FLIRT/UserGuide#rmsdiff) (which will let you calculate root mean squared movement in two ways--relative to the previous volume, and absolute RMS movement relative to the identity matrix), you need to create two text files consisting of lists of numbers, one running from 1 to the number of volumes in your paradigm, and one running from 0 to one minus the total number of volumes. You can use [this gist](https://gist.github.com/allisonjack/c43ad20e51c410872139) to create these files.

6. Run rmsdiff_b4_prestats.pipe. This pipe file calls mcflirt_script.sh and rmsdiff_b4_prestats.sh. First, it runs FSL's [MCFLIRT](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/MCFLIRT) (motion correction/linear image registration tool), which generates matrices with motion parameters that are needed for the next step. Then rmsdiff is run. You will end up with a three-column file for each individual participant, listing participant ID and both RMS values for each timepoint.

7. Run motion_outliers.pipe. This workflow calls: motion_outliers_pipeline.sh, outlier_count.sh, and prep_confounds_b4_prestats.sh. It will run [fsl_motion_outliers](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FSLMotionOutliers) to identify outlier volumes according to [Power & colleagues' DVARS metric](http://www.ncbi.nlm.nih.gov/pubmed/22019881), and in doing so will generate subject-specific text files listing 1) DVARS values for each timepoint and 2) matrices in which each row represents a timepoint, where 0 is a non-outlier timepoint and 1 signifies an outlier timepoint (that is, a volume corrupted by excessive motion). It will then generate a text file listing the number of outliers identified for each subject. It will also prepare confound matrices to be used during statistics processing in FEAT by pasting the motion outlier matrices together with matrices representing standard motion parameters (translations & rotations in x,y,z). 

8. You can analyze the RMS and motion outlier values outside of LONI pipeline using any standard statistical software, but I will describe how I use R to complete this task. Use [this gist](https://gist.github.com/allisonjack/bb54a67196cb394cd63d) to combine all your subject-specific RMS files into one large text file. If you have created this file remotely, use Filezilla to pull "rms.txt" to your local computer. You will also need the motion_outliers_count_[timestamp].txt file. Then use motion_metrics.R to generate summary statistics on your motion data. You can also use the script to filter participants on particular motion cutoffs. 

9. Get skullstripped brains (T2 weighted and MPRAGE) with gold-standard manual correction from Desiree (with Elizabeth's UW group).

9. Time to run prestatistics processing. Use the workflow update_fsf_prestats.pipe, which calls create_prestats_fsf.sh and the template design file PRESTATS.fsf.