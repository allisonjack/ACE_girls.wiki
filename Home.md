# Welcome to the ACE_girls wiki!

## General tips:

* Guide was written with Unix/Linux users in mind.
* Useful software: LONI Pipeline, Filezilla, R (with the R Studio IDE), and a good text editor. I recommend TextWrangler and/or vim. 

## Overall workflow:

1. Go to the LONI IDA website and [create a data collection](http://pipeline.bmap.ucla.edu/learn/user-guide/building-a-workflow/#IDA). 
2. Run IDAGet.pipe to download your data collection.
3. Run NIfTI_convert_organize.pipe to sort this nonsense into subject-specific directories, check for and record duplicate runs of specific imaging protocols, and convert to NIfTI. Each NIfTI file will have an associated "info" text file listing imaging parameters scooped from the DICOM header.

