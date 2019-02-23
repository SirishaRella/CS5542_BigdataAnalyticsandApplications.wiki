### Table of Contents
**[1. Dataset Description](#datset_description)**<br>
**[2. Perform NLP on top of captions](#nlp)**<br>
**[3. Image Statistics](#statistics)**<br>
**[4. Sample images and perform SIFT feature extraction](#sift)**<br>
<a name="datset_description"/>
## 1. Dataset Description
![](https://github.com/SirishaRella/CS5542_BigdataAnalyticsandApplications/blob/master/Lab-1/documentation/caption_dataset.PNG)
<a name="nlp"/>
## 2. Perform NLP on top of captions
### a. Caption dataset contains the captions with its corresponding image file name.
![](https://github.com/SirishaRella/CS5542_BigdataAnalyticsandApplications/blob/master/Lab-1/documentation/caption_dataset.PNG)
### b. Keyword dataset contains the words to be searched in captions.
![](https://github.com/SirishaRella/CS5542_BigdataAnalyticsandApplications/blob/master/Lab-1/documentation/keyword_dataset.PNG)
### c. Now we create a [StanfordCoreNLP](https://stanfordnlp.github.io/CoreNLP/) pipeline, with [POS](https://stanfordnlp.github.io/CoreNLP/pos.html) tagging, [lemmatization](https://stanfordnlp.github.io/CoreNLP/lemma.html)
### d. Create empty folders for each keyword.
![](https://github.com/SirishaRella/CS5542_BigdataAnalyticsandApplications/blob/master/Lab-1/documentation/create_empty_folders.PNG)
### e. After creating the StanforsCoreNLP pipeline, We create an empty Annotation and run the pipeline on each caption in caption dataset.
![](https://github.com/SirishaRella/CS5542_BigdataAnalyticsandApplications/blob/master/Lab-1/documentation/pipeline.PNG)
![](https://github.com/SirishaRella/CS5542_BigdataAnalyticsandApplications/blob/master/Lab-1/documentation/annotation.PNG)
### f. Now performing Lemmatization on the CoreAnnotations to find whether the caption consists keyword.
### g. If a caption contains the keyword then we find its image file name and copy it to corresponding keyword folders.
![](https://github.com/SirishaRella/CS5542_BigdataAnalyticsandApplications/blob/master/Lab-1/documentation/move_images.PNG)
<a name="statistics"/>
## 3. Image Statistics
<a name="sift"/>
## 4. Sample images and perform SIFT feature extraction

