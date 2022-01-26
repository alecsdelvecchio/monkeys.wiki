# 

Conversion from .dat to .mat. The information for unzipping the files and performing decomposition and tracking is at _MonkeySharedFolder\script_raw_files_

The main function to unzip the file is _Merge_EMG_Newcastle_Updated_Batch _- which unzip all the files in a folder. 

_Batch_Decomp.m_ performs the batch decomposition for all the files in a folder that are unzipped in matlab files. 

#

Motor unit decomposition

Motor units were identified through convolutive blind source separation, see Negro et al. J Neural Engineering https://iopscience.iop.org/article/10.1088/1741-2560/13/2/026027/meta

#

Motor unit tracking

See https://physoc.onlinelibrary.wiley.com/doi/10.1113/JP273662 and
https://iopscience.iop.org/article/10.1088/1741-2552/ab4d05
