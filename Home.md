Welcome to the Auditory-OddBall-DeepNet wiki!
This repo is designed to import EEG and/or fNIRS data with various formats to MNE package and combine them into one database.
Then according to the criteria set in the beginning of preloader.py preprocess the data and finally store it as a .fif file.
Then main-process.py would use the data and feed it to a genetic algorithm to find the best hyperparameter to get the best accuracy and lowest loss for the deep net trained in netfunctions.py
The function.py file has all the functions needed to import EEG/fNIRS files to a single merged MNE raw file or separate ones if needed.
midfunctions.py is a middle function that facilitates the job.

All the functions have help and comments so that they are super clear.

You can start by opening the preloader.py and editing the parameters according to the help and comments.

More info can be found here:

# Functions.py
The functions.py file contains essential functions for processing and analyzing EEG and fNIRS data within a research framework. Key functionalities include loading data files from specified directories, designing and applying various filters like notch and bandpass to the data, preprocessing steps like ICA for EEG data, importing data into MNE (a Python package for EEG and MEG analysis), editing metadata of MNE Raw objects, and merging EEG with fNIRS data for combined analysis. It provides a comprehensive toolkit for researchers working with neurophysiological data, enabling advanced signal processing and analysis techniques.

## Detail

This file contains foundational functions for handling and processing EEG and fNIRS data. It includes methods for loading data, applying filters (such as notch and bandpass filters), preprocessing EEG data using Independent Component Analysis (ICA), and integrating data with the MNE package for further analysis.

Input: Raw EEG and fNIRS data from files.
Output: Preprocessed data ready for analysis, including filtered EEG data and MNE-compatible objects.



# EEG_fNIRS_Info
Class to store information about the EEG and fNIRS data. This would make it easy to work with the data and pass the information to the MNE and PyTorch functions. The EEG_fNIRS_Info.py file defines a class for organizing and managing information related to EEG and fNIRS data. This class aims to simplify data handling and facilitate integration with MNE and PyTorch functions. It includes attributes for specifying directories, channel names and numbers, sampling frequencies, filter settings for both EEG and fNIRS data, as well as metadata like subject ID, experimenter, and experiment description. This structured approach enhances data management for neurophysiological research, promoting efficient and error-minimized workflows.

## Detail

Defines a class that encapsulates all necessary metadata and settings for EEG and fNIRS data processing, such as file paths, channel names, sampling frequencies, and filter settings. This class serves as a centralized information repository to streamline data handling.

Input: Configuration parameters such as directories, channel names, and processing settings.
Output: An organized structure of EEG and fNIRS data information for easy access throughout the analysis pipeline.


    Attributes:
    eeg_dir (str): Directory of the EEG data. The default is None. A path to the EEG data should be provided otherwise an error will be raised in the processing pipeline.
    eeg_ch_names (list): List of EEG channel names. The default is None. Please provide the correct channel names Otherwise random naming will be used and it would lead to location confusion. E.g. ['Fpz','AFz','F5','F6','FCz','FC3','FC4','Cz','C5','C6','TTP7','TTP8','TPP7','TPP8','Pz']
    eeg_ch_numbers (list): List of EEG channel numbers. The default is None. Please provide the correct channel numbers Otherwise All the columns in the 'Key' will be used. iF EEG data is not the whole data specify this. E.g. [1,15]
    eeg_key (str): Key to access the EEG data. The default is 'signal'. Please provide the correct key to access the EEG data in the mat file. This is the sub-structure of Mat-file that contains the EEG data.
    eeg_stimulus_no (int): Number of stimuli in the EEG data. The default is column number 32. Please provide the correct column number of stimuli in the EEG data.
    eeg_stimulus_name (str): Name of the stimuli in the EEG data. The default is 'StimulusCode'. Please provide the correct name of the stimuli in the EEG data.
    eeg_lowcut (float): Low cut frequency for the EEG data. The default is None. If a low cut frequency is not provided, the data will not be filtered.
    eeg_highcut (float): High cut frequency for the EEG data. The default is None. If a high cut frequency is not provided, the data will not be filtered.
    eeg_notch (float): Notch filter frequency for the EEG data. The default is None. If a notch filter frequency is not provided, the data will not be filtered. Normal 
    eeg_fs (int): Sampling frequency of the EEG data. The default is 256 Hz. Please provide the correct sampling frequency of the EEG data if that is different from the default value.
    hbo_dir (str): Directory of the HbO data. The default is None. A path to the HbO data should be provided otherwise an error will be raised in the processing pipeline.
    hbr_dir (str): Directory of the HbR data. The default is None. A path to the HbR data should be provided otherwise an error will be raised in the processing pipeline.
    hbo_fs (int): Sampling frequency of the HbO data. The default is 7.8125 Hz. Please provide the correct sampling frequency of the HbO data if that is different from the default value.
    hbr_fs (int): Sampling frequency of the HbR data. The default is 7.8125 Hz. Please provide the correct sampling frequency of the HbR data if that is different from the default value.
    hbo_lowcut (float): Low cut frequency for the HbO data. The default is None. If a low cut frequency is not provided, the data will not be filtered.
    hbr_lowcut (float): Low cut frequency for the HbR data. The default is None. If a low cut frequency is not provided, the data will not be filtered.
    hbo_highcut (float): High cut frequency for the HbO data. The default is None. If a high cut frequency is not provided, the data will not be filtered.
    hbr_highcut (float): High cut frequency for the HbR data. The default is None. If a high cut frequency is not provided, the data will not be filtered.
    hbo_ch_names (list): List of HbO channel names. The default is None. Please provide the correct channel names Otherwise random naming will be used and it would lead to location confusion. Itshould be "S#-D#" formant for each channel. Like "S1-D1" for the channel related to Source 1 to Detector 1.
    hbr_ch_names (list): List of HbR channel names. The default is None. Please provide the correct channel names Otherwise random naming will be used and it would lead to location confusion.
    sources (dict): Dictionary of fNIRS source locations. A dictionary with the source names as keys and the source locations as values. The default is None. Please provide the correct source locations E.g. Dict('S1': 'F3', 'S2': 'Fz', 'S3': 'F4', 'S4': 'TP7', 'S5': 'P5', 'S6': 'TP8', 'S7': 'P6')
    detectors (dict): Dictionary of fNIRS detector locations. A dictionary with the detector names as keys and the detector locations as values. The default is None. Please provide the correct detector locations E.g. Dict('D1': 'F1', 'D2': 'F2', 'D3': 'T7', 'D4': 'CP5', 'D5': 'P7', 'D6': 'T8', 'D7': 'CP6', 'D8': 'P8')
    subject_id (int): ID of the subject. The default is 00. Please provide the correct subject ID. (Folder name of the subject data. E.g. 01, 02, 03, etc.)
    exprimenter (str): Name of the experimenter. The default is 'NeuralPC Lab URI'. Please provide the correct name of the experimenter.
    experiment_description (str): Description of the experiment. The default is 'Auditory Oddball Task'. Please provide the correct description of the experiment.


