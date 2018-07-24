Welcome to the EMG_sensor wiki!
Welcome to the EMG_sensor wiki!

This study will use one muscle sensor Electromyography (EMG) to perform the classification between 3-6 gestures. The data collection process will take 100 samples in the form of time-domain for each gesture, then converted into frequency-domain data using Discrete Fouriur Transform (DFT) and feature extraction to get 18 features. After getting the features, we will perform feature selection with Correlation-based Feature Selection (CFS) to reduce the total features used and do not damage the accuracy of the classification model created, ie the classification with Arificial neural Network (ANN). The analytical process will use the resulting accuracy value for each gestures used.

i have 4 folders in this repository with explanations, as below

**emg_arduino**
is a program embedded in Arduino to obtain data on sensors

**emg_processing**
is a 'processing' program used to read the program 'emg_arduino' to get data and store that data into csv data

**feature_extraction_processing**
is a program for feature extraction of data that has been collected

**result data and feature**
is a collection of data successfully collected and processed

this project has been published in the link below!!
[my paper](http://www.worldresearchlibrary.org/up_proc/pdf/1552-153079157751-55.pdf)

if you are interested in developing this project and need an explanation, you can email me <faisal.siaz971@gmail.com> 