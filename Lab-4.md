# Image Caption Generator

# Objective:

### Developed a CNN-LSTM model that can generate an automatic commentary for a video. 

# Steps:

### Given a youtube video link where it generates a video and caption file using pytube module. 

![](https://github.com/SirishaRella/CS5542_BigdataAnalyticsandApplications/blob/master/Lab-4/Documentation/download_video.JPG)

### Breaking the video into frames for every 5 seconds and cleaning the captions file to make sure it fits to the LSTM model.

![](https://github.com/SirishaRella/CS5542_BigdataAnalyticsandApplications/blob/master/Lab-4/Documentation/captions_sc.JPG)

# Model building and training:

Used Lab-3 image caption generator model with keras to train the model.

# Output:
Took a sample test video link from youtube, broke the video into frames and generated captions for each frame which ultimately combined to form a commentary for the video

![](https://github.com/SirishaRella/CS5542_BigdataAnalyticsandApplications/blob/master/Lab-4/Documentation/output.JPG)