# Netfunctions.py

The netfunctions.py file is dedicated to training and evaluating the LGGNet model, a neural network architecture designed for processing neurophysiological data. It includes functions for converting datasets into DataLoader objects for training, validation, and testing, initializing the deepnet model with specified parameters and data, and running the model with options for plotting results and testing. This file is crucial for researchers aiming to apply deep learning techniques to EEG and fNIRS data analysis, providing a framework for model training, evaluation, and optimization.

## Detail

Focused on neural network operations, particularly training and evaluating the LGGNet model. Functions here convert datasets into DataLoader objects, initialize the neural network with given parameters, and execute the training and testing of the model.

Input: Preprocessed EEG and fNIRS data, neural network parameters.
Output: Trained neural network model, performance metrics such as accuracy and loss.



# main-process.py

The main-process.py script integrates various components for processing and analyzing EEG data. It demonstrates the workflow from loading and preprocessing EEG data, through epoching based on specific events, to training a neural network model with parameters optimized using a genetic algorithm. This script exemplifies a comprehensive approach to neurophysiological data analysis, incorporating advanced techniques such as deep learning and genetic algorithms for parameter optimization.

## Detail

Integrates various components for a complete EEG data analysis workflow. It demonstrates loading data, preprocessing, epoching, and applying a neural network model with parameter optimization.

Input: Raw EEG data files.
Output: Neural network model performance results and potentially, insights into the EEG data based on model predictions.


# midfunctions.py

The midfunctions.py file offers mid-level functionalities for EEG and fNIRS data analysis, bridging the gap between raw data handling and advanced processing. It includes functions for importing data into the MNE environment, applying preprocessing steps, epoching based on specific events, and preparing datasets for neural network training. This file serves as a crucial link in the processing chain, enabling efficient data transformation and preparation for deep learning applications.

## Detail

Provides mid-level functionality that bridges the gap between raw data handling and advanced processing. This includes importing data into MNE, preprocessing, epoching, and preparing data for neural network analysis.

Input: Raw EEG and fNIRS data, preprocessing and epoching parameters.
Output: Preprocessed and epoched data ready for machine learning applications.

# preloader.py

The preloader.py script is designed for preprocessing EEG and fNIRS data, then saving it in a .fif format for further processing. It outlines steps to specify data directories, EEG and fNIRS channel names, source and detector locations, and subject information. Additionally, it includes options for using Independent Component Analysis (ICA) for EEG data preprocessing. This script is essential for preparing data for in-depth analysis, making it a foundational step in the workflow outlined in the main-process.py script.


## Detail

Prepares EEG and fNIRS data for analysis by preprocessing and saving it in a format conducive to further processing (.fif format for MNE). It outlines the steps for specifying data directories, channel names, and preprocessing options like ICA.

Input: Raw EEG and fNIRS data files.
Output: Preprocessed data saved in .fif format, ready for detailed analysis in the main processing pipeline.
