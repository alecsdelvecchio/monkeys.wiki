After decomposition and motor unit tracking, the data is organized (1) and processed (2) as follow: 

1) ORGANIZATION

The folder: 

**yourpath\MonkeySharedFolder\processed_data\MonkeyMI** (or MA) where MI stands for Midori (Monkey 1) and MA stands for Malibu (Monkey 2). 

contains 10 subfolders. In each folder, there are the raw .dat files and the processed .mat files. 

The files ending with _*_decompdata.mat_, correspond to the unzipped .dat files. This file is used to generate the decomposed EMG files. 

The decomposed motor unit files with the spike trains and other information from decomposition has the filename __*_DECOMPOSED.mat__
We used the information of the motor unit action potential (obtained from spike trigger averaging) to track the motor unit across days (see code /Utilities/match_V5ale.m)

We iterated this code across all days (n=10). Therefore, in each folder, there are 10 files containing the matched motor unit information (EMG and spikes) as well as the accuracy in tracking. These files are denoted with _Tracking_Day_TargetedDay_and_OtherDay.mat_

#

2) PROCESSING

To display all of these values and accuracy, most of the figures can be plotted in the sections of **__main.m__** code. This code runs the analysis for all days and both monkeys. There are some options to improve speed (omitting the NMF and synchronization, this takes 2-3 days of processing).  The output of factorization can be extracted from matlab data files (_MonkeySharedFolder\script_processed_files\Analisi_NNMF_11_11_2021_). 

NOTE that you should run the main.m file in sections, i.e., in MATLAB the sections start and end by two %% symbols. Each section in main.m plots some figures in the manuscript. 

Read carefully the txt file (_MonkeySharedFolder\script_processed_files\README.txt), which contains the information on all the variables in this folder.
 