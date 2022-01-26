After decomposition and motor unit tracking, the data is organized (1) and processed (2) as follow: 

1) ORGANIZATION: 

The folder: 

**yourpath\MonkeySharedFolder\processed_data\MonkeyMI** (or MA) where MI stands for Midori (Monkey 1) and MA stands for Malibu (Monkey 2). 

contains 10 subfolders. In each folder, there are the raw .dat files and the processed .mat files. 

The files ending with _*_decompdata.mat_, correspond to the unzipped .dat files. This file is used to generate the decomposed EMG files. 

The decomposed motor unit files with the spike trains and other information from decomposition has the filename __*_DECOMPOSED.mat__
We used the information of the motor unit action potential (obtained from spike trigger averaging) to track the motor unit across days (see code /Utilities/match_V5ale.m)

We iterated this code across all days (n=10). Therefore, in each folder, there are 10 files that contain the matched motor unit information (EMG and spikes) as well as the accuracy in tracking. These files are denoted with _Tracking_Day_TargetedDay_and_OtherDay.mat_

To display all of these values and accuracy, see subsection below. 