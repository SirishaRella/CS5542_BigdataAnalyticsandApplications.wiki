### Objectives:
**[1. Dataset](#datset_description)**<br>
**[2. Performing NLP](#nlp)**<br>
**[3. Displaying Image Statistics](#statistics)**<br>
**[4. SIFT feature extraction](#sift)**<br>
<a name="datset_description"/>
_________________________________________________________________________________________________________________________
## 1. Dataset
Used flickr30 dataset to retrieve the images related to basketball, baseball and football.
![](https://github.com/SirishaRella/CS5542_BigdataAnalyticsandApplications/blob/master/Lab-1/documentation/caption_dataset.PNG)
<a name="nlp"/>
__________________________________________________________________________________________________________________________
## 2. Performing NLP
### a. Dataset that contains captions with the filename.
![](https://github.com/SirishaRella/CS5542_BigdataAnalyticsandApplications/blob/master/Lab-1/documentation/caption_dataset.PNG)
### b. Search keywords in captions
![](https://github.com/SirishaRella/CS5542_BigdataAnalyticsandApplications/blob/master/Lab-1/documentation/keyword_dataset.PNG)
### c. Pipeline for tokenization and Lemmatisation.
### d. Create directories for all the keywords to store corresponding images
![](https://github.com/SirishaRella/CS5542_BigdataAnalyticsandApplications/blob/master/Lab-1/documentation/create_empty_folders.PNG)
### e. Creation and Running of pipeline
![](https://github.com/SirishaRella/CS5542_BigdataAnalyticsandApplications/blob/master/Lab-1/documentation/pipeline.PNG)
![](https://github.com/SirishaRella/CS5542_BigdataAnalyticsandApplications/blob/master/Lab-1/documentation/annotation.PNG)
### f. Performing Lemmatization to find the keywords in captions
### g. Once the keyword is present in the caption using regular expression we are finding the corresponding images in image directory.
![](https://github.com/SirishaRella/CS5542_BigdataAnalyticsandApplications/blob/master/Lab-1/documentation/move_images.PNG)
<a name="statistics"/>
__________________________________________________________________________________________________________________________
## 3. Image Statistics
### a. Intializing the values to 0.
![](https://github.com/SirishaRella/CS5542_BigdataAnalyticsandApplications/blob/master/Lab-1/Documentation/intiialization_hashmap.PNG)
### b. Code that checks for image name and find all the images if we find a keyword in the caption.
![](https://github.com/SirishaRella/CS5542_BigdataAnalyticsandApplications/blob/master/Lab-1/Documentation/ImageStatistics_code.PNG)

### c. Image Statistics that displays the count of all the images with those search keywords.
![](https://github.com/SirishaRella/CS5542_BigdataAnalyticsandApplications/blob/master/Lab-1/Documentation/ImageStatistics.PNG)

_________________________________________________________________________________________________________________________
## 4. Sample images and perform SIFT feature extraction

### Extraction of key features using SIFT for the extracted images using NLP and Lemmatization. 
![](https://github.com/SirishaRella/CS5542_BigdataAnalyticsandApplications/blob/master/Lab-1/Documentation/code1.PNG)
![](https://github.com/SirishaRella/CS5542_BigdataAnalyticsandApplications/blob/master/Lab-1/Documentation/sift.PNG)
![](https://github.com/SirishaRella/CS5542_BigdataAnalyticsandApplications/blob/master/Lab-1/Documentation/code2.PNG)
![](https://github.com/SirishaRella/CS5542_BigdataAnalyticsandApplications/blob/master/Lab-1/Documentation/sift2.PNG)